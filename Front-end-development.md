# Week 1


## Chapter 4: Data Structures: Objects and Arrays

**Arrays**

Een array is een dataset die in tegenstelling tot bijv. een string, de mogelijkheid geeft om meerdere waarden in een variabele te stoppen. De waarden in een array hebben een eigen index (deze begint bij 0 voor het eerste item in de array), waarmee de waarde achterhaald kan worden.  
`let lijstMetNummers = [0, 1, 2, 3, 4];`   
`console.log(lijstMetNummers[4];`   
   
  
**Properties**

Praktisch alle Javascript values hebben properties (eigenschappen van de waarde), de enige uitzonderingen zijn `null` en `undefined`. Er zijn 2 manieren om de properties van een waarde te gebruiken.  
`waarde[x]` probeert te achterhalen waar `x` voor staat, en gebruikt dat als string voor de naam van de property.  
`waarde.x` haalt de waarde op van `x`.  
Een voorbeeld van een property bij een array is `array.length`, dit geeft terug hoe lang de array is (hoeveel items er in zitten)

**Methods**

String en array waarden beschikken ook over een aantal properties die een functie uitvoeren op de betreffende waarde.  
`let naam = Daniel`  
`console.log(naam.toUpperCase());`   
toUpperCase is in dit geval een methode van de string en geeft de waarde terug in hoofdletters.

**Objects**

Als je meer dan alleen een nummer of een tekst op wilt slaan, kun je hiervoor gebruik maken van objecten. Dit is te vergelijken met een row uit een database, waarin je meerdere delen van data wilt opslaan.  
`let maandag = {`  
`ontbeten: true,`   
`activiteiten: ["werk", "sport", "slapen"]`  
`};`

**Math Object**

Het math object is eigenlijk een verzameling van een aantal functies. Math is nooit nuttig als waarde, maar kan gebruik worden om berekeningen te maken, of om bijv. waarden te randomizen.  
`Math.cos()` `Math.sin()` zijn daar voorbeelden van.

**JSON**

Json is een bestandtype wat het makkelijk maakt om data op te slaan en te delen met anderen, omdat de data geserialiseerd is. Json lijkt erg op hoe arrays en objecten er in JS uitzien. Het enige grote verschil is dat om elke property dubbele quotes (`""`) heen moeten.

## Chapter 13: JavaScript And The Browser

**Het web**

Een netwerk protocol beschrijft de manier van communicatie die plaatsvindt op dat netwerk. Er zijn allerlei verschillende protocols, sommige zijn er voor het zenden of ontvangen van email, of het delen van bestanden, maar ook voor de wat minder prettige doeleinden (zoals het overnemen van een geinfecteerde computer)  
Een goed voorbeeld van zo'n netwerk protocol is Hypertext Transfer Protocol (HTTP), dit dient ervoor om pakketjes met informatie op te halen (bijv. websites). Een HTTP request kan er zo uitzien:  
`GET /index.html HTTP/1.1`  

Het proces wat zorgt dat de pakketjes op de juiste volgorde, en op de correcte bestemming komen is erg complex en brengt de nodige problemen met zich mee. Het Transmission Control Protocol (TCP) bevat een oplossing voor deze problemen, elk systeem wat verbonden is met het internet kunnen er namelijk mee overweg. Het idee is dat de ontvangende computer moet "luisteren" naar de zendende computer voordat de communicatie plaatsvindt, dit werkt door het gebruik van ports (de nummers van die "listeners")

Het World Wide Web is een verzameling van de eerder genoemde protocols. Het woord Web in de naam verwijst naar het feit dat de pagina's verbonden zijn aan elkaar, en een gebruiker er op die manier doorheen kan "bewegen". Alles wat nodig is om een deel uit te maken van het web, is een systeem wat verbonden is met het internet en wat luistert naar port 80, zodat andere computers documenten kunnen opvragen.

Elk document op het web heeft een eigen Uniform Resource Locator (URL), deze ziet er als volgt uit:  
`http://eloquentjavascript.net/13_browser.html`  
Het eerste deel van de URL toont dat het gebruik maakt van het HTTP protocol. Daarna volgt de server waar de documenten van opgevraagd worden. Tot slot volgt een string die naar het specifieke bestand wat we zoeken verwijst.

**HTML en Javascript**

Hypertext Markup Language is het bestandsformaat wat gebruik wordt voor web-pagina's, een HTML bestand bevat zowel tekst, als ook tags die de structuur rond de tekst beïnvloeden. HTML bestanden hebben een head, en een body. De head bevat informatie over het document, en de body bevat de inhoud van het document zelf. 
Om in HTML gebruik te maken van Javascript kan de `<script>` tag gebruikt worden, zodra de browser de HTML leest en deze tag tegenkomt zal hetgeen wat er in staat uitgevoerd worden.  
`<script>alert("Hello world!");</script>`  


## Chapter 14: The Document Object Model

**Document Structuur**

Een HTML bestand bestaat eigenlijk uit blokken die in elkaar genest zitten, en op die manier een structuur creëren. Neem als voorbeeld de `<body>` tag, deze kan om een `<article>` heenzitten, en in het article blok kunnen dan weer `<p>` tags zitten die de paragraven van de tekst structuur geven, zo zitten er verschillende blokken met inhoud in een HTML bestand, die als geheel bepalen hoe de structuur van de pagina is.  

**Wijzigingen maken in de DOM**

Vrijwel alles aan de DOM structuur kan veranderd worden door Javascript te gebruiken. 
Voorbeeld:  
Een HTML bestand kan een `<h1>` tag hebben waar tekst in staat, bijvoorbeeld:  
`<h1>Titel van de tekst</h1>`  
Vervolgens kan deze `<h1>` tag in Javascript geselecteerd worden met:   
`var h1 = document.querySelector('h1')`     
Daarna kan die variabele gebruikt worden om de tekst van de `<h1>` tag te veranderen, en dus de DOM te manipuleren  
`h1.textContent =  'Nieuwe titel';` 







## Progressive Enhancement Findings

Het feit dat er zo veel verschillende computers en mobiele telefoons gebruikt worden tegenwoordig, heeft een uitdaging als gevolg voor ontwerpers. Hoe maak je maximaal gebruik van de meest geavanceerde of moderne features op een systeem, zonder dat de gebruikers met oudere toestellen daar nadelen van ondervinden?

Het idee van Progressive Enhancement is dat je aan de hand van wat voor toestel de gebruiker heeft een andere versie van je product toont.  
Bij iemand met een oud toestel zonder veel bijzondere features zorg je dus dat hij alleen de "bare bones" van je product te zien krijgt (dus alleen het essentiële zonder veel extra's). Terwijl iemand met een meer up-to-date, en krachtig toestel een hoop features bovenop die al bestaande "bare bones" versie te zien krijgt.  

Het overkoepelende doel is dus het bouwen van websites die werken voor **iedereen** 

![Visualisatie Progressive Enhancement - A. Foster](https://fosterinteractive.com/sites/default/files/inline-images/progressive-enhacementcover-image_1.jpg)

### Bronnenlijst

**Artikel**  

Foster Interactive. (2012, 9 maart). Progressive Enhancement - A Technique For Building Future Friendly Websites. Geraadpleegd op 11 februari 2021, van https://fosterinteractive.com/blog/progressive-enhancement-a-technique-for-building-future-friendly-websites

**Afbeelding**

Foster, A. (2012). Progressive Enhancement - A Technique For Building Future Friendly Websites [Visualisatie]. https://fosterinteractive.com. Geraadpleegd van https://fosterinteractive.com/blog/progressive-enhancement-a-technique-for-building-future-friendly-websites      



# Week 2