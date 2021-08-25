Sending Input to the rules engine
===

The rules engine accepts input in the form of rules Objects. The objects can be defined in JSON, CSV, or Javascript. The most common way to send input data to the rules engine is as an API call with the objects embedded in either JSON or CSV format.

This section covers defining rules objects, first for testing, via the `Test Object` node in the IDE or the `Objects` parameter manually, and later as part of an API call, as input to the rules engine.

## Test Objects in the IDE

The Monkruls IDE allows adding Test Objects to the project by clicking the <img width="78px" height="70px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/testObjectIcon.png"> icon.

These objects are not sent as input to a deployed rules package. They are only used for testing - either via (simulation scenarios)[https://github.com/TekMonksGitHub/monkruls/wiki/Running-Simulations] or as additional input to [Decision tables for testing](https://github.com/TekMonksGitHub/monkruls/wiki/Testing-Decision-Tables).

## Types of objects

Monkruls can ingest input objects in various formats. These are `CSV Tables`, `JSON Objects`, `Javascript Objects`, and the most important, `REST API Objects`.

### CSV Tables  
A CSV table is simply a collection of an object and its values, as an array. The internal representation of a CSV table is an array of `<data name>.<column name>`. To illustrate this better, consider the CSV table shown below, as shown its name is `StudentTable`

<p align="center"><img width="1022px" height="662px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/studentObjectCSV.png"></p>

This table will be represented internally as the following object

```
Student: {
   Name: ["Jake Smith"],
   GPA: ["3.2"]
}
```


### JSON Objects   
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

### Javascript Objects    
Another very useful way to define the input is as a Javascript object. Monkruls allows calling any function, including custom functions, and embedding their results as the value of the object. For example, if we want to call external APIs or run SQL queries on databases to get their results as the input object for our rules engine.

This allows integrating an external system that can support files, APIs, or databases as the sources for the rules engine input data.

To use the Javascript data type option select `JSON/Javascript` as the type, when first double-clicking the data node in the diagram inside IDE.

<p align="center"><img width="302px" height="242px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/typePicker.png"></p>

For example, the following illustrates defining a data object as an SQL query call on a MySQL database. This example utilizes the additional Enterprise Integration Pack for the Monkruls engine. 


<p align="center"><img width="1034px" height="690px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/sqlStudentObject.png"></p>

The resulting object's internal format will be similar to the format for CSV tables. 

**SQL Table**
<p align="center"><img width="327px" height="50px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/studentSQLTable.png"></p>

**Internal object format**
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

Please note, using SQL queries or APIs which take a long time to run, can impact the performance of the rules engine. One should be careful about having the rules engine run such integrations inside it, rather than extracting the providing such data as input in CSV or JSON format to the rules engine. 

### REST API Objects   
 
This is the most common means of sending input to the rules engine. The API calls to the rules can (and should) embed the input data on which the engine has to perform processing. 

For example, if the API endpoint is `http://127.0.0.1:9090/apps/monkruls/gpaRules`, then one example of an incoming REST message, which embeds the input object, could be as illustrated below

```
{
  "name":"gpaRules",
  "objects": [{
		"description": "Student - Passes",
		"name": "Student",
		"data": {"Name":["Jake Smith"], "GPA":["3.3"]}
	}]
}
```

The name identifies the rules package to run. The objects declare the input objects on which to run the rules, **in JSON format**.

The output from the rules engine for this rule would be as below. The results property contains the output objects we requested from the rules engine. When called as a REST API, the rules engine always echos back the input, along with a `rulsResult` object containing the final results. This helps in auditing the results.

```
{
	"result": true,
	"rulsResult": {
		"objects": {
			"Student": {
				"Name": ["Jake Smith"],
				"GPA": ["3.3"],
				"Outcome": "Pass"
			},
			"$failed_rules": [{
				"bundleName": "Decision1",
				"rule": {
					"condition": "(Student.GPA[0]>=3.5)",
					"do": "[Student.Outcome=\"Distinction\"]",
					"reason": "GPA Less than 3.5 means no distinction"
				},
				"index": 0
			}, {
				"bundleName": "Decision1",
				"rule": {
					"condition": "(Student.GPA[0]<2.0)",
					"do": "[Student.Outcome=\"Fail\"]",
					"reason": "GPA More than 2.0 needed to pass"
				},
				"index": 2
			}],
			"$failed_reasons": [{
				"reason": "GPA Less than 3.5 means no distinction"
			}, {
				"reason": "GPA More than 2.0 needed to pass"
			}],
			"$runtime": 11
		},
		"results": {
			"Output": {
				"Name": ["Jake Smith"],
				"GPA": ["3.3"],
				"Outcome": "Pass"
			}
		}
	},
	"name": "gpaRules",
	"objects": [{
		"description": "Student - Passes",
		"name": "Student",
		"data": {
			"Name": ["Jake Smith"],
			"GPA": ["3.3"]
		}
	}]
}
```

The `rulsResult` property contains the incoming objects, plus two special objects `$failed_rules` which lists rules which failed to match the input, and `$failed_reasons` which contains the reasons why these rules failed.