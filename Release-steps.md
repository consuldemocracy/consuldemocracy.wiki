Everybody loves releases :smile:, but there are many things to do and it's easy to miss one. Here's a checklist.

1. Open a pull request updating the CHANGELOG and changing `app/controllers/installation_controller.rb` and `publiccode.yml`. Check pull requests for previous releases for references.
2. Open a pull request to [update Crowdin translations](https://github.com/consuldemocracy/consuldemocracy/wiki/Crowdin-maintenance) and add it to the CHANGELOG.
3. Open a **draft** pull request for [the installer](https://github.com/consuldemocracy/installer/) to install the new version (in that pull request, use the release branch on the `git archive` line for now).
4. Rebase the `demo-staging` branch against the release branch and deploy it to the staging server.
5. Create a new release draft. Check [previous releases](https://github.com/consuldemocracy/consuldemocracy/releases/) for references. **Don't add a tag yet to make sure you don't accidentally publish it**.
6. Prepare the text of the announcement for our slack channel.
7. Check there aren't any new patch releases for the current version of Ruby. Same with Rails and Node.js.
8. Check there aren't any pending security alerts.
9. Create a temporary branch, make a commit introducing linter errors in Ruby, ERB, JavaScript and CSS files, and check that `bundle exec pronto run` is working properly.
10. Comment the code in `config/initializers/sass.rb` and check there aren't any warnings when compiling the assets, other than the ones in external gems or node packages.
11. Rebase the `axe_accessibility_tests` branch against the `master` branch and run the test suite to check there aren't any accessibility regressions.
12. Once it's approved, merge the pull request to update Crowdin translations.
13. Run `i18n-tasks unused -l es` and `i18n-tasks missing -l es` to check Spanish translations are up to date.
14. Check that in the pull request that updates the CHANGELOG there aren't any warnings in our CI when running the tests.
15. For non-patch releases, create new spaces and variants for English and Spanish in the [technical documentation](https://docs.consuldemocracy.org/tech_docs) and configure the github synchronization. This requires creating a new branch with a `docs-` prefix.
16. Once it's approved, update the release date in both the CHANGELOG and publiccode.yml and merge the pull request updating them.
17. Rebase the `demo` branch against the `master` branch and deploy it to the demo server.
18. Check "Create a discussion for this release" in the release draft and select the "Releases" category for that discussion.
19. Update the link to the CHANGELOG in the release draft and publish the release.
20. Edit the release in order to add a link to the release discussion. Check previous releases for references.
21. Update the `git archive` line in the pull request to update the installer so it points to the just-generated tag.
22. Once the tests have passed, merge the pull request to update the installer.
23. Publish a new release for the installer. The version number should be the same as the version number of the new version of Consul.
24. For patch releases, update the [technical documentation](https://docs.consuldemocracy.org/tech_docs) so it includes the new release. For non-patch releases, mark the variant for the new release (created earlier) as default and make sure they appear at the top of the variants list. **Make sure not to overwrite changes done by people editing the documentation via gitbook**.
25. Send an announcement to the slack channel, including a link to the changelog, the release notes and the release discussion.
26. Add a new column to our [Kanban project](https://github.com/orgs/consuldemocracy/projects/2) for the next version and update the "Pull request merged" workflow in the [project workflows](https://github.com/orgs/consuldemocracy/projects/2/workflows).
27. When deleting an old column from the Kanban project, make sure to click on "delete all" before deleting the column itself (if you don't, you'll have to manually remove every pull request that was in that column one by one).
28. Check README.md and README_ES.md for broken or outdated links (Roadmap, Spanish docs index) and update them to match the current GitHub Projects and published documentation.