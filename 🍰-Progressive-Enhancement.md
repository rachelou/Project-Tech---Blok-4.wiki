## Wat is Progressive Enhancement?

Progressive Enhancement is een benadering in webontwikkeling waarbij er begonnen wordt met een eenvoudige, maar functionele versie van een website of webapplicatie en er vervolgens geavanceerdere functies en functionaliteiten aan toegevoegd worden. Op deze manier wordt ervoor gezorgd dat de website of applicatie voor iedereen werkt, ongeacht het type apparaat of de browsermogelijkheden van de gebruiker.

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

<img width="716" alt="image" src="https://github.com/rachelou/Project-Tech---Blok-4/assets/74224093/9b1519e6-8d93-4469-b95d-a3b575cff889">
```



## Input veld voor Naam
Het kan ook zo zijn dat gebruikers een browser hebben, waarbij de validatie voor een veld niet wordt gedaan vanuit de browser. Daarom heb de validatie vanuit javascript ook gedaan, zodat er altijd feedback wordt gegevens als de invoer leeg is. 

Validatie voor het naamveld als HTML browser validatie niet ondersteunt wordt (Progressive enhancement)

```javascript

const  validateName  = () => {

if (name.trim() ===  "") {

setNameError("Naam is verplicht");

return  false;

}

setNameError("");

return  true;

};

<img width="664" alt="image" src="https://github.com/rachelou/Project-Tech---Blok-4/assets/74224093/414c9cd1-a611-480c-b91e-9811ac0315c3">
```






