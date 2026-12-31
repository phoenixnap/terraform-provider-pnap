# Changelog

## [v0.35.0]

### Added
- Added the computed `reserved_ips` attribute to private and public network resources and data sources.

### Changed
- Updated location documentation to reference the current BMC API documentation instead of maintaining static lists of supported locations.
- Updated the phoenixNAP BMC SDK and SDK helper dependencies.

### Fixed
- Updated IP-block waiters to honor configurable Terraform operation timeouts.

### Removed
- Removed support for the deprecated `reset` action in the `pnap_server` resource because the BMC API no longer supports this operation. Remove `action = "reset"` from existing Terraform configurations before upgrading.
