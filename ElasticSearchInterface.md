## 2015-02-11 puntjes maarten

###  +
1. Wat is ie snel!!!
1. Wat werkt de autocompletion netjes!

### verbeteringen:

1. (FIXED) partij en persoon restrictie werkt nog niet
1. (FIXED) phrase queries werken niet goed: : "zouden moeten willen"
1. (FIXED) Stop query en andere parameters in GET string in URL
1. (FIXED) De "snippet" gaat niet altijd goed. Bij http://resolver.politicalmashup.nl/nl.proc.sgd.d.196819690000007.3.1 krijg je alleen " Aan de orde is de behandeling van de" als snippet. (Zoek op "aan de orde is"). 

### [Aggregations](id:agg) (DONE)
The following sound really exciting to use in our case

1. <http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/search-aggregations-bucket-significantterms-aggregation.html> , for the different parties _who owns which topic in which way?_
1. <http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/search-aggregations-bucket-datehistogram-aggregation.html> For the n-gram viewer like application, with a breakdown over the parties
1. Standard facets: ik denk dat dat dit is <http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/search-aggregations-bucket-terms-aggregation.html>


## [Bugs](id:bugs)

### 2015-03-06 MM

* Canada
   * In resolver, one cannot click to members
   * Member files are not (yet) in resolver.