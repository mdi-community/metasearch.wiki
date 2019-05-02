# Model for cross-repository queries

## Describing a query

* query constraints
  * text terms to be applied against unspecified fields
  * recognized common terms
    * e.g. species, person-name, ...?
    * if the term is used in the query, it is applied to a repository query in the most appropriate way to that repository
    * repository is not required to use the constraint on a particular term if it is not appropriate

## Executing and managing a query

* Each repository has an adapter layer that takes generalized constraints into the specific syntax of the repository

## Organizing results

Result of a query is a list of result sets where each item is a result from a repository.
Generally, should be able to get result data from a particular repository in its native form.

Common container for holding a result from a repository, include:
 * number of matched records
 * set of 
 * (anything else?)

A result object might look like:
```JavaScript
{
  "totalMatches": 123,  // total number of records matching the query
  "length": 20,         // number of records in this set of results
  "begin": 0,           // index/sequence number of the first record in this result
  "search": {
    "text": "...",             // the text this search was looking for
    "restrictions": { "..." }  // the constraints/facets affecting the returned results
  },
  "next":  "https://...",  // url for retrieving the next set of results (optional)
  "results": [ { "..." }, { "..." }, { "..." } ]  // an array containing the returned results
}
```
A common container for encapsulating a single matched record would be in each of the array entries. This might look like:
```json
{
  "id": "5c9e7a53de363b00017b6bc5",
  "name": "Common Material Name",
  "description": "Friendly free text description where available",
  "author": { "name": "Author Name", "orcid": "ORCID ID" },
  "elements": "C 8 H 10 N 4 O 2",
  "native": {
    "object": "contains native representations",
    "smiles": "Cn1cnc2c1c(=O)n(C)c(=O)n2C"
  }
}
```
where the ID field is a unique identifier for the result, the elements are optional and give the elements in the sample/material/chemical system with optional proportions. Many of these elements could be enhanced through the use of JSON-LD.