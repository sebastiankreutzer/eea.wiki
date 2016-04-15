# Installation
Voraussetzung für die Verwendung von EEA ist eine aktuelle Version des Java JDKs (mindestens Version 7).

## Anmerkungen zu libGDX
EEA basiert auf dem libGDX-Framework und verwendet daher auch das Buildsystem [Gradle](http://gradle.org/).
Die Installation wird ausführlich in der libGDX-Dokumentation beschrieben.

## Aufsetzen eines neuen libGDX-Projekts
Um mit EEA arbeiten zu können, muss zuerst ein neues libGDX-Projekt aufgestzt werden. Von uns wird die Verwendung von Eclipse empfohlen, allerdings können auch andere IDEs genutzt werden. Eine Anleitung dazu findet sich unter [https://libgdx.badlogicgames.com/documentation.html](https://libgdx.badlogicgames.com/documentation.html).  
Beim Aufsetzen der Entwicklungsumgebung kann die Installation des Android SDK weggelassen werden, da sich EEA auf Desktopanwendungen beschränkt.  
Informationen zur Projektstruktur findet sich [hier](Importieren eines bestehenden EEA Projekts#struktur-eines-projekts).

## Einbinden der EEA-Jar (Eclipse)
Wenn ein neues libGDX-Projekt aufgesetzt und in Eclipse importiert wurde, kann nun die EEA-Bibliothek hinzugefügt werden. Dazu muss die aktuelle Jar [hier](TODO) heruntergeladen werden.

Diese kann dann mit folgenden Schritten eingebunden werden:
* Rechtsklick auf das _-core_-Projekt im Package Explorer
* Auswahl `Build Path -> Configure Build Path` 
* `Add External JARs` im Reiter `Libraries` klicken und die EEA-Jar auswählen
* Zum Schluss im Reiter `Order and Export` das Häkchen für die Jar setzen

Optional können zusätzlich noch Javadocs hinzugefügt werden. Diese können [hier (noch nicht vorhanden)](TODO) heruntergeladen und dann im gleichen Menü gesetzt werden.

## Ausführung
Die Main-Methode zum Ausführen des Projekts befindet sich im "-desktop"-Projekt (standardmäßig unter dem Namen "DesktopLauncher").
Mit `Rechtsklick -> Run As -> Java Application` wird das Programm gestartet.