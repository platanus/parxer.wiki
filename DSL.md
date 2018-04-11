To start working with this gem you need to define the parser rules using de DSL. The first step is to choose from where to inherit. If you want to parse `xls` or `xlsx` you need to inherit from `Parxer::XlsParser` but, if you want to work with `csv`, you'll need to use `Parxer::CsvParser`.

With the DSL you can define:

* [[Columns]]
* [[Validators]]
* [[Formatters]]
* [[Hooks]]

You can see a DSL example in the [[Quick Start]] section.