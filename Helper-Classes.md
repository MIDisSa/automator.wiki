We created a few classes to help map data.

## CSVReader
The CSVReader class deals with a clean and processed csv file and stores the relevant values in the correct places in another helper class called 'Parameters'

## Parameters
The Parameters class' purpose is to store the values it is handed by the CSVReader and provide them when needed via getters.

## ABMRunner
The ABMRunner starts up our Agent-based Model and interacts with it using NetLogo's Controlling API. It gets the values from the Parameters class and configures the ABM accordingly. After that it runs the model for a certain amount of days and reports the results, how many adopters and considerers there are at the end.

## CLIRunner
The CLIRunner contains and runs the CLI-commands to run the selected optimization in the background using BehaviorSearch (Optimization tool which comes with NetLogo). There is no direct output, but the optimizer stores the CSV-files which contain the optimization's results in a separate results folder in the repository.

## ModelInput

## ModelResults