# UK proceedings

## Punten van Kaspar

Ik heb ook even naar de UK Hansards in PM gekeken. In verband met de "role" en "function" attributen, vielen me enkele mogelijke onregelmatigheden op die me voordien waren ontgaan (Ik heb Jonathan en Jane hiervan ook op de hoogte gebracht, omdat zij, veronderstelde ik, aan de slag zijn met de data). Hieronder volgt meer gedetailleerde informatie.

-De notatie van pm:role (en dus ook pm:function) lijkt me weinig consistent, een minister kan in hetzelfde debat zowel de "mp" als "government" rol vervullen. Ik begrijp de logica echter niet. Misschien is het beter deze rollen constant te houden binnen eenzelfde debat?

Enkele voorbeelden:

uk.proc.d.2014-01-30.6.2.236 pm:speaker="Mark Harper" pm:party="Con" pm:function="The Minister for Immigration" pm:role="government"
uk.proc.d.2014-01-30.6.2.238 pm:speaker="Mark Harper" pm:party="Con" pm:role="mp"

 

uk.proc.d.2014-01-30.6.2.2.1 pm:speaker="Theresa May" pm:party="Con" pm:function="The Secretary of State for the Home Department" pm:role="government"

uk.proc.d.2014-01-30.6.2.4 pm:speaker="Theresa May" pm:party="Con" pm:role="mp"

 

Hier volgt een lijstje van gelijksoortige onregelmatigheden die me redelijk frequent lijken voor te komen. Ik geeft steeds the pm:id, zodat je het makkelijk kunt terugvinden.

-Functie komt in plaats van de naam en "role" komt niet overeen met "function"
uk.proc.d.1961-11-28.4.1.4
pm:speaker="The Prime Minister" pm:party="unknown" pm:role="mp"
uk.proc.d.1968-05-02.11.4.2
pm:speaker="The Minister of State, Department of Education and Science (Miss Alice Bacon)" pm:party="Lab" pm:role="mp"

-"The Chairman" of "The Deputy Speaker" bezitten pm:role="mp". Is "chair" niet logischer? 
Deputy Chairman
uk.proc.d.1961-12-05.14.1.4
pm:speaker="The Deputy-Chairman" pm:party="unknown" pm:role="mp"

Mr Deputy Speaker
uk.proc.d.1962-01-25.11.4.104
pm:speaker="Mr. Deputy-Speaker" pm:party="Con" pm:role="mp"
uk.proc.d.1962-01-25.11.4.190
Mr. Deputy-Speaker" pm:party="unknown" pm:role="mp"

-Het volgende lijkt me ook iets niet te kloppen, gelet op het feit dat Labour op de oppositiebanken zetelt:
uk.proc.d.2014-01-30.6.2.44
pm:speaker="Dawn Primarolo" pm:party="Lab" pm:function="Madam Deputy Speaker" pm:role="government"
