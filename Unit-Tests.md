Fuctions to convert to UnitTests:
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


* GetGastgezin
* GetAllGastgezinnen
* FillBaseModel

------------------------------

* BeschikBeschikbareGastgezinnen
* AlleGastgezinnen
* AddPlaatsing
* UpdatePlaatsing
* GetPlaatsingen