# Architecture/Code Overview
* Work in Progress

```
                                   API
             [EF Provider] <------------------> [BrightChain API Node] (Blazor REST + GraphQL + OData)
                                                          ||
                                                          ||
                                                          \/
                                                 [BrightChain Service]
                                                           (whitener, etc)
                                                           (basic file ingestion, retrieval, helpers, etc)
```
https://github.com/The-Revolution-Network/BrightChain/discussions/42