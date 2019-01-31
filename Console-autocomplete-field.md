Plucks all distinct values for attribute:

```
= f.input :superhero, autocomplete: true
```

You can pass your own collection:

```
= f.input :superhero, autocomplete: ['Batman', 'Spider-Man']
```

Works with traco and `translated_inputs`:

```
== translated_inputs f, :technique, autocomplete: true
```