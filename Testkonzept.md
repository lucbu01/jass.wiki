Das Testkonzept beinhaltet eine Auflistung manueller Tests, welche meistens nicht durch Unit- oder e2e-Test abgedeckt werden konnten. Auf Performance-Test wird verzichtet, der Grund dafür wird am Ende der Seite erläutert.

| Test Nummer | Feature  | erwartetes Ergebnis | aktuelles Ergebnis | Notiz |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| 1 |  |  |  |  |
| 2 |  |  |  |  |
| 3 |  |  |  |  |
| 4 |  |  |  |  |
| 5 |  |  |  |  |
| 6 |  |  |  |  |
| 7 |  |  |  |  |
| 8 |  |  |  |  |
| 9 |  |  |  |  |

### Verzicht Performance-Test
Da grösstenteils sehr wenig Code ausgeführt wird Verzichten wir darauf. Die meisten unserer Daten werden in der bereits als schnell geltenden In-Memory Datenbank gespeichert und daraufhin über das Internet zum Benutzer weitergegeben. Daher macht es aus unserer Sicht keinen Sinn Performance-Tests zu schreiben, da wir über kein Potenzial Verfügen die In-Memory Datenbank zu überarbeiten oder die Internetverbindung unserer Benutzer zu verbessern.