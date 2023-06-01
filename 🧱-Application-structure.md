De client/server workflow in mijn repository omvat twee mappen: een map voor de back-end en een map voor de frontend. Wanneer een gebruiker een datum selecteert, wordt deze selectie eerst naar de webserver gestuurd. Vervolgens wordt deze data vanaf de server naar mijn MongoDB-database verzonden. Het doel is om deze gegevens later op te halen en weer te geven in een admin-weergave, zodat de beheerder alle boekingen kan bekijken.

In de back-end gebruik ik EJS om het admin-paneel te renderen. Dit betekent dat de server de EJS-template gebruikt om de HTML-pagina op te bouwen met de benodigde gegevens. Dit admin-paneel wordt later aan de beheerder getoond.

In de front-end render ik een pagina waar gebruikers een datum kunnen selecteren. Dit gebeurt in de browser, waarbij de front-end code verantwoordelijk is voor het opbouwen van de gebruikersinterface en interactie. De gebruiker kan een datum selecteren via deze pagina, en vervolgens wordt deze selectie naar de webserver verzonden voor verdere verwerking.

Samengevat: de back-end is verantwoordelijk voor het ontvangen van de gebruikersselectie, het opslaan van deze gegevens in de database en het renderen van het admin-paneel. De front-end zorgt voor het weergeven van de pagina waar gebruikers een datum kunnen selecteren en het verzenden van deze selectie naar de server.

Hieronder zie je afbeeldingen van de admin-weergave die met EJS in de back-end wordt gerenderd en de pagina waar gebruikers een datum kunnen selecteren die in de front-end wordt gerenderd:

Admin-weergave:
<img width="893" alt="image" src="https://github.com/rachelou/Project-Tech---Blok-4/assets/74224093/346e8b11-5f64-46bb-b8db-b785012efa3b">


Pagina voor datumselectie:
<img width="725" alt="image" src="https://github.com/rachelou/Project-Tech---Blok-4/assets/74224093/4a7ee363-8839-47c1-8c50-77c116f6363a">


Met deze workflow kunnen gebruikers een datum selecteren, worden de gegevens op de server verwerkt en opgeslagen in de database, en kan de beheerder later alle boekingen bekijken via het admin-paneel.