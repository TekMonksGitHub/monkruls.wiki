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

## Defining a custom function manually

To manually add the custom function, add them to the functions section of the rules package JSON file. The `code` property of the functions object can contain either the actual code for the function or path to a javascript file that contains the code. It is better to embed the code inline, rather than create a package with multiple dependent files.

To convert a file containing the code, into an in-line function there is a utility available under the `tools` subfolder. The usage of this utility is documented below, when this command is run, it will produce valid JSON inline code for the given file. This can be copied and pasted into the rules package to inline the function.

```
$ node tools/filetojsonstring.js ../functions/my_functions.js
```

The figure below illustrates the function definition listed above, embedded manually into a complete rules package.

```
{
    "rule_bundles": [],
    "functions": [
        {
            "name": "average",
            "code": "/*jshint esversion: 6 */\nexports.average = function(array) {\n  \tif (!Array.isArray(array)) return array;\n    else return array.reduce((accum, value)=>accum = accum+value)/array.length;\n};"
        }
    ],
    "data": [],
    "rule_parameters": [],
    "outputs": [],
    "objects": [],
    "simulations": []
}
```

If we were to embed the code file for the function instead then the same could be achieved using the following example. This is a more useful technique if we are developing shared function libraries, as the same code can be shared across multiple rules bundles.

``` 
{
    "rule_bundles": [],
    "functions": [
        {
            "name": "average",
            "code": "/path/to/my/function.js"
        }
    ],
    "data": [],
    "rule_parameters": [],
    "outputs": [],
    "objects": [],
    "simulations": []
}
```

The definition for custom functions has two properties - `name`, which is just an identifying name, `code` which is the actual code.

## Exporting and naming the functions properly
When defining the function remember to export it with the right name. For example, `export.sayHello = function(name) {return "Hello "+name;}` will be called as sayHello("Adam") from expression language. The name the function is exported with is the name used in the Monkruls EL language.

It is also important to not name two functions the same, else one will overwrite the other during rule execution.

## Prebuilt core functions

Monkruls ships with some prebuilt core functions, as part of its Expression Language. These are documented below.

**intersect**  
Returns the intersection of the given arrays, arguments should be array1, array2, ..., array_n. Called as `intersect(array1, array2, ..., array_n)`.

**intersect_size**  
Intersects the given arrays, and returns the size of the intersection array. Arguments should be array1, array2, ..., array_n. Called as `intersect_size(array1, array2, ..., array_n)`.

**union**  
Returns the union of the given arrays. Arguments should be array1, array2, ..., array_n. Called as `union(array1, array2, ..., array_n)`.

**union_size**  
Returns the size of the union of the given arrays. Arguments should be array1, array2, ..., array_n. Called as `union_size(array1, array2, ..., array_n)`.

**object_sum**  
Sums the given object, where each key's value is a numerical value. If the key's value is non-numeric then it assumes it is zero. The two params are - `object` this is the first param and it is the object to use, `keys` this is the second param and is an array of the object's keys to sum. If the second param is skipped, then all the keys of the object are used for calculating the sum. Called as `object_sum(object, keys_to_sum_as_an_array)`.

**sum**  
Sums the given arguments, the caller should call as `sum(numer1, number2, ..., number_n)`.

**count**  
Returns the number of elements inside the given array. Called as `count(array)`.

**match_pattern**  
Returns an array returning sub-elements of the given array which match the given pattern. Called as, `match_pattern(array, pattern)`.

**valueOf**  
Returns the scalar value of the given property inside the given array or object or the value of the global property with the same name. Called as `valueOf(property_name, object)`.


## Additional Custom Function Packages
The following additional custom function packages are available from TekMonks, either as part of the Enterprise subscription or as add-on modules.

* Excel Package - Most Excel functions
* Financial Package - Useful for the financial industry
* Statistics Package - Various Statistical Functions
* Database Connectivity Package - Functions for running queries on various databases like MySQL, PostgreSQL, MariaDB, Oracle.
* API Connectivity Package - Functions for REST APIs.