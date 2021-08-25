Calling the rules package as a REST API
===
Monkruls server allows calling any published package as a REST API.

Typically the REST API is secured using API keys, though this may vary depending on how the server is secured. The API keys for your rules server should be available from the system administrator of the server, or from TekMonks if the TekMonks cloud server is being used.

The API can be called by using the following information

## API Endpoint
This is the URL of the REST API. It is usually in the following format
```
http[s]://[IP or hostname of the rules server]:[port usually 9090]/apps/monkruls/[rules package name]
```

The `[IP or hostname of the rules server]` is the IP address or the hostname of the rules server.

The endpoint port is usually 9090. 

The `[rules package name]` is the name with which the rules package was published.

## REST Verb
The Monkruls API server uses POST commands for calling the APIs.

## REST Input
The object to execute the rules onto. This object must match the format for which the rules are coded. This is sent as the object parameter of the API call.

## HTTP Header
Monkruls uses the HTTP header `x-api-key` for passing in the API key. You should be able to ascertain the key for the Rules server from your rules server administrator.

For example, in the examples discussed before, the API endpoint will be `http://127.0.0.1:9090/apps/monkruls/gpaRules`.


## REST Message Format
The REST message carries two parameters as input to the rules engine. The first one is `name` which must match the package name the rules package was published with.

The second one is `objects` which must match the input object format expected by the rules. The `objects` parameter is an array of input objects, either in JSON or CSV format. Though all the formats discussed on [this](https://github.com/TekMonksGitHub/monkruls/wiki/Rules-Objects) page could be used, but we strongly recommend using JSON as the input format.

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

As discussed, the `name` identifies the rules package to run. The `objects` declare the input objects on which to run the rules. 

## REST Response Format  

The output from the rules engine for this rule would be as below. The rules package [developed on the example on this page](https://github.com/TekMonksGitHub/monkruls/wiki/Developing-a-minimal-rules-package) would assign this input as a student who passes the course but doesn't get a distinction. This is what happens in the output below. 

The `results` property contains the output objects we requested from the rules engine.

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

### The REST result format
The result of the REST API call will echo the incoming data, that is, `name` and `objects` params, just as they were passed to the API. 

The `rulsResult` property contains the results from the rules engine. It consists of two subsections

#### rulsResult.objects  
This consists of all the internal objects of the rules engine, in the state they were when the rules run finished. It also contains two special objects `$failed_rules` and `$failed_reasons`. `$failed_rules` lists rules which failed to match the input. `$failed_reasons` contains the reasons why these rules failed. These may be useful to analyze the output of the rules engine and why it made the decisions it did.

The third property `$runtime` documents the time it took the rules engine to actually run the rules. It helps diagnose the performance of the rules engine.

#### rulsResult.results  
This is the output from the rules engine. It matches the `outputs` defined in the rules package. These are discussed in more detail on [this page](https://github.com/TekMonksGitHub/monkruls/wiki/Defining-Outputs).


## Using external API testing tools

Any external API testing tool which supports REST APIs can be used to test the rules engine APIs. This includes `curl`.

The figure below shows an illustration of calling the published rules API from [Talend API Tester](https://chrome.google.com/webstore/detail/talend-api-tester-free-ed/aejoelaoggembcahagimdiliamlcdmfm?hl=en) chrome extension.

<p align="center"><img width="1000px" height="565px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/APITesting.png"></p>