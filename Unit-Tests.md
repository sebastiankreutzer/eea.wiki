# Unit Tests
Es ist sinnvoll, EEA-Projekte mit JUnit zu testen. Dies ist allerdings nur mit dem Headless-Backend möglich, da das Spiel gestartet werden muss, ohne die grafische Oberfläche anzuzeigen.

## Anlegen eines neuen Unterprojekts
Da das Desktop-Projekt bereits ein anderes Backend verwendet, muss ein neues Unterprojekt angelegt werden.
Dies funktioniert wie folgt (%name% muss mit dem entsprechendem Projektnamen ersetzt werden):
* "File" -> "New Java Project"
* "Project name" auf "%name%-test" setzen
* "Use default location" abwählen
* Neuen Ordner "test" unter Hauptprojektordner erstellen und als "Location" setzen
* Mit "Finish" bestätigen

## Konfiguration des Projekts
Wir haben nun ein neues Java-Projekt im Hauptordner erstellt; nun muss dieses noch konfiguriert werden.
Dazu konvertieren wir dieses zunächst zu einem Gradle-Projekt.
* Rechtsklick auf Projekt
* "Configure" -> "Convert to Gradle Project"

Nun müssen wir dem Hauptprojekt mitteilen, dass es ein neues Unterprojekt gibt.
Dazu öffnen wir "settings.gradle" und fügen 'test' hinten an die "include"-Anweisung an.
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

Damit das Unterprojekt auch als solches erkannt wird, müssen wir noch manuell die ".project" des Hauptprojekts anpassen. Dazu fügen wir folgende Zeilen unter den bereits vorhandenen Matchern ein:
```
<matcher>
	<id>org.eclipse.ui.ide.multiFilter</id>
	<arguments>1.0-projectRelativePath-equals-true-false-test</arguments>
</matcher>
```

Anschließend muss das Hauptprojekt mit **F5** refresht werden.

So wie auch die anderen Unterprojekte, braucht unser neues Projekt eine eigene "build.gradle".
Diese legen wir nun mit folgendem Inhalt an:
```
apply plugin: "java"

sourceCompatibility = 1.6
sourceSets.main.java.srcDirs = [ "src/" ]

project.ext.assetsDir = new File("../core/assets");

dist.dependsOn classes

eclipse {
    project {
        name = appName + "-test2"
        linkedResource name: 'assets', type: '2', location: 'PARENT-1-PROJECT_LOC/core/assets'
    }
}

task afterEclipseImport(description: "Post processing after project generation", group: "IDE") {
  doLast {
    def classpath = new XmlParser().parse(file(".classpath"))
    new Node(classpath, "classpathentry", [ kind: 'src', path: 'assets' ]);
    def writer = new FileWriter(file(".classpath"))
    def printer = new XmlNodePrinter(new PrintWriter(writer))
    printer.setPreserveWhitespace(true)
    printer.print(classpath)
  }
}
```

Zu guter letzt muss Gradle aufgerufen werden, um die fehlenden Abhängigkeiten zu laden:
* Rechtsklick auf das Unterprojekt
* "Gradle" -> "Refresh All"
 
## Erstellen von Tests
Neue JUnit-Tests können nun wie gewohnt erstellt und ausgeführt werden.
Als Vorlage für die Testklasse kann folgender Code verwendet werden:
```Java
import static org.junit.Assert.*;

import org.junit.After;
import org.junit.Before;
import org.junit.Test;

import com.badlogic.gdx.Gdx;
import com.badlogic.gdx.backends.headless.HeadlessApplication;
import com.badlogic.gdx.backends.headless.HeadlessApplicationConfiguration;

public class Test {
	
	HeadlessApplication app;
	Game game;
	

	@Before
	public void setUp() throws Exception {
		HeadlessApplicationConfiguration config = new HeadlessApplicationConfiguration();
		config.renderInterval = 1.0f/60.0f;
		game = new Game(); // Use your game class here
		app = new HeadlessApplication(game, config);
	}

	@After
	public void tearDown() throws Exception {
		app.exit();
	}

	@Test
	public void test1() {
		assertTrue(true);
		// Test something here
	}
	
	@Test
	public void test2() {
		assertTrue(true);
		// Test something different here
	}

}
```