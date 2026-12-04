<h1 align="center">CI Sentinel</h1>

<p align="center">
  <a href="README.md">Tiếng Việt</a> | <a href="README.ja.md">日本語</a>
</p>

Template CI một-file để kiểm tra **bảo mật** (lỗ hổng) và **license** của các thư viện đang dùng, dựa trên [OSV-Scanner](https://github.com/google/osv-scanner). Chỉ cần copy một file vào repo là chạy.

| Nền tảng | File cần copy | Đặt vào |
| --- | --- | --- |
| GitHub Actions | `.github/workflows/ci-sentinel.yml` | `.github/workflows/ci-sentinel.yml` |
| CircleCI | `.circleci/config.yml` | `.circleci/config.yml` |
| AWS CodeBuild | `codebuild/buildspec.yml` | `buildspec.yml` (root repo) |

## Ba job

| Job | Việc làm | Khi nào fail |
| --- | --- | --- |
| `security` | Quét lỗ hổng đã biết trong dependency qua cơ sở dữ liệu OSV | Có lỗ hổng |
| `license` | Kiểm tra license của dependency theo allowlist SPDX | Có license ngoài allowlist |
| `composer-audit` | Chỉ cho PHP: quét advisory của Packagist bằng `composer audit`. Repo không có `composer.lock` thì bỏ qua | Có advisory |

Job `license` không tạo report hay artifact. Có lỗi thì báo và dừng ngay. Job này chỉ fail vì license: lỗ hổng do job `security` báo.

## PHP (Composer)

osv-scanner có 2 hạn chế với `composer.lock`, template xử lý như sau:

- **License:** osv-scanner không có dữ liệu license của Packagist, mọi package PHP đều ra `UNKNOWN`. Job `license` đọc license trực tiếp từ `composer.lock` (mọi `composer.lock` được git theo dõi, kể cả thư mục con). Package có nhiều license (`BSD-3-Clause OR GPL-3.0-only`) chỉ cần một license nằm trong allowlist.
- **Lỗ hổng:** cơ sở dữ liệu OSV không có advisory của FriendsOfPHP (mã `PKSA-...`), nên job `security` bỏ sót một phần lỗ hổng PHP. Job `composer-audit` bổ sung phần này. Job này quét toàn bộ `composer.lock`, không chỉ phần PR thay đổi, nên advisory cũ chưa xử lý cũng làm job fail: hãy nâng package có advisory.

Package PHP dùng license ngoài allowlist nhưng đã được duyệt thì khai báo trong `LICENSE_EXCEPTIONS`, dạng `vendor/package:SPDX-id`, ví dụ `ezyang/htmlpurifier:LGPL-2.1-or-later`. Ngoại lệ chỉ có hiệu lực với đúng license đó. Ecosystem khác dùng `[[PackageOverrides]]` trong `osv-scanner.toml`.

## Cách dùng

### GitHub Actions

1. Copy `.github/workflows/ci-sentinel.yml` vào repo.
2. Sửa `ALLOWED_LICENSES` (và `LICENSE_EXCEPTIONS` nếu dùng PHP) trong phần `env` cho đúng policy.
3. Commit và mở PR. Workflow chạy theo `pull_request`, trên mọi branch.

Job `security` dùng reusable workflow chính thức `google/osv-scanner-action`, chỉ báo lỗ hổng **mới do PR đưa vào** (quét diff). Mặc định `upload-sarif: false` để chạy được cả repo private không có GitHub Advanced Security. Nếu có Code scanning, đổi thành `true` để kết quả hiện ở Security > Code scanning.

### CircleCI

1. Copy `.circleci/config.yml` vào repo.
2. Sửa parameter `allowed_licenses` (và `license_exceptions` nếu dùng PHP) cho đúng policy.
3. Push. Workflow `ci-sentinel` chạy trên mọi branch.

CircleCI không có trigger riêng cho PR và không quét diff: job `security` báo **mọi** lỗ hổng hiện có. Lỗ hổng cũ chưa xử lý sẽ làm mọi branch fail, hãy thêm `osv-scanner.toml` ở root repo để ignore (osv-scanner tự đọc).

Job `composer-audit` chạy trên image `cimg/php:8.4`. Repo không dùng PHP có thể xoá job này khỏi `workflows` để không phải tải image.

### AWS CodeBuild

1. Copy `codebuild/buildspec.yml` vào root repo với tên `buildspec.yml`. Nếu project đã có buildspec cho việc khác, đặt file ở đường dẫn khác (ví dụ `ci/ci-sentinel.yml`) và khai báo trong cấu hình "Buildspec name" của project CodeBuild.
2. Sửa `ALLOWED_LICENSES` (và `LICENSE_EXCEPTIONS` nếu dùng PHP) trong `env.variables` cho đúng policy.
3. Tạo project CodeBuild trỏ tới repo, image Linux x86_64 có `bash`, `curl` và `jq` (ví dụ `aws/codebuild/standard:7.0`). Để chạy theo PR, bật webhook với event `PULL_REQUEST_CREATED`, `PULL_REQUEST_UPDATED` và `PULL_REQUEST_REOPENED` (GitHub, Bitbucket, GitLab), và bật "Report build status" để kết quả hiện trên PR.

Giống CircleCI, CodeBuild không quét diff: cả 3 bước kiểm tra toàn bộ repo. Ba bước được gộp trong một build, bước nào fail cũng không làm các bước sau dừng; build fail ở cuối và in tên các bước fail. Bước `composer-audit` cần PHP trên image (image `standard` có sẵn); nếu image chưa có `composer`, buildspec tự cài.

## Cấu hình

| Mục | GitHub Actions | CircleCI | AWS CodeBuild |
| --- | --- | --- | --- |
| Allowlist license (SPDX, cách nhau bằng dấu phẩy) | `env.ALLOWED_LICENSES` | parameter `allowed_licenses` | `env.variables.ALLOWED_LICENSES` |
| Ngoại lệ license cho package PHP (`vendor/package:SPDX-id`, cách nhau bằng dấu phẩy) | `env.LICENSE_EXCEPTIONS` | parameter `license_exceptions` | `env.variables.LICENSE_EXCEPTIONS` |
| Version osv-scanner | `env.OSV_SCANNER_VERSION` **và** `@v2.7.1` trong `uses:` của job `security` | parameter `osv_scanner_version` | `env.variables.OSV_SCANNER_VERSION` |

Mặc định allowlist chỉ có `MIT,Apache-2.0`. Dependency dùng BSD, ISC... sẽ bị báo vi phạm, hãy bổ sung nếu policy cho phép.

Trên GitHub Actions, `uses:` không nhận biến, nên khi nâng version phải sửa cả hai chỗ.

## Tham khảo

- [OSV-Scanner](https://github.com/google/osv-scanner)
- [Tài liệu GitHub Action](https://google.github.io/osv-scanner/github-action/)
- [Buildspec reference (AWS CodeBuild)](https://docs.aws.amazon.com/codebuild/latest/userguide/build-spec-ref.html)
- [Tài liệu License scanning](https://google.github.io/osv-scanner/usage/license-scanning/)
- [composer audit](https://getcomposer.org/doc/03-cli.md#audit)
