Das Testkonzept beinhaltet eine Auflistung manueller Tests, welche meistens nicht durch Unit-Test abgedeckt werden konnten. Auf Performance-Test und e2e-Test wird verzichtet, der Grund dafür wird am Ende der Seite erläutert.

| Test Nummer | Feature  | erwartetes Ergebnis | aktuelles Ergebnis |
| ------------- | ------------- | ------------- | ------------- | 
| 1 | Menu | Der Benutzer ruft die Website auf, gibt sich einen Namen und klickt auf Spiel erstellen. Dabei erhält er eine UserId im Lokalen Speicher. Die Website wird geschlossen und erneut angezeigt. Der Benutzer wird erkannt und der zuvor eingegebene Namen wird im Namen-Feld angezeigt. |  | 
| 2.1 | Lobby | Vier verschiedene Browser (Ingkognito = 1 Browser) werden aufgestartet. Mit dem ersten wird ein Spiel erstellt und die anderen Drei können über die geteilte ID dem Spiel beitreten und die Namen werden automatisch bei den anderen Angezeigt. |  |
| 2.2 | Lobby | Der Button "Spiel starten" kann erst angeklickt werden, wenn sich Vier Spieler in der Lobby befinden. |  |
| 3 | Game: Karten verteilen / Mischen  | Nachdem ein Spiel gestartet wurden, werden jedem der Vier Benutzer Neun unterschiedliche Karten angezeigt, welche im Spiel einmalig vorkommen. |  |
| 4 | Jass-Karten | Unterhalb des Spielfeldes werden die deutschen Jass-Karten angezeigt. |  |
| 5 |  |  |  |
| 6 |  |  |  |
| 7 |  |  |  |
| 8 |  |  |  |
| 9 |  |  |  |

### Verzicht Performance-Test
Da grösstenteils sehr wenig Code ausgeführt wird Verzichten wir darauf. Die meisten unserer Daten werden in der bereits als schnell geltenden In-Memory Datenbank gespeichert und daraufhin über das Internet zum Benutzer weitergegeben. Daher macht es aus unserer Sicht keinen Sinn Performance-Tests zu schreiben, da wir über kein Potenzial Verfügen die In-Memory Datenbank zu überarbeiten oder die Internetverbindung unserer Benutzer zu verbessern.
### Verzicht e2e-Test
Da wir für e2e-Test Vier Benutzer brauchen und daher Vier verschiedene Clients hochfahren müssten, was den Umfang dieses Projektes überschreiten würde, werden wir hier auf e2e-Test verzichten.