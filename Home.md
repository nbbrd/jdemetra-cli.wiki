#Overview

The commands follow the conventional Unix option syntaxes with [short and long options](Short-and-long-options) (e.g. `-?` and `--help`).

A command-line help can be triggered by using the option `-?`.

By default, most commands print the result on the standard output. This behavior is useful for combining commands.  
`$ dem spreadsheet2ts data.xslx | dem ts2outliers -o result.xml -f`

Two commands can be chained provided that the output of the first can be used as input by the second. See below for a description of the I/O

#Available commands

Command | description |input | output
------- | ----------- |----- | ------
terror | Check of the last observations | [ts](Data-types#ts) | _csv_
ts2outliers | Anomaly detection | ts | outliers
ts2dstats | Descriptive statistics | ts | dstats
ts2sa | Seasonal adjustment | ts | sa
ts2seasonalitytests | Seasonality tests | ts | _csv_
sa2ts | SA export to TS | sa | ts
tsaggregate | Aggregation | ts | ts
tscrop | Filtering | ts | ts
tsclean | Cleaning | ts | ts

### I/O commands
Command | description |input | output
------- | ----------- |----- | ------
ts2chart | Chart generation | ts | image
[odbc2ts](cmd_odbc2ts) | ODBC import | - | ts
random2ts | Random import | - | ts
sdmx2ts | SDMX import | sdmx-data | ts
spreadsheet2ts | Spreadsheet import | spreadsheet | ts
ts2spreadsheet | Spreadsheet export | ts | spreadsheet 
txt2ts | Text import | csv, tsv, txt... | ts
xml2ts | XML import | _xml_ | ts

### Experimental commands
Command | description |input | output
------- | ----------- |----- | ------
stm_airline | Comparison structural/airline models | ts | -csv-