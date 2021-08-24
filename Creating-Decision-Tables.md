Creating Decision Tables
==

Monkruls supports two different mechanisms to create rules - Decision Tables and Simple Rules.

Both are interchangeable and equally powerful, that is, there is nothing that simple rules can do, which a decision table can't and vice versa.

Using one or the other is a matter of choice and business domain.

That said, decision tables are more visual, and thus, may be more suited to business users.

## Decision Table
A decision table consists of columns that can be conditioned on properties of incoming objects, written in Expression Language.

To learn more about Javascript Expression Language please click [this link.](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_Operators)

If the conditions listed in the various columns evaluate as `true`, then the table can specify the properties to set. If the column name for a table column doesn't match incoming object properties, then it is taken as a value to set by the rules engine, if the other columns evaluate to `true`.

`Reason` is a special column name, and the rules engine uses it to add reasons for the rules listed in the column. The combination of these reasons can explain the reasoning behind the rules engine making the decision it did, in natural language. It helps in human understanding of the rules engine decisions which is very important both from a logical and audit perspective.

The image below demonstrates a simple decision table, which will help illustrate these concepts.

<p align="center"><img width="858" height="498" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/gpaDecisionTable.png"></p>

This decision table expects an incoming object called *Student* which will contain *Name* and *GPA* as arrays. An example incoming object, which matches this format, is shown below.

```
"objects": [{
	"description": "Student - Passes",
	"name": "Student",
	"data": {"Name":["Jake Smith"], "GPA":["3.6"]}
}]
```

The format for the input objects really depends on what the rules expect. The Monkruls engine is flexible and does not impose any particular format. This allows for complete freedom and flexibility to rule developers to define their input models, based on their business domains.

The first column in the decision table checks the GPA. The column name is `Student.GPA`. `$` is a special short-form notation in decision tables. It expands to the column name. So `$[0]` expands to `Student.GPA[0]`, as the column name is Student.GPA. In the object shown above `Student.GPA[0]` is equal to `3.6`. So the conditions listed under this column, check various GPA limits.

If the column name doesn't match any incoming properties, then it implies the rules engine should set this property if the conditions listed in other columns are `true`. Thus, this decision table sets a new property called `Student.Outcome` which is set to either `Fail`, `Pass` or `Distinction` depending on the incoming object and the rules listed in the table.

It is also possible to code the value to set as a result of conditions evaluating to `true`, by listing the property name in parenthesis in the column name. This is better illustrated below.

<p align="center"><img width="882" height="209" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/decisionTableAlternateOutput.png"></p>

Both this table and the original table perform the same actions, which is set `Student.Outcome` depending on the rules coded into the table. Which notation to use, depends on what is easier to maintain and understand by the business users.

The conditions inside the decision table can use variables instead of hard-coded values. For example, the row for Distinction could be written as following in Monkruls Expression Language

<p align="center"><img width="858" height="123" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/decisionTableVariables.png"></p>

When written in this format, `MinimumGPAForDistinction` is a variable, whose value would be supplied independently of the Decision Table, and can be changed later. A variable is provided to the rules engine by enclosing its name between the `{{` and `}}` symbols. Variable names can have spaces, though it is not encouraged. 

## Adding Decision Tables using IDE
In the IDE a new rule can be added by clicking the Decision icon <img width="61" height="70" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/decisionIcon.png">. The figure below shows a simple Decision Table being added to the IDE.

<p>&nbsp;</p>
<p align="center"><img width="1016" height="489" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/decisionTableAdded.png"></p>

Once it has been added, double click the Decision icon to define the table.

## Adding Decision Tables manually
To manually add the decision tables, save them as a CSV from some other editor, for example, Excel. The CSV can be imported directly into the IDE by using the `Load` button in the decision table editor. Alternatively, the CSV can be pasted into the package, under the rules bundle section. Remember to add `csv://` scheme to identify that it is in a CSV format. The figure below illustrates the same decision table embedded manually into a complete rules package.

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
	"objects": []
}
```

## Rule Dependencies
In a decision table, the rules are evaluated in the order they are listed in the decision table. For example, in the given table, the student will be evaluated for Distinction first, then for the passing grade, and finally for failure.

<p align="center"><img width="858" height="498" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/gpaDecisionTable.png"></p>

Do note, if the rules have interdependencies, the rules engine can take care of those regardless of the order they are run in, as the engine can figure out if a latter rule affects the internal state which requires previous rules to be evaluated again.  