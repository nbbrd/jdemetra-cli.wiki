# Short and long options

The commands follow the conventional Unix option syntaxes with short and long options.

## Short options:
- begin with a single hyphen (`-`) followed by a single letter or digit, or question mark (`?`), or dot (`.`)  
`$ spreadsheet2ts data.xlsx -v -f`
- can be clustered in a single argument  
`$ spreadsheet2ts data.xlsx -vf`
- can accept single arguments  
`$ spreadsheet2ts data.xlsx -o result.xml`

## Long options:
- begin with two hyphens (`--`), followed by multiple letters, digits, hyphens, question marks, or dots  
`$ spreadsheet2ts data.xlsx --verbose`
- can accept single arguments  
`$ spreadsheet2ts data.xlsx --aggregation Sum`
- can be abbreviated so long as the abbreviation is unambiguous  
`$ spreadsheet2ts data.xlsx --agg Sum`
- can use a single hyphen instead of a double so long as it doesn't introduce ambiguity  
`$ spreadsheet2ts data.xlsx -a Sum`
