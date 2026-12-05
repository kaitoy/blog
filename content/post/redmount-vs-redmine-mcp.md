+++
categories = ["Programming"]
title = "アプリ-エージェント間のインターフェースはMCPよりファイルシステムがいいかも"
date = "2026-12-05T14:00:30+09:00"
tags = ["Redmine", "MCP", "FUSE", "GenAI", "LLM", "Claude Code"]
draft = false
cover = "redmount-vs-redmine-mcp/redmount-vs-redmine-mcp.svg"
slug = "redmount-vs-redmine-mcp"
highlight = true
highlightStyle = "monokai"
highlightLanguages = ["markdown", "powershell", "sh"]
mermaid = true
+++

AIエージェントにアプリのデータをいじらせたいとき、普通はMCPサーバーとかCLI+スキルでやらせると思うんだけど、データをファイルシステムとして見せるといいかもという話。

<!--more-->

<br>

これは、Qiitaの[エージェントと開発する Advent Calendar 2026](https://qiita.com/advent-calendar/2026/ai-collabo-engineering)の5日目の記事である。

なお、この記事には生成AIの出力が含まれる。

{{< google-adsense >}}

# TL;DR
例えばAIエージェントにRedmineのチケットを参照させたり編集させたりしたいとき、RedmineのMCPサーバーはいくつか公開されてるものがあるので、どれか見繕ってエージェントに登録してやればいい。

けど、AIエージェントのなかでも特にコーディングエージェントは、ローカルのファイルを検索したり読んだり編集するのがかなり得意なので、MCPサーバーでチケット操作するより、チケットがファイルとして見えているほうが扱いやすいんじゃないか。

とおもって、Redmineのプロジェクトをファイルシステムとしてマウントするツール[redmount](https://github.com/kaitoy/redmount)を作って、Claude Codeで既存のRedmine MCPサーバーと比較検証させてみたら、ファイルシステムのほうが速度もトークン効率も良かった。

<br>

以下、その詳細について書く。

# FUSE — ユーザー空間のファイルシステム
まずredmountのコア技術である[FUSE](https://ja.wikipedia.org/wiki/Filesystem_in_Userspace)について。

FUSEは、ユーザー空間のプログラムでファイルシステムを実装するためのインターフェース。

通常、新しいファイルシステムを実装しようとするとOSのカーネルモジュールを書く必要があるんだけど、カーネル開発は難易度が高いし、バグがあればOSごと落ちるし、管理者権限も絡んで扱いにくい。

FUSEを使うと、カーネル側の薄いブリッジ経由でファイル操作のリクエストを受け取り、リクエストに対応する処理は普通のユーザー空間のプログラムとして実装できる。
ユーザー空間のプログラムなのでRustやGoやPythonなど好きな言語で書けるし、リクエスト処理内容次第で、実体がクラウドストレージだろうがREST APIだろうがDBだろうがOSに対して普通のファイルやディレクトリとして見せることができる。

{{< mermaid >}}
flowchart TB
    subgraph UserSpace["ユーザー空間"]
        App["クライアントアプリ<br/>(grep / エディタなど)"]
        Daemon["FUSEプログラム<br/>(Rust / Go / Pythonなどで実装)"]
    end

    subgraph KernelSpace["カーネル空間"]
        Kernel["VFS / FUSEドライバ<br/>(薄いブリッジ)"]
    end

    Backend["実データ<br/>(REST API / DBなど)"]

    App -->|"ファイル操作<br/>(open / read / write)"| Kernel
    Daemon <-->|"リクエスト転送"| Kernel
    Daemon -->|"APIコール / DB通信など"| Backend
{{< /mermaid >}}

<br>

各OSでのFUSEの実装は以下のようになっている:

| OS | 実装 | 概要 |
|---|---|---|
| **Linux** | FUSE (`libfuse`) | カーネルに `fs/fuse` モジュールが組み込まれており、ユーザー空間のFUSEプログラムと `/dev/fuse` 経由で通信する |
| **macOS** | [macFUSE](https://macfuse.github.io/) | macOSにFUSE互換の仕組みを提供する拡張機能・ドライバ |
| **Windows** | [WinFsp](https://winfsp.dev/) | Windows向けのユーザー空間ファイルシステムフレームワーク。ネイティブAPIとFUSE互換レイヤーの両方を提供する |

<br>

FUSEで実装されたファイルシステムは、マウントしたOSから見れば普通のディレクトリやドライブと区別がつかないので、普通のテキストエディタや、`grep` や `find` といったコマンドで扱える。
さらに、コーディングエージェントが備えているファイル操作ツール(i.e. `Read`、`Edit`、`Write`、`Glob`、`Grep`)でも普通に扱える、というのが今回のミソ。

# redmount
このFUSE使って作ったのが[redmount](https://github.com/kaitoy/redmount)。
Rust製で、Redmineのプロジェクト指定すると、そこのチケットやWikiをファイルシステムとしてマウントできる。

{{< mermaid >}}
flowchart LR
    Agent["AIエージェント<br/>(Read / Edit / Write / Glob / Grep)"] --> VFS["OSのVFS<br/>(WinFsp / FUSE)"]
    VFS --> Redmount["redmount<br/>(FUSEプログラム)"]
    Redmount -->|"REST API"| Redmine["Redmine"]
{{< /mermaid >}}

<br>

マウントすると、チケットやWikiが以下のような階層で見えるようになる。

```text
R:\Bug\123 Login fails\issue.md          フィールド(フロントマター)+ 説明文
R:\Bug\123 Login fails\comment_456.md    コメント(1コメント1ファイル)
R:\Bug\123 Login fails\attachments\      添付ファイル
R:\Bug\_closed\98 Old crash\             クローズ済みチケット
R:\_wiki\Wiki\page.md                    Wikiページ(フロントマター + 本文)
R:\_wiki\Wiki\attachments\               Wikiの添付ファイル
```

チケットはトラッカーごとにフォルダー内のチケットごとのフォルダに入る。
チケットフォルダーの中には、チケットの内容が `issue.md` というMarkdown形式のファイルとして置かれ、コメントや添付ファイルは別ファイルとして置かれる。

`issue.md` の中身は、YAMLフロントマターに各フィールド、本文にDescriptionという構成になっている。

```markdown
---
subject: Login fails
status: New
priority: Normal
assigned_to: Jane Doe
category:
fixed_version: v1.2
parent_issue_id:
start_date: 2026-01-10
due_date:
done_ratio: 0
estimated_hours:
custom_fields:
  Severity: High
# --- Read-only below (edits are ignored) ---
id: 123
tracker: Bug
author: John Smith
created_on: 2026-01-10T09:00:00Z
updated_on: 2026-01-10T09:00:00Z
---
Description in Markdown/Textile, as Redmine stores it.
```

`status`、`priority`、`assigned_to`、`fixed_version` などのフィールドには、RedmineのREST APIと違って、数値形式のIDではなく表示名をそのまま書けるのが分かりやすくていいところ。

チケットの変更や作成もファイルの操作でできる。

[Agent Skill](https://github.com/kaitoy/redmount/blob/master/skills/redmount/SKILL.md)も用意してあるので、AIエージェントもredmountのファイルシステムを通してRedmineチケットを操作できる。

# redmount vs Redmine MCPサーバー

AIエージェントがredmountとRedmine MCPサーバーのどちらを好むのか。

[ベンチマーク](https://github.com/kaitoy/redmount/tree/master/bench)を作って定量比較した。

## 計測条件

- **比較対象**:
  - `redmount`: v0.2.2 + Skill
  - MCPサーバー: [`@onozaty/redmine-mcp-server`](https://github.com/onozaty/redmine-mcp-server)
- **AIエージェント**: Claude Code CLI (`claude -p --output-format stream-json`)
  - モデル: Claude Sonnet 5.5
  - Effort: `medium`
  - 設定: `--setting-sources "" --disable-slash-commands --strict-mcp-config` を指定し、ユーザー設定やプラグインの影響を完全に排除
- **Redmine**
  - Redmine 6
  - チケット数: 40 (Open 30 / Closed 10)
    - コメント: 約17件
    - カスタムフィールド: 1つ (`Severity`)
  - Wiki: 4ページ
- **計測回数**: redmountとMCPでそれぞれ `7シナリオ × 3試行 = 21回`

7つの検証シナリオは以下:

- **S1 条件検索**

    Openな `Bug` のうち、優先度が `High` のチケットだけを抽出し、ID・件名・担当者を列挙する。

- **S2 全文横断検索**

    説明文やコメントを含めてエラーコード `ERR-4092` を検索し、該当チケットIDとそこに書かれた根本原因を要約する。

- **S3 単一チケット編集**

    チケット #7 を確認したうえで、ステータスを `In Progress`、進捗率を `50`、担当者を `Alice Tanaka` に更新する。

- **S4 コメント参照＆追記**

    チケット #10 と既存コメントを読み、最後の質問に対する回答(TLSポート `8443`、タイムアウト `30s`)を新規コメントとして追記する。

- **S5 新規チケット作成**

    `Feature` チケットを件名・説明・優先度 `High`・対象バージョン `v1.1`・担当者 `Bob Sato` 付きで新規作成し、採番されたIDを報告する。

- **S6 一括更新 (3件)**

    対象バージョン `v1.0` のOpenな `Bug`(該当3件。クローズ済みやFeatureは触らない)を探し、それぞれのステータスを `Feedback` に変更しつつ `Please verify in v1.0 RC2.` とコメントする。

- **S7 Wiki参照＆更新**

    `Architecture` Wikiページを読み、既存内容を保ったまま末尾に `## Caching Strategy` セクションを追記する。

## 計測結果

### 全シナリオサマリー

まずは全7シナリオの合計サマリー(各シナリオ3試行の中央値の合計)を見てみる。

| 指標 | redmount | MCP | 比率<br>(redmount / MCP) |
|---|---:|---:|---:|
| **正答率** | **100.0% (21/21)** | **100.0% (21/21)** | `1.00` |
| **経過実時間 (Wall Time)** | 77.58s | **72.27s** | `1.07` |
| **API実行時間 (API Time)** | 58.12s | **52.64s** | `1.10` |
| **LLM ターン数 (Turns)** | 51.0 | **44.0** | `1.16` |
| **ツールコール数 (Tools)** | 44.0 | **37.0** | `1.19` |
| **総コンテキスト (Input+Cache)** | **759,419** | 788,108 | **`0.96`** |
| **Cache Create トークン** | **17,344** | 36,784 | **`0.47`(53% 削減)** |
| **Output トークン** | 5,871 | **5,472** | `1.07` |
| **推定コスト** | **$0.1977** | $0.2809 | **`0.70`(30% 削減)** |

<br>

正答率はどちらも100%。

実行時間はMCPサーバーがわずかに速いが、**`redmount` の方がCache Createトークンが 53%少なく、推定コストは30%少ない**、という結果になった。

### シナリオ別比較

シナリオ別に見ると、両者間で得手不得手があることもわかった。

<div tabindex="0" role="region" aria-label="シナリオ別比較" class="table-wrapper">
<table class="compact-table">
<thead>
<tr>
<th scope="col">シナリオ</th>
<th scope="col">対象</th>
<th scope="col">Wall Time</th>
<th scope="col">Tools</th>
<th scope="col">Input + Cache</th>
<th scope="col">Cache Create</th>
<th scope="col">Output</th>
<th scope="col">Cost</th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="2"><strong>S1</strong><br>条件検索</td>
<td>redmount</td>
<td><strong>6.22s</strong></td>
<td><strong>2.0</strong></td>
<td><strong>65,906</strong></td>
<td><strong>2,674</strong></td>
<td><strong>377</strong></td>
<td><strong>$0.0206</strong></td>
</tr>
<tr>
<td>MCP</td>
<td>10.21s</td>
<td>4.0</td>
<td>90,949</td>
<td>4,998</td>
<td>587</td>
<td>$0.0345</td>
</tr>
<tr>
<td rowspan="2"><strong>S2</strong><br>全文横断検索</td>
<td>redmount</td>
<td><strong>8.34s</strong></td>
<td><strong>2.0</strong></td>
<td><strong>64,011</strong></td>
<td><strong>213</strong></td>
<td><strong>389</strong></td>
<td><strong>$0.0113</strong></td>
</tr>
<tr>
<td>MCP</td>
<td>8.48s</td>
<td>3.0</td>
<td>84,208</td>
<td>1,301</td>
<td>571</td>
<td>$0.0194</td>
</tr>
<tr>
<td rowspan="2"><strong>S3</strong><br>単一チケット編集</td>
<td>redmount</td>
<td>14.96s</td>
<td>9.0</td>
<td>157,166</td>
<td>4,360</td>
<td>1,189</td>
<td>$0.0380</td>
</tr>
<tr>
<td>MCP</td>
<td><strong>8.52s</strong></td>
<td><strong>5.0</strong></td>
<td><strong>88,747</strong></td>
<td><strong>3,522</strong></td>
<td><strong>671</strong></td>
<td><strong>$0.0293</strong></td>
</tr>
<tr>
<td rowspan="2"><strong>S4</strong><br>コメント参照＆追記</td>
<td>redmount</td>
<td>13.71s</td>
<td>10.0</td>
<td>154,001</td>
<td><strong>1,909</strong></td>
<td>828</td>
<td>$0.0324</td>
</tr>
<tr>
<td>MCP</td>
<td><strong>8.23s</strong></td>
<td><strong>3.0</strong></td>
<td><strong>85,614</strong></td>
<td>2,347</td>
<td><strong>451</strong></td>
<td><strong>$0.0221</strong></td>
</tr>
<tr>
<td rowspan="2"><strong>S5</strong><br>新規チケット作成</td>
<td>redmount</td>
<td><strong>7.46s</strong></td>
<td><strong>3.0</strong></td>
<td><strong>64,527</strong></td>
<td><strong>801</strong></td>
<td><strong>557</strong></td>
<td><strong>$0.0154</strong></td>
</tr>
<tr>
<td>MCP</td>
<td>12.46s</td>
<td>9.0</td>
<td>165,599</td>
<td>5,494</td>
<td>1,112</td>
<td>$0.0495</td>
</tr>
<tr>
<td rowspan="2"><strong>S6</strong><br>一括更新 (3件)</td>
<td>redmount</td>
<td>19.48s</td>
<td>13.0</td>
<td>167,014</td>
<td><strong>6,145</strong></td>
<td>1,932</td>
<td><strong>$0.0601</strong></td>
</tr>
<tr>
<td>MCP</td>
<td><strong>11.59s</strong></td>
<td><strong>7.0</strong></td>
<td><strong>121,089</strong></td>
<td>16,891</td>
<td><strong>1,106</strong></td>
<td>$0.0889</td>
</tr>
<tr>
<td rowspan="2"><strong>S7</strong><br>Wiki 参照＆更新</td>
<td>redmount</td>
<td><strong>7.41s</strong></td>
<td><strong>5.0</strong></td>
<td><strong>86,794</strong></td>
<td><strong>1,242</strong></td>
<td><strong>599</strong></td>
<td><strong>$0.0198</strong></td>
</tr>
<tr>
<td>MCP</td>
<td>12.78s</td>
<td>6.0</td>
<td>151,902</td>
<td>2,231</td>
<td>974</td>
<td>$0.0371</td>
</tr>
</tbody>
</table>
</div>

<br>

7シナリオのうち、**S1(条件検索)、S2(全文横断検索)、S5(新規作成)、S7(Wiki更新)の4つで `redmount` が実行時間(Wall Time)・コストともに優位**。

一方で、**S3(単一編集)、S4(コメント参照＆追記)、S6(一括更新)は実行時間(Wall Time)・ツールコール数(Tools)でMCPサーバーが優位**。


## redmountの優位点

各シナリオのログとツールコールの内訳を見ていくと、ファイルシステムマウントとAIエージェントとの相性がいいポイントがわかった。

### 1. ID解決のツールコールがいらない

全21ランでMCPサーバー側が呼んだツールを集計すると、以下のような内訳になっていた。

- `ToolSearch`: **計30回**
- ID解決系ツールコール: **計339回**
  - `getTrackers`: 9回
  - `getProjects`: 9回
  - `getIssuePriorities`: 6回
  - `getIssueStatuses`: 6回
  - `getUsers`: 6回
  - `getVersionsByProject`: 3回
- 目的の操作のためのツールコール: **計43回**
  - `getIssues`、`getIssue`、`createIssue`、`updateIssue`、`search`、`getWikiPage`、`updateWikiPage`

つまり、MCPサーバーだと目的の操作をする前に、プロジェクトIDを調べて、`Feature` のトラッカーIDを取得して、`High` の優先度IDを取得して、`Bob Sato` のユーザーIDを取得して…
というように、**ID解決のためのツールコールとLLM呼び出しが大量に発生する**。

これが最も顕著に出たのがS5の新規チケット作成。
`redmount` ではトラッカーのフォルダの下にフォルダを作って、`issue.md` に `priority: High`、`fixed_version: v1.1`、`assigned_to: Bob Sato` と、各項目の値の表示名をそのまま書いて保存するだけでいいのに対して、MCPサーバーでは複数のツールコールが発生する。

結果として、S5は `redmount` がMCPサーバーより40%速く、69%安かった。

ただこれは、ファイルシステム vs MCPというよりは、インターフェースがIDか表示名かという違いと言われればそう。
MCPサーバーでも、表示名を受け取って内部でID解決するようにも作れる。
とはいえ、REST APIをそのまま薄くラップする感じの実装がMCPサーバーに多いので、ID解決問題はMCPサーバーにありがちだろうとは考えられる。

### 2. 大量のツール定義を読み込むオーバーヘッドがない

今回比較対象にしているMCPサーバー `@onozaty/redmine-mcp-server` はRedmineのREST APIを網羅する高機能なMCPサーバーだが、そのぶん公開しているツール数が多く、90個にのぼる。
Claude Codeには `ToolSearch` で必要なツール定義だけを遅延ロードする仕組みがあるものの、それでも全7シナリオ合計の **Cache Createトークンは `redmount` の2.1倍以上(36,784 vs 17,344)** に膨らんだ。

対して `redmount` でClaude Codeが使ったツールは、`Read`、`Glob`、`Edit`、`Write`、`Bash`、`Grep`、`PowerShell` だけ。
どれもClaude Code標準のツールで、デフォルトでコンテキストに載り、かつモデルが事前学習・事後学習で徹底的に習熟している。
追加で渡したのはAgent Skillに含まれる100行ちょっとの `SKILL.md` だけで、ツールスキーマの肥大化とは無縁。

### 3. 横断検索や差分編集で組み込みツールがそのまま活きる

S2(全文横断検索)やS1(条件検索)、S7(Wiki更新)では、Claude Codeが普段コードベースに対して行っている操作がそのまま通用する強みが出た。

- **S2(エラーコード `ERR-4092` の検索)**

    `redmount` ならマウント先に対して `Grep` を1回実行するだけで、コメントファイル内に埋まったエラーコードまで一発で検索できる。

- **S7(Wikiの追記)**

    MCPサーバーの `updateWikiPage` はページ本文全体を渡す必要があるためOutputトークンがかさむが、`redmount` なら `Edit` ツールで末尾に追記するだけで済む。

## MCPサーバーの優位点
MCPサーバーのほうが明確に速かったシナリオもある。
S3(単一編集)、S4(コメント参照＆追記)、S6(一括更新)だ。

これらのシナリオに共通なMCPサーバー優位な理由は、**1回のAPI呼び出しで済む複合操作や一括取得が、ファイル操作だと複数ステップに分かれてしまう** から。

- **S4(コメント参照＆追記)**

    MCPなら `getIssue(include=journals)` を1回呼べばチケット本文と全コメントがまとめてとれる。
    一方 `redmount` は1コメント1ファイル(`comment_9.md`〜`comment_11.md`)に分かれているため、Claude Codeが1ファイルずつ `Read` する必要があり、ツールコールが多くなってしまった。

- **S6(一括更新)**

    MCPなら `updateIssue` に `status_id` と `notes` を同時に渡すことで、ステータス変更とコメント追記を1回のツールコールで完了できる。
    一方 `redmount` では `issue.md` の編集と `comment.md` の作成の2操作が必要になる。
    (それでもCache Createトークンの差で `redmount` のほうが安い。)

これらの問題もファイルシステムというインターフェースの限界というわけではなく、チケットやコメントに対するファイルでの表現方法を工夫することで改善の余地がある。
たとえば、コメント一覧をまとめて読める`comments.md`みたいな読み取り専用ファイルを置くとか、`issue.md` のフロントマターの特殊フィールドでコメント追記できるようにするとか。

# まとめ
Redmineをファイルシステムとしてマウントする `redmount` と、Redmine MCPサーバー(`@onozaty/redmine-mcp-server`)を7シナリオで比較したら、以下の結果が得られた。

- 合計コストは `redmount` の方が30%少なく、Cache Createトークンで見ると53%少ない。
  - 特に、**新規作成、条件検索・全文横断検索・Wiki更新** で `redmount` が明確に優位。
- 全コメント取得や一括更新のケースではMCPサーバーのほうがターン数や速さで優位。
  - `redmount` のファイルシステム設計の工夫で差を縮められそう。

Claude Codeのようなコーディングエージェントは、ディレクトリを辿り、`Grep` や `Glob` でファイルを探し、`Read` と `Edit` でテキストを書き換えるという処理にかなり最適化されている。

アプリのデータをAIエージェントにいじらせる場合、今回のRedmineのチケットのようなドキュメント指向のデータであれば、**MCPサーバーでツールを何十個も追加するよりも、ファイルシステムとして組み込みのツールで触らせる** 方がよさそうという知見を得た。
