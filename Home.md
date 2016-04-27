#Overview

The commands follow the conventional Unix option syntaxes with [short and long options](Short-and-long-options) (e.g. `-?` and `--help`).

A command-line help can be triggered by using the option `-?`.

By default, most commands print the result on the standard output. This behavior is useful for combining commands.  
`$ dem spreadsheet2ts data.xslx | dem ts2outliers -o result.xml -f`

Two commands can be chained provided that the output of the first can be used as input by the second. See below for a description of the I/O

#Available commands

Command | description |input | output
------- | ----------- |----- | ------
terror | Check of the last observations | tsxml, json | _csv_
ts2outliers | Anomaly detection | tsxml, json | _specific xml_
ts2dstats | Descriptive statistics | tsxml, json | _specific xml_
ts2sa | Seasonal adjustment | tsxml,json | saxml, json(sa)
ts2seasonalitytests | Seasonality tests | tsxml,json | _csv_
sa2ts | SA export to TS | saxml, json(sa)
tsaggregate | Aggregation | tsxml, json | tsxml, json
tscrop | Filtering | tsxml, json | tsxml, json
tsclean | Cleaning | tsxml, json | tsxml, json

### I/O commands
Command | description |input | output
------- | ----------- |----- | ------
ts2chart | Chart generation | tsxml, json | _chart_
[odbc2ts](cmd_odbc2ts) | ODBC import | | tsxml, json
random2ts | Random import | | tsxml, json
sdmx2ts | SDMX import | | tsxml, json
spreadsheet2ts | Spreadsheet import | xls...| tsxml, json
ts2spreadsheet | Spreadsheet export | tsxml, json | xls...
txt2ts | Text import | csv, tsv, txt... | tsxml, json
xml2ts | XML import | | tsxml, json

### Experimental commands
Command | description |input | output
------- | ----------- |----- | ------
stm_airline | Comparison structural/airline models | tsxml, json | -csv-