Each elasticsearch type (topic, scene, stage_direction, speech)  has its own mapping  
**topic**  
```
#!json
"topic" : {
  "dynamic": "strict",
  "properties" : {
    "id" : {
        "type": "string",    
        "index" : "not_analyzed"  
    },
    "fulltext" : {
        "type" :    "string",
        "analyzer": "pm_analyzer",
        "fielddata": { 
	        "filter": {
				"frequency": { 
					"min": 0.001, 
					"max": 0.50
				}
	        }
	    }
    },
    "topic_title" : {
        "type" : "string",
        "analyzer" : "pm_analyzer"
    },
    "speakers" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "parties" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "paragraphs_count" : {
    	"type" : "integer",
    	"index" : "not_analyzed"	
    },
    "speeches_count" : {
    	"type" : "integer",
    	"index" : "not_analyzed"	
    },
    "scenes_count" : {
    	"type" : "integer",
    	"index" : "not_analyzed"	
    },
    "stagedirs_count" : {
    	"type" : "integer",
    	"index" : "not_analyzed"	
    },
    "dc_identifier" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "dc_date" : {
        "type" : "date",
        "format" : "dateOptionalTime || yyyy-MM-ddZ"
    },
    "pm_house" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "pm_legislative_period" : {
        "type" : "string",
        "index" : "no"
    },
    "main_categories" : {
    	"type" : "string",
		"index" : "not_analyzed"
    },
    "sub_categories" : {
    	"type" : "string",
		"index" : "not_analyzed"
    },
    "dossier_numbers" : {
    	"type" : "string",
		"index" : "not_analyzed"
    }
  }
}
```

**scene**
```
#!json
"scene" : {
  "dynamic": "strict",
  "properties" : {
    "id" : {
        "type": "string",
        "index" : "not_analyzed"    
    },
    "type" : {
        "type" : "string",
        "index" : "not_analyzed"  
    },
    "topic_title" : {
        "type" : "string",
        "analyzer" : "pm_analyzer"
    },
    "speaker" : {
        "type" : "string",            
        "index" : "not_analyzed"  
    },
    "member_ref" : {
    	"type" : "string",
    	"index" : "not_analyzed"
    },
    "fulltext" : {
        "type" :    "string",
        "analyzer": "pm_analyzer",
        "fielddata": { 
	        "filter": {
				"frequency": { 
					"min": 0.001, 
					"max": 0.50
				}
	        }
	    }
    },
    "function" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "speakers" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "party" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "party_ref" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "parties" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "role" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "paragraphs_count" : {
    	"type" : "integer",
    	"index" : "not_analyzed"	
    },
    "speeches_count" : {
    	"type" : "integer",
    	"index" : "not_analyzed"	
    },
    "stagedirs_count" : {
    	"type" : "integer",
    	"index" : "not_analyzed"	
    },
    "parent_topic" : {
    	"type" : "string",	
    	"index" : "not_analyzed"
    },
    "dc_identifier" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "dc_date" : {
        "type" : "date",
        "format" : "dateOptionalTime || yyyy-MM-ddZ"
    },
    "pm_house" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "pm_legislative_period" : {
        "type" : "string",
        "index" : "no"
    },
    "main_categories" : {
    	"type" : "string",
		"index" : "not_analyzed"

    },
    "sub_categories" : {
    	"type" : "string",
		"index" : "not_analyzed"
    },
    "dossier_numbers" : {
    	"type" : "string",
		"index" : "not_analyzed"
    }
  }
}
```

**stage_direction**  
```
#!json
"stage_direction" : {
  "dynamic": "strict",
  "properties" : {
    "id" : {
        "type": "string",
        "index" : "not_analyzed"   
    },
  	"type" : {
  	    "type" : "string",
        "index" : "not_analyzed"
  	},
    "fulltext" : {
        "type" :    "string",
        "analyzer": "pm_analyzer",
         "fielddata": {
	        "filter": {
				"frequency": { 
					"min": 0.0001, 
					"max": 0.50
				}
	        }
	    }
    },
    "topic_title" : {
        "type" : "string",
        "analyzer" : "pm_analyzer"
    },
    "contains_speeches" : {
    	"type" : "integer",
    	"index" : "not_analyzed"	
    },
    "paragraphs_count" : {
    	"type" : "integer",
    	"index" : "not_analyzed"	
    },
    "speeches_count" : {
    	"type" : "integer",
    	"index" : "not_analyzed"	
    },
    "parent_topic" : {
    	"type" : "string",	
    	"index" : "not_analyzed"
    },
    "parent_scene" : {
    	"type" : "string",	
    	"index" : "not_analyzed"
    },
  	"speakers" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
  	"parties" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "dc_identifier" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "dc_date" : {
        "type" : "date",
        "format" : "dateOptionalTime || yyyy-MM-ddZ"
    },
    "pm_house" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "pm_legislative_period" : {
        "type" : "string",
        "index" : "no"
    },
    "main_categories" : {
    	"type" : "string",
		"index" : "not_analyzed"
    },
    "sub_categories" : {
    	"type" : "string",
		"index" : "not_analyzed"
    },
    "dossier_numbers" : {
    	"type" : "string",
		"index" : "not_analyzed"
    }
  }
}
```

**speech**

```
#!json
"speech" : {
  "dynamic": "strict",
  "properties" : {
    "id" : {
        "type": "string",
        "index" : "not_analyzed"  
    },
    "fulltext" : {
        "type" :    "string",
        "analyzer": "pm_analyzer",
         "fielddata": { 
	        "filter": {
				"frequency": { 
					"min": 0.0001, 
					"max": 0.50
				}
	        }
	    }
    },
    "topic_title" : {
        "type" : "string",
        "analyzer" : "pm_analyzer"
    },
    "function" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "speaker" : {
        "type" : "string",
        "analyzer": "standard"
    },
    "member_ref" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "party" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "party_ref" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "role" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "paragraphs_count" : {
    	"type" : "integer",
    	"index" : "not_analyzed"	
    },
    "parent_topic" : {
    	"type" : "string",	
    	"index" : "not_analyzed"
    },
    "parent_scene" : {
    	"type" : "string",	
    	"index" : "not_analyzed"
    },
   	"parent_stagedir" : {
    	"type" : "string",	
    	"index" : "not_analyzed"
    },
    "dc_identifier" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "dc_date" : {
        "type" : "date",
        "format" : "dateOptionalTime || yyyy-MM-ddZ"
    },
    "pm_house" : {
        "type" : "string",
        "index" : "not_analyzed"
    },
    "pm_legislative_period" : {
        "type" : "string",
        "index" : "no"
    },
    "main_categories" : {
    	"type" : "string",
		"index" : "not_analyzed"
    },
    "sub_categories" : {
    	"type" : "string",
		"index" : "not_analyzed"
    },
    "dossier_numbers" : {
    	"type" : "string",
		"index" : "not_analyzed"
    }
  }
}
```