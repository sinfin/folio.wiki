CMS pages consist of atoms. Atoms can be added to any model using the `Folio::HasAtoms` concern. Use `Folio::HasAtoms::Basic` for single locale or `Folio::HasAtoms::Localized` for localized atoms.

```ruby
class ProjectNamespace::Model < ApplicationRecord
  include Folio::HasAtoms::Basic
end
```

## Atom definition

Atom models are subclasses of `Folio::Atom::Base`. Each STI variant defines it's view cell and a set of constants that define its structure. Example:

```ruby
class ProjectNamespace::Atom::Foo < Folio::Atom::Base
  ATTACHMENTS = %i[cover]

  STRUCTURE = {
    title: :string,
    content: :richtext,
    orientation: %w[vertical horizontal]
  }

  ASSOCIATIONS = {
    product: %w[ProjectNamespace::Product],
  }

  def self.cell_name
    'project_namespace/atom/foo'
  end

  def self.console_icon
    :eye
  end
end
```


## Generating atoms

regular atom:

```
$ rails g folio:atom foo
      create  app/models/project_namespace/atom/foo.rb
      create  app/cells/project_namespace/atom/foo_cell.rb
      create  app/cells/project_namespace/atom/foo/show.slim
      create  test/cells/project_namespace/atom/foo_cell_test.rb
```

molecule-forming atom:

```
$ rails g folio:molecule person
      create  app/models/project_namespace/atom/person.rb
      create  app/cells/project_namespace/molecule/people_cell.rb
      create  app/cells/project_namespace/molecule/people/show.slim
      create  test/cells/project_namespace/molecule/people_cell_test.rb
```
