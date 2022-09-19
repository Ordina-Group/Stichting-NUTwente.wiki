### GitHub Repository
Nieuwe A-Team leden hebben toegang nodig tot de [Stichting-NUTwente](https://github.com/OrdinaNederland/Stichting-NUTwente) GithHub repository. Hiervoor kunnen de volgende rollen van toepassing zijn:
  * **Maintain** (voor standaard toegang)
  * **Admin** (voor het aanpassen van GitHub secrets)

### Azure
Binnen Azure hebben A-Team leden toegang nodig tot de _Stichting-NUTwente_ resource group in de _Ordina N.V._ tenant. Deze toegang kan alleen gegeven worden door Michiel Hamers.

De leden zullen hiervoor toegang moeten krijgen tot de Ordina Azure Directory : Name -- Ordina N.V. DomainId -- ordinanlosd.onmicrosoft.com

Voor het lokaal runnen van de applicatie moet het ip adres van het teamlid gewhitelist worden op de development SQL server. dit kan binnen de _Stichting-NUTwente_ resource group op de volgende manier: `nutwenteoekraienedev (SQL server) -> Networking -> Add your client IPv4 address (xxx.xxx.xxx.xxx)`.

Om een rol toe te voegen aan een account binnen de ontwikkelomgeving is toegang nodig tot de _nutwenteb2cdev.onmicrosoft.com_ AADB2C tenant. Deze toegang kan verleend worden door global admins binnen deze tenant.

Daarnaast kan het voorkomen dat toegang tot de productie AADB2C tenant nodig is. Dit is: _nutwenteb2c.onmicrosoft.com_

### Project A & NUT-Vluchtelingen opensource
voor dit project zullen de leden ook toegang moeten krijgen tot de Teams omgeving van het A-Team. Dit moet gedaan worden door Michiel Hamers



