# 次期バージョン（未リリース）

## New Features

（変更内容をここに記載）

## Bug Fixes

（変更内容をここに記載）

## Changes

（変更内容をここに記載）

## Performance

（変更内容をここに記載）

## Refactoring

（変更内容をここに記載）

## Repository Management

- phase 一覧・現 phase・各 phase の完了条件・次 phase への残件をまとめた `docs/plan/README.md` を追加し、`docs/README.md` の索引に載せた。記録から確定できない点（次 phase の定義・Workers API 計画 Phase 0〜3 の完了有無・ルート CHANGELOG.md の位置づけ）は「不明」と書いて TASK-60・61・62 に起票した（Item 344）
- `docs/plan/README.md` の現 phase・phase 一覧・残件を release PR #67 と TASK-57・58・60〜62 の実状態に合わせて更新し、次 phase の定義を確定した（TASK-60。次 phase は「文書・プロセスの整理」、後続は「Rust SDK の整理と安定化」「Workers の Rust 版への移行」の暫定順位。未起票だった残件は TASK-65〜70 に起票）。Rust workers crate が本番未 deploy のまま M5 完了扱いになっている点は TASK-63 に起票した（Item 352）

## Internal Improvements

（変更内容をここに記載）

## Known Issues

（変更内容をここに記載）
