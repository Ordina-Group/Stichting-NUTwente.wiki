in dit document staat de manier van werken beschreven

# Scrum

Dit project hanteert een scrum setup waarbij gebruik gemaakt wordt van 1 week sprints met elke dag een daily stand-up van een half uur. Deze standup zal dagelijks bijgewoond worden door de project lead en zal om de week op maandag bijgewoond worden door een contact persoon vanuit NuTwente.

De dagelijkse stand-ups worden gebruikt om de bezigheden van gisteren te bespreken en om aan te geven waar we ons vandaag mee bezig gaan houden. Ook word er tijd genomen om bepaalde issues verder uit te werken indien deze nog niet duidelijk zijn voor de developer of tester.

wanneer de contactpersoon van NuTwente aanwezig is wordt de stand-up gebruikt om nieuwe issues aan de backlog toe te voegen, om priorities toe te kennen aan de issues en om een refinement te doen over de issues die deze week opgepakt worden.

# Van issue naar main

## Aanmaken van een issue

Wanneer een probleem of een wens aankomt bij het team zal hier een issue voor aangemaakt worden in de backlog. Dit issue moet de komende punten bevatten:
- Wat is het probleem?
- Wat is de oplossing?
- Wat zijn alternatieve oplossingen? (indien mogelijk)
- Wat is de DoD? (Definition of Done)

De definition of done zal opgesplitst worden in simpele testbare acties, dit om het voor de developers overzichtelijk te maken en het makkelijker te maken voor de tester om concrete tests uit te voeren.

## Refinement 

Tijdens de refinement zal een prioritijd aan het issue gekoppeld worden en zal gecontroleerd worden of het issue duidelijk is. Waarbij des te lager de prioriteit, des te meer haast zit er achter.

## in progress

Wanneer een issue opgepakt word voor development word deze naar 'in progress' verplaatst binnen het project board. de developer zal zichzelf aan het issue koppelen om duidelijk te maken wie er mee bezig is.

## peer review

Wanneer een issue afgewerkt is zal een pull request aangevraagd worden voor de branch en zal het issue verplaatst worden naar de 'awaiting peer review' column. Hier zal een andere developer dan weer een review over geven en dan of goedkeuren voor de testomgeving of afkeuren zodat potentiele aanpassingen gemaakt kunnen worden door de originele developer.

## Test omgeving

Voordat een issue door kan gaan naar de life omgeving komt deze eerst terecht in de development test omgeving. Issue's moeten duidelijke testbare eigenschappen (devinition of done) hebben voordat het naar de test omgeving mag. deze omgeving dient als een testomgeving voor de testers binnen het project en dient als laatste controle. de testers zullen aan de hand van de definition of done kijken of de applicatie werkt en of het geen dingen doet die het niet zou moeten doen. wanneer deze test goed doorstaan is zal het issue naar de main omgeving gezet worden, anders zal het terug gaan naar in progress met de informatie uit het tester review