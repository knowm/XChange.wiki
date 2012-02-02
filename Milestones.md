Developers should refer to the [Design Notes](https://github.com/timmolter/XChange/wiki/Design-Notes) page for implementation details.

## Terms of reference
* MH denotes a "must have" requirement without which the library is useless.
* CH denotes a "could have" requirement without which the library is limited, but still workable for the majority of clients.
* Milestone denotes a collection of requirements that make up a release candidate.
* Data Transfer Object (DTO) for carrying state through the system
* Data Access Object (DAO) wraps DTOs to communicate with remote data 

## Milestone 1 (v0.0.1)
* MH Support for Session against MtGox Bitcoin exchange 
* MH Support for Service for price list (requires request Message and response Message support)
