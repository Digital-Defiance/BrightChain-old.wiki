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

* EF Provider: EntityFramework provider that keeps a lightweight cache (if not running on a node, otherwise connects directly) of blocks for internal use only and pulls them from the API node as needed to provide data to the service
* BrightChain API Node / BrightChain Service are really the core and work together. Provides methods to ingest and retrieve data and connects to physical storage.

This is a work in progress/concept.