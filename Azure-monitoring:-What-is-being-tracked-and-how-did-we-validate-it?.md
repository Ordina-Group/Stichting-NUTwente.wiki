# Overview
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