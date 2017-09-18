# Overview

The commands follow the conventional Unix option syntaxes with [short and long options](Short-and-long-options) (e.g. `-?` and `--help`).

A command-line help can be triggered by using the option `-?`.

By default, most commands print the result on the standard output. This behavior is useful for combining commands.  
`$ dem spreadsheet2ts data.xslx | dem ts2outliers -o result.xml -f`

Two commands can be chained provided that the output of the first can be used as input by the second. See below for a description of the I/O.

# Available commands

Command | description |input | output
------- | ----------- |----- | ------
`terror` | Check of the last observations | [ts-collection](Data-types#tscollection) | _csv_
`ts2outliers` | Anomaly detection | [ts-collection](Data-types#tscollection) | [outliers](Data-types#outliers)
`ts2dstats` | Descriptive statistics | [ts-collection](Data-types#tscollection) | [dstats](Data-types#dstats)
`ts2sa` | Seasonal adjustment | [ts-collection](Data-types#tscollection) | [sa](Data-types#sa)
`ts2seasonalitytests` | Seasonality tests | [ts-collection](Data-types#tscollection) | _csv_
`sa2ts` | SA export to TS | [sa](Data-types#sa) | [ts-collection](Data-types#tscollection)
`tsaggregate` | Aggregation | [ts-collection](Data-types#tscollection) | [ts-collection](Data-types#tscollection)
`tscrop` | Filtering | [ts-collection](Data-types#tscollection) | [ts-collection](Data-types#tscollection)
`tsclean` | Cleaning | [ts-collection](Data-types#tscollection) | [ts-collection](Data-types#tscollection)

### I/O commands
Command | description |input | output
------- | ----------- |----- | ------
`ts2chart` | Chart generation | [ts-collection](Data-types#tscollection) | [image](Data-types#image)
[`odbc2ts`](cmd_odbc2ts) | ODBC import | - | [ts-collection](Data-types#tscollection)
`random2ts` | Random import | - | [ts-collection](Data-types#tscollection)
`sdmx2ts` | SDMX import | [sdmx-data](Data-types#sdmx-data) | [ts-collection](Data-types#tscollection)
`spreadsheet2ts` | Spreadsheet import | [spreadsheet](Data-types#spreadsheet) | [ts-collection](Data-types#tscollection)
`ts2spreadsheet` | Spreadsheet export | [ts-collection](Data-types#tscollection) | [spreadsheet](Data-types#spreadsheet)
`txt2ts` | Text import | csv, tsv, txt... | [ts-collection](Data-types#tscollection)
`xml2ts` | XML import | _xml_ | [ts-collection](Data-types#tscollection)
`uri2ts` | URI import | uri | [ts-collection](Data-types#tscollection)

### Experimental commands
Command | description |input | output
------- | ----------- |----- | ------
`cholette` | - | - | -
`denton` | - | - | -
`expander` | - | - | -
`proxytest` | - | - | -
`ssfdenton` | - | - | -
[`workspace`](cmd_workspace) | - | - | -

