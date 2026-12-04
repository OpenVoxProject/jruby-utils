# Changelog

All notable changes to this project will be documented in this file.

## [7.1.0](https://github.com/OpenVoxProject/jruby-utils/tree/7.1.0) (2026-12-04)

[Full Changelog](https://github.com/OpenVoxProject/jruby-utils/compare/7.0.4...7.1.0)

**Security fixes:**

- Update dependency org.openvoxproject:jruby-deps to v10.1.3.1-1 \(main\) [\#150](https://github.com/OpenVoxProject/jruby-utils/pull/150) ([renovate[bot]](https://github.com/apps/renovate))

**Merged pull requests:**

- Add the Prepare Release workflow [\#145](https://github.com/OpenVoxProject/jruby-utils/pull/145) ([nmburgan](https://github.com/nmburgan))

## [7.0.4](https://github.com/OpenVoxProject/jruby-utils/tree/7.0.4) (2026-09-22)

[Full Changelog](https://github.com/OpenVoxProject/jruby-utils/compare/7.0.3...7.0.4)

**Implemented enhancements:**

- CI: Allow OpenVox 8 releases [\#135](https://github.com/OpenVoxProject/jruby-utils/pull/135) ([bastelfreak](https://github.com/bastelfreak))

## [7.0.3](https://github.com/OpenVoxProject/jruby-utils/tree/7.0.3) (2026-08-22)

[Full Changelog](https://github.com/OpenVoxProject/jruby-utils/compare/7.0.2...7.0.3)

**Fixed bugs:**

- Fix base branch regex escaping in renovate.jsonc [\#111](https://github.com/OpenVoxProject/jruby-utils/pull/111) ([Sharpie](https://github.com/Sharpie))
- Update docstrings for compile-mode setting [\#110](https://github.com/OpenVoxProject/jruby-utils/pull/110) ([Sharpie](https://github.com/Sharpie))
- Refactor logger configuration, fix hardcoded DEBUG log level [\#109](https://github.com/OpenVoxProject/jruby-utils/pull/109) ([Sharpie](https://github.com/Sharpie))
- Default jruby.compile.invokedynamic to false [\#108](https://github.com/OpenVoxProject/jruby-utils/pull/108) ([Sharpie](https://github.com/Sharpie))

**Merged pull requests:**

- Update minimum Leiningen version to 2.12.0 [\#107](https://github.com/OpenVoxProject/jruby-utils/pull/107) ([corporate-gadfly](https://github.com/corporate-gadfly))

## [7.0.2](https://github.com/OpenVoxProject/jruby-utils/tree/7.0.2) (2026-08-11)

[Full Changelog](https://github.com/OpenVoxProject/jruby-utils/compare/7.0.1...7.0.2)

## [7.0.1](https://github.com/OpenVoxProject/jruby-utils/tree/7.0.1) (2026-08-11)

[Full Changelog](https://github.com/OpenVoxProject/jruby-utils/compare/7.0.0...7.0.1)

## [7.0.0](https://github.com/OpenVoxProject/jruby-utils/tree/7.0.0) (2026-07-24)

[Full Changelog](https://github.com/OpenVoxProject/jruby-utils/compare/6.0.0...7.0.0)

**Implemented enhancements:**

- JRuby: Update 10.0.6.0-\>10.1.1.0 [\#97](https://github.com/OpenVoxProject/jruby-utils/pull/97) ([bastelfreak](https://github.com/bastelfreak))

**Merged pull requests:**

- Update renovate for JRuby 10.1 [\#96](https://github.com/OpenVoxProject/jruby-utils/pull/96) ([bastelfreak](https://github.com/bastelfreak))
- document the various branches [\#95](https://github.com/OpenVoxProject/jruby-utils/pull/95) ([bastelfreak](https://github.com/bastelfreak))

## [6.0.0](https://github.com/OpenVoxProject/jruby-utils/tree/6.0.0) (2026-07-13)

[Full Changelog](https://github.com/OpenVoxProject/jruby-utils/compare/5.5.0...6.0.0)

**Breaking changes:**

- Ensure GEM\_PATH always contains JRuby bundled gems [\#91](https://github.com/OpenVoxProject/jruby-utils/pull/91) ([Sharpie](https://github.com/Sharpie))
- Clean up code around JRuby 10, re-enable optimizations [\#85](https://github.com/OpenVoxProject/jruby-utils/pull/85) ([Sharpie](https://github.com/Sharpie))
- Update dependency org.openvoxproject:jruby-deps to v10 \(main\) [\#83](https://github.com/OpenVoxProject/jruby-utils/pull/83) ([renovate[bot]](https://github.com/apps/renovate))

**Merged pull requests:**

- Build release JARs with Java 21 [\#92](https://github.com/OpenVoxProject/jruby-utils/pull/92) ([Sharpie](https://github.com/Sharpie))
- Update test suites with JRuby 10 compatibility [\#84](https://github.com/OpenVoxProject/jruby-utils/pull/84) ([Sharpie](https://github.com/Sharpie))
- Prepare for JRuby 10 [\#82](https://github.com/OpenVoxProject/jruby-utils/pull/82) ([Sharpie](https://github.com/Sharpie))

## [5.5.0](https://github.com/OpenVoxProject/jruby-utils/tree/5.5.0) (2026-07-06)

[Full Changelog](https://github.com/OpenVoxProject/jruby-utils/compare/5.4.1...5.5.0)

**Fixed bugs:**

- \[Bug\]: Memory leak with JRuby 9.4.13.0, and newer [\#76](https://github.com/OpenVoxProject/jruby-utils/issues/76)
- Fix memory leak and upgrade to JRuby 9.4.15.0 [\#81](https://github.com/OpenVoxProject/jruby-utils/pull/81) ([Sharpie](https://github.com/Sharpie))

**Merged pull requests:**

- ci: enable automerge for dependabot and renovate bot [\#80](https://github.com/OpenVoxProject/jruby-utils/pull/80) ([rwaffen](https://github.com/rwaffen))

## [5.4.1](https://github.com/OpenVoxProject/jruby-utils/tree/5.4.1) (2026-07-02)

[Full Changelog](https://github.com/OpenVoxProject/jruby-utils/compare/5.4.0...5.4.1)

**Fixed bugs:**

- Make Shutdown Idempotent [\#73](https://github.com/OpenVoxProject/jruby-utils/pull/73) ([Sharpie](https://github.com/Sharpie))

## [5.4.0](https://github.com/OpenVoxProject/jruby-utils/tree/5.4.0) (2026-05-11)

[Full Changelog](https://github.com/OpenVoxProject/jruby-utils/compare/5.3.8...5.4.0)

**Merged pull requests:**

- Bump version to 5.4.0-SNAPSHOT [\#65](https://github.com/OpenVoxProject/jruby-utils/pull/65) ([nmburgan](https://github.com/nmburgan))

## [5.3.8](https://github.com/OpenVoxProject/jruby-utils/tree/5.3.8) (2026-04-24)

[Full Changelog](https://github.com/OpenVoxProject/jruby-utils/compare/5.3.7...5.3.8)

**Implemented enhancements:**

- CI: Add Java 25 support  [\#58](https://github.com/OpenVoxProject/jruby-utils/pull/58) ([bastelfreak](https://github.com/bastelfreak))

## [5.3.7](https://github.com/OpenVoxProject/jruby-utils/tree/5.3.7) (2026-04-13)

[Full Changelog](https://github.com/OpenVoxProject/jruby-utils/compare/5.3.6...5.3.7)

**Merged pull requests:**

- replace clj-time usage with Java Time API [\#51](https://github.com/OpenVoxProject/jruby-utils/pull/51) ([corporate-gadfly](https://github.com/corporate-gadfly))

## [5.3.6](https://github.com/OpenVoxProject/jruby-utils/tree/5.3.6) (2026-01-21)

[Full Changelog](https://github.com/OpenVoxProject/jruby-utils/compare/5.3.5...5.3.6)

**Merged pull requests:**

- Downgrade ring-core version in project.clj [\#43](https://github.com/OpenVoxProject/jruby-utils/pull/43) ([nmburgan](https://github.com/nmburgan))

## [5.3.5](https://github.com/OpenVoxProject/jruby-utils/tree/5.3.5) (2026-01-12)

[Full Changelog](https://github.com/OpenVoxProject/jruby-utils/compare/5.3.4...5.3.5)

**Merged pull requests:**

- Remove unnecessary variables for tk and ks [\#41](https://github.com/OpenVoxProject/jruby-utils/pull/41) ([nmburgan](https://github.com/nmburgan))
- Move version pins [\#40](https://github.com/OpenVoxProject/jruby-utils/pull/40) ([nmburgan](https://github.com/nmburgan))

## [5.3.4](https://github.com/OpenVoxProject/jruby-utils/tree/5.3.4) (2026-01-10)

[Full Changelog](https://github.com/OpenVoxProject/jruby-utils/compare/5.3.3...5.3.4)

## [5.3.3](https://github.com/OpenVoxProject/jruby-utils/tree/5.3.3) (2026-01-10)

[Full Changelog](https://github.com/OpenVoxProject/jruby-utils/compare/5.3.2...5.3.3)

## [5.3.2](https://github.com/OpenVoxProject/jruby-utils/tree/5.3.2) (2026-01-09)

[Full Changelog](https://github.com/OpenVoxProject/jruby-utils/compare/5.3.1...5.3.2)

**Merged pull requests:**

- Remove clj-parent [\#25](https://github.com/OpenVoxProject/jruby-utils/pull/25) ([nmburgan](https://github.com/nmburgan))

## [5.3.1](https://github.com/OpenVoxProject/jruby-utils/tree/5.3.1) (2026-01-04)

[Full Changelog](https://github.com/OpenVoxProject/jruby-utils/compare/5.3.0...5.3.1)

**Merged pull requests:**

- Revert back to 9.4.12.1 [\#24](https://github.com/OpenVoxProject/jruby-utils/pull/24) ([nmburgan](https://github.com/nmburgan))

## [5.3.0](https://github.com/OpenVoxProject/jruby-utils/tree/5.3.0) (2026-01-03)

[Full Changelog](https://github.com/OpenVoxProject/jruby-utils/compare/5.2.1...5.3.0)

**Merged pull requests:**

- Update JRuby to 9.4.14.0, clj-parent, i18n [\#23](https://github.com/OpenVoxProject/jruby-utils/pull/23) ([nmburgan](https://github.com/nmburgan))

## [5.2.1](https://github.com/OpenVoxProject/jruby-utils/tree/5.2.1) (2025-12-31)

[Full Changelog](https://github.com/OpenVoxProject/jruby-utils/compare/4.2.0...5.2.1)

**Merged pull requests:**

- Fix releases repo definition [\#22](https://github.com/OpenVoxProject/jruby-utils/pull/22) ([nmburgan](https://github.com/nmburgan))
- CI and version: Changes for OpenVox namespacing [\#21](https://github.com/OpenVoxProject/jruby-utils/pull/21) ([nmburgan](https://github.com/nmburgan))
- Add Renovate configuration [\#12](https://github.com/OpenVoxProject/jruby-utils/pull/12) ([bastelfreak](https://github.com/bastelfreak))
- CI: Configure minimal permissions & Use Ubuntu 24.04 runners & configure proper dummy job we can depend on [\#11](https://github.com/OpenVoxProject/jruby-utils/pull/11) ([bastelfreak](https://github.com/bastelfreak))
- CI: Add dummy job we can depend on [\#6](https://github.com/OpenVoxProject/jruby-utils/pull/6) ([bastelfreak](https://github.com/bastelfreak))
- Add Java 21 to CI [\#5](https://github.com/OpenVoxProject/jruby-utils/pull/5) ([bastelfreak](https://github.com/bastelfreak))
- CI: Run on pushes and merges [\#4](https://github.com/OpenVoxProject/jruby-utils/pull/4) ([bastelfreak](https://github.com/bastelfreak))
- Delete unused mend workflow [\#2](https://github.com/OpenVoxProject/jruby-utils/pull/2) ([bastelfreak](https://github.com/bastelfreak))
- dependabot: check for github actions [\#1](https://github.com/OpenVoxProject/jruby-utils/pull/1) ([bastelfreak](https://github.com/bastelfreak))



\* *This Changelog was automatically generated by [github_changelog_generator](https://github.com/github-changelog-generator/github-changelog-generator)*
