Linters zijn ontworpen om je code te verbeteren door de broncode te analyseren en eventuele problemen te identificeren. Het gebruik van een linter heeft verschillende voordelen, waaronder het verminderen van fouten en het schrijven van leesbare code. Daarnaast kunnen linters effectief worden gecombineerd met formatters. Een formatter zorgt ervoor dat je code consistent en gemakkelijk leesbaar is door bijvoorbeeld alle spaties op dezelfde manier te behandelen of alle quotes gelijk te maken.

ESLint is geïnstalleerd via het NPM-scriptsysteem, waardoor ik regels kon toevoegen. Ik heb de volgende regels toegevoegd:

`  rules: {`
    `"camelcase": ["warn", "always"],`
    `"no-empty-function": ["warn", "always"],`
    `"array-bracket-spacing": ["warn", "all"],`
    `"quotes":["error", "single"]`
  `}`
`}`


# Prettier als formatter
Een formatter zorgt ervoor dat je code consistent en gemakkelijk leesbaar is. Ik heb eerst 'Beautify' gedownload, maar ik vind 'Prettier' prettiger werken. In het settings.json-bestand van 'Visual Studio Code' kun je gemakkelijk aangeven welke instellingen je wilt gebruiken voor de formatter. Dit is de reden waarom ik de voorkeur geef aan 'Prettier'. 

