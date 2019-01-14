## Use the `Folio::HasAtoms` concern.

```ruby
# app/models/my_project/product.rb

class MyProject::Product < ApplicationRecord
  include Folio::HasAtoms
end
```

## Modify the console controller

Add `atoms_strong_params` and use the `sti_atoms` method.

```ruby
# app/controllers/folio/console/my_project/products_controller.rb

module Folio
  class Console::MyProject::ProductsController < Console::BaseController
    ...

    private

      def product_params
        sti_atoms(
          params.require(:my_project_product)
                .permit(:title,
                        :description,
                        *atoms_strong_params)
        )
      end
  end
end
```

