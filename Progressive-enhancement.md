## Wat is progressive enhancement?

Progressive enhancement is een strategie in het ontwerpen van je website, waarbij je ervoor zorgt dat iedereen de basisfuncties van de componenten kan gebruiken en/of lezen, en wanneer mogelijk je de extra functies erbij krijgt.  

 Hierdoor zorg je ervoor dat de gebruikers die bv. een oudere browser gebruiken nog steeds het basiselement kunnen gebruiken, en de gebruikers die wel up-to-date zijn alle extra trucjes kunnen gebruiken. De lagen hiervan zijn: eerst HTML, dan CSS en dan Javascript. 


<br>


## Wat is mijn idee om te maken?

De focus gaat komen op het maken van een voorkeuren(filter) component, voor het zoeken van een huis/appartement. Hierbij kan je voorkeuren instellen voor wat je zoekt in een kamer.   

Dit gaat dan om het budget en hoeveel kamers in het huis. Het idee is dat je deze invult in de _app_ dan opslaat naar een _database_. Zo kunnen deze voorkeuren vergeleken worden met de database van de bestaande kamers op de app, en dan worden degene die met de voorkeuren overeenkomen laten zien in de app. 



### Met alle Javascript en CSS
Met alle functies werkend zou het er zo gaan uitzien: 
* Kies uw budget: met meerdere budget opties, bijvoorbeeld 500-600 per maand etc. Dit kun je dan kiezen met een handige slider.
* Kies de stad waar je wilt wonen: Door middel van API's krijg je hier een dropdown met verschillende steden dichtbij, waar je uit kunt kiezen.

### Zonder Javascript
Zonder de Javascript zou het er uitzien als gewoon velden waarin je je budget en de stad invult. Het werkt nog steeds, maar is minder handig. 


<br>


## Componenten van sites die ik gebruik waar dit op lijkt

### Dropdown
Bij Google agenda heb je wanneer je een nieuwe afspraak wilt maken, altijd dat je een tijd kan neerzetten. Wanneer je de tijd klikt komt er een vaste lijst met tijden die je kan aanklikken. Zo wil ik dat mijn component ook gaat werken. 

<img src="https://user-images.githubusercontent.com/90182146/167370592-da9c59fa-df9b-4305-b765-ced6d3aec38c.jpg" width="700" />


<br>

### Slider

Ik wil een slider gebruiken om het budget te kiezen. Dit is handiger dan een textfield, omdat je zo ook gelijk de limieten kunt zien. 

<img src="https://user-images.githubusercontent.com/90182146/170959639-20895749-6dff-438c-bb23-655a9288b7f2.png" width="700" />


<br>


## How it's made 

Door middel van een functie die gebeurd wanneer alles geladen is, komt de drop down te voorschijn, en verdwijnt de text-field. Vervolgens zoekt de Geolocation API naar je locatie, in coördinaten. Deze stuurt hij naar de GeoDB API, die door deze locatie een lijst met steden in de buurt ophaalt. 

Zonder JS:

<img src="https://user-images.githubusercontent.com/90182146/170982981-59f5bbb1-e6eb-40a3-8c8f-c8f0e3952219.png" width="500" />

Met Javascript:

<img src="https://user-images.githubusercontent.com/90182146/170983064-69f0c0a5-fc62-40af-b957-6ba871b89ca7.png" width="500" />



<br>


## Sources

How to - range sliders. How To Create Range Sliders. (n.d.). Retrieved May 4, 2022, from https://www.w3schools.com/howto/howto_js_rangeslider.asp 