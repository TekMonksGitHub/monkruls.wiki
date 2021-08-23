Creating simple rules and Expression Language
==

Monkruls supports two different mechanisms to create rules - Simple Rules and Decision Tables.

Both are interchangeable and equally powerful, that is, there is nothing that simple rules can do, which a decision table can't and vice versa.

Using one or the other is a matter of choice and business domain.

That said, decision tables are more visual, and thus, may be more suited to business users.

## Simple Expression Language (EL) Rules
A simple EL rule consists of four clauses, each is explained below. An example of a simple rule is documented below, which decides if a student has passed a course or not.

```
{
    "condition": "Student.GPA[0] >= 2.0 && Student.GPA[0] <= 4.0",
    "do": "Student.Outcome='Pass'",
    "else_do": "Student.Outcome='Fail'",
    "reason": "Not able to meet the GPA requirements for graduation."
}
```

**Condition clause**  
This is the actual rule itself, that is, what is the condition for this rule. Incoming objects and data are usually used to build the condition expression. MonkRuls uses an extended version of Javascript Expression Language, with additional operators for variable expansion and a column operator, used only when writing EL expressions for Decision Trees.

To learn more about Javascript Expression Language please click [this link.](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_Operators)

Rules can use variables instead of hard-coded values. For example, the same rule as above but developed using variables would be written as following in Monkruls Expression Language

```
{
    "condition": "Student.GPA[0] >= {{MinimumPassingGPA}} && Student.GPA[0] <= {{MaximumPossibleGPA}}",
    "do": "Student.Outcome='Pass'",
    "else_do": "Student.Outcome='Fail'",
    "reason": "Not able to meet the GPA requirements for graduation."
}
```

When written in this format, `MinimumPassingGPA` and `MaximumPossibleGPA` are variables, whose values would be supplied independently of the rule, and can be changed later. A variable is provided to the rules engine by enclosing its name between the `{{` and `}}` symbols. Variable names can have spaces, though it is not encouraged. 

**Do clause**  
The `do` clause specifies what the engine should do if the condition is evaluated as `true`. Typically, one would modify the value of the incoming object to indicate that it passed evaluation from the rules. The original object itself can be used, or an empty collator object can be provided to collate such rule results.

**Else Do clause**  
The `else_do` clause specifies what the engine should do if the condition is evaluated as `false`. Typically, one would modify the value of the incoming object to indicate that it passed evaluation from the rules. The original object itself can be used, or an empty collator object can be provided to collate such rule results.


**Reason clause**  
The reason clause is used to document why the rule exists, and what the operator should be informed if the rule fails. This is an important clause, as it helps explain why the rules engine made the decision it made. All failed reasons are later documented and returned as output, at the end of the rules run. 

The combination of these reasons can explain in natural language the reasoning behind the rules engine making the decision it did. It helps in human understanding of the rules engine decisions which is very important both from a logical and audit perspective.

## Adding rules using IDE
In the IDE a new rule can be added by clicking the rules icon. The figure below shows a simple rule being added to the IDE.

<p align="center"><img width="1000" height="670" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/EmptyRule.png"></p>

Once it has been added, double click the rule to define its various clauses, i.e. conditions, do, else_do and reason. See the figure below for the same rule as above, defined using the IDE.

<p align="center"><img width="1000" height="670" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/FilledRule.png"></p>

## Rule Dependencies
Monkruls supports adding rule dependencies. If the rules are being developed manually, then the order in which they are listed, is the evaluation order. 

For example, in the following rules declarations, the rule `CompareDegree` is evaluated first, and then the rule `MeetsGradRequirements` is evaluated since they are listed in that order. 

Do note, if the rules have interdependencies, the rules engine can take care of those regardless of the order they are run in, as the engine can figure out if a latter rule affects the internal state which requires previous rules to be evaluated again.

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

In the IDE the same can be achieved by connecting the rules using arrows. For example, in the figure below, `Rule1` will be evaluated before `Rule2`.

<p align="center"><img width="420" height="244" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/ruleDependencies.png"></p>

