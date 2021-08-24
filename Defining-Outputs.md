Outputs
===
Outputs specify the information we want back from the rules engine, as the result of running the rules over the input objects.

The rules engine can return any internal object as the output. Usually, the output will be either collated back into the input objects, or an empty object which will be filled with the output. 

The `do` clause of the business rules, or the corresponding column in decision tables, defines where to store the output of the rule. For example, the following rule sets an output property on the incoming `Student` object, if the student's GPA is higher than 2.0 and less than 4.0.

```
{
    "condition": "Student.GPA[0] >= 2.0 && Student.GPA[0] <= 4.0",
    "do": "Student.Outcome='Pass'",
    "else_do": "Student.Outcome='Fail'",
    "reason": "Not able to meet the GPA requirements for graduation."
}
```

For such a rule, we'd probably want the `Student` object back, as the output. 

## Adding outputs using IDE
In the IDE a new output can be added by clicking the output icon <img width="55" height="66" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/outputIcon.png">. The figure below shows an output being added to the project via the IDE. 
  
  
<p>&nbsp;</p>
<p align="center"><img width="1025" height="690" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/outputAdded.png"></p>

The description of the output can be changed by right-clicking the node and renaming it. See below for an illustration.
  
<p>&nbsp;</p>
<p align="center"><img width="269" height="352" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/renameOutput.png"></p>


Double click the output node in the IDE diagram to edit the properties of the output and define it further. The image below shows the properties dialog when an output node is double-clicked in the IDE.

<p align="center"><img width="1013" height="601" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/outputProperties.png"></p>


A completed output properties dialog is shown below

<p align="center"><img width="891px" height="499px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/simpleOutput.png"></p>

## Adding outputs manually
To manually add the outputs, add them to the `outputs` section of the rules package JSON file. This property is an array that contains the outputs the rules package will be returning. The figure below illustrates an output definition embedded manually into a complete rules package. 

```
{
	"rule_bundles": [{
		"name": "GPADecision",
		"rules": [{
			"decisiontable": "csv://Student.GPA,Student.Outcome,Reason\r\n$[0]>={{MinimumGPAForDistinction}},Distinction,GPA Less than 3.5 means no distinction\r\n2.0<=$[0] && $[0]<{{MinimumGPAForDistinction}},Pass,GPA More between 2.0 to 3.5 for Pass grade\r\n$[0]<2.0,Fail,GPA More than 2.0 needed to pass"
		}]
	}],
	"functions": [],
	"data": [],
	"rule_parameters": [{
		"name": "MinimumGPAForDistinction", 
		"value":"3.5", 
		"helptext":"Minimum GPA for a distinction"
	}],
	"outputs": [{
		"name": "Student",
		"output": "Output"
	}],
	"objects": []
}
```

Here the incoming object called `Student` is returned back, with the name `OutputResults`. Thus, we expect to see `OutputResults.Outcome` as our output of the rule listed earlier in this document.

## Output Properties
The different properties are

* **Output Name** - This is the name of the output object, as returned by the rules engine, as part of its output.

* **Internal object name** - This is the internal object, which should be returned as the output. 

If the output is being defined manually, then the attribute `name` corresponds to the internal object name, and the attribute `output` corresponds to the output object name.

```
"outputs": [{
		"name": "Add internal object name here",
		"output": "Add output object name here"
}],
```

## Outputs in API Response

API responses carry the output object as defined in the `outputs` section of the rules package. For example, for the rule definition shown below

<p align="center"><img width="891px" height="499px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/simpleOutput.png"></p>


The API output is listed below. 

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

Notice that the object `Output` is populated and sent back by the rules engine in the `results` section of the API response. This is as defined in the rules package.