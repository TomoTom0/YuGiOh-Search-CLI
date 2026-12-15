# Branch Protection Rules

このリポジトリでは、コード品質を保つために以下のブランチ保護ルールを設定しています。

## 保護対象ブランチ

### `main` ブランチ
- ✅ **直接push禁止**
- ✅ **PRからのみマージ可能**
- ✅ **PRは`dev`ブランチからのみ許可**（`Validate PR source branch` が必須）
- ✅ **必須ステータスチェック15件の成功とベースブランチ最新化（`strict: true`）が必須**
  - `test.yml`: `lint`、`unit-tests (20.x)`、`unit-tests (22.x)`（旧 `unit-tests (18.x)` は廃止）
  - `rust-ci.yml`: `check+test (*)` 6件、`wasm32 build (success)`、`wasm32 compile-fail (*)` 4件
  - `pr-validation.yml`: `Validate PR source branch`
- ✅ **レビューコメントの解消が必須**（`required_conversation_resolution: true`）
- ❌ **Approve（承認）は不要**（`required_approving_review_count: 0`）
- ✅ **管理者にもルール適用**（`enforce_admins: true`）
- ✅ **Force push禁止**（`allow_force_pushes: false`）
- ✅ **ブランチ削除禁止**（`allow_deletions: false`）

### `dev` ブランチ
- ✅ **直接push禁止**
- ✅ **PRからのみマージ可能**
- ✅ **featureブランチ等からのPRを受け付け**
- ✅ **必須ステータスチェック14件の成功とベースブランチ最新化（`strict: true`）が必須**
  - `test.yml`: `lint`、`unit-tests (20.x)`、`unit-tests (22.x)`
  - `rust-ci.yml`: `check+test (*)` 6件、`wasm32 build (success)`、`wasm32 compile-fail (*)` 4件
- ✅ **レビューコメントの解消が必須**（`required_conversation_resolution: true`）
- ❌ **Approve（承認）は不要**（`required_approving_review_count: 0`）
- ✅ **管理者にもルール適用**（`enforce_admins: true`）
- ✅ **Force push禁止**（`allow_force_pushes: false`）
- ✅ **ブランチ削除禁止**（`allow_deletions: false`）

## ワークフロー

```
feature/* → dev → main
```

### 開発フロー

1. **機能開発**: `feature/*` 等の作業ブランチで開発
2. **dev へPR**: 作業ブランチ → `dev`
   - `dev` の必須ステータスチェック14件がすべて通ること
   - レビュー指摘をすべて解消すること
3. **main へPR**: `dev` → `main`
   - `dev` ブランチからのみ可能（`Validate PR source branch`）
   - `main` の必須ステータスチェック15件がすべて通ること
   - レビュー指摘をすべて解消すること

## GitHub Actions

### Node / TypeScript テスト (`.github/workflows/test.yml`)
- `lint`: `pnpm install --frozen-lockfile` と `pnpm run build`（Node.js 20.x）
- `unit-tests (20.x)` / `unit-tests (22.x)`: `pnpm install --frozen-lockfile`、`pnpm run build`、`pnpm test:unit`（Node.js 20.x / 22.x マトリクス。旧 `unit-tests (18.x)` は廃止）

### Rust SDK CI (`.github/workflows/rust-ci.yml`)
- `check+test (default)` / `check+test (fs)` / `check+test (format)` / `check+test (fs+format)` / `check+test (vector-search)` / `check+test (vector)`: native 環境での feature マトリクス別 `cargo check` + `cargo test`
- `wasm32 build (success)`: `ygo-search`（`--no-default-features`）および `ygo-search-workers` の `wasm32-unknown-unknown` ビルド検証
- `wasm32 compile-fail (fs)` / `wasm32 compile-fail (format)` / `wasm32 compile-fail (vector-search)` / `wasm32 compile-fail (vector-index)`: native 専用 feature が `wasm32-unknown-unknown` で拒否されることの検証

### PR検証 (`.github/workflows/pr-validation.yml`)
- `Validate PR source branch`: `main` への PR が `dev` ブランチからのみであることを検証（他のブランチからの PR は失敗、`main` 向け PR のみ必須）

## ルール詳細

### required_status_checks

PRをマージする前に最新のベースブランチとの統合（`strict: true`）および以下の必須チェックすべての成功が必要です。

#### `dev` ブランチ（14件）
```json
{
  "strict": true,
  "contexts": [
    "lint",
    "unit-tests (20.x)",
    "unit-tests (22.x)",
    "check+test (default)",
    "check+test (fs)",
    "check+test (format)",
    "check+test (fs+format)",
    "check+test (vector-search)",
    "check+test (vector)",
    "wasm32 build (success)",
    "wasm32 compile-fail (fs)",
    "wasm32 compile-fail (format)",
    "wasm32 compile-fail (vector-search)",
    "wasm32 compile-fail (vector-index)"
  ]
}
```

#### `main` ブランチ（15件）
```json
{
  "strict": true,
  "contexts": [
    "lint",
    "unit-tests (20.x)",
    "unit-tests (22.x)",
    "Validate PR source branch",
    "check+test (default)",
    "check+test (fs)",
    "check+test (format)",
    "check+test (fs+format)",
    "check+test (vector-search)",
    "check+test (vector)",
    "wasm32 build (success)",
    "wasm32 compile-fail (fs)",
    "wasm32 compile-fail (format)",
    "wasm32 compile-fail (vector-search)",
    "wasm32 compile-fail (vector-index)"
  ]
}
```

### required_pull_request_reviews（`dev` / `main` 共通）
```json
{
  "required_approving_review_count": 0,
  "dismiss_stale_reviews": false,
  "require_code_owner_reviews": false,
  "require_last_push_approval": false
}
```
- レビュー承認は不要
- ただし、レビューコメントの解消は必須

### その他の保護設定（`dev` / `main` 共通）
| 設定項目 | 値 | 説明 |
|---|---|---|
| `enforce_admins` | `true` | 管理者も含めてすべてのユーザーにルールを適用 |
| `restrictions` | `null` | 特定のユーザーやチームに限定した push 許可は設定しない |
| `required_linear_history` | `false` | 線形履歴は強制しない（通常のマージコミットも許可） |
| `allow_force_pushes` | `false` | Force push を禁止 |
| `allow_deletions` | `false` | ブランチ削除を禁止 |
| `block_creations` | `false` | ブランチ作成ブロックは無効 |
| `required_conversation_resolution` | `true` | すべてのレビューコメントスレッドの解決が必須 |
| `lock_branch` | `false` | ブランチは読み取り専用ロックしない |
| `allow_fork_syncing` | `false` | fork 同期の特別許可は無効 |
| `required_signatures` | `false` | コミット署名は必須にしない |

## 設定確認

```bash
# main ブランチの保護設定を確認
gh api branches/main/protection

# dev ブランチの保護設定を確認
gh api branches/dev/protection
```

## トラブルシューティング

### "Required status check ... is expected"
→ 対象チェックに対応するワークフロー（`.github/workflows/test.yml`、`.github/workflows/rust-ci.yml`、または `main` 向け PR の場合は `.github/workflows/pr-validation.yml`）が実行され成功していることを確認

### "All conversations must be resolved"
→ PRのすべてのレビューコメントに返信し、解決済みにする

### "Pull request must be from dev branch"
→ `main` への PR は `dev` ブランチからのみ可能です（`Validate PR source branch`）
