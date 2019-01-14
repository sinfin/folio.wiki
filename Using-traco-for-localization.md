Add `traco` to Gemfile and install.

```ruby
# Gemfile

gem 'traco'
```

Enable folio integration.

```
$ rails generate folio:traco
```

This creates migrations for atoms and nodes and an initializer.