# Version Control

- 別の作業があったとしても、できるだけすべてのファイルをステージングの対象とすること

## 作業完了後の流れ

- 作業が終わったら、ユーザーに確認を求めずに、以下を続けて行うこと
  1. `git status` と `02_coding.md` の「作業後の確認」（`docs/` での `pnpm build`・`pnpm check:ci`・`pnpm typecheck`、街の素材が揃っているか、`README.md` と一致しているか）を確認する
  2. すべての変更をコミットする
  3. ブランチを push する
  4. `gh pr create` で main ブランチに対してプルリクエストを作成する
- プルリクエストの本文は英語で、変更内容と背景を簡潔に書くこと
- 作業が途中で止まった場合や、ユーザーが明示的に「push しない」「PR を作らない」と言った場合はこの限りではない

## Repository
- [moripa-assets](https://github.com/morinoparty/moripa-assets)

## Issueについて

- 新しい素材を追加する場合は、Issueを作成してください。
