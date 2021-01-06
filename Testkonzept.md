Das Testkonzept beinhaltet eine Auflistung manueller Tests, welche meistens nicht durch Unit-Test abgedeckt werden konnten. Auf Performance-Test und e2e-Test wird verzichtet, der Grund dafür wird am Ende der Seite erläutert.

| Test Nummer | Feature  | erwartetes Ergebnis | aktuelles Ergebnis |
| ------------- | ------------- | ------------- | ------------- | 
| 1.1 | Menu | Der Benutzer ruft die Website auf, gibt sich einen Namen und klickt auf einen der Button. Dabei erhält er eine UserId im Lokalen Speicher. Die Website wird geschlossen und erneut angezeigt. Der Benutzer wird erkannt und der zuvor eingegebene Namen wird im Namen-Feld angezeigt. | Ok | 
| 1.2 | Menu | Mit dem Klick auf den Button Spiel erstellen, wird ein spiel erstellt und man erhält eine ID, welche man an potenzielle Mitspieler weitergeben kann. | Ok |
| 1.3 | Menu | Nach dem Klick auf den Button Spiel beitreten, kann ich die ID, welche ich von einem "Freund" erhalten habe, eingeben und trete dem Spiel bei. | Ok |
| 1.4 | Menu |  |  |
| 2.1 | Lobby | Vier verschiedene Browser (Ingkognito = 1 Browser) werden aufgestartet. Mit dem ersten wird ein Spiel erstellt und die anderen Drei können über die geteilte ID dem Spiel beitreten und die Namen werden automatisch bei den anderen Angezeigt. |  |
| 2.2 | Lobby | Der Button "Spiel starten" kann erst angeklickt werden, wenn sich Vier Spieler in der Lobby befinden. |  |
| 3 | Karten Mischen und verteilen | Nachdem ein Spiel gestartet wurden, werden jedem der Vier Benutzer Neun unterschiedliche Karten angezeigt, welche im Spiel einmalig vorkommen. |  |
| 4 | Jass-Karten | Unterhalb des Spielfeldes werden die deutschen Jass-Karten angezeigt. |  |
| 5 | Karten spielen | Sobald ich am Zug bin, kann ich mit einem Klick auf eine meiner Karten diese spielen. Sobald ich diese gespielt habe, wird die Karte auf dem Spielfeld angezeigt. |  |
| 6.1 | Schieber | Der erste Spieler spielt eine Karte aus, alle anderen müssen, sofern sie eine haben, eine Karte der gleichen Farbe spielen. Ausnahme: wenn ich diese mit einem Trumpf "stechen" will. |  |
| 6.2 | Schieber | Wenn ich nicht eine Karte derselben Farbe habe, wie sie der Erste ausgespielt hat, kann ich irgendeine Karte spielen. |  |
| 7.1 | Trumpf | Am Anfang der Runde kann einer der Benutzer bestimmen, was Trumpf ist. |  |
| 7.2 | Trumpf | Wenn ich einen Trumpf spiele, alle andern aber nicht, gewinne ich die Runde. |  |$
| 7.3 | Trumpf | Wenn ein Trumpf als Erstes gespielt wird, ich aber ein Trumpf-Under habe, diesen nicht spielen muss. |  |
| 8.1 | Weisen | Habe ich mindestens Drei Karten in Folge kann ich diese Weisen und erhalte extra Punkte für mein Team. |  |
| 8.2 | Weisen | Habe ich ein "Stöck" (Trumpf-König und -Dame) kann ich diese Weisen und erhalte extra Punkte für mein Team. |  |
| 9 | Wiederholung | Am Ende eines Spiels kann das gesamte Spiel als Wiederholung abgespielt und angeschaut werden. |  |

### Verzicht Performance-Test
Da grösstenteils sehr wenig Code ausgeführt wird Verzichten wir darauf. Die meisten unserer Daten werden in der bereits als schnell geltenden In-Memory Datenbank gespeichert und daraufhin über das Internet zum Benutzer weitergegeben. Daher macht es aus unserer Sicht keinen Sinn Performance-Tests zu schreiben, da wir über kein Potenzial Verfügen die In-Memory Datenbank zu überarbeiten oder die Internetverbindung unserer Benutzer zu verbessern.
### Verzicht e2e-Test
Da wir für e2e-Test Vier Benutzer brauchen und daher Vier verschiedene Clients hochfahren müssten, was den Umfang dieses Projektes überschreiten würde, werden wir hier auf e2e-Test verzichten.