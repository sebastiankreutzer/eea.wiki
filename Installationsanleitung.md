# Installation
Voraussetzung für die Verwendung von EEA ist eine aktuelle Version des Java JDKs (min. Version 7).

## Aufsetzen von libGDX
Das EEA-Framework baut auf libGDX auf. Um mit EEA arbeiten zu können, muss deshalb zuerst ein neues libGDX-Projekt aufgestzt werden. Von uns wird die Verwendung von Eclipse empfohlen, allerdings können auch andere IDEs genutzt werden. Eine Anleitung dazu findet sich unter [https://libgdx.badlogicgames.com/documentation.html](https://libgdx.badlogicgames.com/documentation.html).
Beim Aufsetzen der Entwicklungsumgebung kann die Installation des Android SDK weggelassen werden, da sich EEA auf Desktopanwendungen beschränkt.

## Einbinden der EEA-Jar (Eclipse)
Wenn ein neues libGDX-Projekt aufgesetzt und in Eclipse importiert wurde, kann nun die EEA-Bibliothek hinzugefügt werden. Dazu muss die aktuelle Jar [hier](TODO) heruntergeladen werden.
Diese kann dann mit folgenden Schritten eingebunden werden:
* Rechtsklick auf das "-core"-Projekt im Package Explorer
* Auswahl "Build Path" -> "Configure Build Path" 
* "Add External JARs" im Reiter "Libraries" klicken und die EEA-Jar auswählen
* Zum Schluss im Reiter "Order and Export" das Häkchen für das aktuelle Projekt setzen

Optional können zusätzlich noch Javadocs hinzugefügt werden. Diese können [hier](TODO) heruntergeladen und dann im gleichen Menü gesetzt werden.