# Week 1

**Tutorial.sh code:** S2lwLUh1Ygo=

# Week 2

## Templating engine research

Mijn voorkeur voor een Templating Engine in dit project gaat uit naar **EJS**, omdat het zover ik kan beoordelen een erg populaire engine is, die veel enorm veel gebruikt wordt. Dit vind ik belangrijk, omdat het mij de mogelijkheid geeft om met problemen de online forums in te duiken op zoek naar een oplossing. Een oplossing die misschien moeilijker te vinden is bij engines die niet zoveel online support biedt.  

Verder schijnt EJS erg geschikt te zijn voor zowel beginners, als ook professionals. Dit stelt mij wel gerust, en geeft me het idee dat ik er wel mee overweg zal kunnen.  

Hieronder volgen enkele andere goede opties, met een korte beschrijving. 


### Handlebars

Handlebars is een extensie van de Mustache Templating Language.

Voorbeeld: 

### EJS

EJS (Embedded Javascript Templates) is een een van de meest populaire templating engines. EJS is gericht op het maken van een HTML structuur door middel van plain javascript. Omdat EJS zo populair is is er een grote community van actieve gebruikers waar je met evt. vragen terecht kunt, dit en het algemene gebruik maken EJS een goede templating engine voor beginners, zowel als voor professionals.

Voorbeeld:  


### Pug

Pug geeft developers de mogelijkheid om code te schrijven in (bijna) spreektaal, dit schijnt het werken in teamverband, en de productiviteit te verbeteren.

### Nunjucks

Nunjucks is een templating engine, gemaakt door Mozilla, en beschikt over meer features als de andere engines in deze lijst. Nunjucks maakt in de code gebruik van "Block Inheritance" om structuur aan te brengen in de HTML.  

Voorbeeld:  
`{% extends "base.html" %}`

`{% block header %}`  
`<h1>{{ title }}</h1>`  
`{% endblock %}`

### doT

doT is een snelle en efficiënte templating engine, die geen gebruik maakt van andere dependencies en zichzelf dus volledig ondersteund. Het werkt goed in combinatie met Node.js, en erg gebruiksvriendelijk. doT schijnt een erg veilige templating engine te zijn waarbij code injectie nauwelijks voor kan komen.

Voorbeeld:  
`var dots = require("dot").process({path: "./views"});`  
`var render = require('./views/mytemplate');`  
`render({foo:"hello world"});`  
`dots.mydottemplate({it: "dot"});`

### EJS

EJS (Embedded Javascript Templates) is een een van de meest populaire templating engines. EJS is gericht op het maken van een HTML structuur door middel van plain javascript. Omdat EJS zo populair is is er een grote community van actieve gebruikers waar je met evt. vragen terecht kunt, dit en het algemene gebruik maken EJS een goede templating engine voor beginners, zowel als voor professionals.

Voorbeeld:  
`<% if (user) { %>`  
  `<h2><%= user.name %></h2>`  
`<% } %>`

**Bronnen**  
https://openbase.com/categories/js/best-nodejs-html-templating-engine-libraries  
https://colorlib.com/wp/top-templating-engines-for-javascript##  
https://ejs.co/  
https://mozilla.github.io/nunjucks/  
https://pugjs.org  
https://handlebarsjs.com/  
https://olado.github.io/doT/
