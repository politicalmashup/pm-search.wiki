The Python script located in **es/pmsearch/index/mapping** should be used for creating the Elasticsearch index with all types automatically. This has to be done *before* using the indexer.

Usage for index creation:

```
#!bash
cd es/pmsearch/index/mapping
python manage_indices.py create <country code>
```

Deleting an index:
```
#!bash
cd es/pmsearch/index/mapping
python manage_indices.py delete <country code>
```

<country code> should be one of: nl, uk, ca