# Access
To get access to the Azure Resource group, contact Michiel Hamers.

# Resources
The Azure Resource group contains the following resources:
* MySQL Dev server
* MySQL Production server
* ADB2C Tenant
* ADB2Cdev Tenant 
* App Service (website)
* Azure Function (To add user groups to the login tokens)

# Hoe komen developers en/ of tester bij de users van de development omgeveving
1. Login op de Ordina NV directory
2. Kies bij resources voor Stichting nu-twente (resource group)
3. Selecteer bij de opties nutwenteb2cdev.onmicrosoft.com
4. Klik nu de blauwe text in het scherm wat zegt: "Open B2C Tenant"
5. Klik op users

Als je de rechter van een user wil checken/ aanpassen moet je eerst de gebruiker selecteren en dan op group(s) klikken die je wil toevoegen of verijderen.


# Validatie van de Azure monitoring/logging werkt in de live omgeving

## Failed request
Na onderzoek achter gekomen dat Azure niet de HTTP standaarden aanhoud.
Azure doet: Success check for Azure Function is equivalent to "no exception thrown" and a Failed check is "exception thrown". Raising an exception and not returning a HTTP response will mark the Function execution as "Fail".

Na testen is gevalideerd dat het werkt op 20/07/2022
Bekijk het komende figuur:

![image](https://user-images.githubusercontent.com/107199015/179985952-96311b49-5ed3-4aa7-8a4f-05a5756d7048.png)


## Server response time
Moeilijk te testen. Sinds dit meer een metric is voor ons om een snellere website te maken en we niet de expertise hebben om dit te testen is dit overgeslagen.

## Server requests/ User logging/ Sessions/ Events
Alle requests naar de server tellen hier

We valideren of deze tests werken door in te loggen met 4 verschillende accounts
Het verwachte resultaat is:
Er zijn 4 users te zien zijn in de user logging
1. [NuTwente1@gmail.com]
2. [NuTwente2@gmail.com]
3. [NuTwente3@gmail.com]
4. [NuTwente4@gmail.com]

Minimaal 4 requests komen zijn gelogd op de server om in te loggen

In Sessions zou je kunnen zien dat deze 4 users zijn ingelogd zijn genavigeerd naar de homepage en weer zijn uitgelogd.

Dit zou een hoop events als resultaat hebben voor de events logging (hoeveelheid onbekend).

Na testen is gevalideerd dat het bijhouden van users via monitoring werkt op 20/07/2022
Bekijk het komende figuur:

![image](https://user-images.githubusercontent.com/107199015/179986224-7134e143-9f76-4111-bec1-3bf986a0cb3b.png)

Na testen is gevalideerd dat het bijhouden van sessies via monitoring werkt op 20/07/2022
Bekijk het komende figuur:
![image](https://user-images.githubusercontent.com/107199015/179986777-a7d0ad78-ee60-4026-a850-8eb102401942.png)

Er is ook getest op events op 20/07/2022.
Helaas kan ik niet valideren og 63 events correct is en daarom is het niet duidelijk wat hier gemonitord wordt.
Het is ook vreemd dat 4 dezelfde test cases 63 events als resultaat hebben.
Uit logische redenatie zou het een even getal wezen sinds dezelfde stappen 4x zijn gedaan.
Bekijk het komende figuur voor de uitkomsten van de test:
![image](https://user-images.githubusercontent.com/107199015/179987076-f28c3f43-5dad-4b36-83e4-9374a2993c82.png)


## Checking if the server is available
Nog niet getests sinds we de server zouden moeten platleggen om te valideren of dit werkt.
Daarom is er voor een alternatief gekozen en dit alternatief houd in dat er wordt gewacht tot de server een keer crashed of dat de server voor andere werkzaamheden al platgelegd moet worden. Op deze momenten kunnen we de werkelijke downtime vergelijken met de door Azure gemeten downtime en zo valideren of dit werkt

# Azure monitoring en logging hoe kom ik waar en wat doet elke pagina?

## Hoe kom je bij de monitoring?
1. Eerst ga je naar home in de Ordina NV directory

![image](https://user-images.githubusercontent.com/107199015/179713537-1cccd186-673e-40e3-a3e0-700b30429d02.png)

2. Daarna klik je op het gloeilampje met de text nutwente zoals hier in rood gemarkeerd
![image](https://user-images.githubusercontent.com/107199015/179713645-b8918fa8-517c-40a7-a6ad-e6ab29041ba7.png)

3. Nu kom je bij de monitoring tools je scherm zou er zo uit moeten zien
![image](https://user-images.githubusercontent.com/107199015/179713675-38f3cd4c-93c5-44c8-895f-1d66dc7b6867.png)

## Wat zijn de opties binnen Monitoring?
### Activity Log

![image](https://user-images.githubusercontent.com/107199015/179743279-9861cdef-2a74-4edc-ad0a-8944261b15cb.png)

In dit scherm worden de acties bijgehouden die worden gedaan die aanpassingen doen binnen NuTwente monitoring

### Acces control

![image](https://user-images.githubusercontent.com/107199015/179743772-bec7ce32-11cc-47d5-b7f5-3f736cd3a49e.png)

In dit scherm worden de rechten weergeven van alle rollen/ users binnen de applicatie

### Live metrics

![image](https://user-images.githubusercontent.com/107199015/179744073-3cdc294c-bc98-4638-a806-8d1101cb3fa1.png)

In dit scherm kan je live de applicatie monitoren

### Availability

![image](https://user-images.githubusercontent.com/107199015/179744328-53591f27-f4ad-4681-8109-a331844a8ab1.png)

Deze pagina is exclusief voor availability.
Op dit moment zit hier 1 test in die controleert of de site van NuTwente online is.

### Transaction search

![image](https://user-images.githubusercontent.com/107199015/179744693-0967fc99-70e7-4c27-ac3f-d18bd13804e5.png)

Hier kan je een log vinden van alle transaction (denk aan: get/post/tests voor availability)

### Failures

![image](https://user-images.githubusercontent.com/107199015/179744971-0acb9514-c3b2-4fd4-8244-a96b446a7e25.png)

In dit scherm worden alle failures gelogd

### Performance

![image](https://user-images.githubusercontent.com/107199015/179745230-6ca01406-51f9-4c8b-b7a7-6ff6e58f04c0.png)

In dit scherm wordt de performance van de website bijgehouden

### Metrics

![image](https://user-images.githubusercontent.com/107199015/179745519-06361b48-5e5d-4d90-b495-d573d888a15b.png)


In dit scherm kan je metrics maken van alle eerder genoemde logging data.
Als voorbeeld heb ik hier de som van alle uitgevoerde tests omgezet in een grafiek.

### Users

![image](https://user-images.githubusercontent.com/107199015/179746093-c4b9a62c-a195-4697-a600-7f1abab8cb5d.png)

In dit scherm kan je de activiteit van users bekijken.
Deze kunnen ook worden geplot als bar/line of area chart.

Sessions en events laten meer opgedeeld de activiteiten van users zien. 

Sessions laat pakt niet unieke users maar pakt alle sessies en telt deze bij elkaar op.
Deze kunnen ook worden geplot als bar/line of area chart.

Events pakt alle acties die er gedaan zijn op de website en telt die bij elkaar op.
Deze kunnen ook worden geplot als bar/line of area chart.

# Azure monitoring en logging hoe kom ik waar en wat doet elke pagina?

## Hoe kom je bij de Logging?
1. Eerst ga je naar home in de Ordina NV directory

![image](https://user-images.githubusercontent.com/107199015/179713537-1cccd186-673e-40e3-a3e0-700b30429d02.png)

2. Daarna klik je op Log Analytics workspaces

![example3](https://user-images.githubusercontent.com/107199015/179740037-9276f17c-219d-4173-b34f-666fb13d5285.png)

3. Daarna klik je op NuTwenteAnalytics
![example4](https://user-images.githubusercontent.com/107199015/179740307-e6a66c4b-aa8d-4d9d-a0f9-201cb94c6525.png)

Nu ben je aangekomen bij logging. Er zijn echter meerdere soorten logging binnen Azure.

## Voor logging over aanpassingen gedaan door developers binnen Azure klik op äctivity log
![image](https://user-images.githubusercontent.com/107199015/179740954-c9af3fbf-bae0-4c40-9339-68a9e904a175.png)

## Voor alle logging informatie dat je kan benaderen via queries klick je op logs onder het kopje general
![image](https://user-images.githubusercontent.com/107199015/179741309-e43a4e91-467d-4f29-a144-a30f35aa6621.png)

Vanuit de Nutwente Resource Group kan je ook bij deze pagina's komen, zowel de logging als het monitoren. Het is echter aangeraden als je het voor de eerste keer doet om de routes te volgen in deze wiki pagina.


# Hoe kom je bij de Development environment monitoring? 

Eerst ga je naar home in de Ordina NV directory
![image](https://user-images.githubusercontent.com/107199015/181242022-0b671f0b-224c-4702-974b-25ab46b85bc5.png)

Daarna ga je in het drop down menu aan de linker kant naar Dashboard
![Dashboard](https://user-images.githubusercontent.com/107199015/181242459-3746c165-7c53-4c91-8e22-15502bb486ed.png)

Klik nu op NuTwente-dev

![NuTwente-dev](https://user-images.githubusercontent.com/107199015/181242709-262a74a6-cc3e-470f-b9cb-eb4028055a33.png)

Nu kom je bij de monitoring tools. Voor meer informatie wat elke pagina doet kan je dat bekijken in de uitleg eerder on deze pagina van de wiki.

Binnen deze omgeving houden we dezelfde gegevens bij als bij de live server.

#  Hoe/ wanneer is gevalideerd dat de monitoring van de development omgeving werkt?

## Failed request
Failed requests zijn getest door foutieve acties uit te voeren in de development omgeving

Na testen is gevalideerd dat het werkt op 27/07/2022
Bekijk het komende figuur:

![image](https://user-images.githubusercontent.com/107199015/181251041-847b79f6-5946-42d7-9e06-1be990fa6224.png)

Dit resultaat is behaald door een formulier foutief in te vullen door als alle antwoorden die dit toelieten "Henk" in te voeren.

## Server response time
Overgeslagen voor dezelfde reden als live omgeving. We missen de expertise en dit heeft te weinig invloed op het eind product om het waard te maken iemand hier in op te leiden.

## Server requests/ User logging/ Sessions/ Events
Alle requests naar de server tellen hier

We valideren of deze tests werken door in te loggen met 4 verschillende accounts
Het verwachte resultaat is:
Er zijn 4 users te zien zijn in de user logging
1. [NuTwente1@gmail.com]
2. [NuTwente2@gmail.com]
3. [NuTwente3@gmail.com]
4. [NuTwente4@gmail.com]

Omdat dit getest wordt op 2 verschillende browsers en NuTwente1@gmail.com 2x getest voor elke browser verwachten we 10 succesvolle inlog acties.



Na testen is gevalideerd dat het bijhouden van users via monitoring werkt op 27/07/2022
Bekijk het komende figuur:

![image](https://user-images.githubusercontent.com/107199015/181253241-3c8dfad4-23fe-434a-b4d6-e711be214f65.png)

In Sessions zou je kunnen zien dat deze 4 users 2x zijn ingelogd (NuTwente1@gmail.com 4X).

Na testen is gevalideerd dat het bijhouden van sessies via monitoring werkt op 28/07/2022
Bekijk het komende figuur:

![image](https://user-images.githubusercontent.com/107199015/181469565-d2aedd07-9f3d-4f78-8baf-a67d351dd084.png)

Er is niet getest op events.
Sinds in de live omgeving duidelijk werd dat het bijhouden van events niet werkt gebruiken we dit niet als metric.
Daarom gebruiken we dit ook niet als metric in de development omgeving.

## Checking if the server is available
Nog niet getests sinds we de server zouden moeten platleggen om te valideren of dit werkt.
Echter is er een test gebruikt met de validatie van Microsoft zelf. Daarom kunnen we zelfs zonder validatie redelijk zeker zijn van deze check.