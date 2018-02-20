If you have a fork actively used on production there are many scenarios for you to contribute back to consul:

# Prerequisites:
### A. Add consul as remote
In case you don't have consul as a remote on your repo, just add it with:
```bash
git remote add upstream git@github.com:consul/consul.git
```

### B. Have a branch called "upstream" that mirrors consul#master
Just fetch the remote and track consul#master branch but with `upstream` name to avoid conflicts with your own `master` branch:
```bash
git fetch upstream
git branch --track upstream upstream/master
```
If you already had the `upstream` branch created mirroring consul#master just update it with:
```bash
git fetch upstream
git rebase upstream/master
```

# Scenarios:
## 1. You've an existing feature on your codebase
This is the most delicate scenario, as the feature you've may be a bit coupled with any other custom features and hard to be "extracted"

1. Start a feature branch from [your `upstream` branch](https://github.com/consul/consul/wiki/Contributing-to-Consul-from-a-fork#b-have-a-branch-called-upstream-that-mirrors-consulmaster) and cherry-pick commits on it, or just manually make the changes that complete the feature you want to contribute to consul. This way you'll guarantee that in a diff between your branch and consul#master only the relevant changes will be includd.

2. Once you've complete the work you can open a PR against consul#master.

## 2. You're planning to do a feature
This is the best scenario and perfect opportunity to make a contribution, but that doesn't mean you'll have to wait until your PR will get merged into consul an appear in the next release! Lets get started:

1. Check if there's an [open issue](https://github.com/consul/consul/issues?q=is%3Aissue+is%3Aopen+sort%3Aupdated-desc) about the same topic and comment on it if so. If there isn't, [create one](https://github.com/consul/consul/issues/new) explaining all the requirements and background for the feature, maybe we've that planned already or can give you some input about how we would implement that or accommodate the feature in the codebase. *This step is optional, but recommended*

2. Start a feature branch from [your `upstream` branch](https://github.com/consul/consul/wiki/Contributing-to-Consul-from-a-fork#b-have-a-branch-called-upstream-that-mirrors-consulmaster) and work on top of it completing your feature.

3. On this point you can merge your feature branch on to your own master branch and check your feature on your pre-production and production environments, to be 100% sure it works for your needs... just in case it needs some extra fine tuning changes.

4. Last but not least, open a PR from your feature branch against consul#master branch stating that it's a backport from your fork and even linking to your fork's installation urls and adding screenshots ❤️. The more info you add the easier it will be to review, approve and merge 🎉. It may even get some improvements from the core team and once its merged and included in the next release you'll be able to cleanup that changes diff between your fork and consul 👏 