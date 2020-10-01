Resources for test automation with **RSpec**

## Run your tests

Run specific tests by appending the line number of where the example group starts to spec file path preceded by a `:`. The following runs tests for example groups located in `a_spec.rb` file inside the `/spec` directory that start at line 37 and line 87.
```ruby
rspec ./spec/a_spec.rb:37:87
```

- [line number appended to file path | RSpec Core - RSpec - Relish](https://relishapp.com/rspec/rspec-core/docs/command-line/line-number-appended-to-file-path)

If you have followed the best practices of [describing your methods](https://www.betterspecs.org/#describe) with [brief, clear descriptions](https://www.betterspecs.org/#short), organize your tests with [`context`](https://www.betterspecs.org/#contexts), and follow the "[one expectation](https://www.betterspecs.org/#single)" tip, it's possible to use the `-e` option to search for specific strings or even Regex patterns with `-E` to run all the example groups for a method: 

```ruby
rspec ./spec/a_spec.rb -e "GET #edit"
``` 

Or run all the example groups for a particular expectation: 

```ruby
rspec ./spec/a_spec.rb -e "200 OK status"
``` 

- [`--example` option | RSpec Core - RSpec - Relish](https://relishapp.com/rspec/rspec-core/docs/command-line/example-option)

## References
- [**RSpec - Relish**](https://relishapp.com/rspec/), official documentation site for RSpec
- [`rspec-rails`](https://rubydoc.info/gems/rspec-rails/frames) library documentation
- [rspec/rspec-rails GitHub](https://github.com/rspec/rspec-rails)
- [How I learned to test my Rails applications, Part 4: Controller specs | Everyday Rails](https://everydayrails.com/2012/04/07/testing-series-rspec-controllers.html)
- [How We Test Rails Applications | thoughtbot](https://thoughtbot.com/blog/how-we-test-rails-applications)
- [Testing Rails: How expert developers write maintainable tests](https://books.thoughtbot.com/assets/testing-rails.pdf) PDF from thoughtbot
- [Setting up Rails testing with rspec, devise, and the gang | Will Schenk](https://willschenk.com/articles/2015/setting-up-testing/)
- [RSpec cheatsheet in the form of a Rails app | eliotsykes/rspec-rails-examples GitHub](https://github.com/eliotsykes/rspec-rails-examples)
- [RSpec Cheatsheet | eliotsykes GitHub Gist](https://gist.github.com/eliotsykes/5b71277b0813fbc0df56)