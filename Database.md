Binnen dit project wordt gebruik gemaakt van een Azure sql database, deze wordt code first ontwikkeld
om een aanpassing te maken moeten de volgende stappen doorlopen worden:

# 1. Connectie met de Database

Om het project lokaal te kunnen runnen moet je ip op de whitelist staan van de development Azure SQL server. Dit doe je door in Azure de development SQL server op te zoeken (de server, niet de database zelf). Vervolgens druk je in de linker kolom op "Networking" en daarna op "Add your client IPv4 address ([ip address])".

Om deze connectie te krijgen heb je hetvolgende nodig:
* Database connection string
* account login gegevens

beide zijn te vinden in de appsettings.Development.json file

# 2. Mutaties maken aan de database 

nadat er via visual studio een connectie is gemaakt met de database kunnen mutaties uitgevoerd worden, om een database aan te passen zijn de volgende stappen nodig:
* Aanpassingen aan de models in het models project
* Het openen van de 'Package Manager Console'
* Zorg dat bij de Package manager Console het default project ingesteld staat op Ordina.StichtingNuTwente.Data

nadat deze stappen zijn uitgevoerd hoeft alleen maar het commando: Add-Migration (migrationName) uitgevoerd te worden om de aanpassingen door te voeren