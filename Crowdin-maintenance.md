Crowdin likes to both:
- Send files that doesn't have any translated strings
- Send empty files without even the locale on top

That breaks rails... and they doesn't seem to care about fixing that.

So whenever we get a Crowdin PR in order to merge it we must:

1. Stop the crowdin integration (pausing it at the settings > integrations page)
2. `git checkout i18n_master`
3. `git reset master`
4. Remove all empty files with `find config/locales/ -empty -delete; git checkout -- config/locales/custom/.keep'` I highly encourange you to create an alias for this on your bash files as `alias clearlocales='find config/locales/ -empty -delete; git checkout -- config/locales/custom/.keep'`
5. `git add -A`
6. `git commit -m "Update translations from Crowdin"`
7. `git push -f`
8. Wait for travis to pass
9. Merge the PR
10. ¡¡¡¡REMEMBER TO TURN ON AGAIN CROWDIN INTEGRATION!!!