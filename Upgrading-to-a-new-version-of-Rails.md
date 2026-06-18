:information_source: Only take these steps into account when upgrading to a new major or minor version of Rails. Upgrading to a patch version should be straightforward.

1. Change the `Gemfile` and the `publiccode.yml` file to use the new version of Rails.
2. Run `bundle` so you install the gems. If some gems aren't compatible with the new version of Rails, you'll probably have to upgrade those gems.
3. Run `rails app:update` and carefully check which of the suggested changes should be included and which ones shouldn't. Ignore the "new framework defaults" initializer for now.
4. Start a Rails console, a Rails server, and run one system test. If the application fails to start, find out why and fix it. The [Upgrading Ruby on Rails guide](https://guides.rubyonrails.org/upgrading_ruby_on_rails.html) might be helpful.
5. Edit your development database in `config/database.yml` so it uses a temporal database, and run `rake db:drop db:create db:migrate`, so it generates a new `db/schema.rb` file.
6. Run the test suite and check whether all tests pass. If they don't, find out why and fix it.
7. Check for warnings in the test logs. If there are warnings, find out why and fix them.
8. Search the code for TODO items, and see whether there are comments saying "remove/change when upgrading Rails". Do so if that's the case.
9. Check the official [Upgrading Ruby on Rails guide](https://guides.rubyonrails.org/upgrading_ruby_on_rails.html) to see whether there are other things that should be taking into account when upgrading.
19. Check the settings in the "new framework defaults" initializer one by one. Whenever possible, uncomment the setting. You should use one commit per setting, explaining in the commit message why it's safe to uncomment it.
11. Change the `config/application.rb` so it uses the defaults of the new version of Rails and remove all the uncommented settings from the "new framework defaults" initializer. If there are commented settings in that file, move them to `config/application.rb` and configure them so they keep behaving as in the old version of Rails. Remove the "new framework defaults" initializer.
12. Deploy your branch to a staging environment and check everything is OK.