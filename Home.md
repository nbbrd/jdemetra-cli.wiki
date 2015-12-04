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

#Available commands

Command | description
------- | -----------
terror | Check of the last onservations
ts2outliers | Anomaly detection
ts2chart | Chart generation
ts2dstats | Descriptive statistics
ts2sa | Seasonal adjustment
ts2seasonalitytests | Seasonality tests
sa2ts | SA export to TS
odbc2ts | ODBC import
random2ts | Random import
sdmx2ts | SDMX import
spreadsheet2ts | Spreadsheet import
ts2spreadsheet | Spreadsheet export
txt2ts | Text (csv, tsv, ...) import
xml2ts | XML import
tsaggregate | Aggregation
tsfilter | Filtering

### Experimental commands
Command | description
------- | -----------
stm_airline | Comparison structural/airline models
