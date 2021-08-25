Running Simulations
===
The following steps document how to run simulations, using various test objects to test the rules logic.

It is best practice to run various simulations, using various scenarios, before publishing the rules package to the rules server.

Monkruls IDE is built to allow easy simulations, to test the rules packages comprehensively. 

Test objects can be created to match various simulations and then executed as part of a simulation bundle.

Multiple simulations can be created, and saved, as part of the rules package.

## Test Objects and Test Scenarios
Test objects and simulations share a close relationship. This is because test objects form the input for a simulation. Test objects can be added to the project by following the instructions on [this page](https://github.com/TekMonksGitHub/monkruls/wiki/Rules-Objects).

A collection of test objects makes up a simulation scenario. The simulation dialog allows dragging and dropping the test objects to set up the inputs for the simulation. 

Once a simulation has been setup, please remember to click the <img width="30px" height="25px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/tickIcon.png">  icon, in the top right corner, to save the simulation. 

Multiple test scenarios can be saved as simulations to test out the rules logic comprehensively.

The figure below shows two simulations added to the rules package, to test two different test scenarios.

<p align="center"><img width="1032px" height="690px" src="https://github.com/TekMonksGitHub/raw/blob/master/monkruls/multipleSimulations.png"></p>

## Steps to run a simulation
Follow these steps to create and run a simulation.

**Step 1 Creating the simulation.**  
Click on the `Simulate` icon <img width="56px" height="60px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/simulateIcon.png"> to add a simulation. By default, it will be named `Simulation 1`. Rename it to match the simulation scenario by right clicking it. Double click the simulation node in the diagram to open the simulation designer. Once open, drag `Student - Distinction` to the `Objects to Simulate` column. 

Remember to click the <img width="30px" height="25px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/tickIcon.png"> icon, in the top left, to save the properties. See below for an illustration.

<p align="center"><img width="903px" height="600px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/simulationDrag.png"></p>

**Step 2 Running the simulation.**  
Double click the `Simulation 1` icon to reopen it. Once it is open, click on the `Simulate` button to run the simulation. The output window should now display the result, which is that the student passed with a distinction. The output is shown below.

<p align="center"><img width="903px" height="600px" src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/simulationCompleted.png"></p>

This shows the results from a rule engine run, simulating the given scenario. 