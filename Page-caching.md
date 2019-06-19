Setup page caching

```ruby
# config/environments/production.rb

config.action_controller.perform_caching = true
config.action_controller.page_cache_directory = Rails.root.join('public', 'cached_pages')
```

Cache controller actions

```ruby
# app/controllers/home_controller.rb

class HomeController < ApplicationController
  caches_page :index

  def index
    @page = MyProject::Page::Homepage.instance
    set_meta_variables(@page)
  end
end
```

Update nginx config

```
# Index HTML Files
if (-f $document_root/cached_pages/$uri/index.html) {
  rewrite (.*) /cached_pages/$1/index.html break;
}

# Other HTML Files
if (-f $document_root/cached_pages/$uri.html) {
  rewrite (.*) /cached_pages/$1.html break;
}

# All
if (-f $document_root/cached_pages/$uri) {
  rewrite (.*) /cached_pages/$1 break;
}
```

Add folio clear task to schedule

```ruby
# config/schedule.rb

every 1.minute do
  rake 'folio_cache:conditional_clear'
end
```

Update `whenever_roles` in deploy config

```ruby
# config/deploy.rb

set :whenever_roles, [:app, :cron]
```

Set server names

```ruby
# config/initializers/folio.rb

Rails.application.config.folio_server_names = %w[my.app.server my.worker.server]
```

Don't forget to override `self.clears_page_cache_on_save?` on relevant models

```ruby
def self.clears_page_cache_on_save?
  false
end
```