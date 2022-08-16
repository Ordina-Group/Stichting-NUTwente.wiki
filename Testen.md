# Aanpak
(TODO: @CasperHooft, wil jij met hyperlinks en toevoegingen aan de onderstaande tekst regelen dat iemand die "erin wil duiken" op de juiste plekken terechtkomt?)

Op dit moment wordt er systematisch getest op de volgende 3 manieren:
1. Automatisch testen op HTML-niveau met behulp van [RobotFramework](https://robotframework.org/#getting-started) met als library [Selenium](https://www.selenium.dev/).

   In elk scenario wikkelt Selenium een aantal transacties af om vast te stellen of het systeem zich gedraagt zoals verwacht. Selenium rapporteert elke afwikkeling, goed zowel als fout, door een complete log van elk scenario beschikbaar te stellen.
2. Handmatig testen t.b.v. requirements

   Een Excel-sheet bevat alle situaties die manueel getest moeten worden op een manier dat het spreadsheet tevens als testlogboek te gebruiken is. Elke test is gelinkt aan de requirement die het test, zodat we bij fouten gemakkelijk kunnen opzoeken naar welke requirement we moeten kijken. Voor meer informatie over testing in de SDLC zie [SDLC](https://github.com/OrdinaNederland/Stichting-NUTwente/wiki/Software-Development-Life-Cycle)
3. Azure monitoring

   Als er systemen uitvallen, teveel gebruikers op het systeem komen, doorlooptijden traag worden, enzovoorts kunnen de [metingen](Azure) van het Azure platform helpen om te kijken wat er aan de hand is.

# Wensen
1. Een lijst bijhouden van risico's, om te kunnen bespreken wat dat risico betekent voor Nutwente en wat een test bijdraagt aan het beheersen van dat risico. 
2. Testen op API-niveau (bijv. JMeter of Gatling) om minder onderhoud aan tests te hebben als er aan de voorkant dingetjes veranderen.
3. Testen op database niveau om te kunnen testen op database niveau
4. Testen op UI niveau (met bijv. Teststar) om de gebruikers ervaring en gebruik van de applicatie beter te kunnen garanderen
5. Fouten in de configuratie kunnen ervoor zorgen dat tests in Development slagen, maar dat het systeem toch niet goed werkt in productie.

# Test accounts
## Test accounts voor dev en live environment

casper.hooft@ordina.nl 	->	Hooft, Casper	->	group-superadmin

NuTwente1@gmail.com	->	TestAccount1 	->	group-vrijwilliger

NuTwente2@gmail.com	->	TestAccount2 	->	group-superadmin

NuTwente3@gmail.com	->	TestAccount3 	->	group-secretariaat

NuTwente4@gmail.com	->	TestAccount4 	->	group-coordinator

## Huidige Sendgrid mail secret naming Live environment

b  	->	Vrijwilliger/Coordinator

o	->	Vrijwilliger/Secretaritaat

r	->	Vrijwilliger

t	->	Geen rol

## Huidige Sendgrid mail secret naming development environment

b  	->	NuTwente4@gmail.com 	->	TestAccount4 	->Coordinator

o	->	NuTwente3@gmail.com 	->	TestAccount3 	->Secretaritaat

r	->	NuTwente1@gmail.com 	->	TestAccount1 	->Vrijwilliger

t	->	NuTwente2@gmail.com 	->	TestAccount2 	->group-superadmin