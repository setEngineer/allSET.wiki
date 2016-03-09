allSET framework provides a tool - "testZen" which is capable of generating test scenarios based on the configured business rules. Here goes chicken scratches on how to use this tool:

## Business Rules
Based on your application you need to come up with business rules that should be configured in Excel spread sheet in CSV format. First row in the file should contain the name of the fields, Second row should contain type of field. Type can be either

a. Enumeration - use enumeration when you want the values to repeated with different permutation and combination

b. Text - user text when you don't want different permutation and combination of the field

c. Result - field which will have result

3rd row should contain the positive values of the field. i.e. when this value is passed for the field, test scenario will result in positive result. Here is an example:

`Username, password, is login succesfull?`

`Text, Text, Result`

`joe williams, secret12, YES`

## Running TestZen

1. Checkout the allSET source code from GitHub
2. Run the ant target "compilte"
3. Run "io.allset.testzen.TestZen" by passing the location of the CSV file where business rules are configured. Example:

`io.allset.testzen.TestZen C:\workspace\businessRules.csv`

4. Above step is going to generate 2 files:

a. C:\workspace\businessRules-allData.csv
b. C:\workspace\businessRules-positiveData.csv

Here "C:\workspace\businessRules-positiveData.csv" file will only contain test scenarios with valid input data. (i.e. no nulls)

Where as "C:\workspace\businessRules-positiveData.csv" file will only contain test scenarios with negative input data. (i.e. nulls)

