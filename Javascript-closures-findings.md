## Wat is een closure?
 
Een closure is de combinatie van een functie en de `lexical environment` (de locale variabelen die in de scope zaten toen de closure werd aangemaakt)  waarin de functie wordt gedeclareerd.  
Anders gezegd is een closure een feature waardoor een inner function toegang heeft tot de variabelen uit de outer function. ook wel een `scope chain` genoemd.

```js
function outer() {
  var name = 'Daniel';
  function inner() {
    alert(name);
  }
  return inner;
}

var func = outer();
func();
```
Wat interessant is aan dit voorbeeld is dat `inner` gereturned wordt vanuit de `outer`, zodat dat deze eerst wordt uitgevoerd. 


Over het algemeen is het niet handig om functies in andere functies aan te maken, wanneer closures niet direct nodig zijn voor iets. Dit maakt de performance namelijk een stuk minder, het processen duurt langer, en de memory consumption is groter.

### Bronnenlijst 

Ram, P. (2019, 29 augustus). A simple guide to help you understand closures in JavaScript. Geraadpleegd op 8 maart 2021, van https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4

Closures - JavaScript | MDN. (2021, 19 februari). Geraadpleegd op 8 maart 2021, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures


