## Single document placement

Let's create a catalogue placement for `Folio::Site` in `MyProject`.

### Create a model

```ruby
# app/models/my_project/catalogue_placement.rb

class MyProject::CataloguePlacement < Folio::FilePlacement::Base
  folio_document_placement :catalogue_placement
end
```

### Create/modify a site decorator

```ruby
# app/decorators/models/folio/site_decorator.rb

Folio::Site.class_eval do
  include Folio::HasAttachments

  has_one_placement(:catalogue, placement: 'MyProject::CataloguePlacement')
end
```

`has_one_placement` creates two relations - `has_one :catalogue_placement` and `has_one :catalogue, through: :catalogue_placement`

### Add the key to console base controller decorator

```ruby
# app/decorators/controllers/folio/console/base_controller_decorator.rb

Folio::Console::BaseController.class_eval do
  private

    def additional_file_placements_strong_params_keys
      %i[
        catalogue_placement_attributes
      ]
    end
end
```