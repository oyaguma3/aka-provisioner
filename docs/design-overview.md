# aka-provisioner 設計概要

- 作成日: 2026-10-26
- 状態: MVP セット（aka-mvpset）の v1.0.0（タグ `mvpset-v1.0.0`。2026-11）に含まれる版。段階 6 の規模の試験と受入試験の予行を通した（aka-mvpset の概要 §18.14）。経緯: §16 の確認事項は 2026-10-26 にすべて推奨案で合意した（§3.2 の決定事項 1〜8）。段階 3-1 と 3-5 を終えた（2026-10-30・31。§14 の「段階 3-1 で決めたこと」「段階 3-5 で決めたこと」）。段階 4-2 で radsec-ca とエッジの中継を足した（2026-11-02。§14 の「段階 4-2 で決めたこと」）。段階 4 の検証機の通し（aka-mvpset の `verify/stage4/`）と長い時間の試験では本ノードの直しはなく、締めで CI の契約の試験の相手を radsec-ca・エッジの段階 4 の最終のコミットに上げた（2026-11-04。aka-mvpset の概要 §18.10）。段階 5・6 では Go の版、Valkey のバックアップの台本、運用ガイドの注記、CI の契約の試験を直した（aka-mvpset の概要 §18.12・§18.14）。
- 置き場所: 2026-10-27（MVP セットの段階 1）に、aka-mvpset の `docs/nodes/aka-provisioner.md` から本リポジトリの `docs/design-overview.md` に移した。
- 対象: 管理面の中継のノード aka-provisioner（もとは eapaka-node-provisioner。以下「もとの実装」）。
- 関連:
  - aka-mvpset の[要件と構成の概要](https://github.com/oyaguma3/aka-mvpset/blob/main/docs/requirements-overview.md)（以下「概要」）: §5（配置）、§6.4（台帳と変更の経路）、§10（一括投入）、§12（鍵の経路、管理用の mTLS のピン）、§13（ログ）、§17.1（改修）
  - 課金レコード: [charging-records.md](https://github.com/oyaguma3/aka-mvpset/blob/main/docs/charging-records.md) §8.1（利用の集計の中継）
  - 下流の設計概要: [aka-vecgen](https://github.com/oyaguma3/aka-vecgen/blob/main/docs/design-overview.md)、[aka-radius](https://github.com/oyaguma3/aka-radius/blob/main/docs/design-overview.md)、radsec-ca の `docs/design-overview.md` §9、radsec-edge の `docs/design-overview.md` §12.1・§15・§23（段階 4）
  - もとの実装: eapaka-node-provisioner（`0ca238d`、`pocset-v1.0.1`）の[設計概要](https://github.com/oyaguma3/eapaka-node-provisioner/blob/0ca238deb1181e2b9a85b514d9f3894ef93ba85c/docs/design-overview.md)（以下「もとの設計概要」）と [API 仕様](https://github.com/oyaguma3/eapaka-node-provisioner/blob/0ca238deb1181e2b9a85b514d9f3894ef93ba85c/docs/openapi/provisioner-api.yaml)（0.3.0）
  - 本リポジトリにあったもとの実装の設計概要の写し（`docs/poc/design-overview.md`）は、段階 3-5 で消した（中身は上のリンクと同じ）

## 1. 位置づけ

```
[aka-ossbss] ──mTLS（X-Operator-Id / X-Trace-ID / Idempotency-Key）──> [aka-provisioner] ── Valkey（冪等と監査ログ）
                                                                          ├─mTLS（サービス用の WireGuard）─> aka-vecgen 管理API（データ面）
                                                                          ├─mTLS（サービス用の WireGuard）─> aka-radius 管理API（データ面）
                                                                          ├─mTLS（管理面のノードの中）────> radsec-ca 管理API
                                                                          └─mTLS（サービス用の WireGuard）─> radsec-edge 管理API（エッジ ×n）
```

- 管理面の aka-ossbss から、下流（aka-vecgen、aka-radius、radsec-ca、エッジ）への**変更の経路を 1 つにまとめる中継**。下流の管理クライアントは aka-provisioner だけにする（概要 §6.4）。
- 受け持つのは、下流への mTLS（1 つのクライアント証明書で全下流につなぐ）、再送の判定（`Idempotency-Key`）、操作者とトレースID の受け渡し、監査ログ、下流の状態のまとめ。
- 加入者・テナント・AP などのデータは持たない（正本は下流、台帳は aka-ossbss）。画面と権限も持たず、管理クライアント（aka-ossbss）を全権として扱う（もとの実装のまま）。
- もとの実装の中心だった「2 つのノードにまたがる加入者の統合操作と補償」は、MVP では vecgen と radius のデータが独立し（概要の決定事項 6）、aka-ossbss が別々に操作するので、なくす（§16 の D1）。

## 2. 範囲

| 区分 | 内容 |
|---|---|
| 対象 | aka-vecgen・aka-radius・radsec-ca・エッジ（複数）の管理API の中継（許した口だけ）、`Idempotency-Key`、監査ログ、`/status`、下流の登録簿と証明書の読み直し |
| 対象外 | 加入者の統合操作と補償（§16 の D1）、一括投入のジョブ（aka-ossbss の中で動かす。概要 §10.2）、中央の整合のループと望む状態（aka-ossbss。radsec-edge §15）、台帳、画面、操作者ごとの権限、冗長化 |

## 3. 決定事項

### 3.1 概要と他のノードで決めたこと

| # | 内容 | 出どころ |
|---|---|---|
| 1 | 加入者・認可ポリシーの変更の経路は aka-ossbss → aka-provisioner だけ。下流の管理クライアントは aka-provisioner だけ | 概要 §6.4 |
| 2 | vecgen と radius を別々に中継する（2 つのノードにまたがる取り消しをなくす）。一括取得・セッション・状態の操作・利用の集計を中継する。鍵の経路を限る | 概要 §17.1、§12.2、課金レコード §8.1 |
| 3 | 鍵（Ki・OPc）が通るのは、一括投入とシステム管理者の個別の登録（aka-vecgen の登録）だけ | 概要の決定事項 16、§12.2 |
| 4 | 管理クライアントのピンはファイルにして `SIGHUP` で読み直し、同じ識別名に新旧 2 つを書ける。監査ログは Stream と日ごとの JSONL | aka-vecgen の決定事項 7・9 |
| 5 | MVP で変える API は新しい大きい版にし、PoC セットとの互換は持たせない（`/admin/v2`） | 段階 0 の進め方 S5 |
| 6 | エッジと CA への中継は中身を解釈せず、冪等・監査ログ・操作者の付け替えだけを行う。望む状態は持たない | radsec-edge §15・§23.2 の 6 |
| 7 | aka-vecgen と aka-radius は `Idempotency-Key` を扱わず、再送の判定は aka-provisioner に任せる | aka-vecgen の決定事項 11、aka-radius §11.1 |

### 3.2 本書で決めたこと

| # | 内容 | 決定日 |
|---|---|---|
| 1 | 加入者の統合操作と補償をなくす。操作の記録・やり直しのワーカー・`/operations`・IMSI のロック・PLMN マップ・`issues` もなくす（§5。確認事項 D1） | 2026-10-26 |
| 2 | 中継は `/admin/v2/{vecgen,radius,ca}/...` と `/admin/v2/edges/{edgeId}/...` の形で、下流ごとに許す口の一覧（allowlist）を持つ。本文は解釈しない。aka-vecgen の鍵の読み出しは通さない（§6。D2） | 2026-10-26 |
| 3 | 下流を書き換える要求では `Idempotency-Key` を必須にする。radsec-ca とエッジには受け取ったキーをそのまま渡す（§7。D3） | 2026-10-26 |
| 4 | 下流の登録簿（vecgen・radius・ca・エッジ）とクライアント証明書をファイルにし、`SIGHUP` で読み直す。radsec-edge §23.2 の 6 の環境変数 `PROVISIONER_EDGES` を改める。radsec-ca と radsec-edge の管理クライアントのピンも、ファイルと `SIGHUP` にそろえる（段階 4 で直す）（§8。D4） | 2026-10-26 |
| 5 | module パスは `github.com/oyaguma3/aka-provisioner`、コマンド名は `aka-provisioner`、環境変数の接頭辞はもとの `PROVISIONER_` のまま（§4。D5） | 2026-10-26 |
| 6 | 監査ログは下流を書き換える中継が成功したときに残し、`action` は `<下流>.<口の名前>`。Valkey の Stream（上限 100,000 件）と日ごとの JSONL に書く（§10。D6） | 2026-10-26 |
| 7 | 管理面のノードのログも、データ面と同じく Fluent Bit でファイルに書き、日ごとに圧縮して 2 週間持つ。aka-ossbss・radsec-ca も同じ Fluent Bit に送る（§10。D7） | 2026-10-26 |
| 8 | aka-provisioner は RADIUS クライアントの書き込みと共有シークレットの読み出しを中継しない。radsec-edge §14.1 の 4 を、データ面のノードで aka-radius のコマンドで登録する手順に改める（段階 4 で直す）（§5、§15。D8） | 2026-10-26 |

## 4. 技術方針

- もとの実装の方針を引き継ぐ。Go 1.27.5、標準ライブラリを優先、外部依存は `github.com/valkey-io/valkey-go` だけ。
- module パスは `github.com/oyaguma3/aka-provisioner`、コマンド名は `aka-provisioner`、環境変数の接頭辞は `PROVISIONER_`（もとのまま。§16 の D5）。
- 配備は Docker Compose（aka-provisioner と専用の Valkey）。管理面のノードに aka-ossbss・radsec-ca と並べる。
- ブランチは `main` に直接コミットする（もとの実装と同じ）。

## 5. もとの実装からなくすもの

| もとの実装 | MVP | 理由 |
|---|---|---|
| 加入者の統合リソース（`keyStore`、`key`、`policy`、`status`、`issues`）と、作成・変更・削除の補償 | なくす。aka-ossbss が vecgen 側と radius 側を別々に操作する | データが独立した（概要の決定事項 6）。1 つの操作は 1 つの下流で完結する |
| 操作の記録（`op:`、`ops:active`）、やり直しのワーカー、`/operations` | なくす | 補償の要る操作がなくなる。エッジと CA は宣言的で、ずれは aka-ossbss の整合のループが直す |
| IMSI ごとのロック | なくす | 下流の 1 回の操作は下流の中で原子的（Lua）。複数の手順の間の排他が要らなくなる |
| PLMN マップと鍵の置き場所の決め方、vector-gateway の AV クライアント ID の確かめ | なくす | 取得先は IMSI ごとに aka-radius が持つ。AV クライアントは一括投入の設定で aka-ossbss が選ぶ |
| eapaka-radius-server-poc の Provisioning API・aka-only-server の管理API 0.2.0 の型つきのクライアント | なくし、口の一覧つきの中継に統一する | 下流の中身を解釈しない |
| `/clients` の書き込みと `/clients/{id}/secret` の中継 | なくす | RADIUS クライアントは aka-radius のコマンドで管理する（aka-radius の決定事項 6。§16 の D8） |
| `/subscribers/{imsi}/keys` の中継 | なくす | 鍵の読み出しは aka-vecgen で既定で無効。管理面を通さない（概要 §12.2） |

## 6. 中継

### 6.1 口の形

すべて `/admin/v2` の下。下流の名前をパスの最初に置き、残りを下流のパスとして送る。

| aka-provisioner のパス | 下流 |
|---|---|
| `/vecgen/...` | aka-vecgen の `/admin/v2/...` |
| `/radius/...` | aka-radius の `/admin/v2/...` |
| `/ca/...` | radsec-ca の `/...`（パスに接頭辞を付けない作り。radsec-edge §23.2 の 2） |
| `/edges/{edgeId}/...` | そのエッジの `/...` |
| `/status`、`/audit-logs` | aka-provisioner 自身（§9、§10） |

### 6.2 許す口の一覧

下流ごとに、許すメソッドとパスの形の一覧（allowlist）を aka-provisioner のコードに持ち、それ以外は 404（`ROUTE_NOT_ALLOWED`）にする（§16 の D2）。下流を変えても aka-provisioner を変えずに済む「何でも通す」作りにしないのは、鍵の経路を限り（概要 §12.2）、管理面から変えてはいけない操作を通さないため。

| 下流 | 許す口（要点） | 通さない口 |
|---|---|---|
| aka-vecgen | `GET /status`、加入者の一覧・一括取得・登録・取得・変更・状態・戻し・削除、`GET /clients`、`GET /av-server-certificate`、`GET /audit-logs` | `GET /subscribers/{imsi}/keys` |
| aka-radius | `GET /status`、加入者の一覧・一括取得・登録・取得・変更・状態・戻し・削除、`GET /sessions`、`GET /usage`、`GET /clients`、`GET /sources`、`GET /cui/lookup`（Chargeable-User-Identity の値から加入者を引く口。aka-radius の管理API 2.2.0 から。加入者の CUI の設定は `PATCH /subscribers/{imsi}` の本文で、そのまま通る）、`GET /audit-logs` | `DELETE /subscribers/{imsi}/reauth`（高速再認証の文脈を消す口。aka-radius の管理API 2.1.0 から。加入者の状態・ルール・取得先を変えれば aka-radius が自分で消すので、管理面からは通さない。書き込みの口のない RADIUS クライアントと取得先は、もともと下流にない） |
| radsec-ca | OpenAPI の 13 の口すべて（CA の作成と登録・停止、CRL のアップロードと取り直し、取得先の変更、発行、失効、一覧、`/status`） | — |
| エッジ | OpenAPI の 14 の口すべて（宣言、CSR と証明書、反映、CRL の取り直し、再起動、ログ、最後の接続、`/status`。radsec-edge §12.1） | — |

- 一覧は、下流の OpenAPI と突き合わせる試験で、口の書き漏れと余計な口を見つける（§13）。
- パスの値（IMSI、ID、名前）は、形を確かめ、1 つのセグメントとしてエスケープしてから送る（もとの実装のまま。`/a%2Fb` が別の口として届かないように）。

### 6.3 中継の作法

- 要求の本文は解釈せずに送り、下流の応答（エラーを含む）をそのまま返す。ProblemDetails には拡張の項目 `downstream`（`vecgen` / `radius` / `ca` / `edge:<ID>`）を足す。`Location` は aka-provisioner のパスに書き換える。
- 下流に接続できない・タイムアウトは 503（`DOWNSTREAM_UNAVAILABLE`）、下流が ProblemDetails でない応答を返したら 502（`DOWNSTREAM_ERROR`）。どちらも `downstream` つき（もとの実装のまま）。
- `X-Operator-Id` と `X-Trace-ID` は、受け取った値をそのまま下流に渡す（`X-Trace-ID` がなければ採番する）。一括投入の行の操作では、aka-ossbss が `X-Trace-ID` にジョブの ID を入れる（概要 §10.4）。
- 下流の呼び出しのタイムアウトは `PROVISIONER_DOWNSTREAM_TIMEOUT`（既定 5 秒）、radsec-ca とエッジは `PROVISIONER_RADSEC_TIMEOUT`（既定 30 秒。段階 4-2 の P4）。もとの実装は 1 つの操作で下流を 5 回まで呼んだが、MVP では 1 回だけなので、ロックの有効期限との兼ね合いの制限（10 秒まで）はなくす。
- 本文の大きさの上限は 1 MiB（一括取得の 500 件の応答、CSR、CRL を通せるように）。
- 要求と応答の本文はログに出さない（鍵を含みうるため）。

## 7. 再送の判定（Idempotency-Key）

- 下流を書き換える要求（`POST`・`PUT`・`PATCH`・`DELETE`）には `Idempotency-Key` を必須にする（なければ 400 `MANDATORY_IE_MISSING`。§16 の D3）。読み出しには付けない。
- 判定の作りはもとの実装のまま: 同じ管理クライアントから同じキーで届いた要求は 24 時間のあいだ最初の応答を返す（`Idempotent-Replayed: true`）。処理中なら 409（`OPERATION_IN_PROGRESS`）、内容が違えば 422（`IDEMPOTENCY_KEY_MISMATCH`）。覚えるのは 2xx と 4xx だけで、5xx は覚えない。
- radsec-ca とエッジは自分でも `Idempotency-Key` を必須にしている（radsec-ca §9.2、radsec-edge §23.2 の 2）。aka-provisioner は受け取ったキーをそのまま下流に渡す（下流の判定と重なるが、aka-provisioner の Valkey が消えても下流で二重の発行を防げる）。
- aka-vecgen と aka-radius にはキーを渡さない（扱わないため）。
- 一括投入の行の `Idempotency-Key` は、aka-ossbss がジョブの ID と IMSI から作る（概要 §10.3）。
- Valkey に残すのは要求のハッシュと応答だけ。登録の要求の本文（鍵を含む）は残さない。応答は鍵を含まない（下流が返さない）。

## 8. 下流の登録簿と証明書

### 8.1 ファイル

下流の登録簿をファイル（`PROVISIONER_DOWNSTREAMS_FILE`。JSON）に置き、`SIGHUP` で読み直す（§16 の D4）。登録簿と証明書はディレクトリ `downstreams/` ごと読み取り専用でマウントし、パスは登録簿のファイルからの相対で書ける（段階 3-1 の U5）。`ca`・`edges` は省略できる（段階 4-2 の P2）。エッジのサーバー証明書はホスト名を見ず `serverFingerprint` で照合し、radsec-ca はほかの下流と同じ `serverCert` で検証する（P3）。

```json
{
  "clientCert": "client.pem",
  "clientKey": "client.pem",
  "vecgen": { "url": "https://10.x.x.x:9443/admin/v2", "serverCert": "vecgen-admin.pem" },
  "radius": { "url": "https://10.x.x.x:9444/admin/v2", "serverCert": "radius-admin.pem" },
  "ca":     { "url": "https://radsec-ca:9448", "serverCert": "ca-admin.pem" },
  "edges": [
    { "id": "edge-01", "url": "https://10.x.x.x:9447", "serverFingerprint": "…" }
  ]
}
```

- 読み直しで、ファイルが読めない・形が違う・証明書が読めない場合は、前の登録簿のまま続け、ログに出す。
- エッジを足すときは、エッジの導入（radsec-edge §14.1）の後にこのファイルに足して `SIGHUP` を送る（aka-provisioner を止めない）。radsec-edge §23.2 の 6 で決めた環境変数 `PROVISIONER_EDGES` は、このファイルに改める。
- 管理クライアントのピンも、同じく `PROVISIONER_ADMIN_CLIENTS_FILE` に置いて `SIGHUP` で読み直す（§3.1 の 4）。
- 読み直しは `docker compose kill -s HUP aka-provisioner`。

### 8.2 クライアント証明書の入れ替え

管理用の mTLS のピンの入れ替え（概要 §12.3）は、次の順で行う（手順は運用ガイド 3.2）。

1. 新しいクライアント証明書を作る（`aka-provisioner gen-client-cert`）。
2. 全下流のピンのファイルに、新旧の 2 つを並べて書き、それぞれ `SIGHUP` で読み直す（どのノードもファイル。§16 の D4）。
3. aka-provisioner の登録簿のクライアント証明書を新しいものに替えて `SIGHUP` を送る。
4. `/status` で全下流につながることを確かめてから、下流のピンのファイルから古いものを消す。

## 9. 状態（`GET /admin/v2/status`）

- aka-provisioner の版、起動日時、Valkey、登録簿と管理クライアントのピンの読み直しの日時、クライアント証明書の期限。
- 下流ごとの状態: つながるか（最後に確かめた時刻）、下流の `/status` の要点（版、加入者の数、証明書の期限など）、サーバー証明書の期限。下流の `/status` は 30 秒ごとに集めて覚えておき、要求のたびには呼ばない（監視が頻繁に呼んでも下流に負荷をかけない）。
- この口は mTLS なので、監視ノードの blackbox_exporter からは呼べない。コンテナの healthcheck の口はループバックに置き（aka-radius の決定事項 13 と同じ）、下流の状態の監視は aka-ossbss の画面と、aka-provisioner のログの `event_id`（`DOWNSTREAM_UNREACHABLE` など）から行う。

## 10. ログと監査ログ

- ログは JSON（`log/slog`）で標準出力に出す。`event_id` と `trace_id` を付ける（例: `RELAY_COMPLETED`、`RELAY_DENIED`、`DOWNSTREAM_UNREACHABLE`、`DOWNSTREAMS_RELOADED`、`ADMIN_CLIENTS_RELOADED`、`IDEMPOTENT_REPLAYED`）。要求と応答の本文は出さない。
- 監査ログは、下流を書き換える中継が成功したとき（2xx）に残す。項目はもとの実装と同じ（時刻、操作者、管理クライアント、`action`、対象、トレースID、`details`）。`action` は `<下流>.<口の名前>`（例: `vecgen.subscriber.create`、`radius.subscriber.state`、`ca.cert.issue`、`edge.tenant.put`）。`details` は下流の名前と、変えた項目の名前だけ（値は残さない。もとの実装のまま）。
- 置き場所は Valkey の Stream（件数の上限つき）と日ごとの JSONL のファイル（`PROVISIONER_AUDIT_DIR`）。aka-vecgen・aka-radius と同じ形にする（§3.1 の 4）。
- 一括投入では 1 行ごとに監査ログが残る（1 回 1 万件）。Stream の上限は 100,000 件にする（もとの実装は 10,000 件）。
- ログの経路は、管理面のノードでもデータ面と同じく Fluent Bit でファイルに書き、日ごとに圧縮して 2 週間持つ（§16 の D7。aka-radius の決定事項 10）。

## 11. 設定（環境変数）

| 名前 | 内容 | 既定 |
|---|---|---|
| `PROVISIONER_ADDR` | 待ち受け | `:9446` |
| `PROVISIONER_TLS_CERT` / `_TLS_KEY` / `_TLS_HOSTS` | サーバー証明書（なければ自己署名を作る） | もとのまま |
| `PROVISIONER_ADMIN_CLIENTS_FILE` | 管理クライアントのピンのファイル | `/run/secrets/admin-clients` |
| `PROVISIONER_DOWNSTREAMS_FILE` | 下流の登録簿のファイル（§8.1） | `/etc/aka-provisioner/downstreams/downstreams.json`（段階 3-1 の U5） |
| `PROVISIONER_DOWNSTREAM_TIMEOUT` | aka-vecgen・aka-radius の 1 回の呼び出しのタイムアウト（30 秒まで） | `5s` |
| `PROVISIONER_RADSEC_TIMEOUT` | radsec-ca・エッジの 1 回の呼び出しのタイムアウト（30 秒まで。段階 4-2 の P4） | `30s` |
| `PROVISIONER_VALKEY_ADDR` / `_VALKEY_PASSWORD` | 専用の Valkey | もとのまま |
| `PROVISIONER_AUDIT_MAX` / `PROVISIONER_AUDIT_DIR` / `PROVISIONER_AUDIT_RETENTION_DAYS` | 監査ログの Stream の上限、JSONL の書き出し先、持つ日数 | `100000` / `/data/audit` / `14` |
| `PROVISIONER_HEALTH_ADDR` | ループバックの healthcheck の口（段階 3-1 の U9） | `127.0.0.1:9090` |
| `PROVISIONER_LOG_LEVEL` | ログの段階 | `info` |

- なくす: `PROVISIONER_ADMIN_CLIENTS`（ファイルへ）、`PROVISIONER_CLIENT_CERT` / `_CLIENT_KEY`・`_PROV_URL`・`_AKA_URL` などの下流ごとの変数（登録簿へ）、`PROVISIONER_PLMN_MAP`、`PROVISIONER_AKA_AV_CLIENT_ID`。
- コマンド: `aka-provisioner serve`（既定）、`gen-client-cert`、`server-cert`、`check-downstream`（登録簿の全下流の `/status` を確かめる）、`healthcheck`。

## 12. 配備

- 管理面のノードの compose に、aka-provisioner と専用の Valkey を置く。aka-ossbss との間は共有の Docker のネットワーク（もとの実装の共有のネットワーク）でつなぎ、ホストに公開しない。
- radsec-ca とは、同じノードの中の共有の Docker のネットワークでつなぐ。aka-vecgen・aka-radius・エッジには、サービス用の WireGuard のアドレスでつなぐ（下流のサーバー証明書の SAN にそのアドレスを入れる）。
- Valkey は AOF の `appendfsync always`（もとのまま。冪等の記録を失わないため）。

## 13. 試験

| 層 | 内容 |
|---|---|
| 単体 | 口の一覧（許す口・通さない口・パスの値のエスケープ）、冪等（必須、処理中、内容の違い、5xx を覚えない）、登録簿とピンの読み直し（形の誤りで前の設定が残る）、`Location` の書き換え、ProblemDetails の `downstream` |
| 契約 | 下流（aka-vecgen、aka-radius、radsec-ca、radsec-edge）を固定のコミットで CI で起動し、許す口の一覧の全部を呼んで、下流の OpenAPI と口が合っていること、操作者・トレースID が下流の監査ログに残ることを確かめる。エッジと CA は段階 4-2 で足した（下の P12） |
| 規模 | aka-ossbss の一括投入 1 万件（毎秒 5.6 件以上）を、冪等の記録と監査ログを含めて通せること（概要 §16.1） |

## 14. 進め方

| 段階 | 内容 | 終わりの確かめ |
|---|---|---|
| 1 | リポジトリ `aka-provisioner` を作り、eapaka-node-provisioner の履歴ごと移す。改名だけ | 今の CI が通る |
| 3-1 | 統合操作・操作の記録・ワーカー・ロック・PLMN マップ・型つきのクライアントをなくし、口の一覧つきの中継（`/admin/v2/vecgen/...`、`/radius/...`）にする。`Idempotency-Key` の必須化、登録簿とピンのファイル、監査ログの書き出し、`/status` | 単体、aka-vecgen・aka-radius との契約の試験。**済み（2026-10-30）**: 下の「段階 3-1 で決めたこと」 |
| 3-5 | 運用ガイド（下流と管理クライアント、クライアント証明書の入れ替え、Fluent Bit、バックアップと戻し）、`docs/poc/` を消す | 手元の compose。**済み（2026-10-31）**: 下の「段階 3-5 で決めたこと」。エッジの足し方は段階 4-2 で足す |
| 4-2 | radsec-ca とエッジの中継を足す（radsec-edge §23.1 の 4-2） | 契約の試験（エッジと radsec-ca を CI で起動）。**済み（2026-11-02）**: 下の「段階 4-2 で決めたこと」 |

- 段階 3-1 は aka-vecgen・aka-radius の管理API 2.0.0（それぞれの段階 2）の後に行う。

段階 3-1 で決めたこと（2026-10-30。aka-mvpset の概要 §18.7 の段階 3 の進め方 Q1〜Q10 と、確認事項 U1〜U11 はすべて推奨案で合意）:

- U1: 1 つの手順にし、中ではコミットを分けた。
- U2: 許す口は、aka-vecgen は OpenAPI の 14 の口のうち `GET /subscribers/{imsi}/keys` を除く 13（§6.2 の表になかった `GET /clients/{clientId}` を含む）、aka-radius は 14 の口すべて。`POST /subscribers/batch-get` は読み出しとして扱い、`Idempotency-Key` を求めず監査ログにも残さない。一覧にない口は、メソッドが違うだけでも 404（`ROUTE_NOT_ALLOWED`。ログの `RELAY_DENIED`）。パスの値は、IMSI を 5〜15 桁の数字（aka-vecgen の形。aka-radius の 15 桁は下流が確かめる）、`clientId` を 1 以上の整数として確かめる。
- U3: 口の一覧（`internal/api/routes.go` の allowlist と denylist）と、固定のコミットの下流の OpenAPI の口が同じであることを確かめる試験（`TestAllowlistMatchesOpenAPI`）を足した。YAML は外部の部品を使わず、`paths` の字下げで読む。CI の契約の試験のジョブで流す。
- U4: 契約の試験は、aka-vecgen・aka-radius を `versions.env` の固定のコミット（`2d48379`・`ac2f05a`）からバイナリでビルドし、`scripts/contract.sh` でループバックに起動する（Valkey は 3 つとも Docker のコンテナ。手元と CI で同じスクリプト）。試験（`internal/contract`）は、許す口をすべて aka-provisioner を通して呼び、状態コード、`Location` の書き換え、`Idempotency-Key` の再送と食い違い、鍵の読み出しと RADIUS クライアントの書き込みの拒否、下流の誤りの `downstream`、操作者とトレースID が下流と aka-provisioner の監査ログに残ることを確かめる。
- U5: 下流の登録簿は §8.1 のとおり（3-1 は `vecgen`・`radius` だけで、知らない項目と後ろに続くデータは誤り。url は https で、パスが `/admin/v2`）。読み直したら、次の要求から新しいクライアントを使い、前のクライアントの待機中の接続を閉じる。
- U6: ピンのファイルは aka-vecgen・aka-radius と同じ形（aka-radius の `internal/admin/auth` を写した `internal/server/pins.go`）。1 つもないファイルでは起動しない。`SIGHUP` でピン・登録簿・サーバー証明書を読み直す（もとの実装の、1 分ごとにサーバー証明書のファイルを見る作りはやめた）。拒否した接続はログの `ADMIN_CLIENT_REJECTED`（理由、フィンガープリント、送信元）。`gen-client-cert` は下流のピンのファイルに書く 1 行を出す。
- U7: 監査ログは、書き込みの中継が 2xx のときだけ残す。`action` は `<下流>.subscriber.create`・`.update`・`.state`・`.reinstate`・`.delete`、`target` は IMSI（登録は本文の `imsi`）、`detail` は `{"downstream":…,"fields":[本文の項目の名前]}`（値は残さない）。Stream の項目と日ごとのファイルは aka-radius の `internal/audit` と同じ形・同じ作り（`files.go` を写した）。もとの `operation_id`・`result` の項目はなくした。
- U8: `/status` は、版・起動日時・Valkey・管理クライアントと読み直しの日時・登録簿の読み直しの日時・クライアント証明書とサーバー証明書（主体名・期限・フィンガープリント）と、下流ごとの状態（url、サーバー証明書、つながるか、確かめた時刻、誤りと原因の見当、下流の `/status` の本文をそのまま）。下流の `/status` は起動のときと 30 秒ごと、登録簿を読み直したときに集める。つながらなくなったとき（`DOWNSTREAM_UNREACHABLE`）とまたつながったとき（`DOWNSTREAM_REACHABLE`）だけログを出す。
- U9: healthcheck は aka-radius の `internal/health` を写した、ループバックの `GET /healthz`（専用の Valkey の PING）。
- U10: compose に管理面の Fluent Bit を置いた（`configs/fluent-bit/fluent-bit.yaml`。aka-provisioner と Valkey のほか、aka-ossbss・その PostgreSQL・cloudflared のタグも先に書いた）。同じホストで aka-radius の Fluent Bit と並べて試すときのために、ホストのポートを `PROVISIONER_FLUENT_BIT_PORT` で変えられる。同じホストで試す重ね合わせは `compose.aka-radius-admin.yaml`（`compose.eapaka-prov.yaml` を改めた）と `compose.aka-av.yaml`。下流の登録簿と証明書は `downstreams/`、監査ログのファイルは `audit/` をマウントする。
- U11: OpenAPI を 2.0.0 に書き直した（自分の口、中継の口の一覧と作法、エラー。下流の項目は写さない）。README を今の作りに直した。運用ガイドの書き直しと `docs/poc/` の削除は 3-5。
- そのほか: 要求の本文の上限は 1 MiB、下流のタイムアウトの上限は 30 秒（もとの 10 秒の上限はロックとの兼ね合いだったので改めた）、`Idempotency-Key` の処理中の記録の期限は 60 秒。接続ごとの TLS 設定で HTTP/2 が落ちないよう ALPN を入れた。ログの `event_id`: `STARTING`、`*_LOADED`・`*_LOAD_ERR`・`*_RELOADED`・`*_RELOAD_ERR`（`ADMIN_CLIENTS`・`DOWNSTREAMS`・`SERVER_CERT`）、`VALKEY_CONN_ERR`、`AUDIT_DIR_ERR`、`SYS_LISTEN_ERR`、`ADMIN_REQUEST`、`ADMIN_CLIENT_REJECTED`、`RELAY_DENIED`、`DOWNSTREAM_UNREACHABLE`・`DOWNSTREAM_REACHABLE`、`DOWNSTREAM_ERROR`、`IDEMPOTENT_REPLAYED`、`AUDIT`・`AUDIT_WRITE_ERR`・`AUDIT_MAINTAIN_ERR`、`SYSTEM_ERROR`。

段階 3-5 で決めたこと（2026-10-31。aka-mvpset の確認事項 T1〜T10 はすべて推奨案で合意）:

- T2・T3: 運用ガイドを全面的に書き直した（10 章。手本は aka-vecgen・aka-radius の運用ガイド）。設定の一覧は README に置き、ガイドは手順に絞った。手順は手元の compose で、本物の aka-vecgen・aka-radius と aka-ossbss のクライアント証明書を相手に通した（導入、`check-downstream`、mTLS の `/status`、ピンとクライアント証明書の入れ替え、登録簿とピンの形の誤り、サーバー証明書の作り直し、バックアップと戻し、Valkey を失ったとき、Fluent Bit のファイル）。
- T4: CI に「運用ガイドの手順の通し確認」のジョブを足した（compose で起動し、mTLS で `/status`、`check-downstream` の失敗と原因の見当、`Idempotency-Key` の必須と許していない口、ピンの入れ替えと `SIGHUP`、Valkey のバックアップと戻し、Fluent Bit のファイル）。
- T5: RPO・RTO は段階 5 の前に決める。ガイドには取り方と戻し方を書き、頻度は書かない。
- T6: `scripts/backup-valkey.sh`・`restore-valkey.sh` は aka-vecgen・aka-radius から写した。Valkey が持つのは冪等の記録（24 時間）と監査ログの Stream で、失っても業務は続く（ガイドの 8 章）。
- T9: `docs/poc/` を消し、参照はもとのリポジトリの固定のコミット（`0ca238d`）へのリンクにした。
- 手元の試しで分かったこと: ピンのファイルはファイルごとマウントしているので、`sed -i`（新しいファイルに置き換える）で書き換えると、動いているコンテナは古い中身を読み続ける（`SIGHUP` でも効かない。Docker Desktop では `start` が mount の誤りになった）。古い行は `grep -v … > 別のファイル`、`cat 別のファイル > ピンのファイル` でその場で書き換える（ガイドの 4.1・4.2）。サーバー証明書の作り直しはボリュームを消して起動し直す（コマンドは足さない）。

段階 4-2 で決めたこと（2026-11-02。aka-mvpset の概要 §18.9 の段階 4 の進め方と、確認事項 P1〜P13 はすべて推奨案で合意）:

- P2: 登録簿の `ca`・`edges` は省略できる（radsec-ca は aka-provisioner が作る共有のネットワークに入るので aka-provisioner が先に起動し、CA のサーバー証明書はその時点でない）。足すときは `SIGHUP`。URL は接頭辞なし。エッジの ID は slug の形で、重複は誤り。`ca` がなければ 503 `DOWNSTREAM_UNAVAILABLE`、登録簿にないエッジは 404 `EDGE_NOT_FOUND`（どちらも再送の判定の前に断り、覚えない。足した後に同じキーでやり直せる。ログは `DOWNSTREAM_NOT_REGISTERED`）。
- P3: エッジは `serverFingerprint` で照合する（`InsecureSkipVerify` と `VerifyConnection`。チェーンとホスト名は見ない）。`/status` の `serverCertificate` は最後の接続で受け取った証明書で、まだ接続していなければ省く。radsec-ca はほかの下流と同じ `serverCert`（ホスト名も確かめる）。新旧の併記はしない（作り直したら登録簿を改めるまで 503）。`serverFingerprint` はピンのファイルと同じくコロン区切りと大文字も書ける。
- P4: `PROVISIONER_RADSEC_TIMEOUT`（既定 30 秒、上限 30 秒）を radsec-ca とエッジに使う。`/status` の収集と `check-downstream` はどの下流も 10 秒で打ち切る。
- P5: 許す口は radsec-ca の 13 とエッジの 14 のすべて。`action` は §10 の形で `ca.ca.create`・`ca.ca.disable`・`ca.crl.upload`・`ca.crl.refresh`・`ca.crl_source.put`・`ca.cert.issue`・`ca.cert.revoke`、`edge.tenant.put`・`edge.tenant.delete`・`edge.server_csr.create`・`edge.server_cert.put`・`edge.probe_csr.create`・`edge.probe_cert.put`・`edge.tenant.apply`・`edge.crl.refresh`・`edge.tenant.restart`。
- P6: パスの値の形を足した（`tenantId` は `^[1-9][0-9]{0,18}$`、`caId` は `server`・`tenant.<slug>`・`brought.<slug>.<名前>`、`serial` は小文字の 16 進、`edgeId` は slug）。
- P7: `Idempotency-Key` は radsec-ca とエッジの書き込みにだけ、受け取ったキーをそのまま渡す。
- P8: 下流の 409 `IDEMPOTENCY_CONFLICT` は aka-provisioner の冪等の記録に残さない（処理中の記録を消す）。下流が 30 秒を超えると 503 で記録を消し、同じキーのやり直しで下流の「処理中」の 409 を 24 時間覚えてしまうため。
- P9: `Retry-After` と `Idempotent-Replayed` を中継する。`Location` は radsec-ca の `/cas/...`・`/certs/...` を `/admin/v2/ca/...` に書き換える。
- P10: 監査ログの `target` はパスの値（口のパスの最後の `{名前}`）。パスにない登録と発行は `Location` の最後の要素から取り、本文は解釈しない（aka-vecgen・aka-radius の登録も同じにし、本文の `imsi` を読むのをやめた）。`detail` は下流の名前（`edge:<ID>`）と本文の最上位の項目の名前だけ。本文のないときは `fields` を省く。
- P11: `/status` と `check-downstream` は登録簿の今の下流を回す（vecgen、radius、ca、エッジの順）。読み直しで消えたエッジは出さず、集めた結果も忘れる。
- P12: 契約の試験は radsec-ca `934eaeb`・エッジ `6d5652d` を固定のコミットから compose のコンテナで起動する（`scripts/contract.sh` に環境変数 `CA_SRC`・`EDGE_SRC`。aka-vecgen・aka-radius・aka-provisioner はバイナリのまま）。起動の順は本番と同じで、aka-provisioner を先に `ca`・`edges` なしで起動し、その後に登録簿へ足して `SIGHUP` を送る。`internal/contract/radsec_test.go` が、全部の口を aka-provisioner を通して呼び、本物の CA で発行（`group-client` を含む）と持ち込みの CA の登録をし、宣言 → CSR → 署名 → 反映 → AP の TLS 接続（AP・グループ・持ち込みの CA の AP）→ 失効 → `crl:refresh` → 拒否（ほかの AP は巻き込まれない）まで通す。届かない 2 台目のエッジで `/status` と 503、`check-downstream` の失敗と原因の見当を確かめ、Meraki の API キーの値がログと監査ログにないことを確かめる。これが radsec-ca とエッジの実物を組み合わせた最初の確かめ（4-1a・4-1b の試験は試験用の CA だった）。OpenAPI の突き合わせは `:` を含むパスを読めるように直した。自分の API 仕様と口の一覧の突き合わせ（`TestOwnOpenAPI`）も足した。
- P13: OpenAPI は 2.1.0（項目は下流の OpenAPI を正とする）。運用ガイドの 3.5〜3.7 に radsec-ca とエッジの足し方とタイムアウト、10 章に原因の見当。管理面の Fluent Bit に `app.radsec-ca`・`app.radsec-ca-cloudflared` を足した（エッジは自分の Fluent Bit を持つので足さない）。手順は CI の「運用ガイドの手順の通し確認」のジョブでも確かめる。

## 15. 他の文書への反映

次を直す（決定事項 4・8。radsec-edge・radsec-ca の本文は、段階 4 に入るときにまとめて直す。概要 §18.1 の注）。

| 文書 | 直すところ |
|---|---|
| radsec-edge の設計概要 | §14.1 の 4（RADIUS クライアントの登録は、データ面のノードで aka-radius のコマンドで行う。§16 の D8）、§23.2 の 6（エッジの一覧は環境変数ではなく登録簿のファイル。§16 の D4）、§16 の provisioner の行 |
| radsec-ca・radsec-edge の設計概要 | 管理クライアントのピンをファイルにして `SIGHUP` で読み直す（`CA_ADMIN_CLIENTS`・`EDGE_ADMIN_CLIENTS` の環境変数を改める。§16 の D4） |

## 16. 確認事項（2026-10-26 にすべて推奨案で合意。§3.2 の決定事項 1〜8）

| # | 事項 | 推奨 | 理由 |
|---|---|---|---|
| D1 | 統合操作と補償 | なくす。操作の記録・ワーカー・`/operations`・IMSI のロック・PLMN マップ・`issues` もなくす（§5） | vecgen と radius のデータが独立し、1 つの操作が 1 つの下流で完結する。エッジと CA は宣言的で、ずれは aka-ossbss の整合のループが直す。もとの実装の大半の複雑さ（補償、やり直し、鍵の変更が分からない変更）がなくなる |
| D2 | 中継の形 | `/admin/v2/{vecgen,radius,ca}/...` と `/admin/v2/edges/{edgeId}/...` の形で、下流ごとに許す口の一覧（allowlist）を持つ。本文は解釈しない。aka-vecgen の鍵の読み出しは通さない（§6） | 下流ごとに型つきのクライアントを書くより小さく、下流の口が増えても一覧に足すだけで済む。「何でも通す」にしないことで、鍵の経路と管理面から変えてはいけない操作を aka-provisioner で絞れる |
| D3 | `Idempotency-Key` | 書き込みでは必須にする。radsec-ca とエッジには受け取ったキーをそのまま渡す（§7） | aka-vecgen・aka-radius は再送の判定を aka-provisioner に任せたので、付け忘れを入口で断る。aka-ossbss はいつも付ける（一括投入はジョブの ID と IMSI から作る） |
| D4 | 下流の登録簿とピン | 下流の登録簿（vecgen・radius・ca・エッジ）とクライアント証明書をファイルにし、`SIGHUP` で読み直す。radsec-edge §23.2 の 6 の環境変数 `PROVISIONER_EDGES` を改める。radsec-ca と radsec-edge の管理クライアントのピンも、同じくファイルと `SIGHUP` にそろえる（段階 4 で直す） | エッジは 2 台ずつ増えていくので、足すたびに aka-provisioner を止めたくない。クライアント証明書の入れ替え（概要 §12.3）を、どのノードも再起動なしで同じ手順で行えるようにする |
| D5 | 名前 | module `github.com/oyaguma3/aka-provisioner`、コマンド `aka-provisioner`、接頭辞はもとの `PROVISIONER_` のまま | `PROVISIONER_` は他のノードと紛れない |
| D6 | 監査ログ | 書き込みの中継が成功したときに残し、`action` は `<下流>.<口の名前>`。Stream（上限 100,000 件）と日ごとの JSONL（§10） | 一括投入 1 回で 1 万行の記録が残るので、上限を上げる。形は aka-vecgen・aka-radius とそろえる |
| D7 | 管理面のログの経路 | データ面と同じく Fluent Bit でファイルに書き、日ごとに圧縮して 2 週間持つ。管理面のノードの aka-ossbss・radsec-ca も同じ Fluent Bit に送る（§10） | 監視用の PC がどのノードからも同じ形で取りに行けるようにする（概要 §13）。aka-ossbss の設計概要でも確かめる |
| D8 | RADIUS クライアントの登録の流れ | aka-provisioner は `/clients` の書き込みと共有シークレットの読み出しを中継しない。radsec-edge §14.1 の 4（OSS/BSS から provisioner の `/clients` で登録する）を、データ面のノードで aka-radius のコマンドで登録する手順に改める（段階 4 で直す） | aka-radius の決定事項 6 に合わせる。エッジを足すときは WireGuard のピアの設定でデータ面のノードに入るので、同じ機会に登録できる。共有シークレットが管理面を通らない |
