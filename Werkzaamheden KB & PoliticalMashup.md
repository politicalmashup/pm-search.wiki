#### **Website**
- Nieuwe JavaScript/CSS/HTML front-end voor Elasticsearch kb kranten en pm search.

**Bootstrap**
http://getbootstrap.com/

**AngularJS**
https://angularjs.org/

Indeling interface zoals http://search.politicalmashup.nl/

#### **Backend**
Alle collecties worden geparsed naar Elasticsearch JSON, volgens een geschikte mapping.
Deze JSON wordt vervolgens aan de Elasticsearch bulk indexer gegeven voor indexering.  
Server draait op Go (Golang), moderne programmeertaal die zeer geschikt is voor backend, high-performance.
De code voor KB (zowel front-en backend) kan later worden hergebruikt voor een vernieuwde search.politicalmashup.nl

** KB kranten **  
- http://kbkranten.politicalmashup.nl/search laten verwijzen naar de mashup3 zoekmachine.  
- Indexeren van de kb kranten collectie is voltooid op mashup3  
- Redirect ingesteld in de file /etc/httpd/conf/httpd.conf van http://kbkranten.politicalmashup.nl/fullsearch naar http://mashup3.science.uva.nl:9025/ voor de kb kranten search.  

### ES indexering van politicalmashup proceedings
- [Mappings en queries](https://bitbucket.org/sander-m/uvawerk/wiki/Elasticsearch%20queries%20search.politicalmashup.nl)
