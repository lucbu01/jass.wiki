# Eclipse IDE (Backend)
* [JDK installieren](https://adoptopenjdk.net/) (mindestens Version 11)
* [Eclipse Installer herunterladen](https://www.eclipse.org/downloads/)
* Eclipse Installer ausführen
  * **Eclipse IDE for Java EE Developers** installieren
* Folgende Eclipse Plugins über den Marketplace installieren (Help > Eclipse Marketplace)
  * [MoreUnit](https://marketplace.eclipse.org/content/moreunit)
  * [Spring Tools 4](https://marketplace.eclipse.org/content/spring-tools-4-aka-spring-tool-suite-4)
  * [SonarLint](https://marketplace.eclipse.org/content/sonarlint)
* Lombok in Eclipse integrieren
  * [Lombok herunterladen](https://projectlombok.org/download)
  * [Lombok installieren](https://projectlombok.org/setup/eclipse)
* Damit der Code beim Speichern automatisch formatiert wird, werden folgende Einstellungen im Eclipse empfohlen. Für die Formatierung reichen die Eclipse Standardeinstellungen
  * Window > Preferences
    * Java > Editor > Save Actions
      * Perform the Selected action on save
      * Format source code (Format all lines)
      * Organize imports
      * ![Eclipse Einstellungen](https://user-images.githubusercontent.com/35363738/103891794-c1dd3080-50ea-11eb-9f1c-b03db92a7bda.png)

## Backend in Eclipse importieren
* Eclipse starten
* Import Wizard starten (File > Import...)
* Gradle auswählen & **Next** klicken(Gradle > Existing Gradle Project)
* Wenn der Welcome Screen erscheint, **Next** klicken
* Den Ordner auswählen, wo das Git Repository geklont wurde und dann den Unterordner `backend` verwenden
* **Finish** klicken
* Gradle Projekt wurde importiert

## Backend starten

### Command Line
* CMD/Powershell/Bash öffnen
* Zum Unterordner `backend` vom Git-Repo navigieren
* Den Befehl `./gradlew bootRun` ausführen

### Eclipse
* Shortcut [Ctrl] + [3] anwenden
* Nach **Boot Dashboard** suchen und entsprechende View auswählen
* Den Server local > jass auswählen und ausführen

# Visual Studio Code (Frontend)
* [Visual Studio Code installieren](https://code.visualstudio.com/)
* Folgende VSCode-Extensions über den Marketplace installieren:<br>
**Wichtig:** Dabei sind keine Einstellungen zu verändern, wir benutzen die Standardkonfiguration.
  * [Angular Language Services](https://marketplace.visualstudio.com/items?itemName=Angular.ng-template)
  * [Angular Schematics](https://marketplace.visualstudio.com/items?itemName=cyrilletuzi.angular-schematics)
  * [Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
  * [Git Graph](https://marketplace.visualstudio.com/items?itemName=mhutchie.git-graph)
  * [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)
  * [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
  * [stylelint](https://marketplace.visualstudio.com/items?itemName=stylelint.vscode-stylelint)
* Damit der Code beim Speichern automatisch formatiert wird, werden folgende Einstellungen im settings.json (`frontend/.vscode/settings.json`) empfohlen:
```json
{
    "editor.formatOnSave": true,
    "[typescript]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },
    "[html]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },
    "[scss]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },
}
```


## Frontend in Visual Studio Code importieren
* [NodeJs installieren](https://nodejs.org/en/download/)
* Visual Studio Code starten
* Ordner öffnen
  * File > Open Folder...
  * Den Ordner auswählen, wo das Git Repository geklont wurde und dann den Unterordner `frontend` verwenden
* Terminal öffnen (Terminal > New Terminal)
* Den Befehl `npm install` ausführen

## Frontend starten
* Befehl `npm run start:localhost` im entsprechenden VSCode-Terminal ausführen

# Vor dem pushen
Vor dem pushen kann ein Skript ausgeführt werden, um den Codestyle zu überprüfen, den Build und die Tests durchzuführen. Damit wird sichergestellt, dass der Build auf GitHub nicht umfallen sollte.

Skripte (im Repository Folder):
| System | Skript |
| ------ | ------ |
| Windows | `buildAndTest.bat` |
| Unix | `buildAndTest.sh` |