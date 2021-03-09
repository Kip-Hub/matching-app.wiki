# Javascript context findings

## Global context

Context in Javascript verwijst altijd naar de waarde van `this`, maar `this` kan een verschillende waarde hebben afhankelijk van waar het zich bevindt in de code.
Buiten een gemaakte functie verwijst `this` altijd naar de global context het `window` object.
```js
var a = 15;
console.log(this.a);
// => 15
console.log(window.a);
// => 15
```

## Function context

`this` is gerelateerd aan objecten in Javascript. het verwijst naar het object waarin het uitgevoerd wordt. In het voorbeeld hieronder is de waarde van `this` het object waarvan de methode wordt aangeroepen.

```js
var o = {
  prop: 37,
  f: function() {
    return this.prop;
  }
};

console.log(o.f());
// => 37
```

De regels voor `this` zijn echter anders wanneer er in scrict mode `('use strict';)` gewerkt wordt, dan heeft `this` namelijk geen waarde tenzij deze zelf toegewezen is. 

```js
function f2 () {
  'use strict'; 
  return this;
}

console.log(f2() === undefined);
// => True
```



### Bronnenlijst
