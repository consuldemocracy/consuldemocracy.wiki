1. Update Changelog file:
  - Add `## [0.12.0](https://github.com/consul/consul/compare/v0.11...v0.12) - 2018-01-03` bellow `## [Unreleased]...` line (with correct version numbers & date)
  - Add pristine sections to Unreleased:
  ```
	### Added
	### Changed
	### Deprecated
	### Removed
	### Fixed
	### Security
  ```
  - Update version number at Unreleased header link`(https://github.com/consul/consul/compare/v0.12...consul:master)`

2. Update version number at installation controller https://github.com/consul/consul/blob/master/app/controllers/installation_controller.rb#L15

3. Commit changes on both files with "Release vX.XX"

4. Copy Changelog section to Release draft, and type some introductory text.

5. Check every mentioned PR just in case we missed mentioning some important rake task, deprecation, etc..

6. Ask for a Draft review from a second person

7. Publish release 🎉!!

8. Announce at:
  - Slack
  - Twitter
  - Community
  - ?