## Aufsetzen der Entwicklungsumgebung
**Anmerkung:** In der folgenden Anleitung wird davon ausgegangen, dass Eclipse als IDE verwendet wird. Natürlich können auch andere Entwicklungsumgebungen benutzt werde, allerdings können die Schritte zum Aufsetzen dabei variieren.

Das EEA-Framework basiert auf [libGDX](https://libgdx.badlogicgames.com/), welches das Eclipse-Plugin Gradle verwendet.
Gradle kümmert sich darum, dass die von libGDX verwendeten Bibliotheken automatisch heruntergeladen und korrekt importiert werden.

### Installation von Gradle
Das Gradle-Plugin für Eclipse kann von folgender Update-Site installiert werden:
 * Für Eclipse >= 4.4: [http://dist.springsource.com/snapshot/TOOLS/gradle/nightly](http://dist.springsource.com/snapshot/TOOLS/gradle/nightly)
 * Für Eclipse < 4.4: [http://dist.springsource.com/release/TOOLS/gradle](http://dist.springsource.com/release/TOOLS/gradle)

Eine Anleitung für die Installation von Plugins gibt es z.B. [hier](http://agile.csc.ncsu.edu/SEMaterials/tutorials/install_plugin/index_v35.html).

## Importieren des Projekts

### Import des Gradle-Projekts

Nun kann das bestehende Projekt, welches als .zip-Archiv vorliegen sollte, in Eclipse importiert werden.

Dazu sind folgende Schritte auszuführen:
* Entpacken des des .zip-Archivs
* _File_ -> _Import_ -> _Gradle_ -> _Gradle Project_
* Auswahl von des korrekten Ordners und _"Build Model"_ klicken
* Projekte anwählen und mit _"Finish"_ bestätigen

### Struktur eines Projekts

libGDX verwendet eine spezielle Projektstruktur, um verschiedene Teile des Programms voneinander zu trennen.
Da es möglich ist für verschiedene Zielplattformen zu entwickeln, wird für jede Plattform ein eigenes Unterprojekt erstellt.
Folgende Projekte sollten nach dem Import in Eclipse sichtbar sein (wobei "_Projektname_" mit dem tatsächlichen Name zu ersetzen ist).

* **Projektname**: Dies ist das übergeordnete Projekt, dass die anderen Unterprojekte enthält.
* **Projektname-core**: Hier befindet sich der eigentliche Programmcode, der übergreifend auf jeder Plattform genutzt wird.
* **Projektname-desktop**: Das Desktop-Projekt enthält einen "DesktopLauncher", der das Spiel auf dem Computer ausführt.
* **Projektname-test**: Hier befinden sich Tests, die in einer eigenenen Umgebung augführt werden müssen und deshalb ihr eigenes Unterprojekt haben.

### Einbinden der EEA-Jar
Wenn das Projekt erfolgreich in Eclipse importiert wurde, kann nun die EEA-Bibliothek hinzugefügt werden.  
Dazu muss die aktuelle Jar [hier](TODO) heruntergeladen werden.

Diese kann dann mit folgenden Schritten eingebunden werden:
* Rechtsklick auf das "_-core_"-Projekt im Package Explorer
* Auswahl "_Build Path_" -> "_Configure Build Path_" 
* "_Add External JARs_" im Reiter "_Libraries_" klicken und die EEA-Jar auswählen
* Zum Schluss im Reiter "_Order and Export_" das Häkchen für die Jar setzen

Optional können zusätzlich noch Javadocs hinzugefügt werden. Diese können [hier (noch nicht vorhanden)](TODO) heruntergeladen und dann im gleichen Menü gesetzt werden.

## Ausführung
Die Main-Methode zum Ausführen des Projekts befindet sich im "-desktop"-Projekt (standardmäßig unter dem Namen "DesktopLauncher").  
Mit _Rechtsklick_ -> "_Run As_" -> "_Java Application_" wird das Programm gestartet.

## Troubleshooting
Treten bei der Ausführung Fehler auf, weil Assets nicht geladen werden können, liegt das vermutlich daran, dass das Asset-Verzeichnis nicht korrekt verlinkt ist. Dies kann einfach behoben werden indem ein symbolischer Link von "*-desktop/assets" auf "*-core/assets" erstellt wird.
