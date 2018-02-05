Before you go into creating the release, check:
- You've merged the current PR from Crowdin to add all translated new strings (if exists). Check https://github.com/consul/consul/wiki/Crowdin-maintenance for more info about managing the current issues with Crowdin.
- You've merged the PR's that close all planned issues for the release milestone. If not... move issues to next release milestone.
- You've updated the Unreleased section of the Changelog with all merged PR's.
- You've carefully reviewed all merged PR's in case some deprecation warnings or rake tasks to be run are missing in the release notes.

To make a new release (**v0.12** for example...)

1. Update [CHANGELOG.md](https://github.com/consul/consul/blob/master/CHANGELOG.md) file:
   1. Update the version number in the link of the **Unreleased** header `## [Unreleased](https://github.com/consul/consul/compare/v0.12...consul:master)`
   2. Create a header for the new version just bellow the **Unreleased** header like:
      `## [0.12.0](https://github.com/consul/consul/compare/v0.11...v0.12) - 2018-01-03` (with correct version numbers & date)
   3. Add pristine sections under the **Unreleased** header
     ```
    	### Added
    	### Changed
    	### Deprecated
    	### Removed
    	### Fixed
    	### Security
     ```
   4. At the bottom of the file update the versions list by changing the latest version number at:
   	```
      [Unreleased]: https://github.com/consul/consul/compare/v0.12...consul:master
    ```
    and adding a new line bellow it:
    ```
	[0.12.0]: https://github.com/consul/consul/compare/v0.11...v0.12
    ```

2. Update version number at installation controller https://github.com/consul/consul/blob/master/app/controllers/installation_controller.rb#L15

3. Commit changes on both files with "Release v0.12"

4. Copy content from release section of the [Changelog](https://github.com/consul/consul/blob/master/CHANGELOG.md) to create [a new Release draft](https://github.com/consul/consul/releases/new), and write some introductory text.

5. Check every mentioned PR in the changelog, just in case we missed mentioning some important rake task, deprecation, etc..

6. Ask for a Draft review from a second person

7. Publish release 🎉!!

8. Announce at:
  - Gitter
  - Slack
  - Twitter
  - Community
  - ???

9. Create a new milestone (v0.13 in this case) with the issues & PR's to be included on that release, and plan to complete it for no longer than 1 month later. (like https://github.com/consul/consul/milestone/6)

10. Create an issue for next (0.13) release, and announce it to gather input from community about what should go in. (like https://github.com/consul/consul/issues/2232)