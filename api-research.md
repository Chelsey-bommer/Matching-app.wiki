# API Research

## Wat is een API?

Een API (Application Programming Interface) is een tool om data uit te wisselen tussen je applicatie en een server/extern programma. Dit gebeurd door middel van een **request** en een **response**. 

Voorbeelden van bekende API's:
* Google Maps. Deze haalt de locatie van je telefoon op, zodat deze gebruikt kan worden in het maken van routes.
* Universal login: Wanneer je bij een website kan inloggen met je Google account word deze door middel van een API opgehaald. Zo krijgt de website zelf 
  niet die gegevens, omdat deze de API gebruikt hiervoor. 

<br>

## Wat voor API er gebruikt gaat worden

De app gaat om het zoeken van huizen/kamers. Hiervoor kun je voorkeuren invullen, namelijk je budget en hoeveel kamers je wilt. 

Het eerste idee om een API voor te gebruiken was om een soort Funda API te kunnen gebruiken. Hiermee verkreeg je dan de resultaten van je voorkeuren, en hiermee kan je dan gaan matchen. Het probleem was dat er geen gratis verkrijgbare API's te vinden waren, op een met een moeilijke documentation na. 

Na een paar dagen is het component veranderd. I.p.v. in te vullen hoeveel kamers je zoekt, kun je nu de stad ingeven. Dit is logischer om een voorkeur voor te hebben wanneer je een huis zoekt. 

<br>

## API's vergelijken 

Om de beste te vinden zijn er een paar API's vergeleken in deze tabel. 




|        |Topografie API |Countries&Cities API |GeoDB   |Spot API |
|---     |---            |---                  |---     |---      |
|Voor JS |     +         |          +          |   ?    |    +    |
|Gratis  |     +         |          -+         |   +*   |    +    |
|Duidelijke docs|   +-   |          +          |   +    |    +*   |

**Legenda:**

? = Niet/moeilijk te vinden

"*" = met voorwaarden

## Conclusie

<!-- Aan de tabel is te zien dat voor dit project gaat Spot API gebruikt worden. Dit is de beste optie vanwege makkelijk krijgen en duidelijke documentatie. -->

## Sources

https://www.ibm.com/cloud/learn/api 

[Restful API](https://www.pdok.nl/introductie/-/article/basisregistratie-topografie-brt-topnl)

[Countries & Cities API](https://documenter.getpostman.com/view/1134062/T1LJjU52#intro)

[GeoDB API](http://geodb-cities-api.wirefreethought.com/demo)

[Spott API](https://www.spott.dev/)