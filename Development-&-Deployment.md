![](https://camo.githubusercontent.com/ce32bc8bc6f477dc49372db64f43891083999df1/68747470733a2f2f73332d75732d776573742d322e616d617a6f6e6177732e636f6d2f696e7374617363726170652f696e7374617363726170656c6f676f2e706e67)
## Development

After checking out the repo, run `bin/setup` to install dependencies. Then, run `rake spec` to run the tests. You can also run `bin/console` for an interactive prompt that will allow you to experiment.

To install this gem onto your local machine, run `bundle exec rake install`. To release a new version, update the version number in `version.rb`, and then run `bundle exec rake release`, which will create a git tag for the version, push git commits and tags, and push the `.gem` file to [rubygems.org](https://rubygems.org).

## Deployment / Build

```
gem build insta_scrape.gemspec
gem push insta_scrape-v.v.v.gem
```