## Linters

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

Zelf ga ik voor StandardJS. Het is voor mij belangrijker dat er duidelijke documentatie is, dan dat ik zelf regels kan toevoegen. 

<br>

**Voor CSS**

|               |CSSLint| CSSComb | Stylelint|   
|---            |---    |---      |---       |
|Plug&Play      |  -    |     +   |    -     |   
|Customizable   |  -    |     +   |    +     |   
|Duidelijke docs|  +-   |     +   |    +     |  

Ik ga zelf CSSComb gebruiken

<br>

## Formatters 

Formatters doen wat de naam al zegt, je code formatten. Dit zorgt ervoor dat je code één stijl wordt. Zo is het beter te lezen, en ziet het er beter uit.
Wat bekende formatters zijn:

* Prettier
* Beautifier
* Formatter.org: Deze is alleen online te gebruiken

<br>

## Build tools

Build tools zijn tools die je kunt gebruiken in je code, die het makkelijker, sneller en/of overzichtelijker maken om te schrijven.

<br>

### Sass

Sass is een afkorting voor **S**yntactically **A**wesome **S**tyle**s**heet. Sass is een pre-processor voor CSS, dit betekent dat je de unieke syntax van Sass kan gebruiken voor je CSS. En deze wordt hierna naar normale CSS compiled.

In Sass kun je bijvoorbeeld:
* Variabele maken en deze later gebruiken. Bijvoorbeeld: kleuren aanmaken als variabelen, en deze aanhalen waar de kleur nodig is.
* Je kunt een mixin maken, hierin zet je een aantal CSS declaraties die je vaker nodig hebt. Later wanneer je deze dus nodig hebt, hoef je alleen nog maar te zeggen @include. Dit scheelt tijd en zorgt voor minder code. De mixins kan je later ook nog nieuwe arguments geven. 
* Je kunt een property eigenschappen laten overnemen door @extend
* Je kunt elementen met dezelfde parent laten nesten. 

<br>




## Sources

**Linters**

[https://sourcelevel.io/blog/what-is-a-linter-and-why-your-team-should-use-it](https://sourcelevel.io/blog/what-is-a-linter-and-why-your-team-should-use-it)

[https://github.com/caramelomartins/awesome-linters#javascript](https://github.com/caramelomartins/awesome-linters#javascript)

[https://github.com/SamVerschueren/clinton](https://github.com/SamVerschueren/clinton)

[https://eslint.org/](https://eslint.org/)

[https://standardjs.com/](https://standardjs.com/)

[https://docs.sourcelevel.io/engines/csslint/](https://docs.sourcelevel.io/engines/csslint/)

**Formatters**

[https://github.com/csscomb/csscomb.js](https://github.com/csscomb/csscomb.js)

[https://prettier.io/](https://prettier.io/)

**Build tools**

[https://sass-lang.com/guide#topic-6](https://sass-lang.com/guide#topic-6)

[https://raygun.com/blog/css-preprocessors-examples/](https://raygun.com/blog/css-preprocessors-examples/)

[https://sass-lang.com/](https://sass-lang.com/)