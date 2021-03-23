⚠️ **If you're creating a patch release go for [Patch release steps](https://github.com/consul/consul/wiki/Patch-release-steps) guide** 

Before you go into creating the release, check:
- You've merged the current PR from Crowdin to add all translated new strings (if exists). Check https://github.com/consul/consul/wiki/Crowdin-maintenance for more info about managing the current issues with Crowdin.
- You've merged the PR's that close all planned issues for the release milestone.
- You've updated the Unreleased section of the Changelog with all merged PR's.
- You've carefully reviewed all merged PR's in case some deprecation warnings or rake tasks to be run are missing in the release notes.

To make a new release (**v0.12** for example...)

## 0. Configure the github_changelog_generator gem

:warning: We're having issues with the github_changelog_generator gem; it only seems to add part of the merged pull requests. Another option is to install the [github_fast_changelog](https://github.com/jhawthorn/github_fast_changelog) gem and run `export GITHUB_ACCESS_TOKEN=my_github_token; git rev-list current_version...master | github_fast_changelog consul/consul >> CHANGELOG.md` (replace `my_github_token` and `current_version` with your token and the tag for the previous release).

- Add a personal Github token to the `secrets.yml` in the `development` block:

```
github_changelog_token: "your_token"
```

- Update the Release version in `Rakefile`:

```
config.since_tag = 'v0.15'
config.future_release = 'v0.16'
```

- Run the rake task:

```
bin/rake changelog
```

## 1. Update [CHANGELOG.md](https://github.com/consul/consul/blob/master/CHANGELOG.md) file:
   1. Restructure the PRs in the generate changelog into sections (budgets, proposals, styles, etc). Check out previous releases for reference
   1. Update the version number for the new release at the top of the file: `[0.14.0]: https://github.com/consul/consul/compare/v0.13...v0.14`

## 2. Update version number for consul.json

At installation controller https://github.com/consul/consul/blob/master/app/controllers/installation_controller.rb#L15

## 3. Commit changes on both files with "Release v0.12"

## 4. Create Release Draft

Go [create a new Release draft](https://github.com/consul/consul/releases/new) with [the template](https://github.com/consul/consul/wiki/Release-Template/_edit), and fill some introductory text about important release details.

## 5. Check every mentioned PR in the changelog

Just in case we missed mentioning some important rake task, deprecation, etc..

## 6. Ask for a Draft review from a second person

## 7. Publish release 🎉!!

## 8. Update the [installer](https://github.com/consul/installer) so it installs the released version

## 9. Announce at:
  - Gitter
  - Slack
  - Twitter
  - Community

