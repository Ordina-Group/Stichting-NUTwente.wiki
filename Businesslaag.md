# Businesslaag
Onze businesslaag bestaat uit een aantal services en helpers. In principe hebben we van elke service een interface. 

## Services
**DocumentService**

**GastgezinService**
Verantwoordelijk voor het opslaan en ophalen van de Gastgezinnen uit de database

**MailService**
Verantwoordelijk voor het afhandelen van de mailnotificaties. Wordt meestal niet direct aangeroepen, maar via de MailHelper. 

Belangrijkste is dat je hierbij niet zomaar een afzendadres gebruikt maar een door je mailprovider gecontro-leerde adres. Zo kun je via sendgrid niet zomaar van afzendadres wisselen. Let hierbij ook op de api-key die in de properties opgeslagen staat. 

**PersoonService**
Verantwoordelijk voor het opslaan en ophalen van Personen uit de database. Hierbij gaat het meestal om vrijwilligers en verantwoordelijke personen binnen het systeem. 

**ReactionService**
Verantwoordelijk voor het opslaan en ophalen van reacties uit de database. 

## Helpers
**MailHelper**
De mailhelper wordt vooral gebruikt om de mails zelf samen te stellen voordat deze via de MailService word verstuurd.

Let op: op het moment van schrijven zijn er per mail die verstuurd moet worden al wel functies gemaakt, maar moeten deze nog even met de ontwikkeldatabase getest worden. 
