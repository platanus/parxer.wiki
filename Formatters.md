After run the column validators and if the cell is valid, the formatters will be applied.

You can define formatters in 2 ways:

1. **As `column` option**:

    ```ruby
    class SuperheroesParser < Parxer::XlsParser
      column(:alive, name: "Alive", format: :boolean)
    end
    ```

2. **With the `format_with` method**:

    ```ruby
    class SuperheroesParser < Parxer::XlsParser
      column(:name, name: "Name") do
        format_with do
          value.upcase
        end
      end
    end
    ```
According to the previous examples, if you have a xls file with "1" as "Alive" value and "Leandro" as "Name" value, you will get

```ruby
parser = SuperheroesParser.new
result = parser.run("/some_path/superhero.xls"); #=> #<Enumerator: ...>
row = result.next

row.name #=> "LEANDRO"
row.alive #=> true
```



