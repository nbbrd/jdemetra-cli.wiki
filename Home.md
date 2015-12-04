#Overview

The commands follow the conventional Unix option syntaxes with short and long options.

Short options:
- begin with a single hyphen (-) followed by a single letter or digit, or question mark (?), or dot (.)  
`$ spreadsheet2ts data.xlsx -v -f`
- can be clustered in a single argument  
`$ spreadsheet2ts data.xlsx -vf`
- can accept single arguments  
`$ spreadsheet2ts data.xlsx -o result.xml`

Long options:
- begin with two hyphens (--), followed by multiple letters, digits, hyphens, question marks, or dots  
`$ spreadsheet2ts data.xlsx --verbose`
- can accept single arguments  
`$ spreadsheet2ts data.xlsx --aggregation Sum`
- can be abbreviated so long as the abbreviation is unambiguous  
`$ spreadsheet2ts data.xlsx --agg Sum`
- can use a single hyphen instead of a double so long as it doesn't introduce ambiguity  
`$ spreadsheet2ts data.xlsx -a Sum`

The command-line help can be triggered by using the option `-?`.

By default, most commands print the result on the standard output. This behavior is useful for combining commands.  
`$ spreadsheet2ts data.xslx | ts2outliers -o result.xml -f`

Two commands can be chained provided that the output of the first can be used as input by the second. See below for a description of the I/O

#Available commands

Command | description |input | output
------- | ----------- |----- | ------
terror | Check of the last observations | tsxml, json | _csv_
ts2outliers | Anomaly detection | tsxml, json | _specific xml_
ts2chart | Chart generation | tsxml, json | _chart_
ts2dstats | Descriptive statistics | tsxml, json | _specific xml_
ts2sa | Seasonal adjustment | tsxml,json | saxml, json(sa)
ts2seasonalitytests | Seasonality tests | tsxml,json | _csv_
sa2ts | SA export to TS | saxml, json(sa)
odbc2ts | ODBC import | | tsxml, json
random2ts | Random import | | tsxml, json
sdmx2ts | SDMX import | | tsxml, json
spreadsheet2ts | Spreadsheet import | xls...| tsxml, json
ts2spreadsheet | Spreadsheet export | tsxml, json | xls...
txt2ts | Text import | csv, tsv, txt... | tsxml, json
xml2ts | XML import | | tsxml, json
tsaggregate | Aggregation | tsxml, json | tsxml, json
tsfilter | Filtering | tsxml, json | tsxml, json

### Experimental commands
Command | description |input | output
------- | ----------- |----- | ------
stm_airline | Comparison structural/airline models | tsxml, json | -csv-