Dependency Management
===

Monkruls supports adding dependencies between rule executions. The following types of dependencies can be created

* Between simple rules
* Inside the decision table itself
* Between decision tables 
* Between rules and decision tables

## Adding a dependency using the IDE

To add a dependency from the IDE simply drag the connector from the rule or the decision table to the other rule or decision table which depends on the parent executing first.

The figure below demonstrates adding a dependency using the IDE. In its example, `Decision1` decision table is dependent upon the execution of `Rule2` first, which itself is dependent upon `Rule1`.

<p align="center"><img width="786" height="411" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/dependencyExample.png"></p>

Please note, all rules within the IDE are currently added to a single rules bundle. Thus, sandwiching a decision table between two simple rules is not possible, as it will create a dependency cycle. This is a limitation of the IDE.

## Adding a dependency manually

To add dependencies manually just list the rules in the order of the dependency. This is sufficient. 

For example, in the following rules declarations, the rule `CompareDegree` is evaluated first, and then the rule `MeetsGradRequirements` is evaluated since they are listed in that order.

```
[
    {
        "name": "CompareDegree",
	"condition": "caseInsensitiveIsNotEqual(Degree,'fail')",
        "do": ["object.meets_gpa = 1","object.degree=Degree"],
        "else_do": ["object.meets_gpa = 0","object.degree=Degree"],
        "reason": "Degree shows failed, most probably GPA issue."
    },
    {
        "name": "MeetsGradRequirements",
	"condition": "object.meets_gpa",
        "do": "object.meets_grad = 1",
        "else_do": "object.meets_grad = 0",
        "reason": "One of the graduation conditions above was not met."
    }
]
```

Similarly, the rules bundles are also evaluated in the order they are listed. For example in the following example the rules bundle `rules` is evaluated first, then the rules bundle with decision table `Decision1`. Within the bundle `rules`, `Rule1` is executed first, and then `Rule2`.

```
{
    "rule_bundles": [
        {
            "name": "rules",
            "rules": [
                {
                    "description": "Rule1",
                    "nodeName": "rule",
                    "id": "Rule1"
                },
                {
                    "description": "Rule2",
                    "nodeName": "rule",
                    "id": "Rule2"
                }
            ],
            "id": "rulesBundle"
        },
        {
            "name": "Decision1",
            "rules": [
                {
                    "description": "Decision1",
                    "nodeName": "decision",
                    "id": "Decision1"
                }
            ],
            "id": "Decision1Bundle"
        }
    ],
    "functions": [],
    "data": [],
    "rule_parameters": [],
    "outputs": [],
    "objects": [],
    "simulations": []
}
```

## Dependencies between the rows of a table
The rows of the decision table are implicitly dependent on each other. They are evaluated and executed in the order in which they are written, in a top-down hierarchy.

In the figure below, the rule for the `Fail` condition is evaluated first, then the rule for the `Pass` condition.

<p align="center"><img width="852" height="445" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/dependencyDecisionTable.png"></p>

## Auto resolution of dependencies 
Do note, if the rules or decision tables have interdependencies, that is, the solution from one affects a previous one, then the rules engine can take care of those regardless of the order they are run in, as the engine can figure out if a latter rule affects the internal state which requires previous rules to be evaluated again.

So one needn't worry about state transitions when documenting or developing dependencies.

Also as a best practice, it is strongly recommended to limit dependencies to the minimum set possible.
