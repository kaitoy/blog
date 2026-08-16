+++
categories = ["Programming"]
title = "ハンドシェイクよ、さらば。MCP 2026-07-28が変えたもの"
date = "2026-08-15T17:14:01+09:00"
tags = ["MCP", "GenAI", "LLM"]
draft = true
cover = "mcp.png"
slug = "stateless-mcp-server"
highlight = true
highlightStyle = "monokai"
highlightLanguages = ["json", "http"]
mermaid = true
+++

MCPの最新仕様2026-07-28版の変更点を解説する記事。
プロトコルレベルではセッションの概念が消えて、MCPサーバーをステートレスに書きやすくなった。

<!--more-->

なお、この記事には生成AIの出力が含まれる。

{{< google-adsense >}}

# 2026-07-28版がやってきた
去年、[ツールだけじゃない。MCPの全機能を完全に理解する](https://www.kaitoy.xyz/2025/11/23/all-about-mcp/)という記事で、当時のMCPの機能を一通り解説した。
その後[ズンドコキヨシMCPサーバー](https://www.kaitoy.xyz/2025/12/21/zundoko-mcp-server-1/)を作って全機能を実装し、MCPを完全に理解した気になっていた。

ところが2026年7月28日、[MCPの新しい仕様](https://blog.modelcontextprotocol.io/posts/2026-07-28/)が出た。
中身を読んで、完全に理解していたつもりのものが半分くらい無くなっていて驚いた。

**今回の改訂はマイナーチェンジではない。** ざっくり言うと以下の2つが起きた。

1. `initialize`ハンドシェイクと`Mcp-Session-Id`が廃止され、**プロトコルからセッションという概念が消えた**
2. サーバーからクライアントへリクエストを送る仕組みが廃止され、**MRTR (Multi Round-Trip Requests)** という新しいパターンに置き換わった

どちらも後方互換性の無い変更で、既存のMCPサーバーやクライアントはそのままでは新仕様と話せない。
[Changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog)にはMajor changesが9項目、Minor changesが12項目、非推奨化が4項目並んでいる。

SDKの対応は速く、Tier 1のTypeScript、Python、Go、C#は仕様公開と同時に新版をサポートし、Rust SDKもbetaが出ているそうだ。

この記事では、まず旧仕様をおさらいしてから、ステートレス化とMRTRを重点的に、その他の変更点も一通り見ていく。

# おさらい: 2025-11-25までのMCP
機能の全体像は[前の記事](https://www.kaitoy.xyz/2025/11/23/all-about-mcp/)に書いたので、ここでは今回の変更に関わる部分だけ思い出しておく。

## セッションとハンドシェイク
旧仕様のMCPは、通信を始める前に握手をする必要があった。

1. クライアントが`initialize`リクエストを送り、自分のプロトコルバージョンとcapabilities(対応機能)を伝える
2. サーバーが自分のバージョンとcapabilitiesを返す
3. クライアントが`notifications/initialized`通知を送って握手完了

Streamable HTTPトランスポートでは、この`initialize`のレスポンスでサーバーが`Mcp-Session-Id`ヘッダを返し、クライアントは以降の全リクエストにそのIDを付ける。
セッションを終わらせたいときは、そのIDを付けてHTTP DELETEを投げる。

**つまり、握手で合意した内容がセッションに紐付いて保持され、以降のリクエストはその文脈の上で処理される** という設計だった。

## サーバーからクライアントへのリクエスト
MCPは双方向プロトコルで、サーバーからクライアントにリクエストを送ることもできた。

* `roots/list`: サーバーがアクセスしていいディレクトリを訊く
* `sampling/createMessage`: サーバーがホスト側のLLMを使う
* `elicitation/create`: サーバーがユーザーに追加情報を訊く

Streamable HTTPの場合、これらはクライアントがHTTP GETで開いた常設のSSEストリーム、またはリクエスト処理中のSSEレスポンスストリームに流れてきた。
`tools/call`を処理している最中に、サーバーが「ところでどのリージョンに作る?」とユーザーに訊き返す、といったことができたわけだ。

## それが生んでいた制約
この設計は素直で分かりやすい反面、サーバーをスケールさせようとすると途端に面倒になる。

* **セッションの状態をどこかに持たないといけない。** `Mcp-Session-Id`に対応する状態(合意したバージョン、クライアントのcapabilities、アプリケーション固有の文脈)をサーバーが覚えている必要がある
* **ロードバランサーをステートフルにしないといけない。** セッションを握ったインスタンスに後続のリクエストを貼り付ける(sticky session)か、さもなくば全インスタンスでセッション状態を共有ストレージに置く必要がある
* **コネクションを開きっぱなしにしないといけない。** サーバーからリクエストを送るには、送るための経路が開いていなければならない。オートスケールでインスタンスを落とせば、その上のセッションは全部死ぬ

要するに、**旧仕様のMCPサーバーはWebSocketサーバーに近い運用を強いられていた。** ステートレスなHTTP APIをコンテナで並べてラウンドロビンで捌く、という今どき一番ありふれた構成が、そのままでは使えなかった。

{{< mermaid >}}
sequenceDiagram
    participant C as MCPクライアント
    participant LB as ロードバランサー
    participant SA as サーバーA
    participant SB as サーバーB
    C->>LB: initialize
    LB->>SA: initialize
    SA-->>C: Mcp-Session-Id: abc123
    C->>LB: notifications/initialized
    Note over LB: 以降 abc123 のリクエストは<br/>Aに貼り付けないといけない
    C->>LB: tools/call (Mcp-Session-Id: abc123)
    LB->>SA: tools/call
    SA-->>C: 結果
    Note over SB: BはAが握った状態を知らないので<br/>ここには回せない
{{< /mermaid >}}

2026-07-28版で、この制約は丸ごと取り払われた。

# MCPはステートレスになった
新仕様の[Overview](https://modelcontextprotocol.io/specification/2026-07-28/basic)には、こう書いてある。

> The Model Context Protocol (MCP) is a **stateless protocol**: all the information needed to process a request is contained in the request itself.

リクエストの処理に必要な情報は、すべてそのリクエストの中に入っている。
サーバーは各リクエストを独立に処理し、**同じコネクション上の過去のリクエストからも文脈を推測してはならない。**

## initialize/initialized は廃止された
握手が無くなった代わりに、握手で伝えていた情報は各リクエストの`_meta`フィールドが運ぶようになった。

| キー | 型 | 必須 | 内容 |
|---|---|---|---|
| `io.modelcontextprotocol/protocolVersion` | `string` | Yes | このリクエストのプロトコルバージョン |
| `io.modelcontextprotocol/clientCapabilities` | `ClientCapabilities` | Yes | このリクエストに関係するクライアントのcapabilities |
| `io.modelcontextprotocol/clientInfo` | `Implementation` | No | クライアントの名前とバージョン |
| `io.modelcontextprotocol/logLevel` | `LoggingLevel` | No | このリクエストについてサーバーが出すログの最低レベル |

`clientInfo`は必須ではないが、特に理由が無ければ毎回入れるべき(SHOULD)とされている。
逆にサーバーは、各レスポンスの`_meta`に`io.modelcontextprotocol/serverInfo`を入れて自分を名乗るべき(SHOULD)。

Streamable HTTPでの`tools/call`は、こうなる([出典](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http))。

```http
POST /mcp HTTP/1.1
Content-Type: application/json
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: get_weather

{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "get_weather",
    "arguments": {
      "location": "Seattle, WA"
    },
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": {
        "name": "ExampleClient",
        "version": "1.0.0"
      },
      "io.modelcontextprotocol/clientCapabilities": {}
    }
  }
}
```

必須フィールドが欠けたリクエストは不正な扱いで、サーバーは`-32602` (Invalid params)、HTTPなら400を返さなければならない。
また、**サーバーはクライアントが宣言していないcapabilityに依存してはいけない。** 処理に必要なのに宣言されていなければ、`MissingRequiredClientCapabilityError` (`-32021`)を返し、`data.requiredCapabilities`に足りないものを列挙する。

なお`clientInfo`と`serverInfo`は自己申告で、プロトコルは検証しない。表示やログ、デバッグ用であって、これを見て挙動を変えたりセキュリティ判断に使ったりしてはいけないと明記された。

## Mcp-Session-Id も廃止された
セッションが無くなったので、`tools/list`、`resources/list`、`prompts/list`の結果がコネクションごとに変わることも無くなった。
リストの中身はサーバーの状態と認証されたユーザーで決まるものであって、「このコネクションだから」で変わってはいけない。

では、リクエストをまたいで持ち回りたい状態はどうするのか。仕様の答えは明快で、**サーバーが明示的なハンドルを発行して、それをツールの引数として普通に受け渡す。**

例えば「クエリを発行してカーソルを返し、次の呼び出しで続きを読む」ようなツールなら、1回目の戻り値にカーソルIDを載せ、LLMにそれを次の`tools/call`の引数として渡させればいい。
コネクションやセッションに状態を隠すのではなく、**状態をプロトコルの表に出す** という方針だ。

同じ理屈で、stdioトランスポートのプロセスもセッションではなくなった。
1本のstdioプロセスの上に無関係なリクエストが混ざって流れてくることを前提にしなければならないし、クライアントは会話やスレッドの単位でプロセスの寿命を決めるべきではない、とされている。

## 代わりに server/discover が入った
握手が無くなると、クライアントはサーバーの素性を知る手段を失う。
そこで`server/discover`というRPCが追加された。**サーバーは必ず実装しなければならない。** クライアントが呼ぶかどうかは任意。

リクエストは`_meta`以外に中身が無く、レスポンスはこうなる([出典](https://modelcontextprotocol.io/specification/2026-07-28/server/discover))。

```json
{
  "jsonrpc": "2.0",
  "id": "discover-1",
  "result": {
    "resultType": "complete",
    "supportedVersions": ["2026-07-28"],
    "capabilities": {
      "tools": {},
      "resources": {}
    },
    "_meta": {
      "io.modelcontextprotocol/serverInfo": {
        "name": "ExampleServer",
        "version": "1.0.0"
      }
    },
    "instructions": "This server provides weather and resource utilities.",
    "ttlMs": 3600000,
    "cacheScope": "public"
  }
}
```

`initialize`との決定的な違いは、**これを呼ばなくても他のRPCを投げていい** ことだ。
`server/discover`は「サーバーの情報を1発でまとめて取る便利RPC」であって、通らないと先へ進めない関門ではない。

## バージョン交渉はリクエストごとに行われる
バージョンの合意も握手ではなくなった。
クライアントは毎回のリクエストでバージョンを名乗り、サーバーはリクエストごとに受け入れるか拒むかを決める。

サポートしていないバージョンなら、サーバーは自分が話せるバージョンを列挙して返す。

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32022,
    "message": "Unsupported protocol version",
    "data": {
      "supported": ["2026-07-28", "2025-11-25"],
      "requested": "1900-01-01"
    }
  }
}
```

クライアントは`supported`から共通のバージョンを選んで投げ直す。
仕様は、握手ベースの2025-11-25以前を**legacy**、リクエストごとにメタデータを運ぶ2026-07-28以降を**modern**、両対応の実装を**dual-era**と呼び分けている。

## 通知の受け口は subscriptions/listen に一本化された
旧仕様では、サーバー起点のメッセージを受けるためにHTTP GETで常設SSEストリームを開き、リソースの変更通知は`resources/subscribe`で個別に購読していた。
**このGETエンドポイントと`resources/subscribe`/`resources/unsubscribe`は廃止された。**

代わりに`subscriptions/listen`という単一のリクエストがある。
これはPOSTで投げる普通のリクエストで、そのレスポンスストリームが開きっぱなしになって通知を運ぶ。
クライアントは受け取りたい通知の種類を指定して申し込む。

* `toolsListChanged`
* `promptsListChanged`
* `resourcesListChanged`
* `resourceSubscriptions`

サーバーは受理を返し、以降の通知には`io.modelcontextprotocol/subscriptionId`を付けて、どの購読に対応する通知かを分かるようにする。

一方、`notifications/progress`や`notifications/message`のようなリクエストに紐付く通知は、従来どおり**そのリクエストのレスポンスストリームに流れる。** listenストリームには乗らない。
長時間開くストリームなので、間欠期にコネクションを切られないようSSEのコメント行(`:`で始まる行)をキープアライブとして流すことが推奨されている。

## いくつかの機能が消えた
* **`ping`**: 廃止。生死確認はトランスポート層でやれということだと思う
* **`logging/setLevel`**: 廃止。ログレベルはリクエストごとに`_meta`の`io.modelcontextprotocol/logLevel`で指定する。**このフィールドが無いリクエストについて、サーバーは`notifications/message`を出してはならない**
* **`notifications/roots/list_changed`**: 廃止

`logging/setLevel`が消えたのはステートレス化の帰結として素直だ。
「このセッションのログレベルはdebug」という状態を持てなくなったのだから、リクエストごとに言うしかない。

## SSEの再開もできなくなった
`Last-Event-ID`ヘッダとSSEのイベントIDによるストリーム再開とメッセージ再送も廃止された。
ストリームが切れたら、その処理中のリクエストは失われる。**クライアントは新しいrequest IDで投げ直す。**

これも「サーバーは何も覚えない」の徹底で、再送のために送信済みメッセージをバッファしておく必要が無くなった。
なおStreamable HTTPでは、SSEレスポンスストリームを閉じること自体がキャンセルの合図になったので、`notifications/cancelled`はstdio専用になっている。

## 何が嬉しいのか
ここまで削ぎ落とすと、MCPサーバーは **ただのHTTP APIサーバー** になる。

公式ブログの表現を借りれば、どのリクエストも「共有ストレージ無しで、素のラウンドロビンなロードバランサーの背後にある任意のサーバーインスタンスに着地できる」。

{{< mermaid >}}
sequenceDiagram
    participant C as MCPクライアント
    participant LB as ロードバランサー
    participant SA as サーバーA
    participant SB as サーバーB
    C->>LB: tools/list (_meta にバージョンとcapabilities)
    LB->>SA: tools/list
    SA-->>C: 結果
    C->>LB: tools/call (_meta にバージョンとcapabilities)
    LB->>SB: tools/call
    SB-->>C: 結果
    Note over LB,SB: どのリクエストも自己完結しているので<br/>どのインスタンスに振ってもいい
{{< /mermaid >}}

実務上のうまみは結構大きい。

* **sticky sessionの設定が要らない。** ALBのターゲットグループもKubernetesのServiceも、何も考えずデフォルトでいい
* **セッションストアが要らない。** Redisやらセッションアフィニティやらをスケールアウトのために用意する必要がない
* **スケールインでセッションが死なない。** 処理中のリクエストさえ捌き終わればインスタンスを落とせる
* **サーバーレスに素直に載る。** AWS LambdaやCloud Runのような、インスタンスの生存を前提にできない環境でMCPサーバーが普通に書ける。旧仕様でこれをやろうとすると、セッション状態を外部に追い出す作り込みが要った

さらに、Streamable HTTPのPOSTには`Mcp-Method`と`Mcp-Name`ヘッダの付与が必須になった。
`Mcp-Method`はJSON-RPCの`method`、`Mcp-Name`は`params.name`または`params.uri`のコピーだ。

```http
POST /mcp HTTP/1.1
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: get_weather
```

**ボディをパースせずにHTTPヘッダだけでルーティングやレート制限、WAFのポリシー適用ができる。** 「`delete_*`系ツールだけ別の承認フローに回す」「テナントごとに`tools/call`のレートを絞る」といったことが、MCPを理解しないミドルウェアでもできるようになった。
当然ヘッダとボディが食い違うと危ないので、ボディを処理するサーバーは両者の一致を検証し、違っていたら`HeaderMismatch` (`-32020`)を返さなければならない。

セッションを無くしたのは思い切った判断だと思うが、MCPが「ローカルで動くツール連携」から「本番のリモートサービス」に軸足を移した以上、遅かれ早かれ必要だった変更だと思う。
そして**そのしわ寄せが行ったのが、次に見るMRTRである。**

# MRTR: サーバーが訊き返す作法が変わった
セッションと常設ストリームを捨てたということは、**サーバーからクライアントへリクエストを送る経路も捨てた** ということだ。
ElicitationとSampling、Rootsは、どうやって動くのか。

## 双方向リクエストは廃止された
仕様には明確に書かれている。

> Servers **MUST** send server-to-client requests (such as `roots/list`, `sampling/createMessage`, or `elicitation/create`) using the MRTR pattern. The previous pattern of server-initiated requests is no longer supported. This is a breaking change.

サーバーは自前のJSON-RPCリクエストを送れなくなった。
代わりに導入されたのが **MRTR (Multi Round-Trip Requests)** で、サーバーは「情報が足りない」という**結果を返して一旦終わる。**

## MRTRの流れ
{{< mermaid >}}
sequenceDiagram
    participant U as ユーザー
    participant C as MCPクライアント
    participant S as MCPサーバー
    C->>S: tools/call (id: 1)
    Note over S: 処理に必要な情報が足りない
    S-->>C: InputRequiredResult (id: 1)<br/>inputRequests + requestState
    Note over C,S: 最初のリクエストはここで終了
    C->>U: 入力を求める
    U-->>C: 入力を返す
    C->>S: tools/call (id: 2)<br/>元の引数 + inputResponses + requestState
    Note over S: requestStateから文脈を復元して<br/>処理を完了
    S-->>C: CallToolResult (id: 2)
{{< /mermaid >}}

重要なのは、**リトライが別のrequest IDを持つ完全に独立したリクエストである** ことだ。仕様はrequest IDを変えることを要求している。
リトライを処理するサーバーは、リトライリクエストに直接書いてある情報以外は何も要らない。だから最初のリクエストと別のインスタンスに着地しても構わない。

## すべてのResultに resultType が付いた
MRTRを成立させるため、レスポンスの`result`には`resultType`フィールドが必須になった。

* `"complete"`: 通常の結果。中身は最終的な内容
* `"input_required"`: 未完了。中身は`InputRequiredResult`

拡張が独自の`resultType`を追加することもできるが、クライアントが知らない値は不正として扱う。
旧バージョンのサーバーは`resultType`を返さないので、**フィールドが無い場合は`"complete"`とみなす** ことになっている。

## InputRequiredResult の中身
`InputRequiredResult`が持つのは2つのフィールドだけだ。

* `inputRequests` (任意): サーバーがクライアントに叶えてほしいリクエストのマップ。キーはサーバーが振る識別子、値は`ElicitRequest`、`CreateMessageRequest`、`ListRootsRequest`のいずれか
* `requestState` (任意): サーバーにとってのみ意味がある不透明な文字列

どちらか一方は必ず入っていなければならない。実例はこうなる([出典](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr))。

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "resultType": "input_required",
    "inputRequests": {
      "github_login": {
        "method": "elicitation/create",
        "params": {
          "mode": "form",
          "message": "Please provide your GitHub username",
          "requestedSchema": {
            "type": "object",
            "properties": {
              "name": { "type": "string" }
            },
            "required": ["name"]
          }
        }
      },
      "capital_of_france": {
        "method": "sampling/createMessage",
        "params": {
          "messages": [
            {
              "role": "user",
              "content": {
                "type": "text",
                "text": "What is the capital of France?"
              }
            }
          ],
          "systemPrompt": "You are a helpful assistant.",
          "maxTokens": 100
        }
      }
    },
    "requestState": "AEAD-protected blob"
  }
}
```

マップになっているので、**複数の問い合わせを1往復にまとめられる。** ユーザーへの質問とLLMへの問い合わせを同時に投げて、両方の答えを一度に受け取れる。旧仕様の逐次リクエストより効率がいい場面は多そうだ。

クライアントは同じキーで答えを返す。

```json
{
  "github_login": {
    "action": "accept",
    "content": {
      "name": "octocat"
    }
  },
  "capital_of_france": {
    "role": "assistant",
    "content": {
      "type": "text",
      "text": "The capital of France is Paris."
    },
    "model": "claude-3-sonnet-20240307",
    "stopReason": "endTurn"
  }
}
```

これを`inputResponses`として、`requestState`をそのまま添えて、元のリクエストを投げ直す。

## MRTRが使えるのは3つのリクエストだけ
`InputRequiredResult`を返していいのは以下に限られる。

* `tools/call`
* `resources/read`
* `prompts/get`

これ以外のリクエストで返してはならない。`tools/list`が「情報が足りない」と言い出さないのは当然として、`completion/complete`あたりも対象外である点は覚えておいたほうがいい。

なお、サーバーは**クライアントが叶えてくれることを期待してはいけない。** クライアントがリトライしてこない可能性は常にあるし、逆にサーバーが必要な情報を集めるまで何度も`InputRequiredResult`を返し続けることも許されている。
クライアントが要求した情報の一部を返してこなかった場合も、エラーにせず改めて`InputRequiredResult`で訊き直すべき(SHOULD)とされている。

## requestState の面倒はサーバーが見る
ステートレス化のツケは、この`requestState`に集約されている。

クライアントから見れば`requestState`はただの文字列で、**中身を覗いても解釈しても改変してもいけない。** そのまま返すだけ。
問題はサーバー側だ。仕様の要求はなかなか厳しい。

* リクエストに`requestState`が含まれる場合、サーバーは**それを攻撃者が制御する入力として扱わなければならない**
* 認可やリソースアクセス、業務ロジックに影響するなら、HMACやAEADで完全性を保護し、検証に失敗した状態は拒否しなければならない
* リプレイ対策として、完全性保護されたペイロードの中に以下を入れて毎回検証すべき(SHOULD)
    * 認証済みのプリンシパル。別のプリンシパルが提示した状態は拒否する
    * 短いTTL。期限切れは拒否する
    * 元リクエストの識別子(メソッド名とパラメータのダイジェストなど)。合致しないリクエストで提示された状態は拒否する
* これらはリプレイの窓を狭めるだけで**単回使用は保証しない。** 一度しか使ってはいけない`requestState`(ワンタイムの引き換えなど)は、サーバー側で別途その不変条件を守らなければならない

「状態を持たなくていい」と言われて喜んだのも束の間、**サーバーは状態を暗号化して署名してクライアントに預ける責務を負った** ことになる。
セッションIDをRedisに入れるのと、AEADで封をしたトークンをクライアントに持たせるのと、実装の手間はたぶん大差ない。それでも自分は後者を取る。前者はインフラの問題で、後者はアプリケーションの問題だからだ。デプロイ構成を気にせずコードだけで完結するし、SDKもここは面倒を見てくれるようになっている。

## Elicitationはこう変わった
[前の記事](https://www.kaitoy.xyz/2025/11/23/all-about-mcp/)や[ズンドコMCPサーバーのElicitation編](https://www.kaitoy.xyz/2025/12/29/zundoko-mcp-server-2/)で書いたElicitationは、今回一番作法が変わった機能だ。

**変わらなかったもの:**

* formモードとurlモードの2種類がある(urlモードは2025-11-25で入った)
* formモードのスキーマはフラットなオブジェクトとプリミティブ型に限られる
* **formモードでパスワードやAPIキーなどの秘密情報を訊いてはならない。** そういうものはurlモードを使う
* 応答は`accept` / `decline` / `cancel`の3アクション

**変わったもの:**

まず、`elicitation/create`はサーバー起点のリクエストではなく、`InputRequiredResult`の`inputRequests`に載せる要求になった。
capabilityの宣言先も変わり、クライアントは各リクエストの`_meta.io.modelcontextprotocol/clientCapabilities`で毎回宣言する。

```json
{
  "_meta": {
    "io.modelcontextprotocol/clientCapabilities": {
      "elicitation": {
        "form": {},
        "url": {}
      }
    }
  }
}
```

空オブジェクト`{}`はformモードのみの宣言と等価という後方互換ルールがある。
そして**クライアントが宣言していないモードのelicitationを、サーバーは送ってはならない。**

そして一番大きいのが、**`notifications/elicitation/complete`通知と、urlモードの`elicitationId`フィールドが削除された** ことだ。どちらも2025-11-25で導入されたばかりだったが、1バージョンで消えた。

urlモードは、ユーザーをブラウザで外部のURLに飛ばして、MCPクライアントを通らない経路で情報を渡してもらう仕組みだ。
旧仕様では、外部での操作が終わったらサーバーが`notifications/elicitation/complete`を送って知らせ、`elicitationId`で対応付けていた。
サーバー起点のメッセージが送れなくなった以上、この完了通知は成立しない。

新仕様では、**クライアントは元のリクエストをリトライすることでしか結果を知れない。**

{{< mermaid >}}
sequenceDiagram
    participant B as ブラウザ
    participant U as ユーザー
    participant C as MCPクライアント
    participant S as MCPサーバー
    C->>S: tools/call (id: 1)
    Note over S: 秘密情報が必要
    S-->>C: InputRequiredResult<br/>elicitation/create (mode: url) + requestState
    C->>U: このURLを開いていいか確認
    U-->>C: 同意
    C->>B: URLを開く
    C->>S: tools/call (id: 2)<br/>action: accept + requestState
    Note over S: requestStateから対象を特定<br/>完了までブロックすることもある
    B-->>S: ユーザーが外部で入力を完了
    S-->>C: CallToolResult (id: 2)
{{< /mermaid >}}

ここで返る`action: "accept"`は「**URLを開くことにユーザーが同意した**」という意味でしかなく、外部での操作が完了したことは意味しない。
サーバーはリトライを受け取った時点で、`requestState`(または自前で保持した状態)から外部操作が終わったかを判断し、終わっていれば最終結果を、まだなら改めて`InputRequiredResult`を返す。
クライアント側には、ユーザーが手動でリトライやキャンセルをできるUIを用意することが求められている。

`elicitationId`の代わりに何を使うかというと、**サーバーが自分の識別子を`requestState`にエンコードする。** ここでも`requestState`だ。

ちなみにurlモードでサードパーティのOAuthフローを回す場合、フィッシング対策が仕様に明記されている。
悪意あるユーザーAliceがelicitationを発生させ、そのURLを被害者Bobに踏ませると、Bobが認可したトークンがAliceのアイデンティティに紐付いてしまう。
これを防ぐため、**サーバーはelicitationを開始したユーザーとURLを開いたユーザーが同一であることを確認しなければならない。** 具体的には、サードパーティの認可エンドポイントに直接飛ばすのではなく、いったん自分の`/connect`のようなページに飛ばして、セッションクッキーの`sub`とMCPの認可で得た`sub`を突き合わせる、といった実装になる。

## Sampling、Roots、Loggingは非推奨になった
MRTRのおかげでSamplingとRootsも動き続けられるのだが、**この3機能はまとめて非推奨(Deprecated)になった。**

今回同時に導入された[feature lifecycle policy](https://modelcontextprotocol.io/community/feature-lifecycle)により、非推奨になった機能は最低12ヶ月は仕様に残る。既存の実装がすぐ壊れることはないが、新規実装は使うべきではない。

仕様が挙げている移行先はこうなっている。

| 非推奨 | 移行先 |
|---|---|
| Roots | ディレクトリやファイルはツールの引数、リソースURI、サーバーの設定で渡す |
| Sampling | MCPを介さずLLMプロバイダのAPIを直接叩く |
| Logging | stdioならstderrに吐く。あるいはOpenTelemetryを使う |

Samplingは、[前の記事](https://www.kaitoy.xyz/2025/11/23/all-about-mcp/)でも「MCPサーバー提供者がLLMを用意できないときに使えると思う」と書いたものの、実装をほとんど見なかった機能だ。
ホスト側のLLMを勝手に使われるとコストもコンテキストも制御しづらいので、素直にサーバー自身がLLM APIを叩けばいい、という結論になったのだと思う。

Loggingの非推奨とOpenTelemetryへの誘導は納得感がある。今回`_meta`の`traceparent` / `tracestate` / `baggage`によるトレースコンテキスト伝播も仕様に明記されたので、観測は標準的な仕組みに寄せていく方向がはっきりした。

# その他の変更点
主役級の2つ以外にも変更は多い。ざっと拾っておく。

## Tasksはコアから拡張機能へ
実験的機能だったTasksは、コアプロトコルから外れて`io.modelcontextprotocol/tasks`という公式拡張になった。設計も変わっている。

* ブロッキングする`tasks/result`を廃止し、`tasks/get`によるポーリングに変更
* クライアントからタスクへ入力を渡す`tasks/update`を追加
* `tasks/list`を削除
* サーバーはリクエストごとのopt-in無しに、タスクハンドルを自発的に返せるようになった

MRTRが「今のリクエストを完了させるために訊き返す」ためのもので、Tasksが「処理を非同期に継続する」ためのもの、という住み分けになる。

## キャッシュのヒントが必須になった
`tools/list`、`prompts/list`、`resources/list`、`resources/read`、`resources/templates/list`の結果に、`CacheableResult`インターフェイスによる2つのフィールドが必須になった。

* `ttlMs`: 鮮度のヒント(ミリ秒)。クライアントはこの間キャッシュしてポーリングを減らせる
* `cacheScope`: `"public"`か`"private"`。共有中間装置がキャッシュしていいかを制御する

既存の`listChanged`通知を置き換えるものではなく、補完するものと位置付けられている。
併せて、**`tools/list`はツールを決定的な順序で返すべき(SHOULD)** となった。クライアント側のキャッシュのためでもあるが、**LLMのプロンプトキャッシュのヒット率を上げるため** という理由が挙がっているのが面白い。プロトコルの仕様書にプロンプトキャッシュの都合が書かれる時代になった。

## HTTPヘッダ
前述の`Mcp-Method`と`Mcp-Name`に加えて、`x-mcp-header`という仕組みが入った。
サーバーがツールの`inputSchema`のプロパティに`x-mcp-header`アノテーションを付けると、クライアントはその引数の値を`Mcp-Param-{Name}`ヘッダにミラーする。

```json
{
  "name": "execute_sql",
  "inputSchema": {
    "type": "object",
    "properties": {
      "region": {
        "type": "string",
        "x-mcp-header": "Region"
      },
      "query": { "type": "string" }
    },
    "required": ["region", "query"]
  }
}
```

これで`Mcp-Param-Region: us-west1`が付き、リージョンによるルーティングをボディを見ずにできる。
サーバーの実装は任意だが、**クライアントは対応必須。** 値がASCIIで表現できない場合は`=?base64?{値}?=`という形式でエンコードする。

## 認可
* 認可サーバーは[RFC 9207](https://datatracker.ietf.org/doc/html/rfc9207)の`iss`パラメータを返すべき(SHOULD)で、**クライアントは認可コードを引き換える前に`iss`を検証しなければならない**
* Dynamic Client Registration (DCR)では、OpenID Connectのリダイレクトモード衝突を避けるため`application_type`を適切に指定する
* クライアントのクレデンシャルは、それを発行した認可サーバーに束縛される。issuer識別子をキーにして保存し、別の認可サーバーで使い回してはならず、認可サーバーが変わったら登録し直す
* **DCR自体が非推奨になり、[Client ID Metadata Documents (CIMD)](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/client-registration#client-id-metadata-documents)が推奨になった。** CIMDに対応しない認可サーバーとの互換のためにDCRは残る

## スキーマ
* `inputSchema`と`outputSchema`が、JSON Schema 2020-12の任意のキーワードを使えるようになった。`structuredContent`も任意のJSON値でよくなった
* `$ref`がネットワークURIを指していても、**自動で辿ってはならない。** オプトインで有効にする場合もホストのallowlistや、ループバックやリンクローカル、プライベートアドレスの拒否が求められる
* `anyOf`、`oneOf`、`allOf`、`if`/`then`/`else`、`$defs`はDoSの温床なので、深さやサブスキーマ数の上限を設けるべき(SHOULD)

## エラーコードの整理
JSON-RPCが実装定義用に予約している`-32000`〜`-32099`が分割された。

* `-32000`〜`-32019`: レガシー。既存SDKの使用を追認する枠で、新しいコードを割り当ててはならない
* `-32020`〜`-32099`: MCP仕様が専有

この整理に伴い、今回のドラフトで導入されたコードが振り直された。`HeaderMismatch`が`-32020`、`MissingRequiredClientCapability`が`-32021`、`UnsupportedProtocolVersion`が`-32022`。
また、リソースが見つからないエラーが`-32002`から`-32602` (Invalid Params)に変わった。旧サーバーが返す`-32002`はクライアントが受け入れるべき(SHOULD)とされている。

## 拡張機能のネゴシエーション
`ClientCapabilities`と`ServerCapabilities`に`extensions`フィールドが追加された。拡張の識別子をキーに、設定オブジェクトを値に持つマップになる。

```json
{
  "capabilities": {
    "tools": {},
    "extensions": {
      "io.modelcontextprotocol/tasks": {}
    }
  }
}
```

片方が対応していない場合、対応している側はコアの挙動に戻すか、適切なエラーで拒否しなければならない。

## その他の非推奨
* **HTTP+SSEトランスポート** (2024-11-05版のもの)が、正式にDeprecated分類になった。2025-03-26からずっと非推奨扱いではあったが、feature lifecycle policyの下で除去対象として登録された
* Samplingの`includeContext`の値`"thisServer"`と`"allServers"`がDeprecatedに。省略するか`"none"`を使う

# 移行するには
modernとlegacyは基本的に噛み合わない。

* **modernクライアント × legacyサーバー**: 失敗する。stdioでは`server/discover`を先に投げて確実に失敗させ、ユーザーに分かるエラーを出すべき
* **legacyクライアント × modernサーバー**: 失敗する。legacy側にフォールフォワードの手段は無い。modernサーバーは`initialize`へのエラーの中に自分が話せるバージョンを書いておくべき(SHOULD)。それが唯一の手がかりになる
* **dual-eraサーバー**: 両方に対応できる。`_meta`付きのリクエストが来ればステートレスに、`initialize`が来ればlegacyのセマンティクスで処理する。同じエンドポイントで同時に提供してもいい

クライアントがサーバーの世代を見分ける方法はトランスポートごとに違う。

* **stdio**: `server/discover`を投げて探る。modernのエラーが返ればmodern、それ以外のエラーやタイムアウトならlegacyとして`initialize`にフォールバック
* **Streamable HTTP**: modernなリクエストを投げてみる。400が返ったらボディを見て、`UnsupportedProtocolVersionError`のような既知のmodernエラーならmodernサーバーなので投げ直す。ボディが空だったり既知のエラーでなければlegacyとしてフォールバック

400を見た瞬間にフォールバックしてはいけない、というのがポイントだ。modernサーバーもバージョン不一致やcapability不足、ヘッダ不整合で400を返すので、中身を見ないと判別できない。

世代の判定はサーバーの性質であってリクエストごとの性質ではないので、クライアントは結果をプロセスやオリジンの寿命の間キャッシュすべき(SHOULD)とされている。

# まとめ
2026-07-28版の変更を一言でまとめると、**MCPは繋ぎっぱなしの接続を前提にするのをやめ、リクエスト1本で完結するプロトコルになった。**

セッションもハンドシェイクも常設ストリームも消え、MCPサーバーはHTTP APIサーバーとして普通に書けるようになった。
sticky sessionもセッションストアも要らず、スケールアウトもサーバーレスも素直に載る。`Mcp-Method`や`Mcp-Name`のおかげで、MCPを知らないゲートウェイでもルーティングや流量制御ができる。
リモートMCPサーバーを運用する側から見れば、これは間違いなく朗報だ。

一方で、消えた状態がどこかへ行ったわけではない。MRTRの`requestState`という形で、**サーバー実装者の責務として表に出てきた。**
セッションIDを配るのと違って、暗号学的な完全性保護、プリンシパルの束縛、TTL、リプレイ対策までが仕様上の要求になっている。
つまり運用が楽になった分、実装は面倒になった。それでも差し引きでは得だと思う。インフラの制約は自分では選べないが、コードの面倒は自分でどうにかできるからだ。

SamplingとRoots、Loggingの非推奨化も含めて、MCPは「LLMホストの機能をサーバーに貸し出す双方向プロトコル」から「LLMに外部システムを触らせるためのAPI規約」へ、はっきり絞り込まれてきている。
去年ズンドコMCPサーバーで全機能を実装したときは機能の多さに面食らったが、今作り直したら実装するものはだいぶ減るはずだ。Elicitationの往復をMRTRで書き直すのが一番の山になりそうなので、そのうち試してみたい。
