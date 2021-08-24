Minimal Rules Package - End to End 
==
This section will discuss developing a minimal rules package and take it through the entire lifecycle of developing the rules, testing them inside the IDE via simulating the rules, publishing them to a rules server, and finally calling the rules as a REST API on the server.

## Objective
Create a simple rules package which given a student object, that contains the student's name and GPA will decide one of the following

* Did the student pass?
* Did the student pass with a distinction?
* Did the student fail?

## Rules
The rules for this model are quite simple
* If the GPA of the student is equal to or more than 3.5, then the student has passed with a distinction.
* If the GPA of the student is more than or equal to 2.0 and less than 3.5, then the student has passed but doesn't have a distinction.
* If the GPA of the student is less than 2.0 then the student has failed.

## Creating the rules
To create the rules we will use a decision table. To understand how decision tables work, please refer to the section on Decision Tables.

Steps
**Step 1** Click on the Decision table icon on the toolbar and insert a decision table. It will be named `Decision 1` by default.

**Step 2** For testing purposes click on the Test Object icon on the toolbar and insert a test object. It will be named `Object 1` by default. Right-click it, and rename it to `Student - Distinction`, as we will use this object to simulate a student that receives a distinction.

The following diagram highlights the IDE at this stage
<p align="center"><img width="699px" height="499px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/simpleModel.png"></p>

**Step 3** Double click the `Decision 1` decision table to edit it. Add the rules as shown below. Remember to click the <img width="30px" height="25px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/tickIcon.png"> icon, in the top right corner, to save the properties.

<p align="center"><img width="1032px" height="667px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/simpleModelDecision.png"></p>

These rules correspond to the rules we need for this simple rules package. The rules themselves are developed in the `Expression Language` rules language discussed more under the "Simple Rules" section.

**Step 4** Double click the `Student - Distinction` node. Select `CSV` as the type for the node. Add the data to the spreadsheet as shown below. Remember to click the <img width="30px" height="25px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/tickIcon.png"> icon, in the top left, to save the properties.

<p align="center"><img width="865px" height="435px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/simpleTestObject.png"></p>

This simulates a student who should be assigned `Distinction` as the output by the rules engine.

**Step 5** Double click the `Output 1` node. Define the `Output Name` property as `Output` and the `Internal Object Name` property as `Student`. This declares the output object we want from the rules engine. Remember to click the <img width="30px" height="25px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/tickIcon.png"> icon, in the top left, to save the properties.

<p align="center"><img width="891px" height="499px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/simpleOutput.png"></p>

## Testing the rules package
**Step 1 Creating the simulation.**  
Click on the `Simulate` icon to add a simulation. By default, it will be named `Simulation 1`. Double click the simulation node in the diagram to open the simulation designer. Once open, drag `Student - Distinction` to the `Objects to Simulate` column. Remember to click the <img width="30px" height="25px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/tickIcon.png"> icon, in the top left, to save the properties. See below for an illustration.

<p align="center"><img width="903px" height="600px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/simulationDrag.png"></p>

**Step 2 Running the simulation.**
Double click the `Simulation 1` icon to open it. Once it is open, click on the `Simulate` button to run the simulation. The output window should now display the result, which is that the student passed with a distinction. The output is shown below.

<p align="center"><img width="903px" height="600px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/simulationCompleted.png"></p>

## Publishing the rules package
The final rules package with the simulation added will look as below. 

<p align="center"><img width="903px" height="600px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/simpleRulesModelWithSimulation.png"></p>

To publish this package to a rules server, please click the `Publish` icon on the left sidebar, or click the `Save` button, enter the name and then click `Save to the server`. To find the `Publish` icon on the sidebar you may need to scroll the sidebar using your mouse wheel to the bottom.

Either way, the publish dialog will open. Fill in the following
* Server - This is the server's IP or hostname. 
* Port - This is the server's PORT. Usually, this is 9090.
* Admin ID - This is the server's admin ID. You should be able to ascertain this from your rules server administrator.
* Admin ID - This is the server's admin password. You should be able to ascertain this from your rules server administrator.

<p align="center"><img width="1031px" height="687px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/publish.png"></p>

Once these are filled, click the Publish button. After the rules are published, you should see a message "Published Successfully" as shown below.

<p align="center"><img width="1031px" height="687px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/published.png"></p>


## Calling the rules package as an API

The API can be called by using the following information

* API Endpoint - http[s]://[IP or hostname of the rules server]:[port usually 9090]/apps/monkruls/[rules package name]
* REST Verb - POST
* REST Input - The object to execute the rules onto. This object must match the format in which the rules are coded for.
* HTTP Header - x-api-key - The API key for the rules engine. You should be able to ascertain this from your rules server administrator.

For example, in the images shown above the API endpoint will be `http://127.0.0.1:9090/apps/monkruls/gpaRules`.

One example of an incoming REST message could be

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

The `name` identifies the rules package to run. The `objects` declare the input objects on which to run the rules. 

The output from the rules engine for this rule would be as below. The rules package developed in this example would assign this input as a student who passes the course but doesn't get a distinction. This is what happens in the output below. The `results` property contains the output objects we requested from the rules engine.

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

The `rulsResult` property contains the incoming objects, plus two special objects `$failed_rules` which lists rules which failed to match the input, and `$failed_reasons` which contains the reasons why these rules failed. These may be useful to analyze the output of the rules engine.

The figure below shows an illustration of calling the published rules API from [Talend API Tester](https://chrome.google.com/webstore/detail/talend-api-tester-free-ed/aejoelaoggembcahagimdiliamlcdmfm?hl=en) chrome extension.

<p align="center"><img width="1000px" height="565px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/APITesting.png"></p>