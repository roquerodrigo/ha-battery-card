# Changelog

## [1.4.0](https://github.com/roquerodrigo/ha-battery-card/compare/v1.3.1...v1.4.0) (2026-11-30)

### New features

- The card and its editor are now available in German, including regional variants such as de-DE. ([#42](https://github.com/roquerodrigo/ha-battery-card/pull/42))

### Bug fixes

- Regional Slovak locales such as sk-SK now use the Slovak translation instead of falling back to English. ([#42](https://github.com/roquerodrigo/ha-battery-card/pull/42))

## [1.3.1](https://github.com/roquerodrigo/ha-battery-card/compare/v1.3.0...v1.3.1) (2026-11-25)

### Bug fixes

- Battery sensors hidden in Home Assistant are no longer listed by automatic discovery; entities listed explicitly under entities are still shown. ([#39](https://github.com/roquerodrigo/ha-battery-card/pull/39))

## [1.3.0](https://github.com/roquerodrigo/ha-battery-card/compare/v1.2.0...v1.3.0) (2026-11-25)

Battery tiles now use Home Assistant's native tile components, and the visual editor no longer locks the warning level.

### New features

- The warning field in the visual editor can be left empty, and its helper text shows the level currently in use. ([#37](https://github.com/roquerodrigo/ha-battery-card/pull/37))

### Improvements

- Batteries are now shown as tiles built from Home Assistant's native tile components, so the card looks and behaves like the built-in tile cards, with ripple, focus ring and keyboard activation. ([#35](https://github.com/roquerodrigo/ha-battery-card/pull/35))
- Tile icons now follow the sensor's icon in Home Assistant, including custom icons, and levels use your number format; unavailable sensors read as Unavailable. ([#35](https://github.com/roquerodrigo/ha-battery-card/pull/35))
- The warning level now uses the theme's medium battery color, and unavailable sensors use the theme's unavailable color. ([#35](https://github.com/roquerodrigo/ha-battery-card/pull/35))

### Bug fixes

- The visual editor no longer fixes the warning level when you edit other fields, so changing the low threshold keeps moving the warning level as in YAML. ([#37](https://github.com/roquerodrigo/ha-battery-card/pull/37))

## [1.2.0](https://github.com/roquerodrigo/ha-battery-card/compare/v1.1.2...v1.2.0) (2026-08-24)


### Features

* **hacs:** attach the card bundle to every release ([a533a48](https://github.com/roquerodrigo/ha-battery-card/commit/a533a48b8d8cb04d337e92a0edc61410e35a9c08))

## [1.1.2](https://github.com/roquerodrigo/ha-battery-card/compare/v1.1.1...v1.1.2) (2026-08-07)


### Bug Fixes

* preserve unknown config keys and cleared fields in the visual editor, escape user-provided text ([2762b5b](https://github.com/roquerodrigo/ha-battery-card/commit/2762b5b83cdc7d09b3d9a7ff85da714c88258b02))
* validate the "warning" option ([faa6e32](https://github.com/roquerodrigo/ha-battery-card/commit/faa6e327de74fae0caf8c902431400e5b61c86d7))


### Code Refactoring

* expand abbreviated variable names ([6e46873](https://github.com/roquerodrigo/ha-battery-card/commit/6e46873619efdf537714cea17a6c1e3afe1301b9))


### Documentation

* add CLAUDE.md ([c5d4366](https://github.com/roquerodrigo/ha-battery-card/commit/c5d4366ad4a0b7053490600e49a831f72fcb7f29))
* make CLAUDE.md self-contained and current ([5ca7661](https://github.com/roquerodrigo/ha-battery-card/commit/5ca766135ba857f28b3b092a1a02e5134383238d))


### Continuous Integration

* add CodeQL analysis for JavaScript ([76a0eaa](https://github.com/roquerodrigo/ha-battery-card/commit/76a0eaad53ac39b2126122f625805d1fed2021da))
* assign open issues and pull requests to the repository owner ([77f45bd](https://github.com/roquerodrigo/ha-battery-card/commit/77f45bde1a6d29dea9628da114eacccbe7404f94))
* call the shared auto-assign workflow instead of duplicating it ([fa9bab3](https://github.com/roquerodrigo/ha-battery-card/commit/fa9bab3d01a00ba169dbcc6a0dc14c378c9a4004))
* run checks on pull requests targeting any branch ([3e3437b](https://github.com/roquerodrigo/ha-battery-card/commit/3e3437bdde69a8cbe4b200a9a5fe06bc79d1cff4))
* run checks on pull requests targeting any branch ([b5c400a](https://github.com/roquerodrigo/ha-battery-card/commit/b5c400a905cb8531d93cb5dc44311ac8d876e991))
* split the CI workflow into one file per concern ([d9ba5b9](https://github.com/roquerodrigo/ha-battery-card/commit/d9ba5b9f813f3af0f1f749bc24e31ba207aa27fc))
* syntax-check the card JavaScript ([38d48d5](https://github.com/roquerodrigo/ha-battery-card/commit/38d48d56532cacc167fc53a1d6bab7b75c7135b8))


### Miscellaneous Chores

* drop an ESLint directive with no ESLint configured ([a4ffbb7](https://github.com/roquerodrigo/ha-battery-card/commit/a4ffbb7d857fa5d77a566c03f312d71ce386dd89))
* generic .gitignore and explicit minimum HACS version ([d6947a1](https://github.com/roquerodrigo/ha-battery-card/commit/d6947a10dd0292bb1819a009b4ebaab38b1a7389))
* move CI to the shared workflows repository ([a5add81](https://github.com/roquerodrigo/ha-battery-card/commit/a5add81d2296d3734d321ba6b1003afcb70bcf62))
* release on every conventional commit type ([a368885](https://github.com/roquerodrigo/ha-battery-card/commit/a368885cd7e0a726de1274af7a122dfdd85dd85b))

## [1.1.1](https://github.com/roquerodrigo/ha-battery-card/compare/v1.1.0...v1.1.1) (2026-07-15)


### Bug Fixes

* guard against duplicate custom element registration ([dca0b28](https://github.com/roquerodrigo/ha-battery-card/commit/dca0b28eb0acf69b05a5a02547200e3ee7738854))

## [1.1.0](https://github.com/roquerodrigo/ha-battery-card/compare/v1.0.0...v1.1.0) (2026-07-05)


### Features

* Battery Card — Lovelace custom card for Home Assistant ([6c55d1c](https://github.com/roquerodrigo/ha-battery-card/commit/6c55d1ce2df4a8fe184f341e0b65e1b20e292dcb))


### Documentation

* add My Home Assistant button to open the repo in HACS ([46dd5bd](https://github.com/roquerodrigo/ha-battery-card/commit/46dd5bd82f277c3d82e5220ff23cb044e5f98df5))
* add real card screenshots and drop HACS images ignore ([466dba0](https://github.com/roquerodrigo/ha-battery-card/commit/466dba0a77e87d62235b07ebbcbb3399a3b80098))
* move badges and My Home Assistant button to the top ([f82e93e](https://github.com/roquerodrigo/ha-battery-card/commit/f82e93ef5309de21a03c6e8637c7c00cf1fa6803))
