Progressive Enhancement is een benadering in webontwikkeling waarbij er begonnen wordt met een eenvoudige, maar functionele versie van een website of webapplicatie en er vervolgens geavanceerdere functies en functionaliteiten aan toegevoegd worden. Op deze manier wordt ervoor gezorgd dat de website of applicatie voor iedereen werkt, ongeacht het type apparaat of de browsermogelijkheden van de gebruiker.

# Hoe heb ik Progressive Enhancement toegepast in mijn project?

## ES6 arrow function ondersteuning
Er zijn gebruikers die een oude versie hebben van Safari, Android browser of gebruik maken van Internet Explorer. Hierbij kan het mogelijk zijn dat ES6 functies niet (of niet helemaal) ondersteunt worden. Daarom heb ik de knop om een reservering te versturen toch beschikbaar gemaakt voor de gebruikers die hier eventueel mee zouden kampen. Deze knop heeft dan alleen geen styling. 






## Bevestiging van invoer niet zichtbaar als JS niet beschikbaar is
Als de gebruiker geen JavaScript kan gebruiken in zijn of haar browser, dan zal het bevestigings niet zichtbaar zijn om verwarring te voorkomen en de gebruikerservaring te optimaliseren. In dat geval kan de gebruiker zijn of haar gewenste begindatum en einddatum invoeren en deze direct in de invoervelden zien. Hierdoor kan de gebruiker zijn of haar input controleren voordat de gegevens worden verzonden en kan de app goed functioneren zonder dat JavaScript vereist is.

<img width="653" alt="image" src="https://github.com/rachelou/Project-Tech---Blok-4/assets/74224093/84c0e63c-1f1e-4f78-9f59-7b946fa358db">

 {/* Render alleen als een datumbereik is geselecteerd */}
              {dateRange[0] !== null && dateRange[1] !== null && (
                <section className="buttonContainerStyles">
                  {/* Naam invoerveld */}
                  <input
                    type="text"
                    value={name}
                    onChange={(e) => setName(e.target.value)}
                    placeholder="Voer uw naam in"
                    style={{ marginRight: "1rem" }}
                  />
                  {/* Render foutmelding als arrow functions niet worden ondersteund (Progressive enhancement) */}
                  {!isArrowFunctionSupported ? (
                    <span className="error">{nameError}</span>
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




