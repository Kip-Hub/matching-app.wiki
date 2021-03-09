## Wat is hoisting?

Hoisting (wat hijsen betekend) is een standaard gedrag van Javascript wat ervoor zorgt dat alle declaraties naar de top van de huidige scope worden verplaatst. Alle declaraties van variabelen worden namelijk verwerkt voordat er enige code geëxecute wordt.  
Dit heeft als gevolg dat een variabele kan worden gedeclareerd, nadat deze al gebruikt is.

Voorbeeld 1:
```js
name = Daniel; // De waarde Daniel toewijzen aan name variabele

console.log(name); // name tonen in console

var name; // De variabele name declareren 
```

Voorbeeld 2:
```js
var name; // De variabele name declareren 
name = Daniel; // De waarde Daniel toewijzen aan name variabele

console.log(name); // name tonen in console
```

De bovenstaande voorbeelden doen exact hetzelfde, omdat in voorbeeld 1 de declaratie van `var naam` naar boven geplaatst (gehesen) wordt.
### Bronnenlijst

JavaScript Hoisting. (z.d.). Geraadpleegd op 8 maart 2021, van https://www.w3schools.com/js/js_hoisting.asp

Wakio, M. (2021, 25 februari). Understanding Hoisting in JavaScript. Geraadpleegd op 8 maart 2021, van https://www.digitalocean.com/community/tutorials/understanding-hoisting-in-javascript