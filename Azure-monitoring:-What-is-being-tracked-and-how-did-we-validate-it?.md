# Overview
## Failed request
Na onderzoek achter gekomen dat Azure niet de HTTP standaarden aanhoud.
Azure doet: Success check for Azure Function is equivalent to "no exception thrown" and a Failed check is "exception thrown". Raising an exception and not returning a HTTP response will mark the Function execution as "Fail".

## Server response time
Moeilijk te testen. Sinds dit meer een metric is voor ons om een snellere website te maken en we niet de expertise hebben om dit te testen is dit overgeslagen.

## Server requests/ User logging/ Sessions/ Events
Alle requests naar de server tellen hier

We valideren of deze tests werken door in te loggen met 4 verschillende accounts
Het verwachte resultaat is:
Er zijn 4 users te zien zijn in de user logging
[NuTwente1@gmail.com](mailto:NuTwente3@gmail.com)
[NuTwente2@gmail.com](mailto:NuTwente3@gmail.com)
[NuTwente3@gmail.com](mailto:NuTwente3@gmail.com)
[NuTwente4@gmail.com](mailto:NuTwente4@gmail.com)

Minimaal 4 requests komen zijn gelogd op de server om in te loggen

In Sessions zou je kunnen zien dat deze 4 users zijn ingelogd zijn genavigeerd naar de homepage en weer zijn uitgelogd.

Dit zou een hoop events als resultaat hebben voor de events logging (hoeveelheid onbekend).

## Checking if the server is available
Kan ik niet testen sinds ik de server zou moeten platleggen om te kijken of het werkt.
Daarom kies ik voor het alternatief dat is dat ik wacht tot de server een keer crashed of dat de server al down moet en dan check of dit is geregistreerd.