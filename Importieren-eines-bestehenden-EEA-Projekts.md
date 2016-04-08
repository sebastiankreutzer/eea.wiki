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

Nun, da Gradle installiert ist, kann das bestehende Projekt, welches als .zip-Archiv vorliegen sollte in Eclipse importiert werden.