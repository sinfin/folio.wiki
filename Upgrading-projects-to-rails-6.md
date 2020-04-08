Update ruby to 2.6.6 and install bundle.

```
rvm install 2.6.6
gem install bundler
```
Update Gemfile

```ruby
# Gemfile

gem 'rails', '~> 6.0.2.2'
gem 'pg', '~> 1.2.3'
```

Update test environment

```ruby
# config/environments/test.rb

config.cache_classes = false
```

Rename decorators to overrides and add setup to `application.rb`

```ruby
# config/application.rb

overrides = "#{Rails.root}/app/overrides"
Rails.autoloaders.main.ignore(overrides)
config.to_prepare do
  Dir.glob("#{overrides}/**/*_override.rb").each do |override|
    load override
  end
end
```

Change `TargetRubyVersion` in rubocop config

```yaml
# .rubocop.yml

AllCops:
  TargetRubyVersion: 2.6.6
```
