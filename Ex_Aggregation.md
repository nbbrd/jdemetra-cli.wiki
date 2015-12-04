#Direct/indirect seasonal adjustment

Direct-indirect seasonal adjustment can be easily processed using the command lines tool. We describe below the chain of commands that should be used for that purpose, using random time series.

- Create (or read from any source) the time series  
`ramdom2ts --count 3 -o a.xml -f`

- Indirect approach: seasonally adjust the series and aggregate them (with weights)  
`ts2sa -i a.xml --items sa | sa2ts | tsaggregate -w 0.5,0.25,0.25 -o indrect.xml`

_Note that we just keep the sa series and that we have to transform the sa output to the usual ts format (using sa2ts)_

- Direct approach: compute the aggregate and seasonal adjust it  
`tsaggregate -i a.xml -w 0.5,0.25,0.25 | ts2sa --items sa | sa2ts -o direct.xml`

- Seasonality tests on the series  
`ts2seasonalitytests -i indirect.xml -o indirect.csv`  
`ts2seasonalitytests -i direct.xml -o direct.csv`
