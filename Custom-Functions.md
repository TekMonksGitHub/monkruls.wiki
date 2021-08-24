Adding Expression Language Functions
===
Expression language functions extend the functionality and power of the rules expression language. These are the most powerful extension mechanism available for the rules engine. 

They can also be used to develop an EL grammar that is customized for business users.

All rules engine artifacts, simple rules, decision tables, objects, and data definitions support Expression Language functions.

TekMonks also provides custom function packs, which are domain-dependent and help with ease of development of business rules, for their domain.

## Advantage of using custom functions

Custom functions are primarily useful in two scenarios

### Provide missing functionality  
The first is to provide missing functionality. For example, if we wanted to calculate the average of a list of numbers, we could use the reduce function in Expression Language (EL) or provide a custom function. The following snippet shows how to do this using EL.

```
Student.Grades.reduce((accumulator, currentValue) => accumulator + currentValue)/Student.Grades.length
```

Instead, we could use a custom function called `average` to do the same, maybe more clearly.

```
average(Student.Grades)
```

Clearly, the custom function is more succinct, and maybe also clearer. 

In more extreme cases custom functions can (and are) used to integrate with a database, or an external system via REST APIs or other means.


### Develop an easier to use grammar   
The second purpose of custom functions is to provide an easier to use grammar for the business users. As shown before, they may be more comfortable with the custom function `average` rather than the complicated `reduce` expression language expression. 

This allows the Decision Tables to be used similar to spreadsheets by business users.

Expanding more upon the example listed above, the following figures demonstrate the advantage of using custom functions for domain-specific Expression Language grammar. 
  

Decision table comparing the average of grades of a student to make a decision, without custom functions
<p>&nbsp;</p>
<p align="center"><img width="448" height="106" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/functionsExample1.png"></p>

  
Decision table comparing the average of grades of a student to make a decision, with custom functions
<p>&nbsp;</p>
<p align="center"><img width="308" height="106" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/functionsExample2.png"></p>


## Defining a custom function in the IDE

A custom function can be added to the project by clicking the `Function` icon <img width="56" height="60" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/functionIcon.png">. This adds a custom function node into the rules package. To add the code for the custom function double click the node which should open up a syntax-aware code editor to write the logic for the custom function.

For example, the figure below shows adding in the `average` custom function. Remember to click the <img width="30px" height="25px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/tickIcon.png"> icon, in the top right, to save the properties.

<p>&nbsp;</p>
<p align="center"><img width="1032" height="688" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/customAverageFunction.png"></p>
