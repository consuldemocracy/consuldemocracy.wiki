Crowdin likes to both:
- Send files that doesn't have any translated strings
- Send empty files without even the locale on top

That breaks rails... and they doesn't seem to care about fixing that.

So whenever we get a Crowdin PR in order to merge it we must:

1. Stop the crowdin integration (pausing it at the settings > integrations page) so they won't overwrite our work meanwhile we're fixing things.
2. `git checkout i18n_master`
3. `git reset master`
4. Remove all empty files with `find config/locales/ -empty -delete; git checkout -- config/locales/custom/.keep` I highly encourange you to create an alias for this on your bash files as `alias clearlocales='find config/locales/ -empty -delete; git checkout -- config/locales/custom/.keep'`
5. Review all `rails.yml files as they replace dashes for month numbers, breaking rails conventions & making it crash with a ` undefined method `unshift' for #<Hash:0x00000005ca7e70>` alike error. You'll have to fix it manually like:  https://github.com/AyuntamientoMadrid/consul/commit/8d4914e25ec2196d292ca7e5483cfbee241f9ed7 
6. `git add -A`
7. `git commit -m "Update translations from Crowdin"`
8. `git push -f`
9. Wait for travis to pass
10. Merge the PR
11. ¡¡¡¡REMEMBER TO TURN ON AGAIN CROWDIN INTEGRATION!!!