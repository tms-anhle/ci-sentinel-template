<h1 align="center">CI Sentinel</h1>

<p align="center">
  <a href="README.md">Tiếng Việt</a> | <a href="README.ja.md">日本語</a>
</p>

[OSV-Scanner](https://github.com/google/osv-scanner) を使い、利用中のライブラリの**セキュリティ**（脆弱性）と**ライセンス**を検査する、1 ファイル完結の CI テンプレートです。ファイルを 1 つコピーするだけで動作します。

| プラットフォーム | コピーするファイル | 配置先 |
| --- | --- | --- |
| GitHub Actions | `.github/workflows/ci-sentinel.yml` | `.github/workflows/ci-sentinel.yml` |
| CircleCI | `.circleci/config.yml` | `.circleci/config.yml` |
| AWS CodeBuild | `codebuild/buildspec.yml` | `buildspec.yml`（リポジトリのルート） |

## 3 つのジョブ

| ジョブ | 内容 | 失敗する条件 |
| --- | --- | --- |
| `security` | OSV データベースを使い、依存ライブラリの既知の脆弱性を検査 | 脆弱性が見つかった場合 |
| `license` | 依存ライブラリのライセンスを SPDX 許可リストと照合 | 許可リスト外のライセンスがある場合 |
| `composer-audit` | PHP のみ：`composer audit` で Packagist のアドバイザリを検査。`composer.lock` がないリポジトリではスキップ | アドバイザリが見つかった場合 |

`license` ジョブはレポートやアーティファクトを作成しません。エラーがあれば通知し、その場で停止します。このジョブはライセンスが原因の場合のみ失敗し、脆弱性は `security` ジョブが報告します。

## PHP（Composer）

osv-scanner には `composer.lock` に関して 2 つの制約があり、テンプレートでは次のように対応しています。

- **ライセンス：** osv-scanner は Packagist のライセンス情報を持たず、PHP パッケージはすべて `UNKNOWN` になります。`license` ジョブは `composer.lock`（git 管理下のすべての `composer.lock`、サブディレクトリを含む）からライセンスを直接読み取ります。複数ライセンス（`BSD-3-Clause OR GPL-3.0-only`）のパッケージは、いずれか 1 つが許可リストにあれば合格です。
- **脆弱性：** OSV データベースには FriendsOfPHP のアドバイザリ（`PKSA-...`）が含まれないため、`security` ジョブは PHP の脆弱性の一部を見逃します。`composer-audit` ジョブがこれを補います。このジョブは PR の差分ではなく `composer.lock` 全体を検査するため、未対応の既存アドバイザリでも失敗します。該当パッケージを更新してください。

許可リスト外のライセンスでも承認済みの PHP パッケージは、`LICENSE_EXCEPTIONS` に `vendor/package:SPDX-id` 形式で指定します（例：`ezyang/htmlpurifier:LGPL-2.1-or-later`）。例外はそのライセンスに対してのみ有効です。他のエコシステムは `osv-scanner.toml` の `[[PackageOverrides]]` を使います。

## 使い方

### GitHub Actions

1. `.github/workflows/ci-sentinel.yml` をリポジトリにコピーします。
2. `env` の `ALLOWED_LICENSES`（PHP の場合は `LICENSE_EXCEPTIONS` も）を自社ポリシーに合わせて編集します。
3. コミットして PR を作成します。ワークフローは `pull_request` で、すべてのブランチを対象に実行されます。

`security` ジョブは公式の再利用可能ワークフロー `google/osv-scanner-action` を使い、**PR で新たに追加された脆弱性のみ**を報告します（差分スキャン）。既定では `upload-sarif: false` なので、GitHub Advanced Security のない private リポジトリでも動作します。Code scanning が使える場合は `true` に変更すると、結果が Security > Code scanning に表示されます。

### CircleCI

1. `.circleci/config.yml` をリポジトリにコピーします。
2. パラメータ `allowed_licenses`（PHP の場合は `license_exceptions` も）を自社ポリシーに合わせて編集します。
3. push します。ワークフロー `ci-sentinel` がすべてのブランチで実行されます。

CircleCI には PR 専用のトリガーがなく、差分スキャンもありません。`security` ジョブは既存の脆弱性を**すべて**報告します。未対応の古い脆弱性があると全ブランチが失敗するため、リポジトリのルートに `osv-scanner.toml` を置いて除外してください（osv-scanner が自動で読み込みます）。

`composer-audit` ジョブは `cimg/php:8.4` イメージで実行されます。PHP を使わないリポジトリでは、イメージの取得を避けるため `workflows` からこのジョブを削除できます。

### AWS CodeBuild

1. `codebuild/buildspec.yml` を `buildspec.yml` という名前でリポジトリのルートにコピーします。既に別用途の buildspec がある場合は別のパス（例：`ci/ci-sentinel.yml`）に置き、CodeBuild プロジェクトの「Buildspec name」に指定してください。
2. `env.variables` の `ALLOWED_LICENSES`（PHP の場合は `LICENSE_EXCEPTIONS` も）を自社ポリシーに合わせて編集します。
3. リポジトリを参照する CodeBuild プロジェクトを作成します。イメージは `bash`、`curl`、`jq` を含む Linux x86_64 イメージ（例：`aws/codebuild/standard:7.0`）を使います。PR ごとに実行するには、webhook でイベント `PULL_REQUEST_CREATED`、`PULL_REQUEST_UPDATED`、`PULL_REQUEST_REOPENED` を有効にします（GitHub、Bitbucket、GitLab）。結果を PR に表示するには「Report build status」も有効にします。

CircleCI と同様に、CodeBuild は差分スキャンを行わず、3 つの検査はいずれもリポジトリ全体が対象です。3 つの検査は 1 つのビルドにまとめられており、どれかが失敗しても後続の検査は止まりません。最後にビルドが失敗し、失敗した検査名を表示します。`composer-audit` にはイメージ上の PHP が必要です（`standard` イメージには含まれています）。`composer` がない場合は buildspec が自動でインストールします。

## 設定

| 項目 | GitHub Actions | CircleCI | AWS CodeBuild |
| --- | --- | --- | --- |
| ライセンス許可リスト（SPDX、カンマ区切り） | `env.ALLOWED_LICENSES` | パラメータ `allowed_licenses` | `env.variables.ALLOWED_LICENSES` |
| PHP パッケージのライセンス例外（`vendor/package:SPDX-id`、カンマ区切り） | `env.LICENSE_EXCEPTIONS` | パラメータ `license_exceptions` | `env.variables.LICENSE_EXCEPTIONS` |
| osv-scanner のバージョン | `env.OSV_SCANNER_VERSION` **および** `security` ジョブの `uses:` 内 `@v2.7.1` | パラメータ `osv_scanner_version` | `env.variables.OSV_SCANNER_VERSION` |

既定の許可リストは `MIT,Apache-2.0` のみです。BSD や ISC などを使う依存ライブラリは違反として報告されるため、ポリシーが許す範囲で追加してください。

GitHub Actions の `uses:` には変数を使えないため、バージョンを上げる際は 2 か所を修正する必要があります。

## 参考

- [OSV-Scanner](https://github.com/google/osv-scanner)
- [GitHub Action ドキュメント](https://google.github.io/osv-scanner/github-action/)
- [Buildspec リファレンス（AWS CodeBuild）](https://docs.aws.amazon.com/codebuild/latest/userguide/build-spec-ref.html)
- [License scanning ドキュメント](https://google.github.io/osv-scanner/usage/license-scanning/)
- [composer audit](https://getcomposer.org/doc/03-cli.md#audit)
