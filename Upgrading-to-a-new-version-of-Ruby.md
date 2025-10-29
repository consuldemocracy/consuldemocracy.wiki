1. Update the `.ruby-version` file so it uses the new version.
2. Replace every other reference to the old version with the new version, including Docker/CI images, README files, etc.
3. Run the `bundle` command, and make sure the `RUBY_VERSION` and `BUNDLED_WITH` parts of the `Gemfile.lock` file get the right values. The `BUNDLED_WITH` command should have the value of the default version of the Bundler gem in the version of Ruby we're installing.
4. Make sure the parser gem is compatible with the new version of Ruby (if it isn't, you'll get a warning when starting the Rails console); run `bundle update parser` if that isn't the case.
5. Update the `Gemfile` so the `debug` gem uses the version that comes with the new version of Ruby. You can check that at [Ruby Standard Gems](https://stdgems.org/).
6. Update the `Gemfile.lock` so the `erb`, `io-console`, `irb`, `prism`, `psych`, `rdoc`, `reline`, `stringio` and `uri` gems use the version that comes with the new version of Ruby (unless we're already using a more recent version of these gems).
7. (When upgrading to a new major/minor version of Ruby) Check whether there are some Rubocop rules that apply to the new version of Ruby.
8. In the pull request you open, pay particular attention to the test suite logs, since there might be warnings there.

Changes in the code that take advantage of new features included in the new version of Ruby should be addressed in a different pull request.