Anti cache keeps parts of cached pages fresh. Uses `localStorage` and AJAX.

## Example - cart and user icon in a menu cell

Add JS

```javascript
// app/assets/javascripts/application.js

//= require folio/anti-cache
```

Add CSS

```sass
// app/assets/stylesheets/application.sass

@import 'folio/anti-cache'
```

Add routes if updating older project (done by the install generator):

```ruby
# config/routes.rb

scope '/:locale', locale: /#{I18n.available_locales.join('|')}/ do
  get '/anti-cache/*name', to: 'anti_cache#show', as: :anti_cache
end
```

Add anti cache controller if updating older project (done by the install generator) and specify what's done for specific cell names:

```ruby
# app/controllers/anti_cache_controller.rb

class AntiCacheController < ApplicationController
  def show
    case params['name']
    when 'my_project/layout/menu'
      render_cell(params['name'])
    else
      head 400
    end
  end

  private

    def render_cell(name)
      render plain: cell(name).show
    end
end
```

Use `[data-anti-cache]` on the root element of the cell. Add indiviudal `[data-anti-cache-item]` on the items you wish to swap. To blur the stale elements, add the `folio-anti-cache-blurred` class name.

```slim
/ app/cells/my_project/layout/menu/show.slim

ul data-anti-cache=anti_cache_path('my_project/layout/menu', locale: I18n.locale)
  li
    a href=root_path
      ' Root

  li
    a href=other_path
      ' Other

  li
    a href=user_path data-anti-cache-item="1" class="folio-anti-cache-blurred"
      = user.name

  li
    a href=cart_path data-anti-cache-item="2" class="folio-anti-cache-blurred"
      - unless options[:page_being_cached]
        ' cart - #{current_cart.item_count}
```

You can use `@page_being_cached` instance variable to render the cells in a "default" state when the page is being cached (i.e. don't use an actual count for the cart icon).