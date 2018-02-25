We've disabled all rubocop rules by default, and one by one we're enabling them by checking existent conventions in the codebase or opening an internal debate about each controversial ones.

### How you can use rubocop

A. You can configure rubocop on your text editor/IDE using a plugin, but command line usage is okey too.

B. Before creating a PR you can check with rubocop all the files that your branch has modified with a git alias like https://github.com/bertocq/dotfiles/blob/master/.gitconfig#L81 `rud = "!sh -c \"git diff --name-only --diff-filter=d $1..HEAD | grep -E 'rb|rake|Gemfile|ru' | xargs rubocop -a\" -"` This will check your entire PR

### What to do when you see a rubocop offense:

A. Just fix it.

B. If you **don't have time** or is complex to fix:
- **Open an Issue to solve it later on**.
- Explain your reasons in the PR description with a reference to the created issue

C. If you don't agree with the rule for a that **particular occurrence**:
- Add an exception for that file on .rubocop_todo.yml using `rubocop --auto-gen-config` on an individual commit. Or even better is an explicit exception on the line where the offense occurs with something like `# rubocop:disable Lint/RescueException`
- Explain your reasons to make that occurrence an exception on the PR description.

D. If you don't agree with the **rule in general**:
- Comply with the rule fixing the offense and open an issue to discuss about the rule, making a reference in the PR description.


### What will happen when a rubocop offense is not fixed:
- Lazy people may take the "no time to fix" gateway, but it's easier to catch a liar than a one-legged pirate.
- Salty people may usually argue total or partial disagreement with a rule, codebase conventions will prevail over individual opinions most of the time because consistency is important in code readability.