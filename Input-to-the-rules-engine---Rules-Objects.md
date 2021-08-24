Sending Input to the rules engine
===

The rules engine accepts input in the form of rules Objects. The objects can be defined in JSON, CSV or Javascript. The most common way to send input data to the rules engine is as an API call with the objects embedded in either JSON or CSV format.

This section covers defining rules objects, first for testing, via the `Test Object` parameter in the IDE or the `Objects` parameter manually, and later as part of an API call, as input to the rules engine.

## Types of objects

Monkruls can ingest input objects in various formats. These are

**CSV Tables**  
A CSV table is simply a collection of an object and its values, as an array. The internal representation of a CSV table is an array of `<data name>.<column name>`. To illustrate this better, consider the CSV table shown below, as shown its name is `StudentTable`

<p align="center"><img width="1022px" height="662px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/studentObjectCSV.png"></p>

This table will be represented internally as the following object

```
Student: {
   Name: ["Jake Smith"],
   GPA: ["3.2"]
}
```


**JSON Object**  
The input objects can also be input as simple JSON data. The IDE allows a choice to define the object as a JSON object. 

<p align="center"><img width="302px" height="242px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/typePicker.png"></p>

In manual mode, the same can be achieved by defining the object inline as a JSON object. The IDE includes a full validating JSON/Javascript editor which can be used to define data and test objects in JSON format. The image below illustrates defining such an input object.

<p align="center"><img width="1022px" height="662px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/studentObjectJSON.png"></p>

Manually the same object can be defined inside the rules package as follows, in JSON format

```
{
    "rule_bundles": [],
    "functions": [],
    "data": [],
    "rule_parameters": [],
    "outputs": [],
    "objects": [
        {
            "name": "Student",
            "data": {
                "Name": [
                    "Jake Smith"
                ],
                "GPA": [
                    "3.6"
                ]
            }
        }
    ],
    "simulations": []
}
```

Internally this object will be represented similar as before, as shown below

```
Student: {
   Name: ["Jake Smith"],
   GPA: ["3.2"]
}
```

**Javascript Data**  
Another very useful way to define the input is as a Javascript object. Monkruls allows calling any function, including custom functions, and embedding their results as the value of the object. For example, if we want to call external APIs or run SQL queries on databases to get their results as the input object for our rules engine.

This allows integrating an external system that can support files, APIs, or databases as the sources for the rules engine input data.

To use the Javascript data type option select `JSON/Javascript` as the type, when first double-clicking the data node in the diagram inside IDE.

<p align="center"><img width="302px" height="242px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/typePicker.png"></p>

For example, the following illustrates defining a data object as an SQL query call on a MySQL database. This example utilizes the additional Enterprise Integration Pack for the Monkruls engine. 


<p align="center"><img width="1034px" height="690px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/sqlStudentObject.png"></p>

The resulting object's internal format will be similar to the format for CSV tables. 

SQL Table
<p align="center"><img width="327px" height="50px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/studentSQLTable.png"></p>

Internal object format
```
Student: {
   Name: ["Jake Smith"],
   GPA: ["3.2"]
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
            "data": "runSQLQuery('mysql_driver','StudentsDB','SELECT NAME,GPA FROM Students WHERE NAME ='Jake Smith';')"
        }
    ],
    "rule_parameters": [],
    "outputs": [],
    "objects": [],
    "simulations": []
}
```

Please note, using SQL queries or APIs which take a long time to run, can impact the performance of the rules engine. One should be careful about having the rules engine run such integrations inside it, rather than extracting the providing such data in CSV format to the rules engine. 