基本的にはLTNから提供されるソースコードをそのまま展開していますが、GitHubの仕様などの都合により一部改変している箇所があります。ここでは、その一覧を提供します。

- `./.github/workflows/*`
  - GitHub Actionsを用いて管理をする都合で、独自のymlファイルを置いています。
  - オリジナルのファイルは `.github/workflows_orig` に移動してあります。
- `.github/dependabot.yml`
  - 当リポジトリにプルリクエストが来てしまうため、`.github/dependabot_orig.yml` に移動してあります。
- `.gitignore`
  - LTNからは提供されていませんが、実用上の理由から[Misskey本体の.gitignore](https://github.com/misskey-dev/misskey/commit/2e0f3936a88797e66a9be86de1b5f34d6b9b1c91)を置いています。