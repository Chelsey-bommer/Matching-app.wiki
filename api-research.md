## Wat is een API?

Een API (Application Programming Interface) is een tool om data uit te wisselen tussen je applicatie en een server/(extern) programma. Dit gebeurd door middel van een **request** en een **response**. 

Voorbeelden van bekende API's:
* Google Maps. Deze haalt de locatie van je telefoon op, zodat deze gebruikt kan worden in het maken van routes.
* Universal login: Wanneer je bij een website kan inloggen met je Google account word deze door middel van een API opgehaald. Zo krijgt de website zelf 
  niet die gegevens, omdat deze de API gebruikt hiervoor. 

Je hebt tussen API's nog verschillende categorieën: Web API's en externe API's. Web API's halen hun de informatie van het web, en de externe van een externe bron, zoals de namen al zeggen. 

<br>

## Wat voor API's in Rooms 

De app gaat om het zoeken van huizen/kamers. Hiervoor kun je voorkeuren invullen, namelijk je budget en de stad waar je wilt wonen. 

**Web API**: Een die je locatie kan vinden, deze gaat gebruikt worden voor de locatie die de externe API gebruikt.

**Externe API** : Een lijst met steden in de buurt van jouw locatie, waaruit je kan kiezen in mijn formulier. Zo kunnen er huizen in de nabije omgeving gevonden kunnen worden. Dit zorgt voor gepersonaliseerd zoeken, dit is gebruiksvriendelijker.  

Zie de proces pagina voor eerdere ideeën over API's in de Rooms site. 

<br>

## API's vergelijken 

Om de beste te vinden zijn er een paar externe API's vergeleken in deze tabel. 




|        |Topografie API |Countries&Cities API |GeoDB   |Spot API |
|---     |---            |---                  |---     |---      |
|Voor Javascript |     +         |          +          |   +    |    +    |
|Gratis  |     +         |          -+         |   +    |    +    |
|Duidelijke documentatie|   +-   |          +          |   +    |    +*   |

**Legenda:**

? = Niet/moeilijk te vinden

"*" = met voorwaarden

## Conclusie

Aan de tabel is te zien dat voor dit project GeoDB API gebruikt worden. Dit is de beste optie, omdat deze gratis is en duidelijke documentatie heeft. GeoDB (cities) API is ook 9.9/10 populair op Rapidapi en heeft nog steeds actieve discussies, waardoor er ook gegarandeerd altijd hulp bereikbaar is. 

Voor de web API wordt Geolocation API gebruikt, omdat deze veel gebruikt is en wordt aangeraden door Mozilla Developer.

## Sources

Countries &amp; Cities API. (n.d.). Retrieved May 13, 2022, from https://documenter.getpostman.com/view/1134062/T1LJjU52#intro 

IBM Cloud Education. (n.d.). What is an application programming interface (API). IBM. Retrieved May 2, 2022, from https://www.ibm.com/cloud/learn/api 

Mogley, M. (n.d.). GeoDB Cities Api Documentation (wirefreethought). RapidAPI. Retrieved May 13, 2022, from https://rapidapi.com/wirefreethought/api/geodb-cities/ 

Navigatie. PDOK. (n.d.). Retrieved May 12, 2022, from https://www.pdok.nl/introductie/-/article/basisregistratie-topografie-brt-topnl 

The API to find cities, countries and political divisions. (2019). Retrieved May 13, 2022, from https://www.spott.dev/ 