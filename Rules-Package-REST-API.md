Calling the rules package as a REST API
===
Monkruls server allows calling any published package as a REST API.

Typically the REST API is secured using API keys. The API keys for your rules server should be available from the system administrator of the server, or from TekMonks, if TekMonks cloud server is being used.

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