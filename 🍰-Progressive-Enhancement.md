## Wat is Progressive Enhancement?

Progressive Enhancement is een benadering in webontwikkeling waarbij er begonnen wordt met een eenvoudige, maar functionele versie van een website of webapplicatie en er vervolgens geavanceerdere functies en functionaliteiten aan toegevoegd worden. Op deze manier wordt ervoor gezorgd dat de website of applicatie voor iedereen werkt, ongeacht het type apparaat of de browsermogelijkheden van de gebruiker.

## Voorbeelden van Progressive Enhancement?

### Airbnb
Hoewel Airbnb progressive enhancement toepast, is het belangrijk op te merken dat een groot deel van de functionaliteit van de website afhankelijk is van JavaScript. Zonder JavaScript kunnen gebruikers vrij weinig doen op de website. Om gebruikers hiervan bewust te maken, wordt er een melding weergegeven met de volgende boodschap: "Sorry, maar sommige delen van de Airbnb-website werken niet goed als JavaScript is uitgeschakeld.". Daarnaast is er nog een interessante techniek die Airbnb toepast om de gebruikerservaring te verbeteren. Bij het laden van de pagina zie je een skeleton view, een soort plaatsvervanger, van alle data die normaal gesproken geladen zou moeten worden. Deze skeleton view wordt gecreëerd met behulp van CSS. Het geeft gebruikers een visuele indicatie van waar de inhoud zal verschijnen zodra deze is geladen, waardoor de perceptie van snelheid en responsiviteit wordt versterkt. Dit is een slimme manier om de wachttijd te verminderen en de gebruikerservaring te verbeteren terwijl de gegevens achter de schermen worden opgehaald.
<br>
<br>
Dus naast het toepassen van progressive enhancement en het afhankelijk zijn van JavaScript, maakt Airbnb ook gebruik van CSS om een voorlopige weergave van de data te tonen. Dit draagt bij aan de algehele snelheid en bruikbaarheid van de website, waardoor gebruikers sneller kunnen beginnen met het verkennen van de beschikbare accommodaties.
<br>
<br>
<img width="1435" alt="image" src="https://github.com/rachelou/Project-Tech---Blok-4/assets/74224093/e0e8977f-02d3-4f0d-b7f4-c777d8e8e558">

### Ebay
Ebay past een techniek toe waarbij alle elementen die afhankelijk zijn van JavaScript in een "js-only" class worden geplaatst. Met behulp van de volgende code worden alle elementen binnen deze class verborgen:

```html
<style>
                .js-only {
                    display: none !important;
                }
            </style>
```
<br>
Wanneer een HTML-element de class "js-only" heeft, zal de CSS-regel in deze code ervoor zorgen dat het element niet wordt weergegeven door de "display" eigenschap op "none" in te stellen. Door het gebruik van de "!important" verklaring wordt ervoor gezorgd dat deze regel prioriteit heeft boven andere CSS-regels die mogelijk op het element van toepassing zijn.
<br>
<br>
<img width="1439" alt="image" src="https://github.com/rachelou/Project-Tech---Blok-4/assets/74224093/905c4852-7e4d-4353-bdab-53e9d6845ab9">


### ChatGPT
ChatGPT is een webapplicatie ontwikkeld door OpenAI. Wanneer JavaScript is uitgeschakeld, resulteert dit in een wit scherm zonder verdere melding of fallback-techniek. Dit is een voorbeeld waar progressive enhancement (PE) niet goed is toegepast.
<br>
<br>
<img width="1433" alt="image" src="https://github.com/rachelou/Project-Tech---Blok-4/assets/74224093/21789cfa-be3e-4b09-975a-931f2b766c16">


## Hoe heb ik Progressive Enhancement toegepast in mijn project?
### ES6 arrow function ondersteuning
Er zijn gebruikers die een oude versie hebben van Safari, Android browser of gebruik maken van Internet Explorer. Hierbij kan het mogelijk zijn dat ES6 functies niet (of niet helemaal) ondersteunt worden. Daarom heb ik de knop om een reservering te versturen toch beschikbaar gemaakt voor de gebruikers die hier eventueel mee zouden kampen. Deze knop heeft dan alleen geen styling.

```javascript
/* Render alleen als een datumbereik is geselecteerd */}
    
    {dateRange[0] !== null && dateRange[1] !== null && (
    
    <section  className="buttonContainerStyles">
    
    {/* Naam invoerveld */}
    
    <input
    
    type="text"
    
    value={name}
    
    onChange={(e) =>  setName(e.target.value)}
    
    placeholder="Voer uw naam in"
    
    style={{ marginRight:  "1rem" }}
    
    />
    
    {/* Render foutmelding als arrow functions niet worden ondersteund (Progressive enhancement) */}
    
    {!isArrowFunctionSupported ? (
    
    <span  className="error">{nameError}</span>
    
    ) : null}
    
    {/* Render op basis van arrow function ondersteuning (Progressive enhancement) */}
    
    {isArrowFunctionSupported ? (
    
    <Button
    
    variant="contained"
    
    onClick={handleButtonClick}
    
    className="buttonStyles"
    
    disabled={buttonDisabled}
    
    >
    
    Reserveer
    
    </Button>
    
    ) : (
    
    <button
    
    onClick={handleButtonClick}
    
    className="buttonStyles"
    
    disabled={buttonDisabled}
    
    >
    
    Reserveer
    
    </button>
    
    )}

```



### Input veld voor Naam
Het kan ook zo zijn dat gebruikers een browser hebben, waarbij de validatie voor een veld niet wordt gedaan vanuit de browser. Daarom heb de validatie vanuit javascript ook gedaan, zodat er altijd feedback wordt gegevens als de invoer leeg is. 

<img width="664" alt="image" src="https://github.com/rachelou/Project-Tech---Blok-4/assets/74224093/414c9cd1-a611-480c-b91e-9811ac0315c3">
<br>
<br>

Validatie voor het naamveld als HTML browser validatie niet ondersteunt wordt:


```javascript

const  validateName  = () => {

if (name.trim() ===  "") {

setNameError("Naam is verplicht");

return  false;

}

setNameError("");

return  true;

};

```








