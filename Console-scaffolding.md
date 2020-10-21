Use the generator

```
$ rails g folio:console:scaffold model_name
      create  app/views/model_name
      create  app/views/folio/console/model_name/index.slim
      create  app/views/folio/console/model_name/edit.slim
      create  app/views/folio/console/model_name/new.slim
      create  app/views/folio/console/model_name/_form.slim
       error  active_record [not found]
      create  app/controllers/folio/console/model_name_controller.rb
      create  test/controllers/folio/console/model_name_controller_test.rb
```

and add a route to `routes.rb`.

Default actions are defined in the `Folio::Console::DefaultActions` concern so unless you need something specific, there's no need writing them in the generated controller.