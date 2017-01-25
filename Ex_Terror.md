# Terror like processing

The command "dem terror" accepts the following options:

|option	| Description| Default | 
|-------|------------|---------|
|-n, --nbacks|The number of last observations that will be controlled | 1|
|-c, --critical-value|The threshold for the anomalies that will be reported (see _score_ below)|0 (all results are reported)|
|-s, --default-spec|The specification used for Tramo processing (in TR0, TR1,...,TR5, TRfull)|TRfull|

The results (which can be saved in a csv file by means of the -o option) contain for each series and each controlled observation, the actual figure, the forecast and the score (_=(actual-forecast)/stdev_, computed on logs if need be).

For instance, the command 
      dem spreadsheet2ts myfile.xlsx | dem terror -n 3 -o myfile_terror.csv

will analyse the "myfile" Excel workbook and detect, for the last 3 observations of each series, possible anomalies.
The results will be stored in the "myfile_terror" csv file.
It should stressed that the "terror" command can be combined with any data provider.