# Invarianten voor testen
Dit issue bevat een opsomming van invarianten, ofwel constraints waaraan op ieder moment voldaan moet zijn. Ze zijn bedoeld als input voor het testen. Elke test-actie neemt 1 invariant als basis. Dus voor ieder van deze invarianten ontstaat één issue, waarin de invariant wordt omgezet naar acties die ervoor zorgen dat aan de invariant voldaan blijft. Testen is daar een onderdeel van.

1. Voor elke aanmelding dient er een gastgezin-record te zijn.
   Deze regel dwingt het aanmaken van een gastgezin-record, maar ook het vernietigen van een aanmeldingsformulier af.

2. Voor elke aanmelding waarbij een gastgezin-record bestaat en waarvan het achternaam-veld iets anders is dan "-", dient er een persoon te zijn die als gezinslid van dit gastgezin aanspreekbaar is.
   Dit betekent dat het vernietigen van een gastgezin-record ook de vernietiging van het bijbehorende aanmeldformulier impliceert.

3. Als een gastgezin geen buddy heeft, dient de intaker als buddy.
   Initieel is de intaker ook meteen de buddy, omdat de intaker de initiële band met het gastgezin opbouwt.

4. Als het email adres in het persoonsrecord van een gezinslid van een gastgezin niet is ingevuld, wordt het e-mail adres uit het aanmeldformulier gebruikt.
   Deze regel haalt het emailadres van een gastgezin uit het aanmeldformulier,
   maar alleen de eerste keer of wanneer een gebruiker het emailadres per ongeluk verwijdert.
   De regel respecteert wijzigingen in het emailadres van het gastgezin die door editen tot stand zijn gekomen.

5. Een persoonlijk telefoonnummer halen we alleen uit het aanmeldingsformulier als
    1. er geen persoonlijk telefoonnummer in `personPhoneNumber` zit, omdat dat nummer actueler is; of
    2. dit nummer niet als vaste telefoon geregistreerd staat.

6. Als twee persoonsrecords dezelfde voornaam, achternaam, telefoonnummer en e-mail adres hebben, dan betreft het dezelfde persoon.
   Deze invariant zorgt ervoor dat elke persoon een uniek telefoonnummer heeft,
   zodat we het telefoonnummer als identificerend kenmerk van die persoon kunnen gebruiken.
   Dit heeft nut om doublures in de verzameling van persoonsrecords te detecteren.
   Dat kan zomaar gebeuren omdat sommige gastgezinnen zich meer dan eens aanmelden.
   Het kan ook gebeuren als een persoon per ongeluk een verkeerd telefoonnummer krijgt, waar al iemand anders achter zit.
   Die laatste optie komt misschien niet vaak voor, maar dat zou door toekomstige softwarewijzigingen in de toekomst wel plaats kunnen vinden.
   Dit is bedoeld om het twee keer invullen van een aanmeldformulier c.q. intakeformulier toe te staan, zonder dat er doublures in personen ontstaan.

7. Als twee gastgezinnen eenzelfde persoon als gezinslid hebben, dan betreft dit hetzelfde gastgezin.
   Deze invariant staat niet toe dat een persoon lid is van verschillende gastgezinnen.
   Dit is bedoeld om doublures en foute registraties in de gastgezin-administratie te voorkomen.

8. Personen hebben minimaal een achternaam of een telefoonnummer of een e-mailadres.
   Dit is bedoeld om te voorkomen dat er lege records in de personenadministratie voorkomen.

9. Als het woonadres veld op een aanmeldformulier niet leeg (of "-") is, dan bestaat er een adresrecord voor dit aanmeldformulier waarin het woonadres wordt opgeslagen.
   Dit record is bedoeld om het woonadres op te slaan, zodat het gewijzigd kan worden zonder het aanmeldformulier te wijzigen ten behoeve van de juiste historische registratie van het 
   De postcode in het adresrecord mag niet leeg (of "-") zijn.
   De woonplaats in het adresrecord mag niet leeg (of "-") zijn.

 10. Als het woonadres op het aanmeldingsformulier verschilt van het plaatsingsadres,
   dan dient er zowel een woonadres als een plaatsingsadres aan het gastgezin gekoppeld te zijn.

