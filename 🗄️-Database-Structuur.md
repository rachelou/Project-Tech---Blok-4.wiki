# Wat is een Database?

Een database is een digitaal systeem dat wordt gebruikt om gegevens (ook wel data genoemd) op een gestructureerde en georganiseerde manier op te slaan. Het fungeert als een centrale opslagplaats waarin verschillende soorten gegevens kunnen worden opgeslagen en gemakkelijk kunnen worden opgevraagd.

Je kunt een database vergelijken met een georganiseerd archiefsysteem. De database zelf is als het ware het hele archief, elke tabel vertegenwoordigt een lade in het archief, en elk record binnen de tabel is een specifiek stukje informatie of data. Het belangrijke kenmerk van een database is dat het gegevens permanent kan opslaan. In plaats van dat gegevens bijvoorbeeld op je lokale server worden opgeslagen, worden ze opgeslagen in de database wanneer je bijvoorbeeld gegevens uit een formulier ontvangt. Dit zorgt ervoor dat de gegevens veilig en toegankelijk blijven, zelfs na het afsluiten van de applicatie of het uitschakelen van de server.

# Mijn Database structuur

Binnen mijn Database structuur is het belangrijk dat dat gebruikers de gegevens die zij invoeren worden opgeslagen in database. De admin van de app kan deze dan weer terug zien in zijn admin view. De opgegeven "date range" wordt als string eerst verstuurd naar de webserver en vervolgens geschreven naar de Database. Van de CRUD-techniek ga ik gebruik maken van "Create" en "Read". 

# MongoDB Collection
De structuur van de verstuurde data bestaat uit een array met 3 indexes namelijk: Aankomstdatum(0), vertrekdatum(1) en naam. 

<img width="556" alt="image" src="https://github.com/rachelou/Project-Tech---Blok-4/assets/74224093/ecf4b700-11ae-4da7-9924-b20cf548013b">



