In javascript wordt er voor elke functie een nieuwe scope gemaakt, deze scope bepaalt de toegankelijkheid van de variabelen in de code.

Er zijn 2 verschillende scopes, de `local scope` en de `global scope`

## Local scope
Als een variabele binnen een functie wordt gedefinieerd, kan deze variabele ook alleen binnen die functie gebruikt worden. de variabele is dus `local` aan de functie. 
```js
function myFunction() {
  var naam = "Daniel";

  // hier kan naam gebruikt worden
}
// hier kan naam niet gebruikt worden
```
## Global scope
Een variabele die buiten een functie wordt gedefinieerd wordt `global` en kan dus door alle scripts en functie op de pagina gebruikt worden.
```js
var naam = "Daniel";

// hier kan naam gebruikt worden

function myFunction() {
  // hier kan naam ook gebruikt worden
  console.log(naam);
 }
```
## Automatically global scope
In het voorbeeld hieronder is te zien dat er pas in de functie een waarde aan naam wordt gegeven. Javascript maakt de variabele echter wel al aan als `global` variabele, de waarde wordt hier vervolgens pas in de functie aan gegeven.
```js
myFunction();

// hier kan naam gebruikt worden

function myFunction() {
  naam = "Daniel";
} 
```


### Bronnenlijst

JavaScript Scope. (z.d.). Geraadpleegd op 8 maart 2021, van https://www.w3schools.com/js/js_scope.asp  

Scope - MDN Web Docs Glossary: Definitions of Web-related terms | MDN. (2020, 15 september). Geraadpleegd op 8 maart 2021, van https://developer.mozilla.org/en-US/docs/Glossary/Scope