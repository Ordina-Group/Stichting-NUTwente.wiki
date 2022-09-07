# Fuctions to convert to UnitTests
## Functies die het vaakst gebruikt zijn binnen de code
* CheckIfUserExists

-> Kan niet makkelijk getest worden via front end testing, ik raad unit tests aan

-> Als we de validatie omgooien naar een cookie systeem kunnen we API testing proberen met bijvoorbeeld Jmeter

* GetUserByAADID

-> Kan niet makkelijk getest worden via front end testing, ik raad unit tests aan

* getUserFromClaimsPrincipal

-> hier wordt de huidig Gegeven Azure-ID vergeleken met de geregistreerde Azure ID

-> Als je bij deze data kan komen met een http request zou je dit kunnen testen met API tests (Jmeter)

-> Als dat niet mogelijk is valt dit niet tot zeer moeilijk te testen vanaf de frontend

* GetPlaatsingTag

-> Kan niet makkelijk getest worden via front end testing, ik raad unit tests aan

* GetGastgezin

-> Dit is dit een kleine backend functie. Ik raad unit tests zeer aan sinds deze op super veel plekken wordt gebruikt

* GetAllGastgezinnen

-> Dit is dit een backend functie. Ik raad unit tests aan

* FillBaseModel

-> Ik snap deze functie niet maar het ziet er niet uit dat ik deze kan benaderen vanaf de front end.

-> wat ik wel zie is dat hier op een rol een besluit wordt gemaakt. Dit kan worden opegenomen worden in een automated test als een test case.

## Functies die het vaakst gebruikt worden door de gebruikers
* BeschikBeschikbareGastgezinnen

-> Er zou een test kunnen komen op API niveau die deze speciafieke functie aanroept dan iets in de database opvraagt/ verandert en dat dit dan gecheckt wordt. Dit is echter wel een complexe test en deze test moet NOOIT op de live omgeving worden uitgevoerd!

* AlleGastgezinnen

-> Dit is dit een backend functie. Ik raad unit tests aan

* AddPlaatsing

-> Dit is dit een backend functie. Ik raad unit tests aan

* UpdatePlaatsing

-> Dit is dit een backend functie. Ik raad unit tests aan

* GetPlaatsingen

-> Dit is dit een backend functie. Ik raad unit tests aan