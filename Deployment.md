## Heroku

Voor de deployment van de Rooms wordt Heroku gebruikt, omdat deze populair is en ook aangeraden wordt door de leraren van het vak. Heroku is een goede optie wanneer je een kleinschalige website wilt hosten, met Nodejs. Voor grotere projecten zul je wel een maandelijks bedrag moeten betalen. 

## Configuratie

Om je website te deployen moet je een paar stappen volgen. Zie [Deploying Heroku](https://devcenter.heroku.com/articles/git) voor extra info.

1. Kies 1 van de 3 deployment methods. In dit geval heb ik voor de Heroku GIT gekozen.
2. Download de Heroku CLI, hierdoor kun je in je normale CLI ook Heroku commands gebruiken.
3. Clone je repository naar je computer
4. Push hem naar Heroku

## Errors

Een paar veel voorkomende errors die je kunt hebben, die ik zelf ook had:

- Wanneer je gebruik maakt van environment variables in je project, maak deze handmatig aan op je Heroku Dashboard. Zonder doet hij het niet, omdat je je 
  .env file in je .gitignore hebt staan.
- Zorg ook dat je bij je database zorgt dat alle IP-adressen erbij mogen komen. Heroku host je site telkens op een ander IP-adres, dus als je dit niet 
  doet dan krijg je een error. Je zorgt dat alle IP-adressen erbij kunnen komen door het adres 0.0.0 toe te voegen. 


## Sources

https://devcenter.heroku.com/articles/git