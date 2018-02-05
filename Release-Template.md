```
In CONSUL we are trying to stick to a release every month! So here is **NEW_RELEASE_NUMBER** release with:

- ⚙️  **COMMENT_A_IMPORTANT_FEATURE_THAT_GOT_IMPROVED**
- 🔴  **MENTION_SECURITY_UPDATES_IF_ANY**
- ⚠️  **MENTION_DEPRECATIONS_IF_ANY**
- 🙌  **PRAISE_SOMETHING_COOL**

Check the [Changelog](https://github.com/consul/consul/blob/master/CHANGELOG.md#0130---2018-02-05) to see all the changes, or just scroll down to "Release changelog". Please take your time reading all referenced PR's and issues to understand new features & changes. We are working on creating a more comprehensive way to digest release features for next releases.

## Updating your fork
Check how to [keep your fork updated](https://consul_docs.gitbooks.io/docs/content/en/forks/update.html#pulling-changes-from-consul), if you're updating from **PREVIOUS_RELEASE_NUMBER** release you can just:
```bash
git checkout master
git pull
git checkout -b upstream
git fetch upstream
git merge **NEW_RELEASE_NUMBER**
```

## Release changelog

**PASTE_HERE_UNRELEASED_SECTION_FROM_CHANGELOG**
```