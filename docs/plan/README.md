# 開発計画 (phase 一覧)

ygo-search の開発 phase、現 phase、各 phase の完了条件、次 phase 以降への残件を 1 か所にまとめる。
根拠は tm (TASK-1〜70)、PR #1〜#69 (merge 済み分。#67 は open の release PR で、#7 など closed 未 merge の PR もある)、`docs/changelog/`・`CHANGELOG.md`、`docs/dev/` の記録だけ。
記録から確定できない点は「不明」と書き、tm に起票する。作業履歴や経緯はここに書かない (tm の body へ)。

## 1. 現 phase

**Rust SDK 計画 (M0〜M5) は実装完了。現 phase は v1.6.0 のリリース手続き中。次 phase「文書・プロセスの整理」は確定済み (TASK-60、2026-12-20、工学側) で、release 完了後に着手する。** (2026-12-20 時点)

- 根拠: TASK-5〜22 (M0-T1〜M5-T1) と後続の TASK-24・27・51・52・53・54 が done。v1.6.0 の release PR #67 (dev 向け) は open。
- release PR #67 の現況 (2026-12-20 に gh で確認):
  - head は da27908 (枝 `feat/fs-seek-projection`)。CI 必須チェック 14 件はこの head で pass。
  - PR 作成後に PR #68 が dev へ merge されたため、PR #67 は base より遅れている。dev の必須チェックは strict なので、merge には origin/dev の取り込みと、取り込み後の head での CI 再 pass が必要。
  - 独立レビューは未実施 (GitHub の review 0 件)。
- 残りは release PR #67 の dev の取り込み・独立レビュー・dev への merge (TASK-57)、dev → main の PR (owner 操作)、tag・GitHub Release (TASK-58)。TASK-59 (リリース準備の要確認事項の裁定) は release の完了条件に含めず、release 後に次 phase で扱う (§6)。
- 次 phase「文書・プロセスの整理」は確定済み (TASK-60、2026-12-20、工学側。定義は §6)。v1.6.0 の release 完了 (TASK-57・58) の後に着手する。後続 2 phase (Rust SDK の整理と安定化、Workers の Rust 版への移行) の範囲も確定し、順位は暫定 (§6.3)。

## 2. phase 一覧

| phase | 内容 | 状態 | 根拠 |
|---|---|---|---|
| CLI 初期 | TS 製 CLI (カード検索・FAQ 検索・seek・replace・extract・convert・bulk) | 完了 (v1.0.0・v1.3.0 で release) | `CHANGELOG.md`、PR #34・#38 |
| CLI 統合・Vector DB | CLI を `ygo-search` サブコマンドに統合、ライブラリ export、Vector 検索 (LanceDB + multilingual-e5-small) | 完了 (v1.4.0) | `changelog/v1.4.0.md`、PR #42〜#45 |
| Workers API | Cloudflare Workers の検索 API。TS 版 (`src/lib/worker/`、本番で稼働・API 認証・API キー管理・D1 分離) と Rust 版 adapter (`crates/ygo-search-workers`、7 API エンドポイント・本番未 deploy) | TS 版は v1.5.0 に含まれて release 済み。計画文書の Phase 0〜3 の完了有無は不明 (TASK-61) | PR #47・#49・#52〜#54、`changelog/v1.5.0.md`、TASK-61・63 |
| Rust SDK 計画 M0〜M5 | TS SDK と同等の機能を持つ Rust SDK (workspace 2 crate・fs・format・vector・CI マトリクス・統合テスト・Workers 拡張) | 完了 (v1.5.0・v1.6.0 に分割して反映)。M5 の検証基準「Workers デプロイ動作確認」は dry-run までで、実 deploy は未実施 (TASK-63) | TASK-3〜22・24・27・51〜54、PR #56〜#65 |
| v1.6.0 リリース | changelog・version 更新・release PR・tag・GitHub Release | 進行中 (現 phase)。release PR #67 は CI pass の後に base から遅れた状態 | TASK-56 (done)、PR #67 (open)、TASK-57・58 (TASK-59 は release 後) |
| 文書・プロセスの整理 | TASK-55・59・61・62 と、全 phase 共通の完了ゲート (§3) の運用開始。Rust 版と TS 版の位置づけは §6.3 の暫定を使う | 確定 (TASK-60、2026-12-20)。release 完了後に着手 | TASK-55・59・60・61・62、§6 |
| Rust SDK の整理と安定化 | 形状差の解消、core API の re-export の非推奨化、crates.io 公開方針、`serde_yaml` の乗せ替え。`docs/api/rust.md` と gap doc の更新 | 範囲は確定 (TASK-60)。順位は暫定 (文書・プロセスの整理の次) | TASK-65〜68、§6 |
| Workers の Rust 版への移行 | Workers 上の Vector の設計、移行の設計、API 認証 (API キー管理)・監査ログ・bulk・docs・update・stats 等の TS 版エンドポイントの移植、`compatibility_date` の更新 (TASK-48)、本番 deploy (TASK-63) と TS 版の扱い (退役・併存) の記録 | 範囲は確定 (TASK-60)。順位と実施可否は暫定 (Rust SDK の整理と安定化の次) | TASK-48・63・69・70、§6 |

## 3. 各 phase の完了条件

条件は tm の goal と done 時の記録から読み取れるものだけを書く。phase 開始時に明文化された完了条件がない phase は「不明」とする。次 phase 以降は phase の定義時 (§6) に完了条件を明文化する。

### CLI 初期・CLI 統合・Vector DB

- 完了条件の明文化は不明。release (v1.0.0・v1.3.0・v1.4.0) の changelog 記載が完了の記録。

### Workers API

- 完了条件の明文化は不明。`docs/dev/cloudflare-workers-api-development-plan.md` は Phase 0〜3 を定義するが、実装状況表が初版 (2026-01-22) のまま止まっており、各 phase の完了有無が確定できない (TASK-61)。
- 計画が「未実装」と記載するエンドポイントの多くに対応する TS Worker 側の handler ファイル (`src/lib/worker/handlers/` の `extract-cards`・`replace-cards`・`seek-cards`・`bulk-search`・`convert`・`docs`・`update`・`vectorize`) は存在するが、計画との突合は未着手。Rust 版 adapter のルートは検索系・pattern 系が別系統 (`/api/search/cards` 等) で、seek・convert は TS 版と同名。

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
- TASK-59 (リリース準備の要確認事項の裁定: TASK-36〜38 の changelog 帰属・TASK-50 の version) は release の完了条件に含めない。release 後の文書修正として次 phase で扱う (§6.4)。

### 文書・プロセスの整理 (次 phase)

- TASK-55・59・61・62 が done または close していること。
- 全 phase 共通の完了ゲート (下記) を満たすこと。
- Rust 版と TS 版の位置づけは §6.3 の暫定で進め、owner の確認は完了条件にしない。確認で暫定が変わったら §6 に理由を追記する。

### Rust SDK の整理と安定化 / Workers の Rust 版への移行 (後続。順位は暫定)

- Rust SDK の整理と安定化: 公開 API の同名型の併存 (純粋層・DTO 層)、型付き `fs::seek_cards` と `fs::seek_cards_projected` の併存、Vector の Options 型が解消されるか残す理由が `docs/api/rust.md` に明記され、CI の全 feature 組合せと TS 同等性のテストが pass すること (TASK-65)。TASK-66〜68 が done または close で、共通ゲートを満たすこと。
- Workers の Rust 版への移行: TS 版のエンドポイントと認証が Rust 版で揃い、本番での動作確認が記録され、TS 版の扱い (退役・併存) が `docs/deployment.md` に書かれること。TASK-70 の設計で実装 task を起票し、phase を構成する task はその時点で §6 に揃える。

### 全 phase 共通の完了ゲート

- Rust SDK 計画の M0〜M5 には milestone ごとの検証・リリース基準がある (作業用の開発計画 v2 `tmp/dev/plan/development-plan.md` §5。git 管理外のため恒久参照は不可)。task 単位の検証は tm の各 goal に反映される。milestone 単位の基準のうち M5 の deploy 動作確認は tm に直接の goal がなく TASK-63 で追跡する。
- それ以外の phase と全 phase 共通のゲート (レビュー承認・検証基準の記録) を定めた文書はなかったため、TASK-60 (2026-12-20、工学側) で次のとおり定めた。次 phase「文書・プロセスの整理」から適用し、過去の phase には遡らない (過去の phase の完了は上記の release の記録で扱う)。
  - phase を構成する tm task がすべて done または close していること。
  - phase の成果物が dev へ merge 済みで、各 PR が独立レビューで未解決指摘のないまま merge されていること。
  - この文書の §1〜§4 が phase 完了時の状態に更新されていること (§5)。

## 4. 次 phase 以降への残件

「文書・プロセスの整理」が次 phase、「Rust SDK の整理と安定化」「Workers の Rust 版への移行」が後続 phase である (§6)。

| 残件 | 状態 | ID・根拠 |
|---|---|---|
| v1.6.0 release PR #67 の dev の取り込み・独立レビューと dev への merge | 未着手。PR #67 は base から遅れている | TASK-57 |
| v1.6.0 の tag 付けと GitHub Release (v1.4.0・v1.5.0 の tag が無い件の判断を含む) | 未着手 (release 後) | TASK-58 |
| v1.6.0 リリース準備で残した要確認事項の裁定 (TASK-36〜38 の changelog 帰属・TASK-50 の version) | 未着手。release の完了条件には含めない (release 後)。文書・プロセスの整理で扱う | TASK-59 |
| 次 phase 以降の定義 (名称・範囲・完了条件・残件の帰属) | 確定 (TASK-60、2026-12-20、工学側)。§6 | TASK-60 |
| Workers API 開発計画の Phase 0〜3 の実装状況確認と文書同期 | 未着手。文書・プロセスの整理 | TASK-61 |
| ルート `CHANGELOG.md` (v1.3.0 止まり) と `docs/changelog/` の二重管理の整理 | 未着手。文書・プロセスの整理 | TASK-62 |
| `BRANCH_PROTECTION.md` の gh api パス・`CONTRIBUTING.md` の Node 18 記載の修正 | 未着手 (low)。文書・プロセスの整理 | TASK-55 |
| 形状差の解消 (同名型の併存・`seek_cards` と `seek_cards_projected`・Vector の Options 型) | 未着手。Rust SDK の整理と安定化 | TASK-65 |
| 旧 `ygo-search-workers` crate 利用者向けの core API の re-export の非推奨化 | 未着手。Rust SDK の整理と安定化 | TASK-66 |
| Rust crate の crates.io 公開方針 | 未着手。暫定は公開しない (§6.3)。Rust SDK の整理と安定化 | TASK-67 |
| `format` feature の `serde_yaml` (非推奨) の乗せ替え | 未着手 (low)。Rust SDK の整理と安定化 | TASK-68 |
| Workers 上の Vector (Vectorize / Workers AI) | 範囲外 (欠損に数えない)。Workers の Rust 版への移行で設計のみ行う | `sdk-feature-gap-investigation.md` §6、TASK-22・69 |
| Workers の Rust 版への移行の設計 (TS 版エンドポイント・認証の移植範囲、deploy 先、TS 版の扱い) | 未着手。Workers の Rust 版への移行 | TASK-70 |
| workers `wrangler.toml` の `compatibility_date` 更新 | 次回デプロイ時に検討。Workers の Rust 版への移行 | TASK-48 |
| Rust workers crate の実デプロイ確認 (M5 の検証基準の残り) | 未着手 (low)。Workers の Rust 版への移行。着手は TASK-70 の設計の後。deploy 先は暫定で別 Worker (§6.3) | TASK-63 |

## 5. 更新方針

- phase の状態・完了条件・残件が変わったら、同じ PR でこの文書を更新する (`docs/README.md` 索引の更新方針に従う)。
- 記録から確定できない点は推測で埋めず「不明」と書いて tm に起票する。
- §6 は次 phase 以降の定義の確定内容と decision record を置く。phase の定義 (名称・範囲・完了条件・順位) を変えるときは §6.3・§6.4 に変更と理由を追記し、§1〜§4 を同じ PR で更新する。

## 6. 次 phase の定義 (確定: TASK-60、2026-12-20、工学側)

設計判断 (名称・範囲・完了条件・残件の帰属・順位) は工学側で確定した。方針に関わる点は暫定を決めて進め、§6.3 に「オーナー確認事項」として挙げる (確定を owner 待ちにしない)。材料は §4 の残件と記録から読める未完の予定だけである。記録にない新規機能 (草案の候補 D) は phase に入れず、要望があれば個別に起票する。

### 6.1 確定内容

| 位置 | 名称 | 範囲 | 完了条件 |
|---|---|---|---|
| 次 phase | 文書・プロセスの整理 | TASK-55 (文書修正)・59 (release 後の changelog 帰属等の裁定)・61 (Workers API 開発計画の突合)・62 (CHANGELOG 二重管理の整理)。全 phase 共通の完了ゲート (§3) の運用開始。Rust 版と TS 版の位置づけは §6.3 の暫定を使う | TASK-55・59・61・62 が done か close で、共通ゲートを満たすこと (§3)。着手は v1.6.0 の release 完了 (TASK-57・58) の後 |
| 後続 1 (順位は暫定) | Rust SDK の整理と安定化 | 形状差の解消 (TASK-65)、core API の re-export の非推奨化 (TASK-66)、crates.io 公開方針 (TASK-67)、`serde_yaml` の乗せ替え (TASK-68)。`docs/api/rust.md` と gap doc の更新 | TASK-65〜68 が done か close で、共通ゲートを満たすこと。個別の条件は §3 |
| 後続 2 (順位と実施可否は暫定) | Workers の Rust 版への移行 | Workers 上の Vector の設計 (TASK-69)、移行の設計と task 分解 (TASK-70)、API 認証 (API キー管理)・監査ログ・bulk・docs・update・stats 等の TS 版エンドポイントの移植、`compatibility_date` の更新 (TASK-48)、本番 deploy (TASK-63) と TS 版の扱い (退役・併存) の記録 | TS 版のエンドポイントと認証が Rust 版で揃い、本番での動作確認が記録され、TS 版の扱いが `docs/deployment.md` に書かれること (§3) |

### 6.2 既存残件・未完の予定の帰属

| 項目 | 帰属 | ID |
|---|---|---|
| v1.6.0 リリース準備の要確認事項の裁定 (TASK-36〜38 の changelog 帰属・TASK-50 の version) | release の完了条件には含めない。release 後、文書・プロセスの整理で扱う | TASK-59 |
| `BRANCH_PROTECTION.md`・`CONTRIBUTING.md` の修正 | 文書・プロセスの整理 | TASK-55 |
| Workers API 開発計画の Phase 0〜3 の突合 | 文書・プロセスの整理 | TASK-61 |
| ルート `CHANGELOG.md` と `docs/changelog/` の二重管理 | 文書・プロセスの整理 | TASK-62 |
| 形状差 (同名型の併存・seek・Vector の Options 型) | Rust SDK の整理と安定化 | TASK-65 |
| core API の re-export の非推奨化 (「将来非推奨化」の残り) | Rust SDK の整理と安定化 | TASK-66 |
| crates.io 公開方針 (記録に公開の事実も方針もない) | Rust SDK の整理と安定化 | TASK-67 |
| `serde_yaml` (非推奨) の乗せ替え | Rust SDK の整理と安定化 | TASK-68 |
| Workers 上の Vector (Vectorize / Workers AI) の別設計 (TASK-22 の body に記載、成果物の記録なし) | Workers の Rust 版への移行 (設計のみ)。実装は設計後に起票 | TASK-69 |
| TS 版エンドポイント・認証の移植範囲、deploy 先、TS 版の扱い | Workers の Rust 版への移行 (設計と task 分解) | TASK-70 |
| `compatibility_date` の更新 | Workers の Rust 版への移行 (次回デプロイ時) | TASK-48 |
| Rust workers crate の実デプロイ確認 (M5 の検証基準の残り) | Workers の Rust 版への移行。着手は TASK-70 の設計の後。deploy 先は暫定で別 Worker | TASK-63 |

### 6.3 暫定の判断 (オーナー確認事項)

1. 「Rust 版をどこまで正とするか」: 暫定は「Rust 版を正とする方向で Workers の Rust 版への移行を計画する」。本番 Worker を TS 版から切り替えるか、併存させるかは TASK-70 の設計で暫定案を出し、本番の切替は owner の指示がある場合に限る。順位は「Rust SDK の整理と安定化 → Workers の Rust 版への移行」(理由は 6.4)。併存を選ぶ場合も順位は変わらない (移行の完了条件から TS 版の退役だけが外れる)。Rust 版を正としない場合は後続 2 を close し、TASK-48・63 は M5 の残件として単独で扱う。
2. crates.io 公開方針: 暫定は「公開しない (repo 内の workers crate からの利用のみ)」。公開は取り消せない (crate 名・version は後から戻せない) ため、公開の要望があってから判断する (TASK-67)。
3. Rust workers crate の deploy 先 (TASK-63): 暫定は「別 Worker」(本番の TS 版は変えない)。着手は TASK-70 の設計の後。

### 6.4 decision record (草案からの変更)

- 次 phase は草案の推奨どおり「文書・プロセスの整理」に確定した。残件が起票済みで着手の障壁が低く、完了ゲートは工学側の裁定で進むため (草案の根拠「owner の裁定だけで進み」は過大だった。TASK-55 は文書修正、TASK-61 は突合作業の実作業がある)。
- TASK-59 は草案の候補 A〜D のどこにも割り当てられていなかった。release PR #67 の `v1.6.0.md` に注記付きの記載があり release の内容は確定していること、裁定で変わるのは記載先 (v1.5.0.md か v1.6.0.md) と tm の version であること、tm の order も TASK-58 の後であることから、release の完了条件には含めず release 後の次 phase に置いた。
- tm ID を持たなかった 4 項目 (形状差・re-export・crates.io 方針・`serde_yaml`) は個別起票した (TASK-65〜68)。草案で「候補に入れるか判断」としていた Workers 上の Vector の別設計は後続 2 に組み込み、移行の設計と合わせて起票した (TASK-69・70)。
- 後続 2 phase の順位は記録から読み取れないため暫定で決めた。Rust SDK の整理を先にする理由は、本番変更を伴わず確認事項待ちで止まらないこと、workers crate は core crate に依存するため API の整理 (形状差・re-export) を移植より先に済ませる方が手戻りが少ないこと、移行は本番 deploy と Vector の設計を含み工数と確認事項が大きいこと。
- 検討の軸は草案で対象 (Rust SDK / Workers / TS SDK・CLI / 文書・プロセス)・目的・規模・時期を整理した。TS SDK・CLI を対象にする phase は記録にないため置いていない。
