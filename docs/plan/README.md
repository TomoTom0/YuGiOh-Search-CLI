# 開発計画 (phase 一覧)

ygo-search の開発 phase、現 phase、各 phase の完了条件、次 phase への残件を 1 か所にまとめる。
根拠は tm (TASK-1〜64)、merge 済み PR (#1〜#68) と release PR #67、`docs/changelog/`・`CHANGELOG.md`、`docs/dev/` の記録だけ。
記録から確定できない点は「不明」と書き、tm に起票する。作業履歴や経緯はここに書かない (tm の body へ)。

## 1. 現 phase

**Rust SDK 計画 (M0〜M5) は実装完了。現 phase は v1.6.0 のリリース手続き中で、次 phase は草案のみ (owner の確定待ち)。** (2026-12-20 時点)

- 根拠: TASK-5〜22 (M0-T1〜M5-T1) と後続の TASK-24・27・51・52・53・54 が done。v1.6.0 の release PR #67 (dev 向け) は open。
- release PR #67 の現況 (2026-12-20 に gh で確認):
  - head は da27908 (枝 `feat/fs-seek-projection`)。CI 必須チェック 14 件はこの head で pass。
  - PR 作成後に PR #68 が dev へ merge されたため、PR #67 は base より遅れている。dev の必須チェックは strict なので、merge には origin/dev の取り込みと、取り込み後の head での CI 再 pass が必要。
  - 独立レビューは未実施。GitHub の review は 0 件で、Codex の自動レビューは利用上限のため完了せず、指摘は PR 上に残っていない。
- 残りは release PR #67 の dev の取り込み・独立レビュー・dev への merge (TASK-57)、dev → main の PR (owner 操作)、tag・GitHub Release (TASK-58)。
- 次 phase は §6 の草案を owner が確定する (TASK-60)。確定までは未定義。

## 2. phase 一覧

| phase | 内容 | 状態 | 根拠 |
|---|---|---|---|
| CLI 初期 | TS 製 CLI (カード検索・FAQ 検索・seek・replace・extract・convert・bulk) | 完了 (v1.0.0・v1.3.0 で release) | `CHANGELOG.md`、PR #34・#38 |
| CLI 統合・Vector DB | CLI を `ygo-search` サブコマンドに統合、ライブラリ export、Vector 検索 (LanceDB + multilingual-e5-small) | 完了 (v1.4.0) | `changelog/v1.4.0.md`、PR #42〜#45 |
| Workers API | Cloudflare Workers の検索 API。TS 版 (`src/lib/worker/`、本番で稼働・API 認証・API キー管理・D1 分離) と Rust 版 adapter (`crates/ygo-search-workers`、7 API エンドポイント・本番未 deploy) | TS 版は v1.5.0 に含まれて release 済み。計画文書の Phase 0〜3 の完了有無は不明 (TASK-61) | PR #47・#49・#52〜#54、`changelog/v1.5.0.md`、TASK-61・63 |
| Rust SDK 計画 M0〜M5 | TS SDK と同等の機能を持つ Rust SDK (workspace 2 crate・fs・format・vector・CI マトリクス・統合テスト・Workers 拡張) | 完了 (v1.5.0・v1.6.0 に分割して反映)。M5 の検証基準「Workers デプロイ動作確認」は dry-run までで、実 deploy は未実施 (TASK-63) | TASK-3〜22・24・27・51〜54、PR #56〜#65 |
| v1.6.0 リリース | changelog・version 更新・release PR・tag・GitHub Release | 進行中 (現 phase)。release PR #67 は CI pass の後に base から遅れた状態 | TASK-56 (done)、PR #67 (open)、TASK-57・58・59 |
| 次 phase | 草案は §6 (名称・範囲は未確定) | owner の確定待ち | TASK-60 |

## 3. 各 phase の完了条件

条件は tm の goal と done 時の記録から読み取れるものだけを書く。phase 開始時に明文化された完了条件がない phase は「不明」とする。

### CLI 初期・CLI 統合・Vector DB

- 完了条件の明文化は不明。release (v1.0.0・v1.3.0・v1.4.0) の changelog 記載が完了の記録。

### Workers API

- 完了条件の明文化は不明。`docs/dev/cloudflare-workers-api-development-plan.md` は Phase 0〜3 を定義するが、実装状況表が初版 (2026-01-22) のまま止まっており、各 phase の完了有無が確定できない (TASK-61)。
- 計画が「未実装」と記載するエンドポイントの多くに対応する TS Worker 側の handler ファイル (`src/lib/worker/handlers/` の `extract-cards`・`replace-cards`・`seek-cards`・`bulk-search`・`convert`・`docs`・`update`・`vectorize`) は存在するが、計画との突合は未着手。Rust 版 adapter のルートは計画の名称と別系統 (`/api/search/cards` 等)。

### Rust SDK 計画 M0〜M5

- 各 milestone は tm の goal で定義されている (TASK-5〜22)。完了の証跡は次のとおり。
  - M0 (workspace 移行・contract 固定・仕様確定): TASK-5〜7、`dev/m0-t2-contract.md`・`dev/m0-t3-searchcards-filter-spec.md`。
  - M1 (型・フォーマット変換): TASK-8〜10。
  - M2 (fs・フィルタ・seek・フォーマット IO): TASK-11〜14、`dev/feature/m2-*`。
  - M3 (vector PoC・基盤・embedding・index 構築): TASK-15〜18、`dev/feature/m3-*`。
  - M4 (CI feature マトリクス・統合テスト・docs 整備): TASK-19〜21。TS/Rust の機能欠損の解消は `dev/sdk-feature-gap-investigation.md` §6 で確認できる。
  - M5 (Workers 現代化・Workers エンドポイント拡張): TASK-24・22・27。
- 機能欠損は解消済みで、残るのは形状差と Workers 上の Vector (範囲外) のみ (`sdk-feature-gap-investigation.md` §6「残件」)。
- M5 の基準「Workers デプロイ動作確認 (任意タイミング)」は、記録上は TASK-24 の `wrangler deploy --dry-run` 成功まで。Rust workers crate の実 deploy は未実施 (TASK-63)。

### v1.6.0 リリース

- release PR #67 が base (dev) の最新を取り込み、独立レビューで未解決指摘がなく、取り込み後の head で必須 CI 14 件が pass し、dev へ merge される (TASK-57)。
- dev → main の PR が merge され、tag と GitHub Release が作られる (TASK-58。dev → main は owner の操作)。repo の tag と GitHub Release は 2026-12-20 時点で v1.0.0・v1.3.0 のみ。
- 現況: release PR 作成まで完了。CI は pass したが、その後 PR #68 の merge で PR #67 は base から遅れている。レビューと merge は未実施。

### 全 phase 共通の完了ゲート

- Rust SDK 計画の M0〜M5 には milestone ごとの検証・リリース基準がある (作業用の開発計画 v2 `tmp/dev/plan/development-plan.md` §5。git 管理外のため恒久参照は不可。tm の各 goal にも反映)。
- それ以外の phase と全 phase 共通のゲート (レビュー承認・検証基準の記録) を定めた文書は見当たらない。不明 (TASK-60 の phase 定義と合わせて確定する)。

## 4. 次 phase への残件

| 残件 | 状態 | ID・根拠 |
|---|---|---|
| v1.6.0 release PR #67 の dev の取り込み・独立レビューと dev への merge | 未着手。PR #67 は base から遅れている | TASK-57 |
| v1.6.0 の tag 付けと GitHub Release (v1.4.0・v1.5.0 の tag が無い件の判断を含む) | 未着手 (release 後) | TASK-58 |
| v1.6.0 リリース準備で残した要確認事項の裁定 (TASK-36〜38 の changelog 帰属・TASK-50 の version) | 要 owner 裁定 | TASK-59 |
| 次 phase の定義 | 草案あり (§6)。要 owner 裁定 | TASK-60 |
| Workers API 開発計画の Phase 0〜3 の実装状況確認と文書同期 | 未着手 | TASK-61 |
| ルート `CHANGELOG.md` (v1.3.0 止まり) と `docs/changelog/` の二重管理の整理 | 要 owner 裁定 | TASK-62 |
| workers `wrangler.toml` の `compatibility_date` 更新 | 次回デプロイ時に検討 | TASK-48 |
| `BRANCH_PROTECTION.md` の gh api パス・`CONTRIBUTING.md` の Node 18 記載の修正 | 未着手 (low) | TASK-55 |
| Rust workers crate の実デプロイ確認 (M5 の検証基準の残り) | 未着手 (low)。着手時期と deploy 先は TASK-60 に従う | TASK-63 |
| Workers 上の Vector (Vectorize / Workers AI) | 範囲外 (欠損に数えない)。TASK-22 は「別設計」としたが設計の記録はなく、次 phase の候補に入れるかは TASK-60 で判断 | `sdk-feature-gap-investigation.md` §6、TASK-22・60 |

## 5. 更新方針

- phase の状態・完了条件・残件が変わったら、同じ PR でこの文書を更新する (`docs/README.md` 索引の更新方針に従う)。
- 記録から確定できない点は推測で埋めず「不明」と書いて tm に起票する。
- §6 は草案であり、確定前の提案を置く。owner が確定したら §1・§2 に反映し、§6 は確定内容に置き換える。

## 6. 次 phase の定義 (草案・owner の確定待ち)

TASK-60 の草案。材料は §4 の残件と 6.1 の「記録から読める未完の予定」だけに限る。記録にない新規機能の要望は owner の入力待ち。

### 6.1 記録から読める未完の予定

- Workers 上の Vector: M5 では「Vectorize + Workers AI の別設計」として計画の外に置かれ (TASK-22 の body)、設計の成果物は記録にない。`sdk-feature-gap-investigation.md` §6 は SDK の範囲外として扱う。
- Rust workers crate の本番 deploy: 未実施 (TASK-63)。現行の本番 Worker は TS 版 (`src/lib/worker/`) で、API 認証と API キー管理は TS 版のみにある。
- 旧 `ygo-search-workers` crate 利用者向けの core API の re-export: 「将来非推奨化」の予定のまま (`sdk-feature-gap-investigation.md` §4.1)。
- 形状差: 同名型の純粋層・DTO 層での併存、型付き `fs::seek_cards` と `fs::seek_cards_projected` の併存、Vector の Options 型 (`sdk-feature-gap-investigation.md` §5.3・§6)。機能欠損ではないが未整理。
- Rust crate の一般公開: crates.io への公開の記録がなく (crate は 0.1.0、公開しているのは npm の TS package)、公開するかの方針も記録にない。
- `format` feature の `serde_yaml` (非推奨) の乗せ替え: 低優先の負債 (`docs/dev/feature/format-yaml-serde-yaml-deprecated.md`)。

### 6.2 検討軸

| 軸 | 選択肢 |
|---|---|
| 対象 | Rust SDK (core crate) / Workers (Rust 版 adapter) / TS SDK・CLI / 文書・プロセス |
| 目的 | 機能追加 / 安定化と公開 / TS 版からの移行・統合 / 保守 (負債・文書) |
| 規模 | 単一 PR / 複数 PR の小 phase / milestone を複数持つ phase |
| 時期 | v1.6.0 の release 完了 (TASK-57・58) の後 / release と並行 |

### 6.3 候補

| 候補 | 範囲 | 完了条件 (案) |
|---|---|---|
| A. Rust SDK の整理と安定化 | 形状差の解消 (同名型・seek・Vector の Options 型)、re-export の非推奨化、`docs/api/rust.md` と gap doc の更新。crates.io で公開するかは owner の判断 | 公開 API の同名型の併存が解消されるか残す理由が `docs/api/rust.md` に明記され、CI の全 feature 組合せと TS 同等性のテストが pass すること |
| B. Workers の Rust 版への移行 | Workers 上の Vector の設計、API 認証 (API キー管理)・監査ログ、bulk・docs・update・stats 等の TS 版エンドポイントの移植、`compatibility_date` の更新 (TASK-48)、本番 deploy (TASK-63) と TS 版の退役判断 | TS 版のエンドポイントと認証が Rust 版で揃い、本番での動作確認が記録され、TS 版の扱い (退役・併存) が `docs/deployment.md` に書かれること |
| C. 文書・プロセスの整理 | TASK-55・61・62 と全 phase 共通の完了ゲートの定義、Rust 版と TS 版の位置づけの確認 | TASK-55・61・62 が done か close で、完了ゲートが §3 に定義されていること |
| D. 新規機能 | 記録にない。owner の入力待ち | 未定 |

### 6.4 推奨

- v1.6.0 の release 完了後の最初の phase は C を推奨する。残件がすべて起票済みで owner の裁定だけで進み、A・B の前提になる「Rust 版をどこまで正とするか」の確認を含むため。dev の必須チェックが strict なので、PR #67 の merge 後に進めると PR の相互更新が少ない。
- A・B のどちらを次に置くかは記録からは読み取れない。Workers を Rust 版に置き換える意思があるなら B (先に Workers 上の Vector の設計)、Rust SDK を外部に公開する意思があるなら A が先になる。
