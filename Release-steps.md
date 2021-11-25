⚠️ **If you're creating a patch release go for [Patch release steps](https://github.com/consul/consul/wiki/Patch-release-steps) guide** 

Before you go into creating the release, check:
- You've merged the current PR from Crowdin to add all translated new strings (if exists). Check https://github.com/consul/consul/wiki/Crowdin-maintenance for more info about managing the current issues with Crowdin.
- You've merged the PR's that close all planned issues for the release milestone.
- You've updated the Unreleased section of the Changelog with all merged PR's.
- You've carefully reviewed all merged PR's in case some deprecation warnings or rake tasks to be run are missing in the release notes.

To make a new release (**v0.12** for example...)

## Previous step: Check consistent interpolations

Since interpolations with non-existing parameters has caused a few 500 errors in the past, it's interesting to check it before releasing a new version. Here's a script which deals with inconsistencies in the name of the folders (for example, the locale `de` is in the folder `de-DE`):

```bash
#!/bin/bash
all_locales=(ar ast ban ber bg bn bs ca cs da de el en en-GB en-US es es-PE eu fa fi fil fr gd gl he hr hu id it ka mk nl nn nn oc pap pl pt pt-BR ro ru sh si sl so sq sr sr-CS sv-FI sv sw th tl tr uk-UA val yi zh-CN zh-TW)
fake_locales_folders=(   ban    ber    bg    bn    bs    cs    da    de    el    eu    fa    fi    fil    gd    hr    hu    id    ka    mk    oc    pap     pl    ro    sh    si    sl    so    sq    sv    sw    th    tl    tr    yi)
to_hack_locales_folders=(ban-ID ber-DZ bg-BG bn-BD bs-BA cs-CZ da-DK de-DE el-GR eu-ES fa-IR fi-FI fil-PH gd-GB hr-HR hu-HU id-ID ka-GE mk-MK oc-FR pap-pap pl-PL ro-RO sh-HR si-LK sl-SI so-SO sq-AL sv-SE sw-KE th-TH tl-PH tr-TR yi-DE)

# Move fake locales folders to real ones
for((i=0;i<${#fake_locales_folders[@]};i++))
do
  echo "Move fake locales folders to real ones"
  mv config/locales/${fake_locales_folders[$i]} config/locales/${to_hack_locales_folders[$i]}
  echo "Moved folder from: config/locales/${fake_locales_folders[$i]} to config/locales/${to_hack_locales_folders[$i]}"
done

# Move real locales folders to fake ones
for((i=0;i<${#to_hack_locales_folders[@]};i++))
do
  echo "Move real locales folders to fake ones"
  mv config/locales/${to_hack_locales_folders[$i]} config/locales/${fake_locales_folders[$i]}
  echo "Moved folder from: config/locales/${to_hack_locales_folders[$i]} to config/locales/${fake_locales_folders[$i]}"
done

# # Run some i18n-tasks for all existing languages
for locale in ${all_locales[@]}
do
  echo "Checking locale: $locale"
  # i18n-tasks missing -l $locale
  # i18n-tasks unused -l $locale
  i18n-tasks check-consistent-interpolations -l $locale
done
```



## 0. Configure the github_changelog_generator gem

:warning: We're having issues with the github_changelog_generator gem; it only seems to add part of the merged pull requests. Another option is to install the [github_fast_changelog](https://github.com/jhawthorn/github_fast_changelog) gem and run `export GITHUB_ACCESS_TOKEN=my_github_token; git rev-list current_version...master | github_fast_changelog consul/consul >> CHANGELOG.md` (replace `my_github_token` and `current_version` with your token and the tag for the previous release).

- Add a personal Github token to the `secrets.yml` in the `development` block:

```
github_changelog_token: "your_token"
```

- Update the Release version in `Rakefile`:

```
config.since_tag = "1.1.0"
config.future_release = "1.2.0"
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

