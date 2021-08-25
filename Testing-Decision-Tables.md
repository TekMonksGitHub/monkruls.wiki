# Testing Decision Tables in the IDE

Decision tables are complex artifacts that usually can embed multiple complex rules within each row, and operate over multiple objects and data. 

They are the most powerful, yet a fairly good visual means of developing rules.

Monkruls IDE embeds a full testing environment for the decision tables, to help author accurate decision tables, which perform as expected during runtime.

To test a decision table within the IDE follow the following steps

## Step 1 - Code the table or load it
The decision table can be coded within the IDE using the Monkruls Expression Language. The instructions to do so are documented on the [Creating Decision Tables](https://github.com/TekMonksGitHub/monkruls/wiki/Creating-Decision-Tables#creating-decision-tables) page.  

<p align="center"><img width="858" height="498" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/gpaDecisionTable.png"></p>

Alternatively, the decision table can be developed in any external Spreadsheet software, for example, Excel. Save the sheet as CSV and then click the `Load` button in the Decision Table editor to import the CSV directly into the IDE.

## Step 2 - Define the test objects
The decision table will usually operate over incoming data, i.e. Objects. These can be added in two ways - one is via test objects, the second is in the Decision Table editor itself.

### Adding test objects via IDE
The IDE allows defining test objects for decision tables in two ways. The first is to define test objects by clicking the `Test Object` icon <img width="73" height="60" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/testObject.png"> and adding them to the project. Double click the added Test Object node in the project diagram to define the object. The test objects can be in JSON or CSV format. The format to use depends on the rules coded into the decision tables themselves. Usually, JSON would be preferred.

<p align="center"><img width="302" height="242" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/typePicker.png"></p>


The image below displays a test object - defining a student object in JSON that gets an output of "Distinction" for the decision table listed above.

<p align="center"><img width="1022" height="662" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/studentObjectJSON.png"></p>

### Adding test objects in the decision table editor
The second way is to define the test object on the Decision Table editor itself. There is a second sheet inside the Decision Table editor called "Objects". This tab can be right-clicked to change its name to match the object the decision table is operating on. This obviously, is limited to testing decision tables that operate on single incoming objects and can accept data in CSV format. However, it makes quick testing quite easy.

The image below displays a test object - defining the same student object in CSV format, that gets an output of "Pass" for the decision table listed above. Notice how the tab has been renamed to "Student" as that is what the decision table is expecting.

<p align="center"><img width="1022" height="662" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/studentObjectCSV.png"></p>


Once the test objects have been defined, we can proceed to step 3.

## Step 3 - Run the test
Once the test objects and decision table have been defined, open the decision table in the decision table editor, by double-clicking it in the project. Once it is open, click the `Test` button to run the test. A rules engine output window will open, showing the complete output. Also, the IDE will visually highlight the rows which failed to pass the input object by highlighting them in light red color. This allows quick testing of the decision tables against various inputs, to ensure they perform as expected.

The image below shows the output of the test run using the `Student` object defined in step 2 which produces a result of "Pass".

<p align="center"><img width="1022" height="662" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/decisionTableTestRun.png"></p>


Notice, the rules which failed are highlighted in red. The rules engine's raw output is also listed in the floating window which opened up.

The decision table editor can be reset, to hide the test results, using the reset button on the tab bar. <img width="47" height="40" src="https://github.com/TekMonksGitHub/raw/raw/master/monkruls/resetButton.png">