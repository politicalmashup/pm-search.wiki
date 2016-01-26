### Resolver documentation (old)
http://mashup2.science.uva.nl:8004/exist/apps/documentation

### Hoe voeg ik iets toe aan de eXistDb? ###
1. Zet eerst de bestanden in /zfs/ilps-plexest/politicalmashup/data.politicalmashup.nl/permanent/uncompressed/d/eu/proc
2. Wissel naar ilps_bg
3. cd naar exist_scripts in de root van de git repository
4. **python add eu proc**
(Deze pakt nu direct uit het /zfs/... directory de data en voegt ze toe aan eXist.)

### Hoe verwijder ik iets uit de eXistDb? ###
cd naar exist_scripts in de root van de git repository

python delete eu proc

Dit duurt ongeveer 30 minuten voor grote indexes (nl).

### Exist XML -> HTML rendering
Mashup2: /scratch/applications/resolver.politicalmashup.nl-5/app_src/pm-resolver

### Hoe gebruik ik de python environment? ###

source ~/pythonenv/python2/bin/activate

### Hoe valideer ik een xml? ###
cd jing-20091111/bin

jar jing.jar -t -c /scratch/applications/schema.politicalmashup.nl/proceedingsX.rnc /zfs/ilps-plexest/politicalmashup/data.politicalmashup.nl/permanent/uncompressed/d/ca/proc/ca.proc.d.1963-06-*.xml

### Hoe verwijder ik een index? ###

cd ~/bitbucket/politicalmashupsearch/es/pmsearch/index/mapping/

python manage_indices.py delete uk.proc 

python manage_indices.py delete uk.p 

python manage_indices.py delete uk.m

### Hoe maak ik een index aan? ###

python manage_indices.py create uk

### Hoe zet ik een *.xml in het juiste formaat om naar een index? ###

cd ~/bitbucket/politicalmashupsearch/es/pmsearch/index/indexer/

Voor de members

python pmindexer.py uk m ~/data/uk-members/

### Waar kan ik de prepareser voor de UK data vinden? ###

De preparser voor UK heeft Kaspar, dus die staat ergens in Toronto.

### Hoe wissel ik naar ilps_bg gebruiker? ###

sudo su ilps_bg

### Hoe wissel ik weer terug naar mijn eigen account. ###

exit

### Hoe kan ik zien of de indexer nog bezig is? ###

cd ~/bitbucket/politicalmashupsearch/es/pmsearch/index/mapping/bashscripts

./check_indices

Of Online:

http://mashup2.science.uva.nl:9040/_plugin/head/

Als je dit een aantal keer doet zie je bij de index waar je mee bezig bent het docs.count hoger worden.

### Welk wachtwoord heb ik nodig voor de eXist resolver? ###

didldidldidl

### Hoe start ik de eXist resolver? ###

/scratch/applications/resolver.politicalmashup.nl-5/exist/start_jetty.sh

### Hoe stop ik de eXist resolver? ###

/scratch/applications/resolver.politicalmashup.nl-5/exist/stop_jetty.sh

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

### Hoe kill ik de elastic search server? ###

netstat -tulpn

Zoek naar de pid die gekoppeld is aan Java en op poort 9040 draait

kill <pid>

### Hoe start ik de elastic search server op? ###

nohup elasticsearch-1.7.1/bin/./elasticsearch -d

### Waar kan ik de dilipad bestanden vinden op de Canadese server? ###
/w/175/dilipad

### Hoe maak ik een virtual environment aan voor Python? ###

// Maakt nieuwe virtualenv aan en installeert packages uit requirements.txt
pip freeze > requirements.txt
pip install -r requirements.txt

### Hoe bekijk ik de eXist resolver in de browser?
* http://mashup2.science.uva.nl:8004/exist/webdav/db/
* of: http://mashup2.science.uva.nl:8004/exist/apps/dashboard/index.html
* gebruikersnaam: admin
* wachtwoord: didldidldidl

### Hoe pas ik de virtual hosts aan? ###
* vim /etc/httpd/conf/httpd.conf