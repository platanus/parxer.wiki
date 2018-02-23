You can define 3 kind of validators:

### 1 - File Validators
This validators will run against your xls/csv file. For example:

```ruby
class SuperheroesParser < Parxer::XlsParser
  validate_file(:rows_count, max: 50)
end
```

The built in file validators are:

- **File format** *
  
  ```ruby
  class SuperheroesParser < Parxer::XlsParser
    validate_file(:file_format, allowed_extensions: [:xls, :xlsx]) # [:csv] with CsvParser
  end
  ```
  If you are working with an xls parser and try to upload for example a .doc file, you will get an error.

- **File presence** *
  
  ```ruby
  class SuperheroesParser < Parxer::XlsParser
    validate_file(:file_presence)
  end
  ```
  If you do not upload the file, you will get an error.

- **Rows count**

  ```ruby
  class SuperheroesParser < Parxer::XlsParser
    validate_file(:rows_count, max: 50)
  end
  ```
  If you exceed the number of rows to update (50), you will get an error.

- **Header order**

  ```ruby
  class SuperheroesParser < Parxer::XlsParser
    validate_file(:header_order)
  end
  ```

  The order is defined by the execution order of the `column` method. If you have for example:

  ```ruby
  class SuperheroesParser < Parxer::XlsParser
    validate_file(:header_order)

    column(:name, name: "Name")
    column(:super_power, name: "Super Power")
    column(:publisher, name: "Publisher")
  end
  ``` 

  You will need to upload a xls file with "Name" as first column, "Super Power" as second and "Publisher" as third or you will get an error.

> Validators marked with * are included by default in `XlsParser` and `CsvParser` parsers. 
