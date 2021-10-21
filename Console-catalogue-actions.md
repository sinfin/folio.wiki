To make catalogue rows selectable via checkboxes whilst adding option to download or export CSV en masse, add `catalogue_collection_actions` option to `folio_console_controller_for`.

So far, `:destroy` and `:csv` are implemented.

Example usage:

```ruby
class Folio::Console::UsersController < Folio::Console::BaseController
  folio_console_controller_for "Folio::User",
                               csv: true,
                               catalogue_collection_actions: %i[destroy csv]
  
  ...
end
```