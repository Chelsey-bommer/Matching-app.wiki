
Een linter is een tool om errors in je code te signaleren. De naam linter komt van het Engelse woord _lint_. Dit is pluis dat van kleding afkomt, en dit komt terecht in het filter van je droger. Dit vergelijken ze dus met code, omdat kleine stukken code (of dus pluis), grote gevolgen kunnen hebben voor je website/app (of droger). 

Linters kijken naar fouten in je code. Dit gaat om o.a. syntax errors, bugs en style errors. Wat zijn de voordelen van het gebruik van een Linter?:

* Minder errors in je code
* Als je in een team werkt, maakt het de code consistenter en meer leesbaar
<br>

### Welke Linters zijn er?

**Voor Javascript:**

|               |ESLint| StandardJS | Clinton|   
|---            |---   |---         |---     |
|Plug&Play      |  -   |     +      |    +   |   
|Customizable   |  +   |     -      |    +   |   
|Duidelijke docs|  +-  |     +      |    -   |   

Zelf ga ik voor StandardJS. Het is voor mij belangrijker dat er duidelijke documentatie is, dan dat ik zelf regels kan toevoegen. <!-- change naar voor klanten-->


<br>

## Formatters 

Formatters doen wat de naam al zegt, je code formatten. Dit zorgt ervoor dat je code één stijl wordt. Zo is het beter te lezen, en ziet het er beter uit.
Wat bekende formatters zijn:

* Prettier
* Beautifier
* Formatter.org: Deze is alleen online te gebruiken

Zelf ga ik Prettier gebruiken, omdat <!-- ??? -->

<br>

## Build tools

Build tools zijn tools die je kunt gebruiken in je code, die het makkelijker, sneller en/of overzichtelijker maken om te schrijven. Een voorbeeld hiervan is Sass.

### Sass

Sass is een afkorting voor **S**yntactically **A**wesome **S**tyle**s**heet. Sass is een pre-processor voor CSS, dit betekent dat je de unieke syntax van Sass kan gebruiken voor je CSS. En deze wordt hierna naar normale CSS compiled.

In Sass kun je bijvoorbeeld:
* Variabele maken en deze later gebruiken. Bijvoorbeeld: kleuren aanmaken als variabelen, en deze aanhalen waar de kleur nodig is.
* Je kunt een mixin maken, hierin zet je een aantal CSS declaraties die je vaker nodig hebt. Later wanneer je deze dus nodig hebt, hoef je alleen nog maar te zeggen @include. Dit scheelt tijd en zorgt voor minder code. De mixins kan je later ook nog nieuwe arguments geven. 
* Je kunt een property eigenschappen laten overnemen door @extend
* Je kunt elementen met dezelfde parent laten nesten. 

<br>

## Clean code

**Remove dead code**

Om de code netjes te houden is het belangrijk om de code die niet meer gebruikt wordt weg te halen. Wanneer er later toch wel weer toegang tot die code nodig is, is dat weer terug te vinden op GitHub. 


<img src = "https://user-images.githubusercontent.com/90182146/169499509-4329b2b2-cf77-42ea-ae3c-f660945ab58c.jpg" width="600"/> 
<img src = "https://user-images.githubusercontent.com/90182146/169499214-43a7aa69-51ec-4c00-98ac-7cf08d735dd2.png" width="600"/>


<br>
<br>


**Function names should say what they do** & **Use meaningful and pronounceable variable names**

Het is belangrijk om je functies en variabelen duidelijke en betekenisvolle namen te geven, zodat jij en andere mensen die je code bekijken weten wat ze doen.

<img src = "https://user-images.githubusercontent.com/90182146/169503947-3eabced8-c555-411f-8de1-7ffc1799df68.jpg" width="600"/>
<img src = "https://user-images.githubusercontent.com/90182146/169504143-9f4f6b30-4027-4918-9b58-57a3165e61af.jpg" width="520"/>


<br>
<br>


**Only comment things that have business logic complexity.**

<img src = "https://user-images.githubusercontent.com/90182146/169706122-e4d10016-c114-4929-a71e-79fa76abc913.png" width="600"/>
<img src = "https://user-images.githubusercontent.com/90182146/169706128-86997b61-470b-4249-ac3b-894daba02ab0.png" width="600"/>

<br>
<br>

<img src = "https://user-images.githubusercontent.com/90182146/169706133-0a7b4b82-8cb7-4e0a-b816-0ce8e3019a92.png" width="500"/>
<img src = "https://user-images.githubusercontent.com/90182146/169706137-491edf3a-1aac-4dc2-83bf-0c9620e7ea42.png" width="550"/>


<br>
<br>

**Formatting**

Het is handig om in de package.json een pre-start script aan te maken, voor linters en formatters. Zo kun je voordat je website git pushed er met één regel code ervoor zorgen dat het netjes is.

<img src = "https://user-images.githubusercontent.com/90182146/169706803-9fa9ff56-0244-4edc-b666-47ca1951fba2.png" width="700"/>
<img src = "https://user-images.githubusercontent.com/90182146/169706804-31b0c025-eec2-4058-baa0-7e8999c33546.png" width="400"/>



<br>


## Sources

**Linters**

[What is a linter](https://sourcelevel.io/blog/what-is-a-linter-and-why-your-team-should-use-it)

[Awesome linters](https://github.com/caramelomartins/awesome-linters#javascript)

[Clinton](https://github.com/SamVerschueren/clinton)

[Eslint](https://eslint.org/)

[Standardjs](https://standardjs.com/)

[Csslint](https://docs.sourcelevel.io/engines/csslint/)


**Formatters**

[Prettier](https://prettier.io/)


**Build tools**

[css-preprocessors-examples/](https://raygun.com/blog/css-preprocessors-examples/)

[sass-lang.com/](https://sass-lang.com/)

[Clean code javascript](https://github.com/ryanmcdermott/clean-code-javascript)