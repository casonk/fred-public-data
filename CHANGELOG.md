# Changelog

All notable changes to `fred-public-data` are documented here.

## Unreleased

### Changed
- CI: jobs are skipped when a change cannot affect them (rules in `ci.yml`).

- Add the `Private :: Do Not Upload` classifier so PyPI rejects an upload of this
  distribution; the repository is not published as a package.

- Initial scaffold: portfolio-standard governance, continuity, and contributor baseline files.
- `refresh.py` entry point for FRED series download and visualization pipeline.
- Series catalog in `config/series_catalog.toml`.
