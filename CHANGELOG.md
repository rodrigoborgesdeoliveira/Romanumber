# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.3] - 2027-01-01
### Security
- Update `serialize-javascript` to 7.1.7 and Mocha's `minimatch` to 11.0.33 to address Dependabot alerts. (#29, #36)
- Update Mocha's `glob` to 15.0.20 to keep test discovery working with `minimatch` 11. (#36)
- Update `brace-expansion`, `cross-spawn`, `js-yaml`, and `semver` to address additional security advisories in development dependencies. (#30–#36)

## [2.0.2] - 2026-03-27
### Security
- Bump `picomatch` from 2.3.1 to 2.3.2. (#27)

## [2.0.1] - 2026-03-07
### Fixed
- Fix npm publish.

## [2.0.0] - 2026-03-07
### Changed
- **BREAKING:** Minimum supported Node.js version is now `20` (`"node": ">=20"`).

### Security
- Bump `js-yaml` from `4.1.0` to `4.1.1`. (#21)
- Bump `minimatch` from `3.1.2` to `3.1.5`. (#22)
- Bump `serialize-javascript` to address CVE-2020-7660. (#23)

## [1.1.3] - 2025-02-18
### Security
- Update serialize-javascript to fix [Cross-site Scripting (XSS)](https://github.com/rodrigoborgesdeoliveira/Romanumber/security/dependabot/8).
- Update nanoid to fix [Predictable results in nanoid generation when given non-integer values](https://github.com/rodrigoborgesdeoliveira/Romanumber/security/dependabot/7).

## [1.1.2] - 2024-06-20
### Security
- Update braces to fix [uncontrolled resource consumption](https://security.snyk.io/vuln/SNYK-JS-BRACES-6838727).

## [1.1.1] - 2023-07-04
### Security
- Update dependencies to fix [semver vulnerable to Regular Expression Denial of Service](https://github.com/advisories/GHSA-c2qf-rxjj-qqgw).
- Update dependencies to fix [word-wrap vulnerable to Regular Expression Denial of Service](https://github.com/advisories/GHSA-j8xg-fqg3-53r7).

## [1.1.0] - 2022-07-02
### Added
- Validate the number input. (#4)
- Validate the roman numeral input. (#3)

## [1.0.0] - 2022-07-01
### Added
- Function to convert from roman numeral to number. (#1)
- Function to convert from number to roman numeral. (#2)

[Unreleased]: https://github.com/rodrigoborgesdeoliveira/Romanumber/compare/v2.0.3...main
[2.0.3]: https://github.com/rodrigoborgesdeoliveira/Romanumber/compare/v2.0.2...v2.0.3
[2.0.2]: https://github.com/rodrigoborgesdeoliveira/Romanumber/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/rodrigoborgesdeoliveira/Romanumber/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/rodrigoborgesdeoliveira/Romanumber/compare/v1.1.3...v2.0.0
[1.1.3]: https://github.com/rodrigoborgesdeoliveira/Romanumber/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/rodrigoborgesdeoliveira/Romanumber/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/rodrigoborgesdeoliveira/Romanumber/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/rodrigoborgesdeoliveira/Romanumber/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/rodrigoborgesdeoliveira/Romanumber/releases/tag/v1.0.0
