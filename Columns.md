To map a xls/csv column you need to execute the `column` method. So, if you have the following definition:

```ruby
class SuperheroesParser < Parxer::XlsParser
  column(:superhero, name: "Super Hero Name")
end
```

you will be able to access the "Super Hero Name" for each row like this:

```ruby
parser = SuperheroesParser.new
result = parser.run("/some_path/superhero.xls"); #=> #<Enumerator: ...>
row = result.next

row.superhero #=> "Wolverine" 
```

In `column` context you can define:

* [[Validators]]
* Formatters
