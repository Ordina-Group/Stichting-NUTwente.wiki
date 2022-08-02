# Hoe rol je de Azure database terug
## Hoelang duurt dit
Het herstellen van een database via de “restore” functie van Azure kan tot 12 uur duren
## Stappenplan aanmaken database van een specifieke datum en tijds
### Setup
1.	Ga naar https://portal.azure.com/#settings/directory
2.	Selecteer de Ordina N.V. Directory
3.	Als deze optie er niet tussenstaat neem contact op met [bas.plijnaer@ordina.nl](mailto:bas.plijnaer@ordina.nl)
4.	Linksboven in Azure naast de tekst Microsoft Azure klik op de 3 horizontale streepjes
5.	Klik binnen het verschenen menu op All Services
6.	Binnen de categorie “Databases” click op Azure SQL
7.	Ga naar server “nutwenteoekraienedev)” (Als je de live database wil terugrollen selecteer “nutwente-server”)

## Aanmaken van een database die minder dan 1 week in het verleden valt
1.	Ga naar “Back-ups” onder de categorie “Data management”
2.	Selecteer “Restore” in de meest rechter column van de optie nutwente-dev (Als je de live database wil terugrollen selecteer “nutwente-server”)
3.	Selecteer voor een terugrol binnen 1 week bij “Select source” de optie “Point-in-time”

a.	Wanneer de terugrol naar een situatie is van langer dan een week terug selecteer “Long-term backup retention”

i.	Wanneer je dit doet hoed je geen datum op te geven en kan je in plaats daarvan een backup selecteren vanuit de opties

4.	 Selecteer de datum en tijd bij “Restore point (UTC)”
5.	Vernoem nu je database zodat je zelf weet hoe je de nieuwe database noemt

a.	Dit doe je door een herkenbare naam in te vullen bij “Database name”

6.	Selecteer nu links onderaan de pagina “Next : Review + create”
7.	Controleer in dit scherm of alle data klopt

a.	Als alles klopt click op “create”

b.	Als niet alles klopt click op “previous”

i.	Wanneer je alle gegevens hebt aangepast zodat ze wel kloppen click weer op “Next : Review + create” Check of alles klopt en click op “create”

8.	Wacht tot de nieuwe database is deployed, zolang de pagina zegt “Deployment is in progress” is de database nog niet klaar.

 
## Aanmaken van een database die meer dan 1 week in het verleden valt
1.	Ga naar “Back-ups” onder de categorie “Data management”
2.	Selecteer “Restore” in de meest rechter column van de optie “nutwente-server” (de development/ test branch heeft geen wekelijkse backup)
3.	Selecteer voor een terugrol binnen 1 week bij “Select source” de optie “Long-term backup retention”
4.	Selecteer een backup selecteren vanuit de opties Vernoem nu je database zodat je zelf weet hoe je de nieuwe database noemt
a.	Dit doe je door een herkenbare naam in te vullen bij “Database name”
5.	Selecteer nu links onderaan de pagina “Next : Review + create”
6.	Controleer in dit scherm of alle data klopt

a.	Als alles klopt click op “create”

b.	Als niet alles klopt click op “previous”

i.	Wanneer je alle gegevens hebt aangepast zodat ze wel kloppen click weer op “Next : Review + create” Check of alles klopt en click op “create”

7.	Wacht tot de nieuwe database is deployed, zolang de pagina zegt “Deployment is in progress” is de database nog niet klaar.

## Hoe overschrijf je de huidige database in dev
Nadat het deployen voltooid is
1.	Click op “Go to resource”
2.	Click onder de catogorie “Settings” op “Connection strings”
3.	Hier vindt je de connection strings die verwijzen naar je database
4.	Wees zeker dat je de ADO.Net verzie hebt
5.	Kopieer het gedeelte genaamd ”Initial Catalog”
a.	Dit ziet er zo uit: “Initial Catalog=nutwente-dev_NoBratworst;”
6.	Start nu Microsoft Visual Studio op en laad het project “Stuchting-NUTwente”
7.	Binnen “Solution Explorer” Dubbelklik “Solution ‘Ordina.StichtingNuTwente’
8.	Open ‘Ordina.StichtingNuTwente.WebApp’
9.	Scroll naar beneden en selecteer “appsettings.json”
10.	In appsettings.Json navigeer naar “Connectionstrings”
11.	Pas hierin de variabele "NuTwente" aan

a.	Binnen deze variabele verander je het stukje ”Initial Catalog” naar de ”Initial Catalog” die je hebt gekopierd in stap 5

12.	Wanneer je nu de applicatie build gebruik je de nieuwe dev database
 
## Hoe overschrijf je de huidige database in live
Nadat het deployen voltooid is
1.	Click op “Go to resource”
2.	Click onder de catogorie “Settings” op “Connection strings”
3.	Hier vindt je de connection strings die verwijzen naar je database
4.	Kopieer het gedeelte genaamd ”Initial Catalog”
a.	Dit ziet er zo uit: “Initial Catalog=nutwente-dev_NoBratworst;”
5.	Ga naar https://github.com/OrdinaNederland/Stichting-NUTwente/settings
6.	Dan naar secrets -> actions
7.	Click op “manage environment” in de column “AZURE_SQL_CONNECTION_STRING”
8.	Click “update” binnen de column “AZURE_SQL_CONNECTION_STRING”
9.	Vul hier de nieuwe link in die verkregen is bij stap 4

a.	Format van deze link is 

i.	“Server=tcp:nutwente-server.database.windows.net,1433;Initial Catalog=[Naam van Database];Authentication=Active Directory Default”
