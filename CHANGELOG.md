# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

## 3.2.0 - 2026-12-22
### Added
- Support php-weasyprint 3.0 (PHP 8.3+). Its removed options (`format`, `resolution`, `info`, `version`) and invalid `pdf-variant` values in `pdf.options` now make the `weasyprint.pdf` service creation throw an `InvalidArgumentException`
- Resolve a bare command name against the `PATH` also when `pdf.binary` is set through an environment variable (e.g. `%env(WEASYPRINT_BINARY)%`)
### Changed
- Replace `/` and `\` with `-` in PDF response filenames instead of throwing an `InvalidArgumentException`
### Fixed
- Fix an `ErrorException` in debug mode when `pdf.options` is empty (`options: ~` or `options:` with no entries)
- Require `symfony/translation-contracts`, needed by the slugger that builds the ASCII fallback filename (PDF responses failed with a `LogicException` in applications that did not install it)
- Use the real `weasyprint` configuration key (instead of `weasy_print`) in configuration error messages and in the `config:dump-reference` output
- Allow list values in `pdf.options` (e.g. several `stylesheet` or `attachment` entries)
- Fix `InvalidArgumentException` in PDF responses when an ASCII filename contains a `%` character or ends with a newline, or the file extension contains non-ASCII characters
### Security
- Bump minimum version of `pontedilana/php-weasyprint` to 2.10.1, which includes its security fixes
- Bump minimum versions of `symfony/config` (6.4.50, 7.4.23, 8.1.11), `symfony/http-foundation` and `symfony/http-kernel` (6.4.53, 7.4.27, 8.1.15, 8.2.2) to releases without known security advisories. Symfony 8.0, which received no fix, is no longer supported

## 3.1.0 - 2026-05-27
### Added
- Add `pdf.allowed_schemes` configuration to restrict URL schemes allowed in options that accept URLs (passed as the 4th argument of the `Pdf` constructor; effective with php-weasyprint 2.6+)
- Allow disabling the generator timeout by setting `process_timeout: false` (calls `disableTimeout()`)
### Changed
- Resolve a bare `pdf.binary` command name against the `PATH` (via `ExecutableFinder`) for compatibility with php-weasyprint 2.5.1+; absolute paths are used as-is
### Security
- Bump minimum versions of `symfony/http-foundation`, `symfony/http-kernel` and `symfony/process` to known secure releases

## 3.0.0 - 2025-12-12
### Added
- Add Symfony 8 support
- Add automatic ASCII fallback for filenames with Unicode characters in PDF responses
- Add `symfony/string` dependency for robust character transliteration
### Changed
- Improve test coverage with validation and edge case tests
### Removed
- Removed support for Symfony 5.4
- Removed support for EOL PHP versions
- Removed support for php-weasyprint 1

## 2.5.0 - 2025-12-12
### Added
- Add Symfony 8 support
- Added support for PHP 8.5
### Security
- Update `symfony/http-foundation` minimal version to mitigate [CVE-2025-64500](https://github.com/advisories/GHSA-3rg7-wf37-54rm)

## 2.4.0 - 2025-04-10
### Changed
- Add support for php-weasyprint 2.0
### Security
- Update `symfony/http-foundation` minimal version to mitigate [CVE-2024-50345](https://github.com/advisories/GHSA-mrqx-rp3w-jpjp)

## 2.3.0 - 2024-11-04
### Added
- Added support for PHP 8.4

## 2.2.0 - 2024-06-21
### Changed
- Resolve Symfony 7.1 deprecation

## 2.1.0 - 2023-11-20
### Changed
- Add support for Symfony 7 and PHP 8.3
- Bump Symfony 6 support to >= 6.3

## 2.0.0 - 2023-01-16
### Changed
- Drop support for unsupported php-weasyprint versions
- Bump Symfony 6 support to >= 6.2

### Removed
- Remove deprecate Image response

## 1.4.1 - 2023-01-18
### Fixed
- Limit usage of php-weasyprint versions that support "weasyprint.image" service

## 1.4.0 - 2023-01-16
### Added
- Add support for php-weasyprint 0.13

### Deprecated
- Deprecate Image response

## 1.3.0 - 2022-12-09
### Added
- Add PHP 8.2
- Add Symfony 6.2 support

## 1.2.0 - 2022-02-28
### Changed
- Add Symfony 6.0 support

## 1.1.0 - 2022-01-14
### Changed
- Drop Symfony 4.4 support
- Add support for PHP 8.1, bump Symfony 5 support to 5.4

## 1.0.1 - 2021-12-29
### Changed
- Add support for PHP 8.1, bump Symfony 5 support to 5.4

## 1.0.0 - 2021-07-17
### Added
- First public release
