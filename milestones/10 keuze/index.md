# Milestone 1: Onderzoeksvraag

> Voordat je begint met uitwerken maak je in Jupyter een lege notebook. Geef deze een droge titel zoals "Analyseproject van Voornaam Achternaam". Hieronder moet je open vragen beantwoorden. Maak in je notebook kopjes en beantwoord de vragen. Als je code moet schrijven maak je een nieuwe code-cel aan op een logische plek. Zorg dat je boven de code-cel ook een kopje en een omschrijving plaatst van wat de code moet doen.
>
> Tip: de cel met `import` van Pandas kun je copy-pasten van de oefen-notebook.

In verscheidene masters (onder andere Data Science) wordt gevraagd onderzoek te doen aan de hand van bestaande datasets. Ook in de praktijk van het bedrijfsleven zijn grote datasets van groot belang:

- Albert Heijn gebruikt de verkoopgegevens (via de bonuskaart verzameld) om hun voorraadbeheer te optimaliseren; agrarische bedrijven minimaliseren hun stikstofuitstoot met behulp van sensordata uit hun stallen; en applicaties die gebruik maken van Large Language models en die getraind zijn op grote datasets (zoals ChatGPT) zijn niet meer weg te denken uit onze samenleving.

- Zelfrijdende auto's zouden niet mogelijk zonder de analyse van grote hoeveelheden data; een wereld zonder Google Maps is niet meer voor te stellen; en de weersverwachting ontleent haar betrouwbaarheid aan grote hoeveelheden (historische) klimaatdata.

- Zelfs de (semi-)overheid maakt graag gebruik van grote datasets voor 'crowd control' bij grote evenementen, het motiveren en bijsturen van overheidsbeleid en het maken van een flexibele stedenbouwkundige planning. In brievenbussen en ondergrondse vuilcontainers zitten bijvoorbeeld sensoren die bijhouden of ze vol zitten, in de weg zitten sensoren die meten hoeveel verkeer er gebruik van maakt en de kwaliteit van het rioolwater is zorgvuldig in kaart gebracht omdat daarmee uitbraken van ziektes zoals Corona kunnen worden gevolgd.

Dat dat niet altijd goed gaat is bekend door de toeslagenaffaire, maar ook door de vergaande smart cities in China, waar gezichtsherkenning wordt ingezet op manieren die in het "vrije Westen" ondenkbaar zouden zijn of door het feit dat veel medische modellen gebaseerd zijn op de lichamen van (blanke) mannen. Een goed begrip van de gebruikte dataset is daarom essentieel voor het beantwoorden van een onderzoeksvraag met die data.

Het **in kaart brengen** van een dataset wordt ook  wel Exploratory Data Analysis (EDA) genoemd. Een EDA omvat een cijfermatige analyse van de dataset (denk aan de distributie of de centrummaten), maar ook een ethische analyse (zit er bias in de data? hoe verhoudt de data zich tot je onderzoekspopulatie?) en een haalbaarheidsanalyse (is de dataset compleet genoeg? Wordt de dataset sterker als die wordt gecombineerd met andere datasets?). Tot slot geef je in een EDA vast een voorlopig antwoord op je onderzoeksvraag (niet op basis van onderzoek, maar op basis van je eigen indruk van de data).

In dit project ga je de belangrijkste stappen van een EDA doorlopen.

## Keuze dataset

Tijdens het eerste werkcollege verdelen wij de datasets zodanig dat iedere student een unieke dataset heeft. Tijdens de eerste werkcolleges doe je vervolgens een aantal opdrachten die in delen de volgende vraag al beantwoorden. 

**Opdracht 1a** --- Omschrijf in minimaal 500 woorden waarom je deze dataset gekozen hebt, waar deze vandaan komt en hoe de data in elkaar zit (zonder daarbij in te gaan op de inhoud van de data). Wat zijn de belangrijkste kolommen in de dataset? Hoe groot is de dataset (met andere woorden: hoeveel rijen zijn er)? Hoe compleet is de dataset (hoeveel missing values zijn er?) En misschien wel de belangrijkste vraag: is bij het samenstellen van de dataset een sampling-methode gebruikt en zoja: welke?

Dit zijn heel veel vragen, die expres niet mooi geordend zijn. Jij moet dit netjes ordenen in je notebook, zodat je alle vragen overzichtelijk en in een logische structuur beantwoordt.

Als onderdeel van deze vraag moet je de dataset inladen in je Notebook met hulp van Pandas. Zorg dat er een cel is waar je de dataset inlaadt in een dataframe. Vraag aan het eind van de cel de "head" (eerste paar regels) van de dataset op zodat deze wordt getoond (`df.head()`).

## Onderzoeksvraag

**Let op!**: Met deze opdracht gaan we woensdag tijdens het werkcollege aan de slag. 

Normaal bepaal je eerst je onderzoeksvraag en zoek je daar een geschikte dataset bij, maar vanwege de beperkte tijd doen we het in dit vak andersom. Zorg dat je onderzoeksvraag relevant is en niet te groot. De vraag moet natuurlijk opgelost kunnen worden met data-analyse, en niet een groot onderzoek waarbij je ook nog mensen moet interviewen, eindeloos papers lezen, enzovoort.

**Opdracht 1b** Geef in minimaal 250 woorden een onderzoeksvraag die met de gekozen dataset te beantwoorden is. Schets kort een onderzoek (welke data nodig, wat mist er, hoe combineren) waarmee de onderzoeksvraag te beantwoorden is. Je mag hier een beetje dromen. Wij gaan tijdens de vrijdagsessie je op het spoor zetten van een haalbare versie van jouw idee. Motiveer tot slot in 100 woorden dat de betreffende onderzoeksvraag maatschappelijk en/of wetenschappelijk relevant is (en gewoon: wat jij interessant vindt en graag wil begrijpen).

## Inleveren

### Notebook

>Lever je Notebook in op de submit-tab. Alles moet helemaal netjes opgemaakt zijn, inclusief de code die je hebt geschreven. Zorg ervoor dat bij elk onderdeel ook een titel staat, en zo nodig een uitleg van wat het is. 
>**Voordat je de Notebook invert** gebruikt je "Restart kernel and run all cells" om alle code van boven naar beneden in één keer te runnen. Check dat de juiste output gegeven wordt en geen foutmeldingen verschijnen. Gebruik **nooit** "Clear cells" om de output te verwijderen voordat je inlevert.

### Presentatie

Elke vrijdag geef je een mini-verdediging. Hiervoor worden jullie in groepjen ingedeeld, let dus goed op waar en wanneer je op vrijdag moet zijn. Het doel van deze sessies is:

-	De voortgang van je project laten zien. 
- Om te oefenen met het communiceren over data en statistiek.  
-	Feedback te verzamelen van mede studenten en van de aanwezige docent. 

In elk van deze sessies presenteerd iedereen, aan de hand van 5 slides, kort waar zij staan met hun project. Je hebt 4 minuten om te presenteren, gevolgd door 10 minuten voor vragen en discussie. Tijdens deze tien minuten wordt er van hewt publiek verwacht dat zij kritische vragen stellen. Deze vragen vormen vervolgens feedback waar de presentator mee verder kan. Aan het einde van elke sessie neem je nog 15 minuten de tijd om de feedback die jouw gegeven is te verwerken in je logboek. 

Het onderwerp van deze sessies is als volgt:

**Week 1:** Inhoud van de dataset; Waar ga je naar op zoek?
- Slide 1: Waar gaat je dataset over
- Slide 2-4: Wat zijn de meest interessante kolommen? Wat is de datakwaliteit?
- Slide 5: Welke onderzoeksvraag wil jij beantwoorden met deze data?

De slides voor deze presentatie lever je de dag van te voren in. 

## Logboek

Elke donderdag lever je jou logboek in. In de eerste week moet je enkel nog bijhouden wat je buiten de werkcolleges gedaan hebt. Vanaf week twee staat hier ook de feedback die je op de vrijdag ontvangt, en wat je met de feedback hebt gedaan / gaat doen.
