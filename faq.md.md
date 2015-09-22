1. Hoe gebruik ik de python environment?

source ~/pythonenv/python2/bin/activate

2. Hoe verwijder ik een index?

cd ~/bitbucket/politicalmashupsearch/es/pmsearch/index/mapping/

python manage_indices.py delete uk.proc 

python manage_indices.py delete uk.p 

python manage_indices.py delete uk.m

3. Hoe maak ik een index aan?

python manage_indices.py create uk

4. Hoe zet ik een *.xml in het juiste formaat om naar een index? 

cd ~/bitbucket/politicalmashupsearch/es/pmsearch/index/indexer/

Voor de members

python pmindexer.py uk m ~/data/uk-members/

5. De preparser voor UK heeft Kaspar.

6. Hoe wissel ik naar ilps_bg gebruiker?

sudo su ilps_bg

7. Hoe wissel ik weer terug naar mijn eigen account.

exit

8. Hoe kan ik zien of de indexer nog bezig is?

cd ~/bitbucket/politicalmashupsearch/es/pmsearch/index/mapping/bashscripts

./check_indices

Als je dit een aantal keer doet zie je bij de index waar je mee bezig bent het docs.count hoger worden.

9. Welk wachtwoord heb ik nodig voor de eXist resolver?

didldidldidl

10. Hoe start ik de eXist resolver?

/scratch/applications/resolver.politicalmashup.nl-5/exist/start_jetty.sh

11. Hoe stop ik de eXist resolver?

/scratch/applications/resolver.politicalmashup.nl-5/exist/stop_jetty.sh

12. Oxygen installeren

13. Welke versie van de eXist resolver kan ik gebruiken?

resolver.politicalmashup.nl-5

14. Waar staat de afkorting 'proc' voor?

Proceedings

15. Waar staat de afkorting 'm' voor?

Members

16. Waar staat de afkorting 'p' voor?

Party

17. Ik wil een bestand van cs.toronto.edu op mashup2.science.uva.nl krijgen, hoe doe ik dat?

log eerst in op de mashup2 server, en dan op de toronto server en gebruik scp:

scp <id>@cs.toronto.edu:path/naar/bestand.extensie .

18. Hoe kill ik de elastic search server?

netstat -tulpn

Zoek naar de pid die gekoppeld is aan Java en op poort 9040 draait

kill <pid>

19. Hoe start ik de elastic search server op?

nohup elasticsearch-1.7.1/bin/./elasticsearch -d
