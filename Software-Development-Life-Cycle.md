In dit document staat de manier van werken beschreven voor dit project.

# Scrum
Dit project hanteert de scrum methode. Wij doen sprints van 1 week waarbij op werkdagen altijd een daily stand-up plaatsvind van maximaal een half uur. Deze daily stand-up wordt dagelijks bijgewoond door de project lead (Stef Joosten) en zal om de week op maandag bijgewoond worden door een contactpersoon vanuit NuTwente.
De daily stand-ups worden gebruikt voor meerder doeleinden. Als eerste krijgt iedereen in de groep de kans om te bespreken wat ze de vorige werkdag gedaan hebben, waar ze nu mee bezig zijn en wat ze nog gaan doen die dag. Tijdens de stand-up is er ook tijd voor het bespreken van blokkades en het verder uitwerken van issues.
Als er een contactpersoon van NuTwente aanwezig is wordt de stand-up naast de andere doeleinden ook gebruikt om nieuwe issues aan de back log toe te voegen. Bij de nieuwe issues wordt ook de prioriteit samen met de klant toegekend. 

# Van issue naar main

## Aanmaken van een issue
Wanneer een probleem, een wens of een defect aankomt bij het team zal hier een issue voor aangemaakt worden in de back log. Dit issue moet de komende punten bevatten:
- Wat is het probleem?
- Wat is de oplossing?
- Wat zijn alternatieve oplossingen? (indien mogelijk)
- Wat is de DoD? (Definition of Done)

De DoD zal opgesplitst worden in testbare acties (checkboxes), dit doen we om het voor de developers en testers het werk overzichtelijk en concreet te maken.

## Refinement 
Tijdens de refinement zal een prioriteit aan het issue gekoppeld worden en zal gecontroleerd worden of het issue duidelijk is. Waarbij des te lager de prioriteit, des te meer haast zit er achter. Wanneer een issue niet duidelijk wordt bevonden wordt deze besproken tijdens de daaropvolgende stand-up.



## in progress
Wanneer een issue opgepakt word voor development word deze naar 'in progress' verplaatst binnen het project board. De developer(s) koppelen zichzelf aan het issue om duidelijk te maken wie er mee bezig is.

## peer review
Wanneer een issue afgewerkt is zal een pull request aangevraagd worden. De issue verplaatst dan  naar de 'awaiting peer review' column. Het verplaatsen van deze issue is de taak van de developers die aan het issue hebben gewerkt. Wanneer een pull request is aangevraagd zal een andere developer de code nalopen die geschreven is om het issue te voltooien. Het persoon dat de peer revieuw uitvoert kan de pull request goedkeuren of afkeuren. Een pull request wordt altijd afgekeurd als er problemen met de code worden ondervonden. Bij een afkeuring moet er ook duidelijk worden gecommuniceerd wat het probleem is. Bij grotere problemen zal hier een aparte issue voor aangemaakt worden.

## Testomgeving
Voordat een issue door kan gaan naar de live omgeving komt deze eerst terecht in de development test omgeving. Issues moeten duidelijke testbare eigenschappen hebben voordat de issues naar de testomgeving mogen. 

De testomgeving dient laatste controle voordat een issue live gaat. Alle issues worden alijd eerst gecheckt doormiddel van de automatische tests die draaien met behulp van Jenkins op de development omgeving. Deze automatische tests checken of alle rollen in kunnen loggen en op hun home pagina terecht komen.

### Manueel testen
Testers zullen nadat de automatische tests gedaan zijn manueel per issue gaan testen aan de hand van de DoD van het betreffende issue. Hierbij controleren de testers of de applicatie werkt en of het geen dingen doet die het niet zou moeten doen. Alle test cases worden opgesteld in een .xlxs bestand met behulp van Excel en nadat het testen is voltooid wordt dit .xlxs bestand toegevoegd aan het betreffende issue. Hierbij wordt gebruik gemaakt van lantaarnpaal kleur codering.
* Rood   = fail
* Geel   = skip
* Groen  = Succeed

Wanneer deze tests goed doorstaan zijn zullen de issue naar de live omgeving gezet worden. Wanneer de issues niet voldoen aan de tests is het de taak van de testers om een issue aan te maken met het specifieke probleem die de developers dan weer volgens deze manier van werken op zullen pakken.

## Testen in de live omgeving
Wanneer de applicatie in de live omgeving staat wordt deze ook automatisch getest doormiddel van een lichtere versie van de automatische development tests. Alle automatische tests die gegevens aanpassen worden niet gedaan op de live omgeving.


## Gitflow

De Gitflow bestaat uit 2 main branches en meerdere test branches.
De mainbranches zijn:
* Development
* Main

De main branch is de live versie voor de klant.
De Development branch dient als is de productie omgeving en test omgeving.

De workflow:
* Voor nieuwe issues wordt er een branch aangemaakt met als basis de development branch.
* Deze nieuwe branch krijgt een vooraf bepaalde naam *Hierbij worden de standaarden gebruikt uitgelegd bij Branch naming*
* Wanneer een medewerker de branch wil mergen wordt er een pull request aangemaakt van de developer zijn branch naar de Development branch
* Voordat de pull request doorgaat wordt deze gechekt doormiddel van automatische tests, daarna wordt een peer revieuw request geopend naar collega's
* Wanneer de branch van de developer goedgekeurd wordt door zowel de automatische tests als een peer revieuw wordt deze gemerged met development
* Wanneer de developer zijn branch is goedgekeurd door middel van manuele testing gedaan op de development branch zal deze gemerged worden naar main
* De merge request wordt alleen goedgekeurd wanneer de tester acht dat de DoD van het issue verbonden aan de merge is voldaan zonder nieuwe issues te veroorzaken

## Branch Naming

de naming conventies die wij hier hanteren is als volgt

typeOfIssue/IssueExplination/IssueNumber
bijv: Feature/AddingUserDelete/#432

de type issues die wij hanteren zijn:
* Feature ---- een nieuwe functionaliteit wordt toegevoegd
* Fix ---- een oplossing voor iets wat kort geleden naar development is gepushed/een hotfix voor main
* Bug ---- wanneer een bug opgelost wordt
* Update ---- wanneer een bestaande functionaliteit aangepast moet worden om de wensen van de klant te kunnen waarborgen
