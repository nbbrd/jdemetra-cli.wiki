#Overview

The commands follow the conventional Unix option syntaxes with [short and long options](Short-and-long-options) (e.g. `-?` and `--help`).

A command-line help can be triggered by using the option `-?`.

By default, most commands print the result on the standard output. This behavior is useful for combining commands.  
`$ dem spreadsheet2ts data.xslx | dem ts2outliers -o result.xml -f`

Two commands can be chained provided that the output of the first can be used as input by the second. See below for a description of the I/O

#Available commands

Command | description |input | output
------- | ----------- |----- | ------
`terror` | Check of the last observations | [ts](Data-types#ts) | _csv_
`ts2outliers` | Anomaly detection | [ts](Data-types#ts) | [outliers](Data-types#outliers)
`ts2dstats` | Descriptive statistics | [ts](Data-types#ts) | [dstats](Data-types#dstats)
`ts2sa` | Seasonal adjustment | [ts](Data-types#ts) | [sa](Data-types#sa)
`ts2seasonalitytests` | Seasonality tests | [ts](Data-types#ts) | _csv_
`sa2ts` | SA export to TS | [sa](Data-types#sa) | [ts](Data-types#ts)
`tsaggregate` | Aggregation | [ts](Data-types#ts) | [ts](Data-types#ts)
`tscrop` | Filtering | [ts](Data-types#ts) | [ts](Data-types#ts)
`tsclean` | Cleaning | [ts](Data-types#ts) | [ts](Data-types#ts)

### I/O commands
Command | description |input | output
------- | ----------- |----- | ------
`ts2chart` | Chart generation | [ts](Data-types#ts) | [image](Data-types#image)
[`odbc2ts`](cmd_odbc2ts) | ODBC import | - | [ts](Data-types#ts)
`random2ts` | Random import | - | [ts](Data-types#ts)
`sdmx2ts` | SDMX import | [sdmx-data](Data-types#sdmx-data) | [ts](Data-types#ts)
`spreadsheet2ts` | Spreadsheet import | [spreadsheet](Data-types#spreadsheet) | [ts](Data-types#ts)
`ts2spreadsheet` | Spreadsheet export | [ts](Data-types#ts) | [spreadsheet](Data-types#spreadsheet)
`txt2ts` | Text import | csv, tsv, txt... | [ts](Data-types#ts)
`xml2ts` | XML import | _xml_ | [ts](Data-types#ts)

### Experimental commands
Command | description |input | output
------- | ----------- |----- | ------
`stm_airline` | Comparison structural/airline models | [ts](Data-types#ts) | -csv-