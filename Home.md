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
```
{
  "matches": 42,
  "limit": 2,
  "offset": 0,
  "results": [ { ... }, { ... } ]
}
```
A common container for encapsulating a single matched record would be in each of the array entries. This might look like: