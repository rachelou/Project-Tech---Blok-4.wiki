# Welke API's ga ik gebruiken?

## Web APi's

### Fetch API 
De Fetch API is een web-API die beschikbaar is in moderne webbrowsers en kan worden gebruikt om HTTP-verzoeken te maken vanuit JavaScript en om de bijbehorende HTTP-responsen te verwerken. Met de Fetch API kun je data in verschillende formaten, zoals JSON en XML, ophalen van een server en deze gebruiken om dynamische webpagina's te bouwen. Ik zal deze API gebruiken om data van de server op te halen. 


```javascript
// Event handler voor het klikken op de knop

const  handleButtonClick  = () => {

if (validateName()) {

setButtonDisabled(true);

  

fetch("http://localhost:4123/submit-date-range", {

method:  "POST",

headers: {

"Content-Type":  "application/json",

},

body:  JSON.stringify({ dateRange, name }),

})

.then((response) =>  response.text())

.then((data) => {

setServerResponse(data);

})

.catch((error) => {

console.error("Fout:", error);

});

}

};

```
 

### Geolocation API
Ik ga gebruik maken van de Geolocation API om het weer weer te geven in het gebied van de gebruiker. Met behulp van deze API kan ik de geografische locatie van de gebruiker verkrijgen, zoals de breedtegraad en lengtegraad. Hiermee kan ik specifieke weersinformatie ophalen voor dat specifieke gebied. Dit stelt mij in staat om gepersonaliseerde weersvoorspellingen te tonen, afgestemd op de locatie van de gebruiker.


```javascript
// Ophalen van weerdata
  useEffect(() => {
    navigator.geolocation.getCurrentPosition(
      (position) => {
        const latitude = position.coords.latitude;
        const longitude = position.coords.longitude;
        const apiUrl = `https://api.weatherapi.com/v1/forecast.json?key=${apiKey}&q=${latitude},${longitude}&days=4`;

        axios
          .get(apiUrl)
          .then((response) => {
            const weatherData = response.data;
            const forecastData = weatherData.forecast.forecastday.slice(1, 5);
            setWeatherForecast(forecastData);
          })
          .catch((error) => {
            console.error("Fout:", error);
          });
      },
      (error) => {
        console.error("Fout:", error);
      }
    );
  }, []);
  ```

<img width="314" alt="image" src="https://github.com/rachelou/Project-Tech---Blok-4/assets/74224093/c5661e7b-ede5-4a9c-98e1-308a215951c1">

## 3rd party API's
Voor het verkrijgen van accurate weerdata maak ik gebruik van een externe API van [WeatherAPI](https://weatherapi.com/). WeatherAPI is een vertrouwde en uitgebreide weerdienst die ontwikkelaars toegang biedt tot een breed scala aan weergegevens en voorspellingen.

Door gebruik te maken van de WeatherAPI kan ik betrouwbare en realtime weerinformatie integreren in mijn applicaties.

```javascript
// Ophalen van weerdata
  useEffect(() => {
    navigator.geolocation.getCurrentPosition(
      (position) => {
        const latitude = position.coords.latitude;
        const longitude = position.coords.longitude;
        const apiUrl = `https://api.weatherapi.com/v1/forecast.json?key=${apiKey}&q=${latitude},${longitude}&days=4`;

        axios
          .get(apiUrl)
          .then((response) => {
            const weatherData = response.data;
            const forecastData = weatherData.forecast.forecastday.slice(1, 5);
            setWeatherForecast(forecastData);
          })
          .catch((error) => {
            console.error("Fout:", error);
          });
      },
      (error) => {
        console.error("Fout:", error);
      }
    );
  }, []);
  ```

<img width="727" alt="image" src="https://github.com/rachelou/Project-Tech---Blok-4/assets/74224093/7643b10c-9e37-4473-b1b0-b959574b6271"> 


## Welke API's heb ik nog meer onderzocht?
### Openweather API
OpenWeatherAPI is een populaire externe API voor het verkrijgen van weergegevens. Na zorgvuldige overweging heb ik ervoor gekozen om geen gebruik te maken van de OpenWeatherAPI vanwege de beperkingen die gepaard gaan met de gratis versie van deze externe API.

Hoewel de OpenWeatherAPI waardevolle weergegevens en functionaliteit biedt, zijn er enkele beperkingen voor gebruikers van de gratis variant. Deze beperkingen kunnen bijvoorbeeld betrekking hebben op het aantal verzoeken dat per dag kan worden gedaan, de gedetailleerdheid van de gegevens of de toegang tot bepaalde functies. 

### Notification API
Naast het overwegen van externe API's zoals de OpenWeatherAPI, is er ook de Notification Browser API die gebruikt kan worden om meldingen weer te geven aan gebruikers via de browser. Deze API biedt de mogelijkheid om pushmeldingen te sturen naar gebruikers, zelfs wanneer ze niet actief zijn op de betreffende website.

Hoewel de Notification Browser API een krachtige functie is om gebruikers te betrekken en op de hoogte te houden, heb ik ervoor gekozen om hier geen gebruik van te maken vanwege beperkte tijd.

# Welke Libraries ga ik gebruiken?


## React
React ga ik gebruiken, omdat het mij helpt bij het bouwen van een datepicker-app door het gebruik van componenten. Een component is als een klein onderdeel van de app dat je steeds opnieuw kunt gebruiken. Voor een datepicker-app betekent dit dat je de datepicker zelf kunt maken als een apart stukje dat je kunt toevoegen aan andere delen van de app. Dit maakt het gemakkelijk om de datepicker overal te gebruiken waar je dat wilt. Daarnaast is React noodzakelijk om gebruik te maken van Material UI


## Material UI
Om het ontwerpproces van mijn datepicker te versnellen, zal ik gebruik maken van de Datepicker-component in Material UI. Hiermee kan ik veel tijd besparen.

<img width="364" alt="image" src="https://github.com/rachelou/Project-Tech---Blok-4/assets/74224093/378ae35d-fe5a-4848-a114-3a4921865881">
