When Crowdin sends a PR with all new translations, we have to look for some problems that may appear:
- Empty files without any translated strings (happens for new languages or not completely translated ones)
- Changes on the `rails.yml` files around the months listing (removing the dashes, or the first empty dash, or transforming dashes into numbers)

Those breaks rails... and take some time to catch.

## Steps to do a full Crowdin Maintenance:

1. Stop the crowdin integration (pausing it at the Settings > Integrations page) so it won't overwrite our work meanwhile we're fixing things by sending additional commits to the `i18n_master` branch that it uses.
2. Check the branch and undo all commits:
```bash
git checkout i18n_master;
git reset master
```
3. Remove all empty files with:
```bash
find config/locales/ -empty -delete; git checkout -- config/locales/custom/.keep
```
4. Manually review all `rails.yml` checking mentioned problems.
5. Add al files, commit and push:
```bash
git add -A
git commit -m "Update translations from Crowdin"
git push -f
```
6. Wait for travis build to pass
7. Merge the PR
8. Turn Crowdin Integration on back again