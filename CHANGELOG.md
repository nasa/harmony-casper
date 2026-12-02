# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Common Changelog](https://common-changelog.org/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

### Changed
- Added L1 test files and updated code to process new test files.
- Updated code to set the file creation date-time to the time the file is created. If unset, the default creation time is Jan 1, 1980, 12AM.
- Updated file validation code to use xarray to verify the file is valid and not empty. Was using netcdef4 which failed with HDF5 files

## [1.1.0] - 2026-11-11

## Changed
- Fixed bug related to processing variables with no dimensions. Fixed dimension partitioning where coordinate variables are in
groups.
- Updated to retain coordinate paths to identify coordinate variables that exist in multiple groups.
- Switched to use pyarrow instead of pandas to improve speed.

## [1.0.1] - 2026-09-24

### Changed
- Renamed project to `harmony-casper` to avoid name collision in PyPI. ([#47](https://github.com/nasa/harmony-casper/pull/47))

## [1.0.0] - 2026-09-22

### Added
- Added a GitHub Actions workflow to build and publish releases to PyPI. ([#11](https://github.com/nasa/harmony-casper/issues/11))

- Updated the order of output csv filenames Ensure that the dimensional schemas are processed in a deterministic order. ([#16](https://github.com/nasa/harmony-casper/issues/16))

### Changed
- Implemented new streamlined release workflow. ([#28](https://github.com/nasa/harmony-casper/issues/28))

## [0.2.0] - 2026-03-10

### Changed

- Switched dependency management and packaging from Poetry to uv for faster installs and simplified workflow. ([#12](https://github.com/nasa/harmony-casper/issues/12))
