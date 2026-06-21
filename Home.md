このリポジトリ作成時～[2026.5.4-ltn.28490](https://github.com/friuli-jokyo/misskey-ltn-mirror/commit/aaa89e968e2fdb9dde0face8cc59b11b05a66f0d)まで、GitHub Actionsの記載ミスにより、新規ファイルがコミットされていない不具合がありました。そのため、[2026.6.0-ltn.28575](https://github.com/friuli-jokyo/misskey-ltn-mirror/commit/00d23e40455edf9fb348535e087834f71feb412d)のコミットで一気に追加しています。そのため、このコミット以前の差分には新規ファイルが含まれていません。

基本的にはLTNから提供されるソースコードをそのまま展開していますが、GitHubの仕様などの都合により一部改変している箇所があります。ここでは、その一覧を提供します。(LTNのソース変更により、これらの記述は正確ではない可能性があります。)

- `./.github/workflows/*`
  - GitHub Actionsを用いて管理をする都合で、独自のymlファイルを置いています。
  - オリジナルのファイルは `.github/workflows_orig` に移動してあります。
- `.github/dependabot.yml`
  - 当リポジトリにプルリクエストが来てしまうため、`.github/dependabot_orig.yml` に移動してあります。
- `.gitignore`
  - LTNからは提供されていませんが、実用上の理由から[Misskey本体の.gitignore](https://github.com/misskey-dev/misskey/commit/2e0f3936a88797e66a9be86de1b5f34d6b9b1c91)を置いています。