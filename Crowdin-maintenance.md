When Crowdin sends a PR with all new translations, we have to look for some problems that may appear:
- Changes on the `rails.yml` files around the months listing ([invalid translations for day, month, year](https://github.com/consul/consul/pull/2961/commits/0628a663aa6e7ecd306f111034a8267aaddfd1cc))

Those will raise an exception :relieved:

## Steps to do a full Crowdin Maintenance:

1. Check a branch from the linked crowding branch (i18n_master) and squash all commits in another branch:
```bash
git fetch
git checkout i18n_master
git checkout -b i18n_crowdin
git reset $(git merge-base master i18n_crowdin)
```
2. Manually review all `rails.yml` checking mentioned problems.
3. Add al files, commit and push:
```bash
git add -A
git commit -m "Update translations from Crowdin"
```
4. Wait for travis build to pass
5. Merge the PR
6. Sync branch `i18n_master` with `master`

Note: 
If adding a new language:
1. Add it to the available locales in application.rb
2. Add a fallback rule if a language other than English is more appropriate