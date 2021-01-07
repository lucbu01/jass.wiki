# Projektidee
Es wird eine Website erstellt, auf welcher Vier Spieler miteinander Jass spielen können. Dabei können diese Spieler einem öffentlichem Spiel beitreten oder einem privatem Spiel, welches nur über einen speziellen Link oder Einladungscode geschehen kann. Daraufhin kann für jedes Match ein Spieler eine Spielweise wählen (Trumpf, Oben oder Unten, Gusti oder Merry, Slalom).

# User Stories
- Als Benutzer möchte ich mir einen Namen geben können.
- Als Benutzer möchte ich einem Spiel erstellen können.
- Als Benutzer möchte ich meine Freunde mit einem Link einladen können.
- Sofern ein Freund auf den Link klickt, kann er sich einen Namen geben und betretet danach das Spiel.
- Sobald vier Spieler zur Verfügung stehen kann das Spiel gestartet werden.
- Zu Beginn des Spieles erhält jeder Spieler 9 Karten.
- Ein Spieler kann danach die Spielweise wählen (Trumpf, Oben oder Unten, Gusti oder Merry, Slalom).
- Danach kann im Gegenuhrzeigersinn eine Karte gespielt werden.
- Der Spielstand wird nach jeder Runde aktualisiert.
- Nachdem alle Spieler 9 Karten gespielt haben, werden diese neu verteilt und der nächste Spieler im Gegenuhrzeigersinn kann die Spielweise bestimmen.
- Sobald ein Team 3'000 Punkte erreicht hat, hat dieses Team gewonnen.
- Am Ende eines Spiel sieht jeder Benutzer nochmal alle Runden und welche Karten dabei gespielt wurden.

# Technologien
- Spring Boot (mit Websocket) als Backend 
- Angular als Frontend
- In-Memory-Datenbank (H2)