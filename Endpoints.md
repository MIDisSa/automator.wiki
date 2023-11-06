| Rest Mapping | Endpoint | RequestBody | Return | Implemented | Status |
|--------------|----------|-------------|--------|-------------|--------|
| GET | / | | "Greetings from Spring Boot!" | x |
| GET | /testOptimizer | | optimizer result of test model | x |
| POST | /results | ModelInput | ModelResults | X | OK - 200 |
| POST | /results | ModelInput (faulty) | ModelResults | X | Not Acceptable - 406 |
| POST | /results | ModelInput | ModelResults (faulty) | X | Conflict - 409 |
| POST | /resultsGUI | ModelInput | | | Not Acceptable - 406 |
| POST | /resultsGUI | ModelInput | | | OK - 200 |
| POST | /optimization | parameters as json (budget und type optimiz) | json with optimal values | X | Ok - 200 |
| POST | /optimization | parameters as json (budget und type optimiz) (faulty) | json with optimal values | X | Not Acceptable - 406 |
| POST | /optimization | parameters as json (budget und type optimiz) | json with optimal values (faulty) | X | Conflict - 409 |
| POST | /uploadRawCSV | CSV File | | X | Ok - 200 |
| POST | /uploadRawCSV |  | | X | Bad Request - 400 |
| POST | /uploadRawCSV | non-CSV File | | X | Unsupported Media Type - 415 |
| POST | /updateInput | parameters as json | void | X | OK - 200 |
| POST | /updateInput | parameters as json | void | X | Bad Request - 400 |
| PUT | /resetInput |  | void | X | OK - 200 |
| PUT | /resetInput |  | void | | Bad Request - 400 |