### Setting up the index
[Setting up the index](https://bitbucket.org/sander-m/politicalmashupsearch/wiki/Documentation%20for%20setting%20up%20Elasticsearch%20index)

### To index XML proceedings files
[XML-to-Elasticsearch indexer](https://bitbucket.org/sander-m/politicalmashupsearch/wiki/Documentation%20XML-to-Elasticsearch%20indexer)

### Elasticsearch index
The collection consists of:  
- Proceedings  
- Members  
- Parties  

For every country, we have a separate Elasticsearch index:  
for Dutch proceedings: **nl.proc**,  
for Dutch parties: **nl.p**  
for Dutch members: **nl.m**

for UK proceedings: **uk.proc**,  
for UK parties: **uk.p** (not available)  
for UK members: **uk.m**

for CA proceedings: **ca.proc**,  
for CA parties: **ca.p**  
for CA members: **ca.m**

We have 4 separate Elasticsearch types for Proceedings: **topic, scene, stage_direction, speech**  
[Exact index mappings can be found here](https://bitbucket.org/sander-m/politicalmashupsearch/wiki/ES%20mappings%20proceedings)
---
Elasticsearch queries are defined using DSL JSON queries.  
Communication  with Elasticsearch works with a REST API.
The Elasticsearch instance runs at port 9040.
A query can be executed with *curl*:    

```
#!bash

curl -XPOST 'http://localhost:9040/<INDEX>/<TYPE>/_search?pretty=true' -d '<QUERY_JSON>'
```
## Example queries
Text highlighting in query matches is provided by Elasticsearch, simpy using this JSON clause at the bottom:  

```
#!JSON
  "highlight":{
    "fields":{
      "fulltext":{}
    }
```

Search for **speeches** with query text "Nederland kapot bezuinigen", in the period 2010 - 2014:

```
#!bash

curl -XPOST 'http://localhost:9040/nl.proc/speech/_search?pretty=true' -d '{
  "query":{
    "filtered":{
      "query":{
        "match":{
          "fulltext":"Nederland kapot bezuinigen"
        }
      },
      "filter":{
        "bool":{
          "must":[
            {
              "range":{
                "dc_date":{
                  "gte":"2010",
                  "lte":"2014"
                }
              }
            }
          ]
        }
      }
    }
  },
  "highlight":{
    "fields":{
      "fulltext":{

      }
    }
  }
}
'
```
**Note: Phrase queries can be executed by adding "type":  "phrase" to the query match clause**

Search for **speeches** from Wilders(nl.m.02258) with query text "Nederland kapot bezuinigen", in the period 2010 - 2014  

```
#!bash

curl -XPOST 'http://localhost:9040/nl.proc/speech/_search?pretty=true' -d '{
  "query":{
    "filtered":{
      "query":{
        "match":{
          "fulltext":"Nederland kapot bezuinigen"
        }
      },
      "filter":{
        "bool":{
          "must":[
            {
              "range":{
                "dc_date":{
                  "gte":"2010",
                  "lte":"2014"
                }
              }
            },
            {
              "term":{
                "member_ref":"nl.m.02258"
              }
            }
          ]
        }
      }
    }
  },
  "highlight":{
    "fields":{
      "fulltext":{

      }
    }
  }
}
'
```
We can search at different granularity levels. ('fijnmazigheid').  
Search for **scenes** of speaker Mark Rutte(nl.m.02396) with query text "belastingverlaging",
with speakers Wilders(nl.m.02258) and Pechtold(nl.m.02993) both speaking in this scene.

```
#!bash
curl -XPOST 'http://localhost:9040/nl.proc/scene/_search?pretty=true' -d '{
  "query":{
    "filtered":{
      "query":{
        "match":{
          "fulltext":"belastingverlaging"
        }
      },
      "filter":{
        "bool":{
          "must":[
            {
              "term":{
              	"member_ref":"nl.m.02396"
              }
            },
            {
              "term":{
                "speakers":"nl.m.02252"
              }
            },
            {
              "term":{
                "speakers":"nl.m.02993"
              }
            }
          ]
        }
      }
    }
  },
  "highlight":{
    "fields":{
      "fulltext":{

      }
    }
  }
}
'

```
Search for all **topics** about "islam" without Wilders speaking:

```
#!bash
curl -XPOST 'http://localhost:9040/nl.proc/topic/_search?pretty=true' -d '{
  "query":{
    "filtered":{
      "query":{
        "match":{
          "fulltext":"islam"
        }
      },
      "filter":{
        "bool":{
          "must_not":[
            {
              "term":{
                "party_ref":"nl.m.02258"
              }
            }
          ]
        }
      }
    }
  },
  "highlight":{
    "fields":{
      "fulltext":{}
    }
  }
}
'

```
**Scenes** van Wilders waar Pechtold hem niet in interrumpeert  

```
#!bash
curl -XPOST 'http://localhost:9040/nl.proc/scene/_search?pretty=true' -d '{
  "query":{
    "filtered":{
      "filter":{
        "bool":{
          "must":[ 
            {
              "term":{
                "member_ref":"nl.m.02258"
              }
            }
          ],
          "must_not":[
            {
              "term":{
                "speakers":"nl.m.02993"
              }
            }
          ]
        }
      }
    }
  },
  "highlight":{
    "fields":{
      "fulltext":{}
    }
  }
}
'
```
Alle **scenes** over Europa van de PVV waarin D66 interrumpeert:  

```
#!bash
curl -XPOST 'http://localhost:9040/nl.proc/scene/_search?pretty=true' -d '{
  "query":{
    "filtered":{
      "query":{
        "match":{
          "fulltext":"Europa"
        }
      },
      "filter":{
        "bool":{
          "must":[
            {
              "term":{
                "party_ref":"nl.p.pvv"
              }
            },
            {
              "term":{
                "parties":"nl.p.d66"
              }
            }
          ]
        }
      }
    }
  },
  "highlight":{
    "fields":{
      "fulltext":{

      }
    }
  }
}
'

```