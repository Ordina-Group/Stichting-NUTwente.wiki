# Wat doet Github actions op het gebied van testing?
Github actions start tests periodiek op (elke 2 uur).

Github actions test automatisch elke pull request die gedaan wordt richting de development branch.
Als er een onderdeel van de pull request test faalt wordt deze niet geaccepteerd naar de development branch.

# Stap voor stap uitlegt hoe een test aangezet kan worden
Stap 1: Ga naar Github actions (https://github.com/OrdinaNederland/Stichting-NUTwente/actions)
![GithubActions knop](https://user-images.githubusercontent.com/107199015/187918703-ff4ef687-1082-4db3-96e5-8c729d89c50c.png)

Stap 2: Ga naar robot framework tests
![RobotFramework tests knop](https://user-images.githubusercontent.com/107199015/187925448-bc9c3229-8f75-47c7-8239-28373c3b212c.png)

Stap 3: Klik op run workflow
![RobotFramework run tests knop](https://user-images.githubusercontent.com/107199015/187925481-6ffbcc1f-d4ef-4fde-9c7d-55c732b2f30c.png)

Stap 4: Selecteer de branch die je wil testen klik daarna op run workflow.
**Let op** bij het testen van een branch worden ook de tests gebruikt die op deze branch staan.
Dit zorgt ervoor dat als de tests worden aangepast op een branch ook meteen de nieuwste tests gedraaid worden via Github actions
![Use workflow](https://user-images.githubusercontent.com/107199015/187929428-e3b2f26b-f9d2-46f9-958d-2227986f89b6.png)

# Stap voor stap hoe de uitkomsten van de automatische tests ingezien kunnen worden
Stap 1: Ga naar Github actions (https://github.com/OrdinaNederland/Stichting-NUTwente/actions)
![GithubActions knop](https://user-images.githubusercontent.com/107199015/187918716-b1f4a49e-7277-4967-bbb0-5e9b71645ed5.png)

Stap 2: Ga naar robot framework tests
![image](https://user-images.githubusercontent.com/107199015/187933013-65c2d2f1-820f-45be-be4f-43c6cc73e927.png)

Stap 3: Selecteer de test waarvan je de resultaten in wil zien
![Selecteer een robotframework test](https://user-images.githubusercontent.com/107199015/187934351-72fdc6cd-3f04-4e32-b306-61409e0833f1.png)

Stap 4: Scroll naar beneden voor globale resultaten
Hier kun je zien welke tests goed/ fout zijn gegaan.

Als je meer in depth informatie wil over tests ga dan verder naar stap 5.
![Scroll naar beneden voor globale resultaten](https://user-images.githubusercontent.com/107199015/187936174-1e158a7f-0fab-416e-964c-cbbe474942f3.png)


Stap 5: Voor meer in depth informatie klik op results.
Dit download een map genaamd results.
![klik op results](https://user-images.githubusercontent.com/107199015/187937636-a9d608bc-c14b-4a18-aa8c-a7f7146263d8.png)

Stap 6: In de map results staan de files log en report
Deze files bevatten de in depth informatie van de testing
![Log en report](https://user-images.githubusercontent.com/107199015/187938680-4c3399c9-234d-4bd9-bf70-bd7467b02829.png)

Example opened log file
![image](https://user-images.githubusercontent.com/107199015/187938916-f91be0a4-f89f-448a-a40f-80b369602202.png)

Example opened report file
![image](https://user-images.githubusercontent.com/107199015/187939134-769fcfbc-f4d5-418a-a5af-ace2e567b369.png)

