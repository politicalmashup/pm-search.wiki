# From Exist to Elasticsearch for search in proceedings

## Desires
* Same functionality as in <http://search.politicalmashup.nl/>
* Much faster and relibale
* Updates should be easy


## From XML to JSON

### Documents

* The _fijnmazigheid_ in <http://search.politicalmashup.nl/> specifies three levels: **topic, scene, speech**.
* So within ElasticSearch we must create documents (and indexes) for these **plus  stage_direction**
 

#### Metadata
* Metadata used for facetting is either attached at the right level (eg, speaker at speech), or must be inherited from the meta element at the top of the XML document (eg date, 2e kamer of senaat, etc)

##### Metadata to be inherited at every level
* dc:identifier
* dc:date
* pm:house
* pm:legislative_period

#### Elasticsearch

* See <http://exploringelasticsearch.com/modeling_data.html#sec-modeling-type-basics>
* Maarten thinks it is best to model **topic, scene, speech** as flat json structures.
* Thus without any nesting.
* We do allow for fields with an array as value
* **Sander wat denk je hiervan? Ik vond hier niet zo snel wat over** In <http://exploringelasticsearch.com/modeling_data.html#uid35> lijken ze te piepen over de geneste documenten/types.

###### Example: speech

Here is the Python code:

```
# The whole script for turning a speech into an ElasticSearch like flat json object
import urllib2 
import xmltodict
import json

url = "http://resolver.politicalmashup.nl/nl.proc.sgd.d.198319840000869.2.6.11"
xmlfile= urllib2.urlopen(url).read()
xml_as_dict = xmltodict.parse(xmlfile)
# Grab all text
xml_as_dict['speech']['fulltext']=' '.join(p['#text'] for p in xml_as_dict['speech']['p'])
# add the p'ids as a list
xml_as_dict['speech']['p']= [p['@pm:id'] for p in xml_as_dict['speech']['p']]
# Add the id and remove the original field
xml_as_dict['speech']['_id']=xml_as_dict['speech']['@pm:id']
del xml_as_dict['speech']['@pm:id']
# turn to json
xml_as_flat_json=json.dumps(xml_as_dict['speech'],sort_keys=True,  indent=4, separators=(',', ': '))
#print
print xml_as_flat_json

#TODO remove all other non wanted things inside (eg stage-directions) 
```

**Changes made**

1. One new field: `fulltext`
2. changed the name of the identifier field
3. changed the nested p's into a list of just their id's (in the correct orer of course) **noem dit field children_ids**
4.  Delete all fields not in pm:namespace.


###### Scene's and topics and stage directions
The same process can be applied to these.  *More precisely:*

###### Scene
* store all pm attributes of the scene
* New field: pm:speakers = [ speech/@pm::member-ref for speech in scene]
* New field pm:parties = [ speech/@pm::party-ref for speech in scene]
* plak alle text die ergens onder de scene zit aan elkaar in een textveld
*  en de children_ids = [child/@pm:id for child in scene/*] 

###### Topic
* Net als bij scene, 
* **plus** een text index op het pm:title field  

##### Stage-directions
* Niet veel aan, alleen wat iedereen ook heeft
* inherited fields, eigen id, fulltext, children_ids

## Vesrchillende collecties

* Voor elk parlement/land maken we een afzonderlijke collectie (= verzameling indexen zoals boven aangegeven)
* Gebruik de codes in de identifiers om die collecties aan te geven.
* Dus proceedings van nederland heten _nl.proc_, die van canada _ca.proc_, etc.
* De party bio index van nederland gaat dan _nl.p_ heten (Bijvoorbeeld: <http://resolver.politicalmashup.nl/nl.p.pvda?view=html> ) 
