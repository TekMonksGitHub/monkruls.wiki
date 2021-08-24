Adding Rules Data
===

Data is a core concept for the rules engine. The rules engine uses data to process the rules on the incoming objects. Data can be organized as lookup tables or any other data needed by the rules engine. The rules engine will refresh the data for each new run of the rules package.

Rules engine uses Data and input Objects to make decisions. Data should not change dynamically, it represents static business information required by the rules engine to make decisions. 

## Types of data

Monkruls can ingest data in various formats. These are

**Lookup Tables**  
A lookup table is usually a two-column matrix of items and their values. An example of a lookup table could be the employment status of an individual and its weightage in calculating their credit score. 

<p align="center"><img width="856px" height="428px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/lookuptableExample.png"></p>

A lookup table can be indicated as such by clicking the checkbox named `Is Lookup table` in the IDE. 

Manually a CSV can be identified as a lookup table by appending it with the scheme `csvlookuptable://` in the rules JSON package. An example of this is shown below, using the same table as shown above.

```
{
    "rule_bundles": [],
    "functions": [],
    "data": [
        {
            "name": "Data1",
            "data": "csvlookuptable://Employment Type,Weightage\r\nFull Time,5.0\r\nPart Time,3.0\r\nUnemployed,0.5\r\nHome Worker,2.0"
        }
    ],
    "rule_parameters": [],
    "outputs": [],
    "objects": [],
    "simulations": []
}
```

This table will be represented internally as the following object

```
"Employment Type": {
    "Full Time": 5.0,
    "Part Time:" 3.0,
    "Unemployed": 0.5,
    "Home Worker": 2.0
}
```

**CSV Tables**  
A CSV table is simply a collection of an object and its values, as an array. The internal representation of a CSV table is an array of `<data name>.<column name>`. To illustrate this better, consider the CSV table shown below, as shown its name is `RiskTable`

<p align="center"><img width="856px" height="428px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/dataCSVTable.png"></p>

The values inside the table are as below

<p align="center"><img width="856px" height="428px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/dataCSVTableOpened.png"></p>

This table will be represented internally as the following object

```
RiskTable: {
   FinancialRisks: ["CreditRisk", "EmploymentRisk", "LegalRisk", "OtherRisk"],
   NartualRisks: ["Earthquakes", "Tsunamis", "Hurricanes", "Volcanos"]
}
```


**JSON Data**  
The data can also be input as simple JSON data. The IDE allows a choice to define the data as a JSON object. 

<p align="center"><img width="302px" height="242px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/typePicker.png"></p>

In manual mode, the same can be achieved by defining the data inline as a JSON object. The IDE includes a full validating JSON/Javascript editor which can be used to define data and test objects in JSON format. The image below illustrates defining such a data object.

<p align="center"><img width="1032px" height="692px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/dataInJSONEditor.png"></p>

Manually the same data can be defined inside the rules package as follows, in JSON format

```
{
    "rule_bundles": [],
    "functions": [],
    "data": [
        {
            "name": "RiskTable",
            "data": {
                "RiskTable": {
                    "FinancialRisks": [
                        "CreditRisk",
                        "EmploymentRisk",
                        "LegalRisk",
                        "OtherRisk"
                    ],
                    "NaturalRisks": [
                        "Earthquakes",
                        "Tsunamis",
                        "Hurricanes",
                        "Volcanos"
                    ]
                }
            }
        }
    ],
    "rule_parameters": [],
    "outputs": [],
    "objects": [],
    "simulations": []
}
```

**Javascript Data**  
Another very useful way to define data is as a Javascript data object. Monkruls allows calling any function, including custom functions, and embedding their results as the value of the data object. This is very useful, for example, if we want to call external APIs or run SQL queries on databases to get their results as the data for our rules engine.

This allows integrating an external system that can support files, APIs, or databases as the sources for the rules engine data.

To use the Javascript data type option select `JSON/Javascript` as the type, when first double-clicking the data node in the diagram inside IDE.

<p align="center"><img width="302px" height="242px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/typePicker.png"></p>

For example, the following illustrates defining a data object as an SQL query call on a MySQL database. This example utilizes the additional Enterprise Integration Pack for the Monkruls engine. 


<p align="center"><img width="1032px" height="692px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/sqlQueryObject.png"></p>

The resulting object's internal format will be similar to the format for CSV tables. 

SQL Table
<p align="center"><img width="156px" height="98px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/sqlTable.png"></p>

Internal object format
```
RiskTable: {
   FinancialRisks: ["CreditRisk", "EmploymentRisk", "LegalRisk", "OtherRisk"],
   NartualRisks: ["Earthquakes", "Tsunamis", "Hurricanes", "Volcanos"]
}
```

Manually the same Javascript-based data can be defined inside the rules package as follows, in embedded Javascript format

```
{
    "rule_bundles": [],
    "functions": [],
    "data": [
        {
            "name": "SQLData",
            "data": "runSQLQuery('mysql_driver','RiskDB','SELECT * FROM RisksTable;')"
        }
    ],
    "rule_parameters": [],
    "outputs": [],
    "objects": [],
    "simulations": []
}
```

Please note, using SQL queries or APIs which take a long time to run, can impact the performance of the rules engine. One should be careful about having the rules engine run such integrations inside it, rather than extracting the providing such data in CSV format to the rules engine. 