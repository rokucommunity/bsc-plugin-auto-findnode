# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).



## [0.1.9](https://github.com/rokucommunity/bsc-plugin-auto-findnode/compare/0.1.8...v0.1.9) - 2026-12-11
### Changed
 - Security enhancements ([#46](https://github.com/rokucommunity/bsc-plugin-auto-findnode/pull/46), [#51](https://github.com/rokucommunity/bsc-plugin-auto-findnode/pull/51), [#54](https://github.com/rokucommunity/bsc-plugin-auto-findnode/pull/54), [#57](https://github.com/rokucommunity/bsc-plugin-auto-findnode/pull/57), [#63](https://github.com/rokucommunity/bsc-plugin-auto-findnode/pull/63), [#69](https://github.com/rokucommunity/bsc-plugin-auto-findnode/pull/69))
 - upgrade to [brighterscript@0.73.9](https://github.com/rokucommunity/brighterscript/blob/v0.73.9/CHANGELOG.md#0739---2026-12-11). Notable changes since 0.73.3:
     - Security enhancements ([#1804](https://github.com/rokucommunity/brighterscript/pull/1804), [#1805](https://github.com/rokucommunity/brighterscript/pull/1805), [#1854](https://github.com/rokucommunity/brighterscript/pull/1854), [#1873](https://github.com/rokucommunity/brighterscript/pull/1873), [#1875](https://github.com/rokucommunity/brighterscript/pull/1875), [#1882](https://github.com/rokucommunity/brighterscript/pull/1882), [#1951](https://github.com/rokucommunity/brighterscript/pull/1951), [#1955](https://github.com/rokucommunity/brighterscript/pull/1955), [#1974](https://github.com/rokucommunity/brighterscript/pull/1974), [#2014](https://github.com/rokucommunity/brighterscript/pull/2014))
     - Give `AND` higher precedence than OR in the parser ([#1999](https://github.com/rokucommunity/brighterscript/pull/1999))
     - docs: Added a docs website ([#1991](https://github.com/rokucommunity/brighterscript/pull/1991), [#2001](https://github.com/rokucommunity/brighterscript/pull/2001))
     - Short-circuit indexed and xml attribute gets in `??` and ternary ([#1984](https://github.com/rokucommunity/brighterscript/pull/1984))
     - Scrape roku docs from the dev-doc gitlab repo ([#1981](https://github.com/rokucommunity/brighterscript/pull/1981))
     - Respect `--project` path when running `bsc --init` (#1941) ([#1957](https://github.com/rokucommunity/brighterscript/pull/1957))
     - Prevent self-named namespaced const from resolving to itself in hover and definition (#1940) ([#1949](https://github.com/rokucommunity/brighterscript/pull/1949))
     - Honor `.git/info/exclude` when filtering LSP paths ([#1943](https://github.com/rokucommunity/brighterscript/pull/1943))
     - upgrade to [roku-deploy@3.18.5](https://github.com/rokucommunity/roku-deploy/blob/v3.18.5/CHANGELOG.md#3185---2026-12-11). Notable changes since 3.18.4:
         - Security enhancements ([#399](https://github.com/rokucommunity/roku-deploy/pull/399), [#401](https://github.com/rokucommunity/roku-deploy/pull/401), [#430](https://github.com/rokucommunity/roku-deploy/pull/430), [#439](https://github.com/rokucommunity/roku-deploy/pull/439), [#444](https://github.com/rokucommunity/roku-deploy/pull/444), [#460](https://github.com/rokucommunity/roku-deploy/pull/460), [#474](https://github.com/rokucommunity/roku-deploy/pull/474), [#480](https://github.com/rokucommunity/roku-deploy/pull/480))
         - fix: ignore commented manifest lines and preserve them when rewriting ([#477](https://github.com/rokucommunity/roku-deploy/pull/477))
     - Fix "Maximum call stack size exceeded" when transpiling very large classes and blocks ([#1937](https://github.com/rokucommunity/brighterscript/pull/1937))
     - Add component-scope coverage for recursive const resolution ([#1904](https://github.com/rokucommunity/brighterscript/pull/1904))
     - Add `bsc --init` to create a new bsconfig.json ([#1892](https://github.com/rokucommunity/brighterscript/pull/1892))
     - Allow a namespaced const to reference an outer symbol with the same name ([#1905](https://github.com/rokucommunity/brighterscript/pull/1905))
     - Add `...` (DotDotDot) token to the lexer ([#1896](https://github.com/rokucommunity/brighterscript/pull/1896))
     - Fix crash stripping sourceMappingURL comment from non-transpiled files ([#1821](https://github.com/rokucommunity/brighterscript/pull/1821))
     - Tolerate older BrsTranspileState in continue back-transpile ([#1812](https://github.com/rokucommunity/brighterscript/pull/1812))
     - Locate the super() call when injecting field initializers ([#1803](https://github.com/rokucommunity/brighterscript/pull/1803))



## [0.1.8](https://github.com/rokucommunity/bsc-plugin-auto-findnode/compare/0.1.7...v0.1.8) - 2026-09-09
### Changed
 - Security enhancements ([#44](https://github.com/rokucommunity/bsc-plugin-auto-findnode/pull/44))
 - upgrade to [brighterscript@0.73.3](https://github.com/rokucommunity/brighterscript/blob/master/CHANGELOG.md#0733---2026-09-09). Notable changes since 0.73.1:
     - Security enhancements ([#1796](https://github.com/rokucommunity/brighterscript/pull/1796))



## [0.1.7](https://github.com/rokucommunity/bsc-plugin-auto-findnode/compare/0.1.6...v0.1.7) - 2026-09-02
### Changed
 - Security enhancements ([#40](https://github.com/rokucommunity/bsc-plugin-auto-findnode/pull/40), [#41](https://github.com/rokucommunity/bsc-plugin-auto-findnode/pull/41), [#42](https://github.com/rokucommunity/bsc-plugin-auto-findnode/pull/42))
 - upgrade to [brighterscript@0.73.1](https://github.com/rokucommunity/brighterscript/blob/master/CHANGELOG.md#0731---2026-09-02). Notable changes since 0.72.5:



## [0.1.6](https://github.com/rokucommunity/bsc-plugin-auto-findnode/compare/0.1.5...v0.1.6) - 2026-06-10
### Changed
 - Security enhancements
 - upgrade to [brighterscript@0.72.5](https://github.com/rokucommunity/brighterscript/blob/master/CHANGELOG.md#0725---2026-06-10). Notable changes since 0.70.4:
     - Security enhancements



## [0.1.5](https://github.com/rokucommunity/bsc-plugin-auto-findnode/compare/0.1.4...v0.1.5) - 2026-03-24
### Changed
 - Support OIDC ([#25](https://github.com/rokucommunity/bsc-plugin-auto-findnode/pull/25))
 - upgrade to [brighterscript@0.70.4](https://github.com/rokucommunity/brighterscript/blob/master/CHANGELOG.md#0704---2026-03-24). Notable changes since 0.69.10:



## [0.1.4](https://github.com/rokucommunity/bsc-plugin-auto-findnode/compare/0.1.3...v0.1.4) - 2025-06-03
### Changed
 - upgrade to [brighterscript@0.69.10](https://github.com/rokucommunity/brighterscript/blob/master/CHANGELOG.md#06910---2025-06-03). Notable changes since 0.69.7:



## [0.1.3](https://github.com/rokucommunity/bsc-plugin-auto-findnode/compare/0.1.2...v0.1.3) - 2025-04-24
### Changed
 - Add `brighterscript` as dependency ([#14](https://github.com/rokucommunity/bsc-plugin-auto-findnode/pull/14))
 - upgrade to [brighterscript@0.69.7](https://github.com/rokucommunity/brighterscript/blob/master/CHANGELOG.md#0697---2025-04-23). Notable changes since 0.65.16:
     - Significantly improve the performance of standardizePath ([brighterscript#1425](https://github.com/rokucommunity/brighterscript/pull/1425))
     - Prevent running the lsp project in a worker thread ([brighterscript#1423](https://github.com/rokucommunity/brighterscript/pull/1423))
     - Fix issues with the ast walkArray function ([brighterscript#1347](https://github.com/rokucommunity/brighterscript/pull/1347))
     - Fix crash with missing scope ([brighterscript#1234](https://github.com/rokucommunity/brighterscript/pull/1234))
     - Fix crash when diagnostic is missing range ([brighterscript#1174](https://github.com/rokucommunity/brighterscript/pull/1174))
     - Support when tokens have null ranges ([brighterscript#1072](https://github.com/rokucommunity/brighterscript/pull/1072))
     - Add plugin hooks for getDefinition ([brighterscript#1045](https://github.com/rokucommunity/brighterscript/pull/1045))
     - Assign .program to the builder BEFORE calling afterProgram ([brighterscript#1011](https://github.com/rokucommunity/brighterscript/pull/1011))



## [0.1.2](https://github.com/rokucommunity/bsc-plugin-auto-findnode/compare/v0.1.1...v0.1.2) - 2025-04-07
### Changed
 - (chore) Ignore unimportant files during npm publish ([#13](https://github.com/rokucommunity/bsc-plugin-auto-findnode/pull/13))



## [0.1.1](https://github.com/rokucommunity/bsc-plugin-auto-findnode/compare/v0.1.0...v0.1.1) - 2025-01-09
### Fixed
 - Fix missing xml import for newly-generated codebehind file ([#8](https://github.com/rokucommunity/bsc-plugin-auto-findnode/pull/8))
 - Better handling of the codebehind file ([#0](https://github.com/rokucommunity/bsc-plugin-auto-findnode/pull/9))
 - Fix some formatting for the `init()` function in new files ([#10](https://github.com/rokucommunity/bsc-plugin-auto-findnode/pull/10))



## [0.1.0](https://github.com/rokucommunity/bsc-plugin-auto-findnode/compare/315acc957e1f9e26fa8398d1f6f1926c592355a8...v0.1.0) - 2024-08-19
- Initial release, which includes:
 - auto-inject m variables for each element with an ID from xml
 - warn about all `m.top.findNode` calls in the `init()` function
