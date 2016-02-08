# Unit Tests
Es ist möglich, EEA-Projekte mit JUnit zu testen. Dies ist allerdings nur mit dem Headless-Backend möglich, da das Spiel gestartet werden muss, ohne die grafische Oberfläche anzuzeigen.

## Anlegen eines neuen Unterprojekts
Da das Desktop-Projekt bereits ein anderes Backend verwendet, muss ein neues Unterprojekt angelegt werden.
Dies funktioniert wie folgt (%name% muss mit dem entsprechendem Projektnamen ersetzt werden):
* "File" -> "New Java Project"
* "Project name" auf "%name%-test" setzen
* "Use default location" abwählen
* Neuen Ordner "test" unter Hauptprojektordner erstellen und als "Location" setzen
* Mit "Finish" bestätigen

## Konfiguration des Unterprojekts
Wir haben nun ein neues Java-Projekt im Hauptordner erstellt; nun muss dieses noch konfiguriert werden.
Dazu müssen wir dieses zunächst zu einem Gradle-Projekt konvertieren.
* Rechtsklick auf Projekt
* "Configure" -> "Convert to Gradle Project"

Nun müssen wir dem Hauptprojekt mitteilen, dass es ein neues Unterprojekt gibt.
Dazu öffnen wir "settings.gradle" und fügen 'test' hinten an.
In "build.gradle" des Hauptprojekts fügen wir anschließend folgenden Code hinzu:
```
project(":test") {
	apply plugin: "java"
	
	dependencies {
		compile project(":core")
		compile "junit:junit:4.12"
        compile "com.badlogicgames.gdx:gdx-backend-headless:$gdxVersion"
        compile "com.badlogicgames.gdx:gdx-platform:$gdxVersion:natives-desktop"
	}
}
```

Wir können nun die "build.gradle" Datei aus dem Desktop-Projekt als Vorlage nehmen.
Dazu wird diese in das neue Projekt kopiert. 
