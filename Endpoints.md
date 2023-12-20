| Rest Mapping | Endpoint | RequestBody | Return | Implemented | Status |
|--------------|----------|-------------|--------|-------------|--------|
| GET | / | | "Greetings from Spring Boot!" | x |
| GET | /downloadOptimizationResultsCSV |  | CSV | X | OK - 200 |
| GET | /downloadOptimizationResultsCSV |  | CSV |  | Bad - 400 |
| GET | /downloadModelResultsCSV |  | CSV | X | OK - 200 |
| GET | /downloadModelResultsCSV |  | CSV |  | Bad - 400 |
| POST | /clearResultCSVs |  |  | X | OK - 200 |
| POST | /clearResultCSVs |  |  |  | Bad - 400 |
| POST | /updateInput | DataInput (json) | void | X | OK - 200 |
| POST | /updateInput | DataInput (json) | void | X | Bad Request - 400 |
| PUT | /resetInput |  | workingDataInput (json) | X | OK - 200 |
| POST | /updateGlobalInput | UserInput (json) | void | X | OK - 200 |
| POST | /updateGlobalInput | UserInput (json) | void | X | Not Acceptable - 406 |
| POST | /resetGlobalInput |  | workingGlobalInput (json) | X | OK - 200 |
| POST | /results | UserInput (json) | ModelResults (json) | X | OK - 200 |
| POST | /results | UserInput (json) (faulty) | ModelResults (json) | X | Not Acceptable - 406 |
| POST | /results | UserInput (json) | ModelResults (json) (faulty) | X | Conflict - 409 |
| POST | /testUpdateXML | UserInput (json) |  | X | OK - 200 |
| POST | /optimization | OptimizationType (String) | OptimizationOutput (json) |  | Ok - 200 |
| POST | /optimization | OptimizationType (String) (faulty) | OptimizationOutput (json) |  | Not Acceptable - 406 |
| POST | /optimization | OptimizationType (String) | OptimizationOutput (json) (faulty) |  | Conflict - 409 |
| POST | /uploadRawCSV | CSV File | | X | Ok - 200 |
| POST | /uploadRawCSV |  | | X | Bad Request - 400 |
| POST | /uploadRawCSV | non-CSV File | | X | Unsupported Media Type - 415 |
| GET | /testOptimizer | | optimizer result of test model | x |
| POST | /resultsGUI | UserInput | | | Not Acceptable - 406 |
| POST | /resultsGUI | UserInput | | | OK - 200 |