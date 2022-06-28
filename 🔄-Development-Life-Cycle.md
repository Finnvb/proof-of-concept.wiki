# 🔎 Analyseren

### Opdrachtsomschrijving

Deze sprint wordt er een proof of concept opgeleverd. Dit doe je individueel. De proof of concept is een soort van mini-meesterproof waarin je laat zien wat je allemaal hebt geleerd afgelopen twee semesters. Bij de kickoff van deze sprint kon je kiezen uit 11 opdrachten om aan te werken. Ik heb gekozen voor Score. De bedoeling van Score is om een applicatie te maken waarmee je de puntenscore van een sportactiviteit kan bijhouden en later weer kan terugzien. Zo hoef je de score dus niet meer zelf te onthouden of bij te houden in notities. Verder moet je de score ook kunnen delen via social media.

### Analyse

Bij de kickoff heb ik de omschrijving van alle opdrachten goed doorgenomen. Uiteindelijk leek Score voor mij een leuke uitdaging om aan te gaan werken. Vervolgens ben ik met Joost, mijn opdrachtgever, gaan zitten om al mijn vragen te stellen zodat alles duidelijk is. Daarna heb ik een debriefing van de opdracht gemaakt waarin zaken staan zoals de aanleiding, doelstelling etc. Deze kun je via onderstaande link vinden:
[Debriefing](https://github.com/Finnvb/proof-of-concept/wiki/%F0%9F%93%84-Debriefing)

Zodra ik wist wat er allemaal moest gebeuren heb ik een project board opgezet. In de project board staan alle functionaliteiten en taken waar de applicatie aan moet voldoen in de vorm van user stories. Deze user stories heb ik gerangschikt op prioriteit volgens de MoSCoW-methode.



# 🎨 Ontwerpen

Na de analysefase ben ik gaan ontwerpen. Ik begon met schetsen met pen en papier. Ik heb een wireflow gemaakt om de verloop van scherm naar scherm te zien. En ik heb een activity diagram gemaakt waarin de create-a-match user story wordt toegelicht met wat pseudo code. Daarna heb ik in Figma een ontwerp gemaakt van de verschillende schermen van de applicatie. Omdat er geen huisstijl van de opdrachtgever is deze sprint heb ik zelf een kleurenpalette gevonden die ik er goed uit vond zien. Verder maak ik gebruik van de `montserrat` font voor algemene tekst. Ik heb hiervoor Google Fonts gebruikt voor het vinden van een goede font.

### Wireflow
![20220615_120147](https://user-images.githubusercontent.com/26089533/174778478-35551281-5eee-4aef-9c55-cd00097a4c01.jpg)


### Activity Diagram
![20220615_143254](https://user-images.githubusercontent.com/26089533/174778510-c73fcc17-7117-4224-b5b4-6cb87799ff77.jpg)


### Figma
![afbeelding](https://user-images.githubusercontent.com/26089533/174780177-7bf5019b-648a-4b8a-b803-62862015b93e.png)


# 🔨 Bouwen

Ik begon eerst met het opzetten van een basis node applicatie. Ik heb met Node Package Manager (npm) alle dependencies geinstalleerd die ik nodig zou hebben voor dit project zoals `Express`, `EJS`, `node-fetch` en `Nodemon`. Met express heb ik een server opgezet en gestopt in de variabele `app`.