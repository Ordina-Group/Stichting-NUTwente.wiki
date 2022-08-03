Nutwente verwerkt informatie ten behoeve van het plaatsen van Oekraïners bij gastgezinnen in Twente. Dat doet zij in een informatiesysteem voor de werkgroep Huisvesting: de productiedatabase. Daarbij verwerkt Nutwente persoonsgegevens. Nutwente wil de privacy van alle personen graag waarborgen en daarom houdt Nutwente zich aan de regels uit de Uitvoeringswet AVG (UAVG). Dit is vertaald in een aantal privacymaatregelen, die in [Issue #509](https://github.com/OrdinaNederland/Stichting-NUTwente/issues/509) bijeen zijn gebracht en die gelden voor alle verwerkingen in de productiedatabase.

# Privacy Principes

- Voor elk verwerkt persoonsgegeven is het doel van de verwerking bekend, zoals bedoeld in de UAVG, zodat de rechtmatigheid inzichtelijk is.
- Als Nutwente een persoonsgegeven verwerkt respecteert Nutwente de zeggenschap van de eigenaar van dat gegeven.
- Een gegeven over een persoon is van die persoon, zodat deze persoon daar zeggenschap over blijft houden. 
- Nutwente beschouwt elke geregistreerde mening of oordeel als persoonsgegeven van de persoon die deze mening of dit oordeel heeft gegeven.
- Toegang tot de productiedatabase is voorbehouden aan personen op basis van "need to know".
- Nutwente spant zich in om onjuiste gegevens zo snel mogelijk te verwijderen of te corrigeren.
- Er is onderscheid tussen verwijderen en vernietigen. Verwijderde gegevens nog herstelbaar. Vernietigde gegevens zijn onherstelbaar verloren.

# Technische Maatregelen
De volgende vinklijsten verantwoorden met welke technische maatregelen Nutwente zorgt voor privacy in de productiedatabase. Van de afgevinkte items heeft het development team vastgesteld dat de productiedatabase eraan voldoet. Van de andere maatregelen moet dat nog gebeuren.
## Maatregelen met betrekking tot Doelbinding
- [x] Nutwente verwerkt het e-mail adres en/of telefoonnummer(s) van gastgezinnen om deze gezinnen te kunnen bereiken. 
- [x] Nutwente verwerkt het e-mail adres en/of telefoonnummer(s)  van vrijwilligers om deze mensen te kunnen bereiken.
- [x] Nutwente verwerkt plaatsingsadressen om Oekraïners te kunnen plaatsen en het gastgezin aan de plaatsing te kunnen koppelen.
- [x] Nutwente verwerkt het woonadres van een gastgezin, als dat verschilt van het plaatsingsadres, zodat de buddy zonodig het gastgezin kan bezoeken.
- [x] Nutwente verwerkt gegevens die het plaatsingsadres en het gastgezin beschrijven om een goede match te kunnen maken.
- [x] Nutwente slaat alle aanmeldingen op, zodat er een intaker aan gekoppeld kan worden en deze intaker een intakegesprek kan plannen.
- [x] Nutwente slaat alle ingevulde intakeformulieren op, zodat een coördinator in de toekomst plaatsingen kan verzorgen in dit gastgezin.
- [x] Nutwente koppelt de aanmeldingen en de intakeformulieren aan de juiste gastgezinnen, zodat een gebruiker die toegang heeft tot een gastgezin ook kan zien welke formulieren zijn ingevuld.

## Technische maatregelen met betrekking tot authenticiteit van gegevens
- [x] Iedere gebruiker maakt zelf een account (of gebruikt een reeds bestaand Microsoft account) bij de productiedatabase, zodat het e-mailadres en telefoonnummer van deze gebruiker door de gebruiker zelf verstrekt is.

## Technische maatregelen met betrekking tot preventie van datalekken
- [x] Nutwente verwerkt geen onnodige persoonsgegevens, zodat de schade door een eventueel datalek beperkt blijft. Onder onnodig verstaat Nutwente dat het verwerkingsdoel onbekend is of slechts indirect relevant voor het verwerkingsdoel.
- [x] Nutwente verwerkt geen persoonsgegevens van geplaatste personen, zodat een eventueel datalek geen gegevens van geplaatste personen kan opleveren.
- [x] Nutwente verwerkt persoonsgegevens alleen van vrijwilligers die buddy of intaker zijn of zijn geweest, zodat de schade door een eventueel datalek beperkt blijft tot deze personen.
- [x] Een buddy/intaker krijgt alleen toegang tot gegevens van gastgezinnen van wie zij zelf buddy zijn of intaker is of is geweest om datalekken te voorkomen.
- [x] Alleen een Superuser kan de inhoud van de database dumpen naar een spreadsheet, om te garanderen dat de volledige gegevensverzameling bewaard kan worden als de applicatie verhuisd moet worden. Er zijn geen andere datadump functionaliteiten.
- [x] Het development team heeft geen directe toegang tot de database anders dan door de API, zodat er langs directe weg geen datalek vanuit de database kan plaatsvinden.
- [x] In de code repository zijn geen persoonsgegevens aanwezig, zodat het lekken van persoonsgegevens via de code repository ondenkbaar is.
- [x] Het development team beschikt over een dataset met fictieve gegevens voor testdoeleinden, zodat het lekken van authentieke data langs deze weg ondenkbaar is.

## Technische maatregelen met betrekking tot beveiliging
- [x] Iedere gebruiker maakt zelf een account (of gebruikt een reeds bestaand Microsoft account) bij de productiedatabase, zodat niemand dan de gebruiker zelf het wachtwoord kan weten.
- [x] Een persoon kan alleen gegevens verwerken door ingelogd te zijn in de productiedatabase, behalve wanneer deze persoon zich aanmeldt als gastgezin en/of vrijwilliger, zodat onbevoegden geen toegang kunnen krijgen tot persoonsgegevens in deze database.
- [x] Elk gebruik van de productiedatabase geschiedt via de webservice op `https://nutwente.azurewebsites.net/`, zodat de toegang tot de gegevens gecontroleerd kan plaatsvinden.
- [x] De verwerking van accounts geschiedt in de Active Directory van Azure. Nutwente acht de werkwijze van Azure een voldoende garantie dat degene die op enig tijdstip op dat account inlogt dezelfde persoon is als die zich bij de Active Directory heeft geregistreerd als gebruiker van `nutwente.azurewebsites.net`.
- [x] Een persoon die een account aanmaakt bij de productiedatabase krijgt geen autorisaties, tenzij door tussenkomst van een beheerder, zodat de toegang altijd door een bewust besluit van een persoon is verleend.
- [x] Gastgezinnen krijgen geen toegang tot de database, zodat de kring van gebruikers beperkt blijft.
- [x] In de code repository zijn geen secrets, zoals passwords, aanwezig, die lezers van deze repository ongeoorloofd toegang tot de database kan verschaffen.

## Technische maatregelen met betrekking tot integriteit van gegevens

- [ ] De productiedatabase bevat een aantal integriteitschecks, zodat de database beheerder de integriteit van de gegevens in de gaten kan houden.
- [ ] De code van deze applicatie is als code repository beschikbaar op Github als Free Open Source Software, zodat eenieder zich kan vergewissen van de juiste omgang met gegevens.

## Technische maatregelen met betrekking tot het recht op informatie en het recht op correctie
- [x] Nutwente stuurt een e-mail aan het gastgezin na het indienen van een nieuw aanmeldformulier, om te bevestigen dat de aanmelding is geregistreerd.
- [x] Nutwente stuurt een e-mail aan het gastgezin na het indienen van een nieuw intakeformulier, om te bevestigen dat de aanmelding is geregistreerd.
- [x] De buddy kan in overleg met het gastgezin correcties aanbrengen in de gegevens op de aanmelding en op het intakeformulier.
- [x] Het secretariaat heeft inzage in alle persoonsgegevens in de productiedatabase.
- [x] Elke coördinator kan alle persoonsgegevens inzien en wijzigen.
- [x] Alleen een coördinator kan gastgezinnen verwijderen, 
- [x] Er is een herstelscherm, waar ten onrechte verwijderde gastgezinnen en ten onrechte geregistreerde intakers kunnen worden hersteld.

## Technische maatregelen met betrekking tot verwijderen, vernietigen en het recht op vergetelheid
- [x] Nutwente verwijdert (dus: onherstelbaar) op verzoek van een gastgezin alle gegevens inclusief de aanmeldformulieren en intakeformulieren van dat gastgezin.
- [x] De productiedatabase kent een mogelijkheid dat een coördinator kan zien welke gastgezinnen verwijderd zijn, zodat het herstellen van de gegevens tot de mogelijkheden behoort.
- [ ] Recht op vergetelheid.

# Organisatorische Maatregelen
De volgende vinklijsten verantwoorden met welke organisatorische maatregelen Nutwente zorgt voor privacy het dagelijkse werk. Van de afgevinkte items is vastgesteld dat we eraan voldoen. Van de andere maatregelen moet dat nog gebeuren.
## Maatregelen met betrekking tot Doelbinding
- [x] Nutwente verwerkt alleen gegevens van gastgezinnen die relevant zijn voor het plaatsen van Oekraïners.
- [x] Nutwente voldoet niet aan verzoeken van derden om gegevens uit de database te krijgen voor andere doelen dan het plaatsen van Oekraïners.

## Organisatorische maatregelen met betrekking tot zeggenschap
- [x]  Intakeformulieren en aanmeldingen en alle gegevens die daaruit zijn gekopieerd zijn eigendom van het gastgezin, zodat deze zeggenschap behoudt over de informatie die daarin is opgeslagen.
- [x] Opmerkingen en notities zijn eigendom van de auteur ervan, zodat deze zeggenschap behoudt over zijn meningen en oordelen.
- [x] Plaatsingsinformatie is eigendom van Nutwente in de persoon van de coördinator huisvesting, zodat Nutwente hierover zeggenschap behoudt.

## Organisatorische maatregelen met betrekking tot authenticiteit van gegevens
- [x] Nutwente verwerkt alleen e-mail adressen en/of telefoonnummer(s) van gastgezinnen en vrijwilligers die door het gastgezin c.q. de vrijwilliger zelf zijn verstrekt om de authenticiteit van de gegevens te bevorderen.

## Organisatorische maatregelen met betrekking tot preventie van datalekken
- [ ] Aan vrijwilligers is nadrukkelijk te kennen gegeven dat het afdrukken van overzichten een hoog risico van datalekken met zich meebrengt.
- [ ] Een vrijwilliger zal geen overzichten, noch van gastgezinnen noch van andere entiteiten, uit de productiedatabase tonen aan enig gastgezin uit respect voor de privacy van andere gastgezinnen.

## Organisatorische maatregelen met betrekking tot beveiliging
- [x] Iedere gebruiker is zelf verantwoordelijk voor de veilige omgang met zijn of haar inloggegevens.

## Organisatorische maatregelen met betrekking tot integriteit van gegevens

## Organisatorische maatregelen met betrekking tot het recht op informatie en het recht op correctie
- [ ] Gastgezinnen kunnen bij Nutwente inzage vragen in de informatie die over hen is opgeslagen.
- [x] Een buddy is bevoegd om aan zijn of haar gastgezin inzage te geven in de actuele inhoud van het Aanmeldformulier en het Intakeformulier, zodat het gastgezin kan zien wat er over hen is opgeslagen.
- [ ] Een buddy mag de persoonlijke meningen vanuit Nutwente, die in de opmerkingen en notities zijn verwerkt, niet tonen aan een gastgezin om de privacy van de eigenaar(s) van deze meningen te respecteren.