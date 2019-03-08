## Replace Node with Page

Replace all occurances of `Folio::Node` (and `Folio::Category`, `Folio::NodeTranslation`) with `Folio::Page`.

## Update routes

If not using ancestry, use

```ruby
scope '/:locale', locale: /en/ do
  resources :pages, only: [:show], path: ''
end
```