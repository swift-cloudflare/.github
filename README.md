# Swift Cloudflare の共通設定

[Swift Cloudflare](https://github.com/swift-cloudflare) のリポジトリで共有する規則とテンプレートを置く。

- [AGENTS.md](AGENTS.md): 開発の規則の正本
- [CONTRIBUTING.md](CONTRIBUTING.md): 変更を提案する手順
- [SECURITY.md](SECURITY.md): 脆弱性の報告のしかた
- [.github](.github): issue と PR のテンプレート、CI
- [profile/README.md](profile/README.md): 組織のプロフィール

このリポジトリは公開なので、テンプレート、`CONTRIBUTING.md`、`SECURITY.md` はほかのリポジトリにも引き継がれる。引き継がれないものは [AGENTS.md](AGENTS.md#各リポジトリに置くもの) にある。

CI は actionlint と zizmor でワークフローを調べる。この 2 つのバージョンは Dependabot が上げないので、手で上げる。
