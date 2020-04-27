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

**Remove all references to autoloaded paths from initializers!** Do not i.e. set values based on `folio::Site.instance`, as it breaks zeitwerk autoloading.

Rename decorators to overrides and add setup to `application.rb` to work with zeitwerk.

```sh
cd root_of_the_project || exit 1
mv app/decorators app/overrides
for f in app/overrides/**/*_decorator.rb; do newname="${f/_decorator.rb/_override.rb}"; mv $f $newname; done
```

```ruby
# config/application.rb

#...
module Dummy
  class Application < Rails::Application
    #..
    config.load_defaults 6.0
    #...
    overrides = "#{Rails.root}/app/overrides"
    Rails.autoloaders.main.ignore(overrides)
    Rails.autoloaders.main.ignore("#{::Folio::Engine.root}/app/lib/folio/console/simple_form_components")
    Rails.autoloaders.main.ignore("#{::Folio::Engine.root}/app/lib/folio/console/simple_form_inputs")
    config.to_prepare do
      Dir.glob("#{overrides}/**/*_override.rb").each do |override|
        load override
      end

      Dir.glob("#{::Folio::Engine.root}/app/lib/folio/console/simple_form*/**.rb").each do |sf|
        load sf
      end
    end
  end
end
```

Change `TargetRubyVersion` in rubocop config

```yaml
# .rubocop.yml

AllCops:
  TargetRubyVersion: 2.6.6
```
