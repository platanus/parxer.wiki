Once you have defined the behavior of your parser using the [[DSL]], you can use it:

```ruby
parser = SuperheroesParser.new
result = parser.run("/some_path/superhero.xls"); #=> #<Enumerator: ...>
row = result.next
```

### Useful methods

**In parser/file context:**

- `parser.valid_file?`
- `parser.file_error`
- `parser.run`

**In row context:**

- `row.errors?`
- `row.errors`
- `row.attribute_error?(:some_attribute_name)`
- `row.add_attribute(:some_attribute_name)`
- `row.publisher` having a `column(:publisher, name: "Publisher")`
