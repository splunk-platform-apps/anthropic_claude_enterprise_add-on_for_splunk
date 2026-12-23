
# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/) and this project adheres to [Semantic Versioning](http://semver.org/).

## [1.0.2] - 2026-12-23

### Fixed
- `analytics_reports`: "Collect per-user usage" and "Collect per-user cost" fetched only the first page of results and ignored `next_page`, silently dropping every row past the first page. Both reports now follow the cursor until all rows in the collection window are ingested.
- `analytics_reports`: the activity summaries were read from a `summaries` key, but the API returns them under `data`, so no summary events were ingested. They are now read from `data` and follow `next_page`.
- `ADDON_VERSION` in `constants.py` reported `1.2.4`; it now matches the add-on version.

### Changed
- The per-user usage and cost reports request 500 rows per page (previously 100) to reduce the number of API calls.

## [1.0.1] - 2026-12-14

### Fixed
- `compliance_activities`, `compliance_directory` and `compliance_content` input helpers imported the `analytics_reports` module, so all three ran the analytics collector and no compliance data was ingested.

## [1.0.0] - 2026-10-29

### Added
- Initial release of the Anthropic Claude Enterprise Add-on for Splunk.
