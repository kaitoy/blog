+++
categories = ["Programming"]
title = "MCP Apps詳解 ― MCPで宇宙を見た"
date = "2026-03-21T19:06:41+09:00"
tags = ["MCP", "GenAI", "LLM"]
draft = false
cover = "mcp.png"
slug = "mcp-apps-nasa-images"
highlight = true
highlightLanguages = ["typescript", "html"]
highlightStyle = "monokai"
+++

MCP Appsで宇宙のスライドショーを見れるMCPサーバーを実装して仕組みとユースケースを理解できたので、解説する。

<!--more-->

なお、この記事には生成AIの出力は含まれない。

{{< google-adsense >}}

# MCP Appsとは
MCP自体については[以前の記事](https://www.kaitoy.xyz/2025/11/23/all-about-mcp/)で解説したのでここでは端折る。

[MCP Apps](https://modelcontextprotocol.io/docs/extensions/apps)はMCPを拡張した仕様。
MCP Toolsで取得した結果をWeb UIで見たり、Web UIでMCPサーバーとやり取りできる。

このWeb UIはClaude Desktopとかのチャット画面内に埋め込まれるので、ユーザーはMCPツールの呼び出しからグラフィカルな結果の確認や操作まで、シームレスにできて便利。

# MCP Appsのユースケース
MCP Appsの登場によりMCPは、ツールやリソースの機能による単なるテキストのやり取りから、AIがチャット内で専用の操作パネルやビューアを展開する形態へと進化した。

これにより、以下のようなユースケースが実現できるようになる。

1. **Visualization**

    DatadogとかTableauとかPostgreSQLとか、データをためたり分析したりするサービスにMCPでクエリをかけるケースでは、その結果をテキストで返すより、MCP Appsをつかってグラフや表で見せた方が圧倒的にわかりやすい。

2. **Interactive Canvas**

    CanvaとかDraw.ioとか、デザインしたり図を書いたりするサービスをMCPでAIにつないで、プロンプトで絵や図を生成する場合、自然言語で伝えきれないところがあったり気に入らないところが残ったりして、微調整や仕上げを人手でやりたくなることが多い。

    MCP Appsを使えば、チャットで指示してAIで生成されたものをチャット内に直接埋め込むことができるので、ウィンドウの切り替えなしで確認できるし、エディタを埋め込むような形にすればその場で直接調整できるので便利。

3. **Mini Console**

    [フライトの予約](https://github.com/srinipusuluri/airline_reservation_system_mcp)をしたり、GitHubのIssueやServiceNowのチケットを作ったり、サービスに対してなんらかの操作をするようなMCPサーバーでは、ユーザーのプロンプトでのリクエストを受けて、Elicitationとかでテキストベースのやりとりで情報を補完したりして処理を完遂することもできる。
    けど、やりとりが多いと煩雑だし、テキストベースだと、例えば座席の選択とか非常にやりにくいことが想像できる。

    これをMCP Appsでちょっとした画面を表示して操作できるようにしてあげるだけで、かなりユーザビリティが上がる。

    後述のようにMCP Appsはカメラ機能も使えるので、顔認証したり、パスポートのスキャンしたり、QRコードでモバイル連携したり、テキストベースだと不可能なことも可能になる。

4. **Entertainment**

    MCP AppsはWeb UIが使えるので、スライドショー見せたり、音楽流したり、動画見せたり、ユーザーを単に楽しませるような用途も考えられる。
    従来のMCPツールの実用的な用途を超えて、可能性が広がる。

<br>

この他にも、MCP Appsには後述のようにチャットにメッセージやコンテキストを追加する機能もあるので、Web UIで収集した情報を使ったRAGみたいなことも考えられる。

# NASA Images MCP Server
MCP AppsのEntertainmentユースケースの一例として、宇宙の画像のスライドショーを見れるMCPサーバーを作った。

[NASA Images MCP Server](https://www.npmjs.com/package/@kaitoy/nasa-images-mcp-server):

![nasa-images-mcp.gif](https://github.com/kaitoy/nasa-images-mcp-server/raw/master/nasa-images-mcp.gif)

<br>

これをGitHub CopilotとかClaude Desktopにつないで、「地球の画像が見たい」のようなプロンプトを入力すると、[NASA Images API](https://images.nasa.gov/docs/images.nasa.gov_api_docs.pdf)で画像を検索してMCP AppsのWeb UIで表示する。

[公式MCPレジストリ](https://registry.modelcontextprotocol.io/?q=io.github.kaitoy%2Fnasa-images)にも登録した。

# MCP Appsの仕組み

![mcpApps.svg](/images/mcp-apps-nasa-images/mcpApps.svg)

<br>

MCP Appsは図にするとこんな感じ。
右のMCPホストは、ChatGPTとかClaude DesktopとかのAIチャットアプリ。
それに左のMCPサーバーがつないである構成。
このMCPサーバーは、MCP Apps機能を備えたMCPツールが実装されている。

チャットでそのツールが必要になるようなプロンプトを入力すると、MCPホストがMCPサーバーのツールを呼び出して、そのレスポンスを受け取る。
このレスポンスは普通のMCPツールのレスポンスのJSON-RPCオブジェクトとほぼ同じだけど、`_meta`フィールドに以下のようなUIリソース情報(__UIツールメタデータ__)が付く。

**UIツールメタデータ**:

```typescript
{
  ui: {
    resourceUri?: string;
    visibility?: Array<"model" | "app">;
  }
}
```

`visibility`は誰がツールにアクセスできるかという付加的なフラグで、重要なのは`resourceUri`の方。
`resourceUri`の値は`ui://`というスキーマのURIで、上記レスポンスを返したMCPサーバー上のMCPリソースのURI。

MCP Apps対応のMCPホストは、ツールのレスポンスにUIツールメタデータを見つけると、続けて`resourceUri`のURIに対して`resources/read`するリクエストをMCPサーバーに送る。

その結果、以下のような __UIリソースオブジェクト__ を取得する。

**UIリソースオブジェクト**:

```typescript
{
  contents: [{
    uri: string;   // 上記resourceUriとおなじ値
    mimeType: "text/html;profile=mcp-app";
    text?: string; // UIのHTMLドキュメント
    blob?: string; // UIのHTMLドキュメントのbase64エンコード版。
    _meta?: {
      ui?: {
        csp?: {
          // UIからfetch/XHR/WebSocketでアクセスするドメイン
          connectDomains?: string[];

          // UIから取得するリソース(scripts, images, styles, fonts)のドメイン
          resourceDomains?: string[];

          // UIに埋め込むiframeのドメイン
          frameDomains?: string[];

          // base URI
          baseUriDomains?: string[];
        };
        permissions?: {
          camera?: {};         // カメラへのアクセス許可
          microphone?: {};     // マイクへのアクセス許可
          geolocation?: {};    // 地理位置情報へのアクセス許可
          clipboardWrite?: {}; // クリップボードへの書き込み許可
        };
        domain?: string;
        prefersBorder?: boolean;
      };
    };
  }];
}
```

UIリソースオブジェクトにはいろいろプロパティはあるけど、一番大事なのは`text`と`blob`。
`text`か`blob`のいずれかにUIのHTMLドキュメントが書かれているので、MCPホストはそれをiframeの`srcdoc`にセットするなどしてレンダリングする。

このiframeのなかでは以下のようなことが起こる。

1. レンダリングされたHTMLドキュメントに含まれる`<script>`タグにより、JavaScriptアプリ(i.e. __MCPアプリ__)がロードされて実行される。
2. MCPアプリは自身の初期化処理をしたあと、**MCPホストとコネクションを張る。**
3. そのコネクションを通して、MCPホストが上記のMCPツール実行のインプットとレスポンスをMCPアプリに渡す。(これについては詳細を後述する。)
4. MCPアプリは渡されたレスポンスをグラフィカルにユーザーに見せたりしつつ、ユーザーとのインタラクションを開始する。

MCPアプリはコンセプトとしてはMCPクライアントみたいなものとされていて、MCPホストとのコネクションを通してMCPサーバーのツールを実行したりリソースを取得したりできる。

また、上記のUIリソースオブジェクトの`_meta.ui.csp.connectDomains`で指定されたドメインのWebサーバーのAPIを叩いたり、`_meta.ui.permissions`で許可されていればカメラとかにもアクセスできるので、アイデア次第で幅広いことができる。

# MCPホストとMCPアプリ間の通信
前節に書いたように、MCPアプリはMCPホストとコネクションを張り、それにより双方向通信をすることができる。
その通信を実現する仕組みが __postMessageトランスポート__ と呼ばれるもので、MCPアプリとMCPホストとの間で[postMessage](https://developer.mozilla.org/ja/docs/Web/API/Window/postMessage)でJSON-RPCメッセージをやり取りできるようになっている。

例えばMCPアプリが`tools/call`リクエストを送ると、MCPホストがそれをMCPサーバーに送って、結果をMCPアプリに戻してくれる。
同様にMCPアプリから`resources/read`リクエストを送って、MCPホスト経由でMCPサーバーのリソースを読むこともできる。

MCP標準のJSON-RPCメッセージの他、以下のような[MCP Apps特有のメッセージ](https://github.com/modelcontextprotocol/ext-apps/blob/v1.2.0/specification/2026-01-26/apps.mdx#mcp-apps-specific-messages)もある。

- `ui/open-link`: 指定したURLを開くことをMCPホストに要求する。MCPホストは、ブラウザで動いている場合は新タブで、そうでない場合はデフォルトブラウザを起動してそのURLを開く。
- `ui/message`: MCPホストのチャットにメッセージを送る。ロールも指定できるので、ユーザーの代わりにチャットにメッセージを投稿できる。
- `ui/update-model-context`: MCPホストのLLMのコンテクストにメッセージを送る。MCPホストはこのメッセージの中身は基本的にユーザーには見せなくて、ユーザーによる次のチャットメッセージと合わせてLLMに送信する。MCPアプリのUIで収集した情報でLLMのコンテクストを拡張するみたいなことができる。

ここまでに挙げたJSON-RPCメッセージはMCPアプリからMCPホストへの方向のリクエストだけど、逆方向のMCPホストからMCPアプリへのメッセージもある。
この方向のメッセージは今のところ通知だけで、以下のようなものがある。

* MCP標準通知
    * `notifications/resources/list_changed`
* MCP Apps特有の通知
    * `ui/notifications/tool-input`: MCPアプリとのコネクション確立後、MCPツール実行のインプットを通知。
    * `ui/notifications/tool-result`: MCPアプリとのコネクション確立後、MCPツール実行のレスポンスを通知。
    * `ui/notifications/size-changed`: MCPアプリの画面サイズが変更されたことを通知する。

<br>

以上が、MCPホストとMCPアプリ間の通信の仕組みと、通信内容。

このようなMCPホストとMCPアプリ間の通信を処理する、MCPホスト側のコンポーネントは、__Appブリッジ__ と呼ばれる。

## MCPホストとMCPアプリ間のコネクション確立時の通知の挙動
`ui/notifications/tool-input`と`ui/notifications/tool-result`について、ちょっと仕様がわかりにくかったので調べた。

[MCP Appsの2026-01-26版の仕様](https://github.com/modelcontextprotocol/ext-apps/blob/v1.1.2/specification/2026-01-26/apps.mdx#notifications-host--view)を読むと、これらはMCPアプリがMCPホストとのハンドシェイクを完了してコネクションを張ったあと、MCPホストが一回ずつだけ送ってくると書いてある。
役割としては、「MCP Appsの仕組み」の図にあるMCPツールの呼び出しのインプットとレスポンスをMCPアプリに渡すというもの。

だけど[仕様書の別の個所のシーケンス図](https://github.com/modelcontextprotocol/ext-apps/blob/v1.1.2/specification/2026-01-26/apps.mdx#3-interactive-phase)を見ると、MCPアプリからのツール呼び出しについても`ui/notifications/tool-input`と`ui/notifications/tool-result`を送るように見える。
インプットはMCPアプリ自身が送ったものなのでMCPアプリに通知しても意味ないし、レスポンスもツール呼び出しの戻り値として受け取れるので通知は不要。
[MCP Appsの公式SDKのソース](https://github.com/modelcontextprotocol/ext-apps)やそのもととなった[MCP UIのソース](https://github.com/MCP-UI-Org/mcp-ui)を見ても、MCPアプリからのツール呼び出しに対してこれらの通知を送るような設計に見えない。

MCP Apps対応のAIエージェントである[Goose](https://block.github.io/goose/)や、[MCP Apps SDK同梱のサンプルホスト](https://github.com/modelcontextprotocol/ext-apps/blob/v1.2.0/examples/basic-host/README.md)の挙動をみてもMCPアプリからのツール呼び出しに対しては`ui/notifications/tool-input`と`ui/notifications/tool-result`は送らないので、多分仕様書が間違ってる。

# MCP Appsのセキュリティ

## Sandbox Proxy
MCP Appsは上記のようにMCPホストのiframeで読み込まれるんだけど、iframeの中に悪意のあるコンテンツを表示されたり、iframeの中からホストのコンテンツを読み取られたり、悪意のあるツール呼び出しをされたりする危険性がある。

このような危険性を軽減するため、MCP Appsを実装するホストには基本的に __double-iframe sandboxアーキテクチャ__ の実装が要求される。

![mcpApps-sandbox.svg](/images/mcp-apps-nasa-images/mcpApps-sandbox.svg)

このアーキテクチャでは、MCPホストはUIリソースを取得したら、まず[Sandbox Proxy](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx#sandbox-proxy)(上図では、二つある`sandbox iframe`の外側の方)をレンダリングする。

Sandbox ProxyはMCPホストのドメインと異なるURLをソースとするiframeで、[sandbox属性](https://developer.mozilla.org/ja/docs/Web/HTML/Reference/Elements/iframe#sandbox)によって中のHTMLやJavaScriptがアクセスできる機能を制限したもの。
HTMLドキュメント内ではJavaScriptの実行はできるけど、同一オリジンにしかアクセスできなくて、ポップアップを出したり、Cookieにアクセスしたり、フォームを送信したりすることはできない。

## iframeのallow属性
Sandbox Proxyは内部に別のiframe(上図の内側の`sandbox iframe`)を配置して、UIリソースのHTMLドキュメントをレンダリングする。
以降の流れは上の「MCP Appsの仕組み」に書いた通りだけど、セキュリティの観点では、このiframeの[allow属性](https://developer.mozilla.org/ja/docs/Web/HTML/Reference/Elements/iframe#allow)にUIリソースオブジェクトの`permissions`の設定が反映されるというところが重要。

MCPアプリはallow属性で許可した機能にしかアクセスできないわけだけど、MCPホストはMCPサーバーが返してきた`permissions`を精査して、ユーザーの同意をとったりして、安全な機能だけをMCPアプリにアクセス許可することができる。

## Content Security Policy (CSP)
iframeの`allow`属性に加えて、UIリソースのHTMLドキュメントには[Content Security Policy (CSP)](https://developer.mozilla.org/ja/docs/Web/HTTP/Guides/CSP)も設定されて、読み込めるリソースを制限される。

このCSPには、UIリソースオブジェクトの`csp`の設定が反映され、そこで許可したドメインに対してしか、`fetch`でアクセスしたり、スクリプトなどのリソースをダウンロードしたりできない。

UIリソースのHTMLドキュメントにCSPを設定する手段はプロトコルでは特に定められてないけど、Gooseの実装では以下のようにSandbox ProxyのiframeのHTMLドキュメントの[<meta> http-equiv属性](https://developer.mozilla.org/ja/docs/Web/HTML/Reference/Elements/meta/http-equiv)で設定していた。
(`https://images-assets.nasa.gov`は`csp.resourceDomains`で許可したオリジン。)

```html
<meta
  http-equiv="Content-Security-Policy"
  content="default-src 'none';
    script-src 'self' 'unsafe-inline' https://images-assets.nasa.gov;
    script-src-elem 'self' 'unsafe-inline' https://images-assets.nasa.gov;
    style-src 'self' 'unsafe-inline' https://images-assets.nasa.gov;
    style-src-elem 'self' 'unsafe-inline' https://images-assets.nasa.gov;
    connect-src 'self';
    img-src 'self' data: blob: https://images-assets.nasa.gov;
    font-src 'self' https://images-assets.nasa.gov;
    media-src 'self' data: blob: https://images-assets.nasa.gov;
    frame-src 'none';
    object-src 'none';
    base-uri 'self'"
>
```

Gooseの実装ではUIリソースのHTMLドキュメントをiframeの`srcdoc`でレンダリングするため、親のSandbox Proxyのドキュメントの一部(同一オリジン)という扱いになり、上記CSPが継承されて適用される、という寸法。

因みに、[MCP公式SDKのサンプル](https://github.com/modelcontextprotocol/ext-apps/tree/v1.2.2/examples/basic-host)では、Sandbox ProxyのサーバーのレスポンスのHTTPヘッダーでCSPを設定して、内側のiframeには`srcdoc`の代わりに`document.write`でHTMLドキュメントを書き込む実装になっている。
これでもUIリソースのHTMLドキュメントにCSP設定が継承される。

iframeの[csp属性](https://developer.mozilla.org/ja/docs/Web/HTML/Reference/Elements/iframe#csp)がexperimentalじゃなくなったらそっちで設定するようになるのかも。
