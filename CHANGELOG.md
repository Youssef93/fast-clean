# Changelog

Notable changes to fast-clean are documented in this file.

## [1.5.4] - 2026-12-14

### Changed

- Updated development dependencies, including Jest and esbuild.
- Updated transitive dependency overrides to address security advisories.
- Improved README documentation and added project badges.

### Added

- Added contribution guidelines.
- Added a code of conduct.
- Added a security policy.
- Added a changelog.

## [1.5.3] - 2025-11-29

### Changed

- Optimized in-place array cleaning using single-pass compaction
  instead of repeated `splice()` calls, reducing worst-case array
  filtering complexity from O(n²) to O(n), excluding recursive
  cleaning costs.
- Improved non-mutating array cleaning through preallocated
  output arrays and indexed writes.
- Streamlined recursive cleaning and skipped unnecessary
  key-override lookups when no overrides are configured.
- Switched the package entry point to a bundled CommonJS build
  generated with esbuild, targeting Node.js 14.
- Restricted published package contents using an explicit file
  allowlist.

### Added

- Added the ISC license file to the repository and published
  package configuration.

## [1.5.2] - 2025-10-03

### Changed

- Optimized object traversal and empty-object detection to avoid
  unnecessary temporary key arrays.
- Improved array iteration, primitive-value handling, and object
  type checks.
- Reduced redundant lookups for `cleanKeys` and `skipKeys`.
- Explicitly declared the TypeScript declaration file and minimum
  supported Node.js version (14) in package metadata.
- Excluded tests from the published package.

### Added

- Added tests for top-level `undefined`, `null`, primitive
  values, and arrays.

[1.5.4]: https://github.com/Youssef93/fast-clean/pull/23
[1.5.3]: https://github.com/Youssef93/fast-clean/pull/20
[1.5.2]: https://github.com/Youssef93/fast-clean/pull/18
