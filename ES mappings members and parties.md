**member**    
```
#!json
"member" : {
  "dynamic": "strict",
  "properties" : {
    "id" : {
        "type" : "string",
        "index" : "not_analyzed"    
    },
    "first" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "last" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "full" : {
        "type" : "string",
        "analyzer" : "standard"
    },
    "full_alternative" : {
        "type" : "string",
        "analyzer" : "standard"
    },
    "initials" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "gender" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "born_date" : {
        "type" : "date",
        "format" : "dateOptionalTime || yyyy-MM-ddZ"
    },
    "born_place" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "party_ref" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "biography" : {
        "type" : "string",
        "analyzer" : "pm_analyzer"
    },
    "alternative_names" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "dc_title" : {
        "type" : "string",
        "analyzer" : "standard"
    },
    "dc_identifier" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "dc_date" : {
        "type" : "date",
        "format" : "dateOptionalTime || yyyy-MM-ddZ"
    }
  }
}
```

**party**
```
#!json
"party" : {
  "dynamic": "strict",
  "properties" : {
    "id" : {
        "type": "string",
        "index" : "not_analyzed"    
    },
    "name" : {
        "type" : "string",
        "analyzer" : "standard"
    },
    "name_short" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "name_long" : {
        "type" : "string",
        "analyzer" : "standard"
    },
    "dc_title" : {
        "type" : "string",
        "analyzer" : "standard"
    },
    "dc_identifier" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "dc_date" : {
        "type" : "date",
        "format" : "dateOptionalTime || yyyy-MM-ddZ"
    },
    "alternative_names" : {
        "type" : "string",
        "index" : "not_analyzed"
    }
  }
}
```    