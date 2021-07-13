# Architecture/Code Overview
* Work in Progress

For a given node:
```
                         (via rest/graphql/odata)
                                   API                           (Blazor REST + GraphQL + OData)
             [EF Provider] <------------------> [BrightChain API Node] 
                                                          || (internal communication)
                                                          ||
                                                          \/         (whitener, basic file ingestion, retrieval, helpers, etc)
                                                 [BrightChain Service]
                                                          ||
                                                          ||
                                                          \/
                                             (Connect to other nodes via Dapr)

```
https://github.com/The-Revolution-Network/BrightChain/discussions/42