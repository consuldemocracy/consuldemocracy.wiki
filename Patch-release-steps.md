In order to create a patch release (for example over v0.11) we'll have to:
## 1. Checkout the tag v0.11 and create a v0.11.1 branch from it
```bash
git checkout tags/v0.11 -b v0.11.1
```

## 2. Cherrypick the commits that applies the hotfix/patch
```bash
git cherry-pick ******COMMIT_HASH*******
```

## 3. Create a release on that branch

## 4. Publish the release and make announcements