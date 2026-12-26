# Changelog

## [1.7.11](https://github.com/zone-eu/wild-config/compare/v1.7.10...v1.7.11) (2026-12-26)


### Bug Fixes

* report a circular [@include](https://github.com/include) instead of overflowing the stack ([e426383](https://github.com/zone-eu/wild-config/commit/e426383b9a153567a073587ad0023047e4349304))

## [1.7.10](https://github.com/zone-eu/wild-config/compare/v1.7.9...v1.7.10) (2026-10-19)


### Bug Fixes

* keep keys the application set at runtime when the config is reloaded ([8547227](https://github.com/zone-eu/wild-config/commit/85472271bbb6566c610f88d9c11794bd911ec21b))
* let APPCONF_ variables reach config keys that contain dashes ([cf813ad](https://github.com/zone-eu/wild-config/commit/cf813ad76590f86565a1c2db2243f3985a4e59ab)), closes [#13](https://github.com/zone-eu/wild-config/issues/13)

## [1.7.9](https://github.com/zone-eu/wild-config/compare/v1.7.8...v1.7.9) (2026-10-16)


### Bug Fixes

* read "off", "disabled" and "n" as false and keep a non-numeric override as a string ([e6cdd1a](https://github.com/zone-eu/wild-config/commit/e6cdd1a7503e8e23f5b09986d6631900150d3730))

## [1.7.8](https://github.com/zone-eu/wild-config/compare/v1.7.7...v1.7.8) (2026-10-14)


### Bug Fixes

* **deps:** update toml to 5.0.1 ([361b03f](https://github.com/zone-eu/wild-config/commit/361b03f70d9e8062090f8483c5cec3ba79254d64))

## [1.7.7](https://github.com/zone-eu/wild-config/compare/v1.7.6...v1.7.7) (2026-09-28)


### Bug Fixes

* keep string values as strings, deterministic wildcard includes, case-insensitive APPCONF keys, reload drops removed keys ([ff9ab17](https://github.com/zone-eu/wild-config/commit/ff9ab1721f2b3463cfa0258f2f19cc99b998f4da))

## [1.7.6](https://github.com/zone-eu/wild-config/compare/v1.7.5...v1.7.6) (2026-07-20)


### Bug Fixes

* **deps:** update glob, toml and minimist ([5f78bcd](https://github.com/zone-eu/wild-config/commit/5f78bcddd14cba3d8ff87ac5e210a00c57615c3a))

## [1.7.5](https://github.com/zone-eu/wild-config/compare/v1.7.4...v1.7.5) (2026-05-19)


### Bug Fixes

* Add jsdoc to funcs and variables ([#26](https://github.com/zone-eu/wild-config/issues/26)) ([f81788e](https://github.com/zone-eu/wild-config/commit/f81788e839be45df293e0cd808f67e18fae033ef))

## [1.7.4](https://github.com/zone-eu/wild-config/compare/v1.7.3...v1.7.4) (2026-05-14)


### Bug Fixes

* Bump flatted from 3.3.3 to 3.4.2 ([#20](https://github.com/zone-eu/wild-config/issues/20)) ([d265d42](https://github.com/zone-eu/wild-config/commit/d265d42da1a0b091d1ea4c1b49587cd52164485c))
* Bump picomatch from 2.3.1 to 2.3.2 ([#21](https://github.com/zone-eu/wild-config/issues/21)) ([17c8ebd](https://github.com/zone-eu/wild-config/commit/17c8ebd032f0d88649ff03b9fa7f38d5142d4c8b))
* ZMS-63: Add types to project ([#23](https://github.com/zone-eu/wild-config/issues/23)) ([80e18fb](https://github.com/zone-eu/wild-config/commit/80e18fb8abdc2502f32431159aa15c45dd9baba3))

## [1.7.3](https://github.com/zone-eu/wild-config/compare/v1.7.2...v1.7.3) (2025-12-08)


### Bug Fixes

* Bump js-yaml from 3.14.1 to 3.14.2 ([#16](https://github.com/zone-eu/wild-config/issues/16)) ([be0cd1c](https://github.com/zone-eu/wild-config/commit/be0cd1c6b785386f65e4f03a6b2fb47dbf944b87))
* **workflow:** ZMSA-46: update workflows ([#17](https://github.com/zone-eu/wild-config/issues/17)) ([88d7a5d](https://github.com/zone-eu/wild-config/commit/88d7a5d76ac74788489e1909b6b57900cd07578c))

## [1.7.2](https://github.com/zone-eu/wild-config/compare/v1.7.1...v1.7.2) (2025-10-16)


### Bug Fixes

* scope package add release workflow ([#14](https://github.com/zone-eu/wild-config/issues/14)) ([f6f5723](https://github.com/zone-eu/wild-config/commit/f6f57237f1ba4dfcdfdd3c2ac9d77c6835705e8a))
