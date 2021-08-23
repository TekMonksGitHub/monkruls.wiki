Rules in Monkruls are developed as rules packages. A rules package can be a single JSON file or a collection of files. The Monkruls IDE creates all rules packages as a single JSON file. Rules developed outside the IDE are probably easier to manage as a collection of files.

Regardless of the format, the main building blocks for any rules package are as follows.

* **Objects** - These are the incoming input to the rules engine. The engine produces outputs based on incoming objects, and rules. Each run of the rules engine will operate on the new set of incoming objects.

* **Data** - This is the data that the rules engine uses to process the rules on the incoming objects. This can be lookup tables or any other data needed by the rules engine. The rules engine will refresh the data for each new run of the rules package.  

* **Rules and rules bundles** - Rules comprise of Expression Language rules and decision tables. Multiple rules can be combined into a rules bundle for ease of organization.

* **Functions** - These are custom functions that can be provided to the rules engine. Functions are used in expanding objects, data, and also inside the rules expressions themselves, in both singular expression language rules and decision tables.

* **Outputs** - This defines the output objects that the rules engine will send back after processing the incoming objects, rules, functions, and data. In the case of the API interface, these will be the outputs produced by the API.

* **Rule Parameters or Variables** - These are variables used by the rules engine. Their values can be changed after deployment, without requiring any changes to the rules themselves. They, thus, allow customization of various criteria used to evaluate rules. Rules variables can be easily changed by the business users, depending on business conditions.

In the Monkruls IDE, each of these can be added to the rules package by clicking the appropriate icon on the left toolbar of the IDE, shown below. 

Once added, double-clicking the icon will allow customizing the properties of the node. 

<p align="center"><img width="81px" height="624px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/ideToolbar.png"></p>

A minimal rules package will contain one or more rules, inside a rules bundle, and at least one object and one output.

The following is an example of a minimal rules package
```
{
	"rule_bundles": [{
		"name": "GPADecision",
		"rules": [{
			"decisiontable": "csv://Student.GPA,Student.Outcome,Reason\r\n$[0]>=3.5,Distinction,GPA Less than 3.5 means no distinction\r\n2.0<=$[0] && $[0]<3.5,Pass,GPA More between 2.0 to 3.5 for Pass grade\r\n$[0]<2.0,Fail,GPA More than 2.0 needed to pass"
		}]
	}],
	"functions": [],
	"data": [],
	"rule_parameters": [],
	"outputs": [{
		"name": "Student",
		"output": "output"
	}],
	"objects": [{
		"description": "Student - Passes",
		"name": "Student",
		"data": "csv://Name,GPA\r\nJake Smith,3.3"
	}]
}
```

The same model inside the IDE

<p align="center"><img width="1032px" height="667px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/simpleModel.png"></p>

And the associated decision table

<p align="center"><img width="1032px" height="667px" border="1" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/simpleModelDecision.png"></p>

  
We will discuss this rules package in more detail under the [Developing a minimal rules package](https://github.com/TekMonksGitHub/monkruls/wiki/Developing-a-minimal-rules-package) example.
