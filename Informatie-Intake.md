De status van een gastgezin heeft betekenis. Door het initiële gebruik van de status zijn nieuwe inzichten ontstaan over de betekenis van het statusveld.

| Status | Betekenis voor gebruikers |
| ------------- | ------------- |
| Aangemeld  | Het gastgezin heeft zich aangemeld.  |
| Bezocht  | Een intake heeft plaatsgevonden  |
| Geplaatst  | Er is een actieve plaatsing of een reservering.  |
| On hold  | Er mag niet geplaatst worden, maar bewaken wanneer de on-hold stopt.  |
| Verwijderd  | Deze status is niet zichtbaar voor gebruikers. Er wordt niet geplaatst. Het gastgezin komt ALLEEN voor in het "herstelscherm", een beheerscherm voor verwijderde gastgezinnen, waarin een coördinator het gastgezin (incl. bijbehorende formulieren en plaatsingen) kan herstellen.  |

De status is een attribuut van de entiteit gastgezin en wordt automatisch berekend (dus niet editbaar). De status heeft de volgende eigenschappen:

| Status  | Betekenis voor het systeem |
| ------------- | ------------- |
| Aangemeld  | Er is een aanmeldformulier ingevuld, dat gekoppeld is aan het gastgezin. (Er kunnen meerdere aanmeldingen zijn per gastgezin, te herkennen aan hetzelfde adres.) |
| Bezocht  | Het gastgezin heeft een intakeformulier ingevuld en het is compleet. Het intakeformulier is gekoppeld aan het gastgezin.  De intaker is vermeld op het intakeformulier. In de intakeplanning is het veld intaker "bevroren"[^1] en de buddy krijgt de intaker als initiële waarde. Alleen een coördinator kan de buddy wijzigen. Het systeem vult de status Bezocht automatisch in op het moment dat het intakeformulier compleet is en gekoppeld aan het gastgezin. |
| Geplaatst  | Er is een actieve plaatsing of een actieve reservering.  |
| On hold  | Alleen een coördinator en de buddy kunnen een gastgezin on hold zetten. Als gevolg registreert het systeem geen nieuwe plaatsingen. Alleen een coördinator en de buddy kunnen de toestand van On hold veranderen.  |
| Verwijderd  | Het systeem registreert geen veranderingen meer in het gastgezin en in de gekoppelde formulieren, tenzij voor administratieve correctie. Het gastgezin komt ALLEEN voor in het herstelscherm. In dat speciale scherm kan een coördinator een verwijderd gastgezin terugzetten. In dit scherm kan hij ook andere administratieve correcties doorvoeren in het gastgezin, in het aanmeldformulier en het intakeformulier, zoals het veranderen van de intaker nadat de intake heeft plaatsgevonden.  |

Een intakeformulier is compleet als:
1. er in het gastgezin een persoon is met een naam en tenminste een telefoonnummer of e-mail adres; en
2. er een adres is waar plaatsingen kunnen plaatsvinden; en
3. de intaker is ingevuld; en
4. de datum van het bezoek in het verleden ligt; en
5. de disclaimer is aangevinkt.