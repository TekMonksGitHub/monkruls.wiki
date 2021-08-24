Rules Variables
===
Variables are parameters used inside rules, which are evaluated at runtime instead of being hardcoded into the rules. Introducing variables allows the rule designers the flexibility to develop rules, which can be easily modified by the business users later, without having to modify the rule logic itself.

Variables should be well thought out during the rule design phase, and anything whose value can change based on business conditions should probably be added as a variable.

## Adding variables using IDE
In the IDE a new variable can be added by clicking the variables icon <img width="67" height="69" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/variableIcon.png">. The figure below shows a variable being added to the project via the IDE. 
  
  
<p>&nbsp;</p>
<p align="center"><img width="1048" height="679" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/variableAdded.png"></p>

The description of the variable can be changed by right-clicking the node and renaming it. See below for an illustration.
  
  
<p>&nbsp;</p>
<p align="center"><img width="302" height="242" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/renameVariable.png"></p>


Double click the variable node in the IDE diagram to edit the properties of the variable and define it further. The image below shows the properties dialog when a variable is double-clicked in the IDE.

<p align="center"><img width="905" height="598" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/variableProperties.png"></p>

## Adding variables manually
To manually add the variables, add them to the `rule_parameters` section of the rules package JSON file. This property is an array that contains the variables the rules package will be utilizing. The figure below illustrates a variable embedded manually into a complete rules package. 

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
		"output": "output"
	}],
	"objects": []
}
```

## Variable Properties
The different properties are

* **Variable Name** - This is the name used inside rule EL conditions for the value of this variable. The variable is embedded into the rule expression language using `{{VariableName}}` where `VariableName` is the name selected in this property.

* **Variable Value** - This is the value of the variable. It can be changed later.

* **Variable Description** - This is descriptive text describing the purpose of this variable. It helps business users figure out the purpose of this variable later, to help them update its value.

## Modifying Variables

Variables can be modified by changing their values in the Rules Package and republishing the package. 

Alternatively, the business users can also change the value of a variable by editing it from the Monkruls business dashboard. 

<p align="center"><img width="723" height="384" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/modifyVariables.png"></p>

