## Steps to do a full Crowdin update:

**In Crowdin:**
1. Click "Pause Sync" and then "Resume" from the [Github section](https://crowdin.com/project/consul/settings#integration).
2. Approve all translations from the [proofreader view](https://www.youtube.com/watch?v=BXFOZ3bkTGc).
3. Click "Build project" from [settings](https://crowdin.com/project/consul/settings#translations).


**In your local machine:**
1. Check a branch from the linked crowding branch (i18n_master) and squash all commits in another branch:
```bash
git fetch
git branch -D i18n_master
git checkout i18n_master
git branch -D i18n_crowdin
git checkout -b i18n_crowdin
git reset $(git merge-base master i18n_crowdin)
git add -A
git commit -m "Update translations from Crowdin"
git push origin -f i18n_crowdin
```
2. Wait for travis build to pass.
3. Merge the PR.
4. Delete the i18n_master branch in Github (Crowdin will regenerate it when necessary).

**Notes:**

If adding a new language:
1. Add it to the available locales in application.rb.
2. Add a fallback rule if a language other than English is more appropriate.