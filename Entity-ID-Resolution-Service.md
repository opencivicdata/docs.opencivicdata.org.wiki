# Principles

* Data producers need to be able to reconcile IDs with one another so that data can be shared easily and so that consumers can look up an entity without compiling a set of dozens of ids.
* There will be a finite number of trusted data producers, each of which will become responsible for a subset of the total data set.
* It is not desirable to store all data in a single location, nor to have a forced-sync process that all providers must subscribe to.
* Not all data producers are created equally- Open States may be a canonical source for State legislator information, while a hypothetical OpenIdaho might have knowledge on all levels of Idaho state and municipal government that can be trusted to merge these entities.  A technical solution that embraces this reality is desired to help distribute the problem of merging entities among these data sets.
* Merging is hard, and in many cases will not be possible.  Name alone is not enough to merge legislators. 
* Automated merging is error prone and should be avoided in all but the most extreme cases.
* In lieu of automated merging, a system that provides a useful interface to view and approve 'suggested' merges is the best solution.


# Definitions

* **Entity** - A uniquely identifiable person, organization, etc. that has a number of distinguishable properties (may be name, location, party, photo, etc.) and a need to be referred to by a canonical id.  (Examples might be legislators, candidates, or organizations.)
* **Data Producer** - An organization (formal or informal) that is capable of curating a unique set of entities (not all entities must be unique, but their data cannot be a strict subset of data already curated by another organization- there must be some value added)
* ** Central ID Service ** - A central reconciliation service that is accessible by a trusted set of providers.

# Protocol

* Upon creation of a new entity a provider will create a new id in the form `<prefix>:<country>:<uuid4>`.
  * *prefix* - The proposed prefix is `ocd:person` for people, other prefixes can be created as needed.
  * *country* - ISO 2-letter country code (e.g. `us` for the United States)
  * *uuid4* - A randomly generated UUID4.

# Examples

** WIP - copy from other writeup **