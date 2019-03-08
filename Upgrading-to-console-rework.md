## Replace Node with Page

Replace all occurances of `Folio::Node` (and `Folio::Category`, `Folio::NodeTranslation`) with `Folio::Page`.

Don't forget to check for model/controller decorators.

## Update routes

If not using ancestry, use

```ruby
scope '/:locale', locale: /en/ do
  resources :pages, only: [:show], path: ''
end
```

Replace `nested_page_path(page)` with `url_for(page)`.