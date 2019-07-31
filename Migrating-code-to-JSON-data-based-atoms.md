* Replace `atom.data` with `atom` in cell tests.
* Replace `:redactor` with `:richtext` in `STRUCTURE` definitions
* Move attachments keys (cover/images/document/documents) to a new `ATTACHMENTS` constant

```ruby
# before
STRUCTURE = {
  cover: true,
  title: :string,
}

# after
ATTACHMENTS = %i[
  cover
]

STRUCTURE = {
  title: :string,
}
```