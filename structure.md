## Data van client naar de server

Met het formulier worden de variabelen budget en stad gestuurd naar de server, die deze stuurt naar de user collectie in de database. Wanneer jij je voorkeuren wilt updaten wordt de data van de user naar de pagina gestuurd(om de bestaande voorkeuren te zien), en door de form wordt de data weer aangepast.

Nadat jij je voorkeuren hebt verstuurd, filter de server met deze info. Het zoekt naar de data die dezelfde stad heeft, en waarvan de prijs kleiner is dan het ingegeven budget. Die data wordt naar een string omgezet en wat mooier gemaakt. Wanneer de voorkeuren geüpdatet worden, filtert de server opnieuw met de nieuwe user data. 

<img src="https://user-images.githubusercontent.com/90182146/170997656-420b3258-6bd7-4ab9-85d7-76f59c75d1ac.png" />

## Routes

Filter pagina:
- Deze heeft een get route om op de pagina te komen.

Resultaten pagina:
- Deze heeft een post route om de form data op te sturen en dan hier terecht te komen.

Update pagina:
- Deze heeft een get route om de user data op te halen en de pagina weer te geven.
- Deze heeft ook een post om de nieuwe user data naar de database te sturen.

De update resultaten pagina:
- Deze heeft een post route om de form data op te sturen en dan hier terecht te komen.
