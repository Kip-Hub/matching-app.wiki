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

## Chapter 13: JavaScript And The Browser**
~300 Woorden

## Chapter 14: The Document Object Model**
~300 woorden

## Progressive Enhancement Findings