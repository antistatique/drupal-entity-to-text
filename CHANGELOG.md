# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
### Added
- build(deps): allow drupal/coder ^9

### Changed
- refactor: mark the Drush command class final
- ci: test Drupal 11.4 as a stable version
- build(docker): use Drupal 11.4 as default base image
- ci: run Upgrade Status on Drupal 11.4
- docs(gitlab-ci): refresh outdated Drupal versions in comments
- ci: test Drupal 11.5 as a stable version
- build(docker): use Drupal 11.5 as default base image
- ci(gitlab): always run the next minor Drupal version
- ci(gitlab): ignore the legacy Drush command deprecation on Drupal 11.5
- docs(gitlab-ci): refresh outdated Drupal versions in comments
- ci: stop testing Drupal 11.0 and 11.1, no longer supported by paragraphs
- ci: use the upgrade-status:analyze command name

### Removed
- ci: remove PhpDeprecationDetector (phpdd) job, tool and docs

### Fixed
- fix(ci): use the PHPMD 3 `analyze` command
- test: add the DataProvider attribute missing for PHPUnit 12

## [1.3.4] - 2026-10-15
### Changed
- build(docker): use Drupal 11.3 as default base image
- ci(gitlab-ci): strip PHPUnit attributes for phpstan on previous major and refresh Drupal versions in comments
- docs(readme): fix supported Drupal versions
- refactor(hook): use the RequirementSeverity enum with a backward compatible call
- refactor(php): use constructor property promotion
- test(phpunit): add Group and RunTestsInSeparateProcesses attributes

### Fixed
- fix(cspell): add codesniffer to the project dictionary
- fix(phpstan): use the correct case of the NodeToText class name in NodeToTextTest

## [1.3.3] - 2026-08-25
### Fixed
- ci(phpstan): don't store the file entity storage as a class property

### Changed
- ci(phpcs): exclude generated gitlab_templates_version.txt

### Added
- build: allow composer pluign symfony/runtime

## [1.3.2] - 2026-06-08
### Changed
- refactor(hook): use new hook runtime and mark the old one as legacy

## [1.3.1] - 2026-02-25
### Removed
- disable running on Drupal 12 until Paragraph (root dependencies) is compliant

### Added
- update ci PHP runner php 8.3 -> 8.4
- add official support of drupal 11.3

## [1.3.0] - 2025-11-07
### Added
- add official support of drupal 11.2
- add early support of drupal 12.x

### Removed
- drop support of drupal below 11.x

## [1.2.0] - 2025-08-11
### Added
- add official support of drupal 10.5
- add official support of drupal 11.2

### Removed
- drop support of drupal below 10.4.x
- drop support of drupal below 10.3.x
- drop support of drupal 9.x

## [1.1.0] - 2025-02-25
### Removed
- drop support of drupal below 9.5.x

### Changed
- increase timeout to 20sec

### Fixed
- fix D10 deprecations: Creation of dynamic property is deprecated
- fix phpstan not finding coverage class fromParagraphToText

### Added
- add event PRE_PROCESS_FILE to allow client or file alteration before Tika OCR
- add Drupal GitlabCI
- add cpsell project words for Gitlab-CI
- add a new layer of performance by allowing developers to cache OCR'ed files
- add command entity_to_text:tika:warmup
- add cpsell project words for Gitlab-CI
- add official support of drupal 11.1

## [1.0.0] - 2023-01-27
### Added
- init module
- provides a number of utility and helper APIs for developers to transform content into plain text
- add coverage for Drupal 9.3, 9.4 & 9.5
- drop support of drupal below 9.3.x
- add dependabot for Github Action dependency
- add upgrade-status check
- add official support of drupal 10.0

### Fixed
- fix unworking Paragraph to Text transformer
- fix PHPUnit deprecated prophecy integration

### Removed
- remove satackey/action-docker-layer-caching on Github Actions

[Unreleased]: https://github.com/antistatique/drupal-entity-to-text/compare/1.3.4...HEAD
[1.3.4]: https://github.com/antistatique/drupal-entity-to-text/compare/1.3.3...1.3.4
[1.3.3]: https://github.com/antistatique/drupal-entity-to-text/compare/1.3.2...1.3.3
[1.3.2]: https://github.com/antistatique/drupal-entity-to-text/compare/1.3.1...1.3.2
[1.3.1]: https://github.com/antistatique/drupal-entity-to-text/compare/1.3.0...1.3.1
[1.3.0]: https://github.com/antistatique/drupal-entity-to-text/compare/1.2.0...1.3.0
[1.2.0]: https://github.com/antistatique/drupal-entity-to-text/compare/1.1.0...1.2.0
[1.1.0]: https://github.com/antistatique/drupal-entity-to-text/compare/1.0.0...1.1.0
[1.0.0]: https://github.com/antistatique/drupal-entity-to-text/releases/tag/1.0.0
