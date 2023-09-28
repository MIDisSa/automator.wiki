We created a few classes to help map data.

## CSVReader
The CSVReader class deals with a clean and processed csv file and stores the relevant values in the correct places in another helper class called 'Parameters'

## Parameters
The Parameters class' purpose is to store the values it is handed by the CSVReader and provide them when needed via getters.

## ABMRunner
The ABMRunner starts up our Agent-based Model and interacts with it using NetLogo's Controlling API. It gets the values from the Parameters class and configures the ABM accordingly. After that it runs the model for a certain amount of days and reports the results, how many adopters and considerers there are at the end.

## CLIRunner
The CLIRunner contains and runs the CLI-commands to run the selected optimization in the background using BehaviorSearch (Optimization tool which comes with NetLogo). There is no direct output, the optimizer instead creates CSV-files with the results and stores them in a separate folder in the repository.

## ModelInput
This class models the input needed for the NetLogo model. It has three class parameters ```numberOfTicks```, ```frequencyDirectAd```, and ```kindOfIntervention``` and the only methods it contains are the getter methods for these parameters. The ```modelResults``` endpoint receives the three parameters as input in JSON form and maps it directly into the class.

## ModelResults
The ModelResults class has a similar function to the ModelInput class. It contains as class parameters all the parameters that the model returns (```awareFarmers```, ```adopters```, ```awareFarmersPerTick```, ```adoptersPerTick```) and provides getter and setter methods for those parameters.