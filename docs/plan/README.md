# 開発計画 (phase 一覧)

ygo-search の開発 phase、現 phase、各 phase の完了条件、次 phase への残件を 1 か所にまとめる。
根拠は tm (TASK-1〜62)、merge 済み PR (#1〜#66) と release PR #67、`docs/changelog/`・`CHANGELOG.md`、`docs/dev/` の記録だけ。
記録から確定できない点は「不明」と書き、tm に起票する。作業履歴や経緯はここに書かない (tm の body へ)。

## 1. 現 phase

**Rust SDK 計画 (M0〜M5) は実装完了。現 phase は v1.6.0 のリリース手続き中で、次 phase は未定義。** (2026-12-20 時点)

- 根拠: TASK-5〜22 (M0-T1〜M5-T1) と後続の TASK-24・27・51・52・53・54 が done。v1.6.0 の release PR #67 (dev 向け) は open で、CI 必須チェック 14 件 pass が TASK-57 に記録されている。
- 残りは release PR #67 の独立レビューと dev への merge (TASK-57)、dev → main の PR (owner 操作)、tag・GitHub Release (TASK-58)。
- 次 phase の有無・内容は不明 (TASK-60)。

## 2. phase 一覧

| phase | 内容 | 状態 | 根拠 |
|---|---|---|---|
| CLI 初期 | TS 製 CLI (カード検索・FAQ 検索・seek・replace・extract・convert・bulk) | 完了 (v1.0.0・v1.3.0 で release) | `CHANGELOG.md`、PR #34・#38 |
| CLI 統合・Vector DB | CLI を `ygo-search` サブコマンドに統合、ライブラリ export、Vector 検索 (LanceDB + multilingual-e5-small) | 完了 (v1.4.0) | `changelog/v1.4.0.md`、PR #42〜#45 |
| Workers API | Cloudflare Workers の検索 API (Rust 実装・API 認証・APIキー管理・D1 分離) | v1.5.0 に含まれて release 済み。計画文書の Phase 0〜3 の完了有無は不明 | PR #47・#49・#52〜#54、`changelog/v1.5.0.md`、TASK-61 |
| Rust SDK 計画 M0〜M5 | TS SDK と同等の機能を持つ Rust SDK (workspace 2 crate・fs・format・vector・CI マトリクス・統合テスト・Workers 拡張) | 完了 (v1.5.0・v1.6.0 に分割して反映) | TASK-3〜22・24・27・51〜54、PR #56〜#65 |
| v1.6.0 リリース | changelog・version 更新・release PR・tag・GitHub Release | 進行中 (現 phase) | TASK-56 (done)、PR #67 (open)、TASK-57・58 |
| 次 phase | 不明 | 不明 | TASK-60 |

## 3. 各 phase の完了条件

条件は tm の goal と done 時の記録から読み取れるものだけを書く。phase 開始時に明文化された完了条件がない phase は「不明」とする。

### CLI 初期・CLI 統合・Vector DB

- 完了条件の明文化は不明。release (v1.0.0・v1.3.0・v1.4.0) の changelog 記載が完了の記録。

### Workers API

- 完了条件の明文化は不明。`docs/dev/cloudflare-workers-api-development-plan.md` は Phase 0〜3 を定義するが、実装状況表が初版 (2026-01-22) のまま止まっており、各 phase の完了有無が確定できない (TASK-61)。

### Rust SDK 計画 M0〜M5

- 各 milestone は tm の goal で定義されている (TASK-5〜22)。完了の証跡は次のとおり。
  - M0 (workspace 移行・contract 固定・仕様確定): TASK-5〜7、`dev/m0-t2-contract.md`・`dev/m0-t3-searchcards-filter-spec.md`。
  - M1 (型・フォーマット変換): TASK-8〜10。
  - M2 (fs・フィルタ・seek・フォーマット IO): TASK-11〜14、`dev/feature/m2-*`。
  - M3 (vector PoC・基盤・embedding・index 構築): TASK-15〜18、`dev/feature/m3-*`。
  - M4 (CI feature マトリクス・統合テスト・docs 整備): TASK-19〜21。TS/Rust の機能欠損の解消は `dev/sdk-feature-gap-investigation.md` §6 で確認できる。
  - M5 (Workers 現代化・Workers エンドポイント拡張): TASK-24・22・27。
- 機能欠損は解消済みで、残るのは形状差と Workers 上の Vector (範囲外) のみ (`sdk-feature-gap-investigation.md` §6「残件」)。

### v1.6.0 リリース

- release PR #67 の独立レビューで未解決指摘がなく、必須 CI 14 件が pass し、dev へ merge される (TASK-57)。
- dev → main の PR が merge され、tag と GitHub Release が作られる (TASK-58。dev → main は owner の操作)。
- 現況: release PR 作成まで完了。CI は pass (TASK-57)。レビューと merge は未実施。

### 全 phase 共通の完了ゲート

- phase ごとの完了ゲート (レビュー承認・検証基準の記録) を定めた文書は見当たらない。不明 (TASK-60 の phase 定義と合わせて確定する)。

## 4. 次 phase への残件

| 残件 | 状態 | ID・根拠 |
|---|---|---|
| v1.6.0 release PR #67 の独立レビューと dev への merge | 未着手 | TASK-57 |
| v1.6.0 の tag 付けと GitHub Release (v1.4.0・v1.5.0 の tag が無い件の判断を含む) | 未着手 (release 後) | TASK-58 |
| v1.6.0 リリース準備で残した要確認事項の裁定 (TASK-36〜38 の changelog 帰属・TASK-50 の version) | 要 owner 裁定 | TASK-59 |
| 次 phase の定義 | 不明 | TASK-60 |
| Workers API 開発計画の Phase 0〜3 の実装状況確認と文書同期 | 不明 | TASK-61 |
| ルート `CHANGELOG.md` (v1.3.0 止まり) と `docs/changelog/` の二重管理の整理 | 要 owner 裁定 | TASK-62 |
| workers `wrangler.toml` の `compatibility_date` 更新 | 次回デプロイ時に検討 | TASK-48 |
| `BRANCH_PROTECTION.md` の gh api パス・`CONTRIBUTING.md` の Node 18 記載の修正 | 未着手 (low) | TASK-55 |
| Workers 上の Vector (Vectorize / Workers AI) | 範囲外 (欠損に数えない) | `sdk-feature-gap-investigation.md` §6。ID なし |

## 5. 更新方針

- phase の状態・完了条件・残件が変わったら、同じ PR でこの文書を更新する (`docs/README.md` 索引の更新方針に従う)。
- 記録から確定できない点は推測で埋めず「不明」と書いて tm に起票する。
