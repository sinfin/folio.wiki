## Prepend custom HTML

Add `app/cells/folio/console/layout/sidebar/_prepended.slim` to your project.

## Append custom HTML

Add `app/cells/folio/console/layout/sidebar/_appended.slim` to your project.

## Prepend menu links

Use `Rails.application.config.folio_console_sidebar_prepended_link_class_names`, preferably in an initializer.

```ruby
# config/initializers/folio.rb

Rails.application.`config.folio_console_sidebar_prepended_link_class_names = %w[
  MyProject::Model
]
```

## Prepend menu links

Use `Rails.application.config.folio_console_sidebar_prepended_link_class_names`, preferably in an initializer.

```ruby
# config/initializers/folio.rb

Rails.application.config.folio_console_sidebar_prepended_link_class_names = %w[
  MyProject::Model
]
```

## Append menu links (before site configuration link)

Use `Rails.application.config.folio_console_sidebar_appended_link_class_names`, preferably in an initializer.

```ruby
# config/initializers/folio.rb

Rails.application.config.folio_console_sidebar_appended_link_class_names = %w[
  MyProject::Model
]
```

## Instert menu links after the "Pages" link

Use `Rails.application.config.folio_console_sidebar_runner_up_link_class_names`, preferably in an initializer.

```ruby
# config/initializers/folio.rb

Rails.application.config.folio_console_sidebar_runner_up_link_class_names = %w[
  MyProject::Model
]
```
