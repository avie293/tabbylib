# Changelog

## Unreleased

## 3.0.1 - 2026-12-10

|         | Fabric | NeoForge |
|---------|--------|----------|
| 26.4    | Yes    | Yes      |

### Fixed
- Fixed a crash on NeoForge when joining a world, caused by the suggestions of the `/tabbylib` command

## 3.0.0 - 2026-12-08

|         | Fabric | NeoForge |
|---------|--------|----------|
| 26.4    | Yes    | Yes      |

### Changed
- Updated to Minecraft 26.4
- Fabric Loader 0.20.1 or newer and NeoForge 26.4.0.0-beta or newer are now required

## 2.0.1 - 2026-11-02

|         | Fabric | NeoForge |
|---------|--------|----------|
| 26.3    | Yes    | Yes      |

### Added
- Added NeoForge support
### Changed
- Redesigned the config screens
- Deprecated `TabbyConfig#modContainer()`, which only works on Fabric; use `getDisplayName()` and `getVersion()` instead
### Performance
- Improved the performance of the config screens
