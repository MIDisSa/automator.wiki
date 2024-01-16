We created a few classes to help map data.

## ABMRunner
The ABMRunner starts up our Agent-based Model and interacts with it using NetLogo's Controlling API. It gets the values from the Parameters class and configures the ABM accordingly. After that it runs the model for a certain amount of days and reports the results, how many adopters and considerers there are at the end.

## CLIRunner
The CLIRunner contains and runs the CLI-commands to run the selected optimization in the background using BehaviorSearch (Optimization tool which comes with NetLogo). There is no direct output, the optimizer instead creates CSV-files with the results and stores them in a separate folder in the repository.

## CSVBuilder
The CSVBuilder class helps with building the CSV-file which serves as storage for the output data and can be downloaded by the user.

## CSVReader
The CSVReader class deals with a clean and processed csv file and stores the relevant values in the correct places in another helper class called 'Parameters'

## DataInput
The input that the application gets from the frontend is stored in two different input classes. DataInput is one of them. The DataInput class stores all the model parameters which either can be derived from survey data or entered manually by the user.

## ModelResults
The ModelResults class has a similar function to the Input classes. It contains as class parameters all the parameters that the model returns (```awareFarmers```, ```adopters```, ```awareFarmersPerTick```, ```adoptersPerTick```, ```nrOfDirectAds```, ```nrOfChiefTrainings```, ```totalCost```) and provides getter and setter methods for those parameters.

## Parameters
The Parameters class' purpose is to store the values it is handed by the CSVReader and provide them when needed via getters.





## ModelInput
This class models the input needed for the NetLogo model. The only methods it contains are the getter methods for these parameters. The ```modelResults``` endpoint receives these parameters as input in JSON form and maps it directly into the class.
![grafik](https://github.com/ABM-Tanzania/automator/assets/34133192/23879337-39fc-43c0-8017-aae0c4ea1786)

