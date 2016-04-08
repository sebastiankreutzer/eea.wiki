# Installation
Voraussetzung für die Verwendung von EEA ist eine aktuelle Version des Java JDKs (min. Version 7).

## Aufsetzen eines neuen libGDX-Projekts
Das EEA-Framework baut auf libGDX auf. Um mit EEA arbeiten zu können, muss deshalb zuerst ein neues libGDX-Projekt aufgestzt werden. Von uns wird die Verwendung von Eclipse empfohlen, allerdings können auch andere IDEs genutzt werden. Eine Anleitung dazu findet sich unter [https://libgdx.badlogicgames.com/documentation.html](https://libgdx.badlogicgames.com/documentation.html).  
Beim Aufsetzen der Entwicklungsumgebung kann die Installation des Android SDK weggelassen werden, da sich EEA auf Desktopanwendungen beschränkt.

## Importieren eines bestehenden Projekts
Wenn bereits ein vollständig kofiguriertes libGDX-Projekt vorliegt, kann dieses direkt mit Eclipse importiert werden.
Damit die Projektdateien korrekt geladen werden können, wird dazu lediglich das Gradle-Plugin benötigt. Ein aktueller Link zur entsprechenden Update site findet sich ebenfalls in der [libGDX Dokumentation](https://github.com/libgdx/libgdx/wiki/Setting-up-your-Development-Environment-%28Eclipse%2C-Intellij-IDEA%2C-NetBeans%29).

Anschließend wird das Projekt mit folgenden Schirtten importiert:
* "File" -> "Import" -> "General" -> "Existing Projects"
* Auswahl von "Select Archive File" und Projektarchiv angeben
* Projekte anwählen und mit "Finish" bestätigen

## Einbinden der EEA-Jar (Eclipse)
Wenn ein neues libGDX-Projekt aufgesetzt und in Eclipse importiert wurde, kann nun die EEA-Bibliothek hinzugefügt werden. Dazu muss die aktuelle Jar [hier](TODO) heruntergeladen werden.
Diese kann dann mit folgenden Schritten eingebunden werden:
* Rechtsklick auf das "-core"-Projekt im Package Explorer
* Auswahl "Build Path" -> "Configure Build Path" 
* "Add External JARs" im Reiter "Libraries" klicken und die EEA-Jar auswählen
* Zum Schluss im Reiter "Order and Export" das Häkchen für die Jar setzen

Optional können zusätzlich noch Javadocs hinzugefügt werden. Diese können [hier (noch nicht vorhanden)](TODO) heruntergeladen und dann im gleichen Menü gesetzt werden.

## Ausführung
Die Main-Methode zum Ausführen des Projekts befindet sich im "-desktop"-Projekt (standardmäßig unter dem Namen "DesktopLauncher").
Mit Rechtsklick -> "Run As" -> "Java Application" wird das Programm gestartet.

## Troubleshooting
Treten bei der Ausführung Fehler auf, weil Assets nicht geladen werden können, liegt das vermutlich daran, dass das Asset-Verzeichnis nicht korrekt verlinkt ist. Dies kann einfach behoben werden indem ein symbolischer Link von "*-desktop/assets" auf "*-core/assets" erstellt wird.

