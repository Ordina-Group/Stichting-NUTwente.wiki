### Situatie

Tijdens het werken met deze applicatie is door Anke Bosch ondervonden dat wanneer de applicatie word geopend en er word ingelogd de applicatie niet naar behoren werkt en een niet helderen foutmelding op treed.

### Het probleem

Om het probleem op te lossen zijn  een aantal stappen ondernomen.

- Om toegang te krijgen tot de azure omgeving heb ik contact opgenomen met Maarten grootoonk.
- Hierna ben ik met Michiel Hamers gaan kijken in de omgeving naar de verschillende foutmeldingen.
- De foutmeldingen die wij gevonden zijn waren als volgt:
	- Het probleem dat het formulier Intake gastgezin niet kan worden ingevuld als je via het menu formulieren hiernaartoe gaat.
	- het probleem dat er geen toegang is tot de b2c tenant
	- de dev omgeving werkt niet naar behoren met namen het automatisch rechten geven aan nieuwe accounts die zich aanmelden.

### Oplossing

De oplossing die is gebruikt om de gevonden problemen op te lossen zijn:
- Het uitleggen aan de gebruikers wat de positieve workflow is.
- Het toegang vragen aan Bas Plijnaer en Maarten grootoonk tot de azure omgeving
- Het toegang krijgen voor Michiel Hamers tot de azure b2c tenant
- Het werkend krijgen van de ontwikkel omgeving doormiddel van de volgende stappen
	- Open de azure portal
	- Navigeer naar de app service van de dev omgeving (nutwente-dev)
	- in de linker navigatie balk ga je naar de categorie Development Tools
	- klik hier op App Service Editor (preview)
	- Op deze pagina klik je op de Open editor link
	- kopieer de inhoud van de appsettings.json file naar je klembord
	- Open het project lokaal op je pc
	- Plak de inhoud van de appsettings.json in de lokale versie hiervan en in de appsettings.Development.json.
	- Open een gast account versie van een browser naar keuze.
	- Run de applicatie in de gast account browser.