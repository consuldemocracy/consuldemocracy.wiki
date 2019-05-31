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
2. Make sure the name of the locale is correctly translated in `/config/locales/<language_id>/i18n.yml`.
2. Add a fallback rule if a language other than English is more appropriate.

**Gotchas:**

English is the base language in Crowdin, however we also write translations in Spanish directly in Github. Crowdin expects a single language to be maintained from Github and the other languages from Crowdin. This sometimes creates unaccounted behaviours in the Spanish locale (`es`). So please review carefully the Spanish translations and take into account these points:
  - If a translations is obsolete, go to Crowdin and approve the correct translations for that key.
  - If a translations is missing, add it manually in Crowdin, and sync again with Github clicking on "Sync Now" from the [Crowdin Integrations page](https://crowdin.com/project/consul/settings#integration).