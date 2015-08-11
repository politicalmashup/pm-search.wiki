All XML files that are valid according to the [PoliticalMashup schema](http://schema.politicalmashup.nl/schemas.html) can be indexed with a Python script.
*Before* indexing, make sure the Elasticsearch indices and mappings are setup correctly.
[See documentation on how to do this](https://bitbucket.org/sander-m/politicalmashupsearch/wiki/Documentation%20for%20setting%20up%20Elasticsearch%20index).

The indexer script is located in **es/pmsearch/index/indexer**

Instructions how to use:  
```
#!bash
cd es/pmsearch/index/indexer
python pmindexer.py <country code> <index> <xml directory> 
```
where  
<country code> should be one of: nl, uk, ca  
<index> should be one of: proc, m, p

Example:
```
#!bash
python pmindexer.py nl proc data/proceedings
```