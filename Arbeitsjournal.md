# Inhaltsverzeichnis
* [12.11.2020](#12-november-2020)
* [19.11.2020](#19-november-2020)
* [26.11.2020](#26-november-2020)
* [03.12.2020](#3-dezember-2020)
* [10.12.2020](#10-dezember-2020)
* [17.12.2020](#17-dezember-2020)
* [Schulfreie Zeit](#Schulfreie-Zeit)
* [07.01.2021](#07-januar-2021)
* [Reflexion](#Reflexion)

## 12. November 2020
* aufsetzten des Repositorys
* erstellen des Projekt-Boardes und befüllen mit den Issues
* automatisches Ausführen eines Buildes, wenn gepusht wird
* automatisches Deployment auf Heroku
* alle 36 Kartendesigns wurden hinzugefügt

## 19. November 2020
* Erweiterung des Projekt-Boardes mit der Spalte "Backlog"
* automatisches Ausführen eines Buildes wenn auf einen Branch gepusht wird
* automatisches Deployment auf unsere Dev-Umgebung auf Heroku wenn ein Pull-Request erstellt wird
* Erstellen der GUI-Mockups

## 26. November 2020
* Erweiterung des Projekt-Boardes mit neuen Issues.
* Das Menu-Design wurde umgesetzt. (Hintergrundfarbe kann sich noch ändern)
* Das generieren der UUID wurde im Backend hinzugefügt.
* Das erhalten und speichern der UUID wurde im Frontend hinzugefügt.
* Erstellung der Datenstruktur

## 3. Dezember 2020
* Websocket implementiert, sodass eine Benutzer-Id zur Wiedererkennung gespeichert wird. [Wurde über das vergangene Wochenende fertiggestellt]
* Das Spielfeld-Design wurde umgesetzt. (Die aktuellen Bilder sind Hartcodiert und dienen nur als Beispiele)
* Das Erstellen eines Spieles und das Beitreten zu einem Spiel sind nun möglich.

## 10. Dezember 2020
* Multiplayer kann erstellt werden.
* Spielfeld wurde weiter modelliert.
* Die Namen der Spieler werden neben dem Spielfeld angezeigt.
* Alle Änderungen wurden zusammen gemerged.
* Library Updates (ESLint statt TSLint)
* Wiki erstellt für [IDEs aufsetzen](https://github.com/lucbu01/jass/wiki/IDEs-aufsetzen)

## 17. Dezember 2020
* Die Benutzer erhalten jetzt beim Betreten des Spieles ihre Karten.
* Eine Mix-Methode wurde so erstellt, dass diese nach jeder Runde die Karten neu mischelt.
* Die ersten Themen für den IPA-Bericht wurden geschrieben.

## Schulfreie Zeit
* Das Testkonzept wurde erstellt und wird am Ende des Projektes ausgeführt.
* Am IPA-Bericht wurde weitergearbeitet.
* Es ist nun möglich, Karten zu spielen.
* Die Regeln wurden ins Spiel integriert.
* Die Möglichkeit, eine Spielvariante (z.B. Trumpf) zu wählen ist nun möglich.
* Die Codeformatierung wird im CI überprüft.
* Am Ende eines Spieles werden alle Karten aller Runden nochmals offengelegt.
* Die Fehlermeldungen wurden integriert und danach nochmals überarbeitet.

## 07. Januar 2021
* Die Möglichkeit, einem öffentlichen Spiel beizutreten, wurde geschaffen.
* Das Spiel wurde nochmals ausgiebig manuell getestet und Fehler sowie Typos behoben.
* Die Wiki-Seite zum IDE aufsetzten wurde nochmals überarbeitet und vervollständigt.
* Der IPA-Bericht wurde nochmals überprüft und finalisiert.
* Die Schnittstellen-Dokumentation wurde erstellt.
* JUnit Tests wurden erstellt, um die Spiel-Logik zu testen.

## Reflexion
Alles in allem gab es keine grösseren Probleme während dem Projekt, aber natürlich gibt es einige Verbesserungsmöglichkeiten. Die erste ist sicherlich das Aussehen des Frontendes, welches hier eher eine kleinere Priorität hatte. Des Weitern war auch die Arbeitseinteilung für ein Schulprojekts eher Suboptimal, da Schlussendlich Luca viel Arbeit im Backend hatte und die Verknüpfungen im Frontend auch direkt implementierte, da dies wesentlich schneller ging, als es Lars nochmals zu erklären. Schlussendlich ist auch die Testabdeckung eher mager ausgefallen, dies da JUnit-Tests nur einen kleinen Teil im Backend testen können. Jedoch hätten die dazu nötigen e2e-Test viel zu viel Zeit in Anspruch genommen für ein Projekt dieser Grösse.