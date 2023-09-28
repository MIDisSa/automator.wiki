| Rest Mapping | Endpoint | RequestBody | Return | Implemented |
|--------------|----------|-------------|--------|-------------|
| GET | / | | "Greetings from Spring Boot!" |x
| POST | /results | ModelInput | ModelResults |x
| GET | /maxAdopters | | CSV with values to maximize Adopters |x
| GET | /maxKnowledge | | CSV with values to maximize Adopters + Considerers |x
| GET | /minCost | | CSV with values to minimize intervention cost per Adopter |x
| GET | /testOptimizer | | optimizer result of test model | x
| POST | /uploadCSV | CSV File | | x