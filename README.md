<div align="center">

# RuboCop SafeTodoSearcher

<p align="center">
  <a href="https://rubygems.org/gems/rubocop-safe_todo_searcher"><img src="https://img.shields.io/gem/v/rubocop-safe_todo_searcher?style=flat-square&amp;label=gem&amp;color=319e8c&amp;logo=rubygems&amp;logoColor=white" alt="RubyGems version"></a>
  <a href="https://rubygems.org/gems/rubocop-safe_todo_searcher"><img src="https://img.shields.io/gem/dt/rubocop-safe_todo_searcher?style=flat-square&amp;label=downloads&amp;color=4d69af" alt="Total RubyGems downloads"></a>
  <a href="rubocop-safe_todo_searcher.gemspec"><img src="https://img.shields.io/badge/Ruby-2.6%2B-cc342d?style=flat-square&amp;logo=ruby&amp;logoColor=white" alt="Ruby &gt;= 2.6.0"></a>
  <a href="https://github.com/ydah/rubocop-safe_todo_searcher/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/rubocop-safe_todo_searcher/ci.yml?style=flat-square&amp;branch=main&amp;label=CI" alt="CI status"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-356aa0?style=flat-square" alt="MIT license"></a>
</p>

<p align="center">
  <a href="https://github.com/ydah/rubocop-safe_todo_searcher/actions/workflows/codeql.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/rubocop-safe_todo_searcher/codeql.yml?style=flat-square&amp;branch=main&amp;label=CodeQL" alt="CodeQL status"></a>
  <a href="https://www.rubydoc.info/gems/rubocop-safe_todo_searcher/0.1.3"><img src="https://img.shields.io/badge/documentation-reference-317a66?style=flat-square" alt="Documentation"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/changelog-history-626b80?style=flat-square" alt="Changelog"></a>
  <a href="https://github.com/ydah/rubocop-safe_todo_searcher/issues"><img src="https://img.shields.io/github/issues/ydah/rubocop-safe_todo_searcher?style=flat-square&amp;label=issues" alt="Open issues"></a>
  <a href="https://codeclimate.com/github/ydah/rubocop-safe_todo_searcher/maintainability"><img src="https://api.codeclimate.com/v1/badges/38a1dd096ef8135421af/maintainability" alt="Maintainability"></a>
</p>

<p align="center">
  <a href="#installation">Installation</a> · <a href="#usage">Usage</a> · <a href="#development">Development</a> · <a href="#contributing">Contributing</a> · <a href="#license">License</a>
</p>

</div>

Search `rubocop_todo.yml` to see if there are any cop that can be resolved with auto correct.\
If you want to know if the pending remarks in your `rubocop_todo.yml`can be deleted automatically, please use it.

## Installation

Add this line to your application's Gemfile:

```ruby
gem 'rubocop-safe_todo_searcher'
```

And then execute:

```command
bundle install
```

## Usage

After installation, run the following on the command line.

```command
bundle exec rubocop-safe_todo_searcher
```

## Development

After checking out the repo, run `bin/setup` to install dependencies. Then, run `rake spec` to run the tests. You can also run `bin/console` for an interactive prompt that will allow you to experiment.

To install this gem onto your local machine, run `bundle exec rake install`. To release a new version, update the version number in `version.rb`, and then run `bundle exec rake release`, which will create a git tag for the version, push git commits and the created tag, and push the `.gem` file to [rubygems.org](https://rubygems.org).

## Contributing

1. Fork it
2. Create your feature branch (`git checkout -b my-new-feature`)
3. Test it (`rake spec`)
4. Commit your changes (`git commit -am 'Add some feature'`)
5. Push to the branch (`git push origin my-new-feature`)
6. Send a pull request :)

## License

The gem is available as open source under the terms of the [MIT License](https://opensource.org/licenses/MIT).

## Code of Conduct

Everyone interacting in the RuboCop::SafeTodoSearcher project's codebases, issue trackers, chat rooms and mailing lists is expected to follow the [code of conduct](https://github.com/ydah/rubocop-safe_todo_searcher/blob/master/CODE_OF_CONDUCT.md).
