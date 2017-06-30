### Resolver documentation (old)
http://mashup2.science.uva.nl:8004/exist/apps/documentation

### Hoe start ik de webserver voor search.politicalmashup.nl op? ###
Als ilps_bg

```
#!bash


nohup /scratch/applications/search.politicalmashup.nl/politicalmashupsearch/pmsearch/site/goserver/bin/main &
```
### Hoe stop ik de webserver voor search.politicalmashup.nl? ###
Als ilps_bg:

Zoek met netstat -tulpn het pid op van de server die draait op poort 9025 en kill die (kill <pid>).

### Hoe start ik de webserver voor searchdev.politicalmashup.nl op? ###
Als ilps_bg

```
#!bash


nohup /scratch/applications/searchdev.politicalmashup.nl/politicalmashupsearch/pmsearch/site/goserver/bin/main -debug &
```
### Hoe stop ik de webserver voor searchdev.politicalmashup.nl? ###
Als ilps_bg:

Zoek met netstat -tulpn het pid op van de server die draait op poort 9026 en kill die (kill <pid>).

### Hoe start ik de elastic search server op? ###
Als ilps_bg:

nohup /scratch/applications/elasticsearch-politicalmashup/bin/./elasticsearch -d

### Hoe kill ik de elastic search server? ###
Als ilps_bg:

netstat -tulpn

Zoek naar de pid die gekoppeld is aan Java en op poort 9040 draait.

kill <pid>

### logging op elasticsearch server

$ cd /scratch/applications/search.politicalmashup.nl/politicalmashupsearch/pmsearch/indexer
$ en draai dan disable_log of enable_log.sh

Op 2017-06-30 staan daar de proc indexen voor alle landen in. Dus NIET de indexen voor partij en spreker
De logs zelf staan op /scratch/applications/elasticsearch-politicalmashup/logs in file elasticsearch_index_search_slowlog.log
### Hoe start ik de eXist resolver? ###
Als ilps_bg:

nohup /scratch/applications/resolver.politicalmashup.nl-5/exist/start_jetty.sh &

## Recovery modus
Let op: als de eXist db niet goed is afgesloten moet je eerst de .l*ck files verwijderen en dan pas start_jetty aanroepen. De server kan dan in recovery modus starten (je ziet een laadbalkje) en dan kan het even duren voordat hij klaar is. Onderbreek dit proces niet, want dan duurt het alleen maar langer.

### Hoe stop ik de eXist resolver? ###
Als ilps_bg:

cd /scratch/applications/resolver.politicalmashup.nl-5/exist
/scratch/applications/resolver.politicalmashup.nl-5/exist/stop_jetty.sh

Of door jps -m uit te voeren en het juiste process te killen (deze versie kan leiden tot problemen, zie het recovery stukje hierboven).

### Hoe voeg ik data toe aan zowel Elasticsearch als aan resolver?

1. ssh naar mashup2
1. We gaan er in dit voorbeeld van uit dat er in `~/../mmarx3/effe` een boel NL politicalmashup proceedings files staan
2. `sudo su ilps_bg`
1. Zet de Python virtual environment aan: `source /scratch/tools/pythonenv/bin/activate`
1. voeg data toe aan Elasticsearch:
    * `cd /scratch/applications/search.politicalmashup.nl/politicalmashupsearch/pmsearch/indexer/`
    * `python pmindexer.py nl proc ~/../mmarx3/effe`
2. Copieer data naar data.politcalmahsup.nl
    * `cp ~/../mmarx3/effe/* /zfs/ilps-plexest/politicalmashup/data.politicalmashup.nl/permanent/uncompressed/d/nl/proc/ob/`
3. Update Exist resolver (gooi eerst alles weg, en voeg het daarna toe)
    * `cd /scratch/applications/search.politicalmashup.nl/politicalmashupsearch/exist_scripts`
    * `nohup python manage_exist.py delete nl proc &`
    * verifieer dat alles is verwijderd voordat je gaat toevoegen (bijvoorbeeld met Oxygen of in exists db dashboard)
    * wacht met add tot vorige commando klaar is
    * `nohup python manage_exist.py add nl proc &`
 
### Hoe voeg ik iets toe aan de eXistDb? ###

1. Zet eerst de bestanden in /zfs/ilps-plexest/politicalmashup/data.politicalmashup.nl/permanent/uncompressed/ ... Let op: deze map hoort een exacte spiegeling te zijn van de bestanden in de resolver.
2. cd naar exist_scripts in de root van de git repository
3. **python manage_exist.py add eu proc**
(Deze pakt nu direct uit het /zfs/... directory de data en voegt ze toe aan eXist.)


 
### Hoe verwijder ik iets uit de eXistDb? ###
cd naar exist_scripts in de root van de git repository,

python manage_exist.py delete eu proc

Dit duurt ongeveer 30 minuten voor grote indexes (bijvoorbeeld nl).

### Hoe verwijder ik een index voor elasticsearch? ###

cd ~/bitbucket/politicalmashupsearch/pmsearch/index/mapping/

python manage_indices.py delete uk.proc 

python manage_indices.py delete uk.p 

python manage_indices.py delete uk.m

### Hoe maak ik een index aan voor elasticsearch? ###

python manage_indices.py create uk

### Hoe indexeer ik een *.xml in het juiste formaat in de elasticsearch? ###

cd ~/bitbucket/politicalmashupsearch/pmsearch/index/indexer/

Voor de members

python pmindexer.py uk m ~/data/uk-members/

### Hoe draai ik de toko lokaal?
1. Download en installeer elasticsearch-1.7.1 (let op dat het niet nieuwe mag zijn dan 2.0, omdat die versie niet compatible is met onze code en opzet op de server).
2. Zet het aan op poort 9040.
3. Download een sample data van mashup2.science.uva.nl waarmee je wilt testen.
4. Clone deze git repository.
5. Build de webserver (main.go)
6. Draai de webserver
7. Stel een virtualhost in voor de webserver, die kijkt naar poort 9025 (of 9026 als je in debug mode draait)
8. Controlleer of de verbinding werkt in je browser.
9. Voeg alle indices toe met het Python mapping script.
10. Voeg je data toe met het Python indices script (dit kan even duren afhankelijk van de snelheid en RAM van je computer).
11. Test of je een query kan doen in de search engine website.

Mocht het nu nog niet werken dan kan je proberen je computer opnieuw op te starten en vervolgens ergens anders in deze FAQ een oplossing te vinden. Mogelijk staan er URL's voor de website gehardcode, dan moet je die aanpassen.

### Hoe gebruik ik de pm-transformer om bestanden naar xml om te zetten met de xslt?
Via de commandline op mashup2:

java -jar /scratch/tools/bin/saxon9he.jar -t -threads:24 -s:be_ch_incomplet_20160621 -xsl:/scratch/applications/transformer.politicalmashup.nl/d/be/proc/cn/cn-proc.xsl -o:../output

Of voor een enkel bestand kan je Oxygen gebruiken (Maarten Marx heeft daar een licentie voor).


### Exist XML -> HTML rendering
Mashup2: /scratch/applications/resolver.politicalmashup.nl-5/app_src/pm-resolver

### Hoe gebruik ik de python environment? ###

source ~/pythonenv/python2/bin/activate

### Hoe valideer ik een xml? ###
cd jing-20091111/bin

jar jing.jar -t -c /scratch/applications/schema.politicalmashup.nl/proceedingsX.rnc /zfs/ilps-plexest/politicalmashup/data.politicalmashup.nl/permanent/uncompressed/d/ca/proc/ca.proc.d.1963-06-*.xml

Hier staat een script om te valideren met het schematron schema:

bitbucket/politicalmashupsearch/data_valideer/validate.sh

### Waar kan ik de prepareser voor de UK/CA data vinden? ###

De preparser voor UK/CA heeft Kaspar, dus die staat ergens in Toronto.

### Waar kan ik de transformer vinden? ###
Op de volgende git repository:
git@bitbucket.org:ilps/pm-transformer.git

### Hoe pull ik de nieuwste versie van een applicatie in /scratch/applications? ###

Op mashup2

```
sudo su ilps_bg
/scratch/tools/git/./pull.sh transformer # voor transformer.politicalmashup.nl
/scratch/tools/git/./pull.sh pmsearch # voor search.politicalmashup.nl
/scratch/tools/git/./pull.sh pmsearchdev # voor searchdev.politicalmashup.nl

```

### Hoe wissel ik naar ilps_bg gebruiker? ###

sudo su ilps_bg

### Hoe wissel ik weer terug naar mijn eigen account als ik ilps_bg ben. ###

exit (of ctrl+d)

### Hoe kan ik zien of de indexer nog bezig is? ###

cd ~/bitbucket/politicalmashupsearch/pmsearch/index/mapping/bashscripts

./check_indices

Als je dit een aantal keer doet zie je bij de index waar je mee bezig bent het docs.count hoger worden.

### Welk wachtwoord heb ik nodig voor de eXist resolver? ###

**Vraag maarten marx**

### Welke versie van de eXist resolver kan ik gebruiken? ###

resolver.politicalmashup.nl-5

### Waar staat de afkorting 'proc' voor? ###

Proceedings

### Waar staat de afkorting 'm' voor? ###

Members

### Waar staat de afkorting 'p' voor? ###

Party

### Ik wil een bestand van cs.toronto.edu op mashup2.science.uva.nl krijgen, hoe doe ik dat? ###

log eerst in op de mashup2 server, en dan op de toronto server en gebruik scp:

scp <id>@cs.toronto.edu:path/naar/bestand.extensie .

Andersom werkt het niet door een firewall.

### Waar kan ik de dilipad bestanden vinden op de Canadese server? ###
/w/175/dilipad

### Hoe maak ik een virtual environment aan voor Python? ###


```
#!bash
cd ~
# Maakt nieuwe virtualenv aan en installeert packages uit requirements.txt
pip freeze > requirements.txt
virtualenv pythonenv
cd pythonenv 
source bin/activate
pip install -r ~/requirements.txt
```


### Hoe bekijk ik de eXist resolver in de browser?
* http://mashup2.science.uva.nl:8004/exist/webdav/db/
* of: http://mashup2.science.uva.nl:8004/exist/apps/dashboard/index.html
* gebruikersnaam: admin
* wachtwoord: **Vraag maarten marx**

### Hoe pas ik de virtual hosts aan? ###
* vim /etc/httpd/conf/httpd.conf

### Hoe voeg ik een script toe aan de crontab zodat het opstart wanneer de server opstart? ###
Als ilps_bg:

crontab -e

En zet dan een call naar je script zoals:
```
#!bash



@reboot /scratch/crontab/pmsearch

```