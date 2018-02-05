In order to create a patch release (for example over v0.11) we'll have to:
## 1. Checkout the tag v0.11 and create a v0.11.1 branch from it
```bash
git checkout tags/v0.11 -b v0.11.1
```

## 2. Cherrypick the commits that applies the hotfix/patch
```bash
git cherry-pick ******COMMIT_HASH*******
```

## 3. Push branch and review diff
```bash
git push
```
And open https://github.com/consul/consul/compare/tags/v0.11...v0.11.1 to carefully review changes that will be published.

## 4. Create release draft
Create a [new release draft](https://github.com/consul/consul/releases/new) and select right branch, title and tag:
![screen shot 2018-02-05 at 22 06 35](https://user-images.githubusercontent.com/983242/35828737-ed9e5e10-0ac0-11e8-8cb9-329636a74519.jpg)

## 5. Ask for a Draft review from a second person

## 6. Publish release 🎉!!

## 7. Announce at:
  - Gitter
  - Slack
  - Twitter
  - Community
  - ???
