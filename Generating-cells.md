Generate a single view cell.

```
$ ralis g folio:cell articles/box
Running via Spring preloader in process 29974
      create  app/cells/project_namespace/articles/box_cell.rb
      create  app/cells/project_namespace/articles/box/show.slim
      create  test/cells/project_namespace/articles/box_cell_test.rb

```

Place custom stylesheets in `app/cells/project_namespace/articles/box/box.sass`, which get gets loaded automatically.

Place custom js/coffee in `app/cells/project_namespace/articles/box/box.coffee` and require it in `application.js`  - i.e. `//= require project_namespace/articles/box/box`