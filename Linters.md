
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

Zelf ga ik StandardJS gebruiken. Dit is een wat nieuwere, populaire linter. Deze is handig, omdat er vaste regels zijn en hierom geen discussies met teamgenoten, als je deze hebt. Ook is Standardjs populair, omdat er geen moeilijke configuratie is, je begint zo.


<br>

## Formatters 

Formatters doen wat de naam al zegt, je code formatten. Dit zorgt ervoor dat je code één stijl wordt. Zo is het beter te lezen, en ziet het er beter uit.
Wat bekende formatters zijn:

* Prettier
* Beautifier
* Formatter.org: Deze is alleen online te gebruiken

Zelf ga ik Prettier gebruiken, want dit is de populairste formatter die er is. Veel mensen raden deze aan. 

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


## Sources

CSS with&superpowers. Sass. (n.d.). Retrieved May 11, 2022, from https://sass-lang.com/ 

Garcia, M. A. D. (2018, March 8). Why to use JavaScript standard style? LinkedIn. Retrieved May 26, 2022, from https://www.linkedin.com/pulse/why-use-javascript-standard-style-miguel-angel-dur%C3%A1n-garc%C3%ADa/ 

Guimarães, G. (2020, July 3). What is a linter and why your team should use it? SourceLevel. Retrieved May 10, 2022, from https://sourcelevel.io/blog/what-is-a-linter-and-why-your-team-should-use-it 

Hendriks, F. (2019, August 21). Why you should use ESLint, Prettier &amp; Editorconfig. Theodo. Retrieved May 31, 2022, from https://blog.theodo.com/2019/08/why-you-should-use-eslint-prettier-and-editorconfig-together/ 

JavaScript Standard Style. Standard. (n.d.). Retrieved May 10, 2022, from https://standardjs.com/ 

Martins, C. (n.d.). Caramelomartins/Awesome-Linters: A community-driven list of awesome linters. GitHub. Retrieved May 10, 2022, from https://github.com/caramelomartins/awesome-linters#javascript 

Monus, A. (2018, May 1). Popular CSS preprocessors with examples: SASS, less &amp; stylus. Raygun Blog. Retrieved May 11, 2022, from https://raygun.com/blog/css-preprocessors-examples/ 

Pluggable javascript linter. ESLint. (n.d.). Retrieved May 10, 2022, from https://eslint.org/ 

Prettier · opinionated code formatter. Prettier. (n.d.). Retrieved May 10, 2022, from https://prettier.io/ 

Verschueren, S. (n.d.). Samverschueren/Clinton: Project style linter. GitHub. Retrieved May 10, 2022, from https://github.com/SamVerschueren/clinton
