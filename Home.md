
##[Documentatie search.politicalmashup.nl](https://bitbucket.org/sander-m/uvawerk/wiki/Documentation%20search.politicalmashup.nl)


## DiliPaD UvA Januari Sander

### Proceedings

#### EU parlement

1. Repareer de crawler, en doe een crawl tot en met "vandaag"
2. Kijk nog eens kritisch naar je data:
	1. Valide natuurlijk
	2. Maar slaat het ook ergens op?
	3. Vergelijk het eens met het origineel
	4. Kloppen de attributen op de speeches
	5. Kan je het lelijke begin van elke speech, met die gekke stage-directions niet mooier krijgen?
3. Zet het eindresultaat in onze Exist

##### UK parlement

1. Kijk de transformer goed na. pm:role en pm:function gaan niet goed blijkbaar. 
2. Zie [de mails van Kaspar](uk_proceedings_punten_kaspar.md)
3. De UK mensen (Jonathan Blaney) gaan ook nog wat doen met de timestamps. We wachten dit maar af.


### ElasticSearch

#### Kranten

* Domein
	* Kan het op <http://kbkranten.politicalmashup.nl/fullsearch>?
	* met alle parameters natuurlijk als get in de URL
* interface netjes en mooie snippets
* facetten goed
* mooie histogrammen, per jaar (absoluut en relatief), per krant (absoluut en relatief), per type

#### Proceedings data

Het idee is om een elasticsearch op te zetten die de functionaliteit van <http://search.politicalmashup.nl/> heeft voor het Nederlands. Nou ja, wat natuurlijk mogelijk is. 

Daarnaast willen we, voorzover het schem dat toelaat,  diezelfde functionaliteit natuurlijk ook bieden voor de andere collecties. 

Het zou helemaal mooi zijn als we via een google translate automatisch in alle collecties tegelijk konden zoeken.

##### Planning

1. Bekijk wat je allemaal moet indexeren om de functionaliteit van <http://search.politicalmashup.nl/>  aan te kunnen.   
[Link naar mail Maarten](https://bitbucket.org/sander-m/uvawerk/wiki/Plan%20voor%20politicalmashup2elasticsearch)

2. Voor nl en uk betekent dat dat je ook de members en parties zal moeten indexeren, denk ik. (data/permanent/m en data/permanent/p)
3. Probeer zoveel mogelijk van de attributen op speeches mee te nemen. Dat is ook leuk voor facetten.
4. Begin met een  collectie met members en parties (dat is dus alleen nl) (neem alles van na 2000)
5. Hou de resolver in de lucht, en laat die al het "toon-werk" lekker doen. 
6. Hou de SERP (de pagina met hits) aan zoals die nu is (Google style dus).
7. Ga lekker te gek los met maffe grafieken etc bij elke query. 
8. Ook de woordenwolk is te gek! Zorg dat die klikbaar wordt (klikken op woord = zoeken op dat woord)