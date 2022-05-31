## Template Engines vergelijken

**Pug**

Pug, eerder bekend als Jade, is een templating engine waarbij je geen haakjes hoeft te gebruiken bij het schrijven van je code. Dit kan er voor zorgen dat je sneller schrijft, maar het kan het ook onoverzichtelijk maken. 

<img src = "https://user-images.githubusercontent.com/90182146/166436667-a7759c72-bf93-4191-a6d5-f929f9eb91d2.png" width="600"/>

<br>
<br>

**Handlebars**

Handlebars is een simpele templating engine waar bij je dubbele curly braces gebruikt, wanneer je een variable zet in de code. Ook heb je speciale expressions die erg handig kunnen zijn, zoals blockhelpers. Dit zijn _each_ en _With_ , hiermee kun je bijvoorbeeld de informatie uit objecten en arrays halen. 
Handlebars lijkt erg op Mustache template engine, alleen dan met nog meer features om zo makkelijk mogelijk semantische code te schrijven.   

<img src = "https://user-images.githubusercontent.com/90182146/166438701-096b409f-5df4-452e-943f-3325a0555ff1.png" width="700"/>

<br>
<br>

**EJS**

EJS is een templating engine die je simpele Javascript laat gebruiken, in plaats van nieuwe dingen leren. Het enige andere aan EJS is dat je soms <% %> moet gebruiken, wanneer je variabelen wilt aanroepen. EJS is handig om mee te beginnen doordat het gewoon javascript is. 

![templating-ejs](https://user-images.githubusercontent.com/90182146/166634030-5c473958-d511-4f00-9fcd-5672cda10139.png)

## Vergelijken

|                       |Pug |Handlebars |EJS |  
|---                    |---|---         |---|
|Overzichtelijk         | x |   +        | + |   
|Makkelijke installatie | + |   x        | + |   
|Gebruikt normale js    | x |   x        | + |   

## Mijn keuze

Zelf gebruik ik EJS. EJS is het handigst voor beginners, omdat je naast de tags gewone Javascript kunt schrijven. Ook is EJS overzichtelijk en makkelijk te installeren. 



## Sources

Ajagunna, S. (2021, April 16). Top express.js template engines for dynamic HTML pages. LogRocket Blog. Retrieved May 4, 2022, from https://blog.logrocket.com/top-express-js-template-engines-for-dynamic-html-pages/ 

EJS. (n.d.). Retrieved May 3, 2022, from https://ejs.co/ 

Handlebars. (n.d.). Retrieved May 3, 2022, from https://handlebarsjs.com/guide/expressions.html#basic-usage 

Ivanovs, A. (2022, March 9). Top 14 templating engines for JavaScript to improve and simplify your workflow 2022. Colorlib. Retrieved May 3, 2022, from https://colorlib.com/wp/top-templating-engines-for-javascript/ 

Pugjs. (n.d.). Pugjs/Pug: Pug – robust, elegant, feature rich template engine for Node.js. GitHub. Retrieved May 3, 2022, from https://github.com/pugjs/pug 

Template engines. Template Engines. (2017). Retrieved May 3, 2022, from https://expressjs.com/en/resources/template-engines.html 

Vella, A., &amp; Ansari, R. (2021, December 23). 7 javascript templating engines with code examples - developer drive. Web Development Blog, News and Tutorials | DeveloperDrive.com. Retrieved May 4, 2022, from https://www.developerdrive.com/best-javascript-templating-engines/ 