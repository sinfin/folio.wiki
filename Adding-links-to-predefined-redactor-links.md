Add the classes and path procs as well as rails paths to console links controller decorator

```ruby
# app/decorators/controllers/folio/console/links_controller_decorator.rb

Folio::Console::LinksController.class_eval do
  private

    def additional_links
      {
        MyProject::Product => Proc.new { |product| main_app.my_project_products_path(product) },
      }
    end

    def rails_paths
      {
        root_path: Homepage.model_name.human,
      }
    end
end
```