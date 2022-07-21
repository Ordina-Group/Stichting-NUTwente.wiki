De Nutwente applicatie verstuurt mailnotificaties op momenten waar mensen moeten reageren op een gebeurtenis. De volgende notificaties zijn door Nutwente gevraagd. Er is een email waarin iets preciezer staat naar wie de mails moeten worden verstuurd. Daarin zijn ook de mail-teksten opgenomen.

| Gebeurtenis | Event | Notificatie | aan | cc |
| --- | --- | --- | --- | --- |
| Nieuwe plaatsing | POST "/GastgezinController/PostPlaatsing" (button "Plaats") | Bevestiging van plaatsing | buddy | bestuur |
| Gewijzigde plaatsing | POST "/Gastgezin/UpdatePlaatsingen" (button "Opslaan") | Bevestiging van plaatsing | buddy | bestuur |
| Vertrek | #deletePlaatsingButton680 in page "Gastgezin" | Bevestiging van vertrek | buddy | bestuur |
| Nieuwe reservering | POST "/GastgezinController/PostPlaatsing" (button "Plaats") | Bevestiging van reservering | buddy | |
| Aanmelding door gastgezin | #submitbtn in page "GastgezinAanmelding" | Bevestiging van aanmelding | gastgezin, Coördinator | Secretariaat |
| Intakegesprek | #submitbtn in page "GastgezinIntake" | Bevesting van intake | gastgezin | Coördinator |
| Aanmelding vrijwilliger | #submitbtn in page "VrijwilligerAanmelding" | Bevestiging van aanmelding als vrijwilliger | Coördinator Vrijwilligers | |