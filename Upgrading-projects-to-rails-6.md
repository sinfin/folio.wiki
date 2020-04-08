Update ruby to 2.6.6 and install bundle.

```
rvm install 2.6.6
gem install bundler
```

Update test environment

```ruby
# config/environments/test.rb

config.cache_classes = false
```

Change `TargetRubyVersion` in rubocop config

```yaml
# .rubocop.yml

AllCops:
  TargetRubyVersion: 2.6.6
```
