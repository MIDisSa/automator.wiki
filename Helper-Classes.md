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
<img width="365" alt="dataInput" src="https://github.com/ABM-Tanzania/automator/assets/91471725/792b58d9-064d-4982-afa5-2de34eb10db6">


## ModelResults
The ModelResults class has a similar function to the Input classes. It contains as class parameters all the parameters that the model returns (```awareFarmers```, ```adopters```, ```awareFarmersPerTick```, ```adoptersPerTick```, ```nrOfDirectAds```, ```nrOfChiefTrainings```, ```totalCost```) and provides getter and setter methods for those parameters.

## OptimizationOutput


## OptimizationResults
The optimizer returns a specific set of output parameters in a specific form. The OptimizationOutput class' purpose is to store that kind of output and pass it on to the OptimizationResultsConverter class.

## OptimizationResultsConverter
The Converter class converts the optimizer's results which are stored in OptimizationResult into the applications actual output form which is stored in the OptimizationOuput class and can be accessed by the user.

## Parameters
The Parameters class' purpose is to store the values it is handed by the CSVReader and provide them when needed via getters.

## UserInput
The UserInput class is the seconds input class that stores all the model parameters that depend on the user's preferences like number of days the model should run, intervention costs, intervention type etc.
<img width="323" alt="userInput" src="https://github.com/ABM-Tanzania/automator/assets/91471725/6f310b01-a681-4145-9222-33c3cbbad7a7">


## XMLUpdater
The optimizer reads its settings from a specifically structured XML-file. These settings have to be accessed and updated every time the user starts an optimization process. That's what the XMLUpdater class is responsible for.