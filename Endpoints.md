| Rest Mapping | Endpoint | RequestBody | Return | Implemented | Status |
|--------------|----------|-------------|--------|-------------|--------|
| GET | / | | "Greetings from Spring Boot!" | x |
| GET | /testOptimizer | | optimizer result of test model | x |
| POST | /updateGlobalInput | parameters as json | void |  | OK - 200 |
| POST | /updateGlobalInput | parameters as json | void |  | Bad Request - 400 |
| POST | /resetGlobalInput |  | workingGlobalInput | | OK - 200 |
| POST | /resetGlobalInput |  | workingGlobalInput | | Bad Request - 400 |
| POST | /results | UserInput | ModelResults |  | OK - 200 |
| POST | /results | UserInput (faulty) | ModelResults |  | Not Acceptable - 406 |
| POST | /results | UserInput | ModelResults (faulty) |  | Conflict - 409 |
| POST | /resultsGUI | UserInput | | | Not Acceptable - 406 |
| POST | /resultsGUI | UserInput | | | OK - 200 |
| POST | /optimization | OptimizationType (String) | json with optimal values |  | Ok - 200 |
| POST | /optimization | OptimizationType (String) (faulty) | json with optimal values |  | Not Acceptable - 406 |
| POST | /optimization | OptimizationType (String) | json with optimal values (faulty) |  | Conflict - 409 |
| POST | /uploadRawCSV | CSV File | | X | Ok - 200 |
| POST | /uploadRawCSV |  | | X | Bad Request - 400 |
| POST | /uploadRawCSV | non-CSV File | | X | Unsupported Media Type - 415 |
| POST | /updateInput | parameters as json | void | X | OK - 200 |
| POST | /updateInput | parameters as json | void | X | Bad Request - 400 |
| PUT | /resetInput |  | workingDataInput | X | OK - 200 |
| PUT | /resetInput |  | workingDataInput | | Bad Request - 400 |
| GET | /exportOptimizationResults |  | CSV |  | OK - 200 |
| GET | /exportOptimizationResults |  | CSV |  | Bad - 400 |
| GET | /exportModelResults |  | CSV |  | OK - 200 |
| GET | /exportModelResults |  | CSV |  | Bad - 400 |