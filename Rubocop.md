We've disabled all rubocop rules by default, and one by one we're enabling them by checking existent conventions in the codebase or opening an internal debate about each controversial ones.

### How you can use rubocop

A. You can configure rubocop on your text editor/IDE using a plugin, but command line usage is okey too.

B. Before creating a PR you can check with rubocop all the files that your branch has modified with `git diff --name-only --diff-filter=d master..HEAD | grep -E 'rb|rake|Gemfile|ru' | xargs rubocop -a`

### What to do when you see a rubocop offense:

A. Just fix it.

B. If you don't agree with the rule for a that **particular occurrence**:
- Explain your reasons to make that occurrence an exception on the PR description.

C. If you don't agree with the **rule in general**:
- Comply with the rule fixing the offense and open an issue to discuss about the rule, making a reference in the PR description.
