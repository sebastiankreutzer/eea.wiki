## Überblick über das Framework

EEA2 bietet verschiedene vorgefertigte Klassen die es dem Nutzer erlauben schnell und einfach eine lauffähige Applikation zu erstellen und zu füllen. Eine Reihe von abstrakten Klassen, in der Regel durch das Präfix "EEA" gekennzeichnte, können dazu als Vorlage für die eigene, konkrete Implementation genutzt werden.
Die folgenden Abschnitte sollen einen Überblick über die unterschiedlichen Klassentypen und deren Anwendungszweck geben.

### EEAGame
Die ```EEAGame``` Klasse dient als Vorlage für ein mit dem EEA2 Framework erstelltes Spiel. Sie initialisiert die von libGDX bereitgstellte Objekte beziehungsweise die darauf aufbauende EEA2 Klassen, dies sind insbesonder ```GraphicsEEA``` und ```ResourceManager```. Sie bietet einen statischen Zugriff auf die Instanzen dieser Klasse.
Außerdem verwaltet diese Klasse die Instanzen der EEAGameStates. In der Mathode ```initGameStates()```, die automatisch beim Start der Applikation aufgerufen wird, sollen diese initialisiert werden.

### EEAGameStates
Mit EEA2 erzeugte Spiele sind zustandsbasiert, repräsentiert durch ```EEAGameState``` Objekte welche von der ```Screen``` Klasse aus libGDX erbt. Jeder ```EEAGameState``` verwaltet seine eigene Menge von ```Entity``` Objekten in einem ```EntityManager```, diese bestimmen die Logik des jeweiligen Zustands. Mit der ```setScreen(Screen screen)``` der ```EEAGame``` Instanz oder mittels einer ```ChangeStateAction``` kann der Zustand gewechselt werden.

### Entity
Eine Entity ist im Grunde erstmal ein leeres Hüllenobjekt. Sie wird als solche noch nicht gemalt, besitzt aber dennoch eine Position, Größe und Rotation. Erst nach hinzufügen einer ```EEARenderComponent``` wird die Entity gezeichnet.
Sie hat auch noch keine Logik, dies wird durch hinzufügen von ```EEAComponent```, ```EEAEvent``` und ```EEAAction``` erreicht.

### EntityManager
Ein ```EntityManager``` verwaltet alle Entities eines ```EEAGameState``` Objekts, er sorgt für die Rendern und Updaten der Entities und bietet außerdem Methoden zur Kollisionserkennung.

### EEAComponent
Components erweitern Entities um ihre gewünschten Funktionen. Sie können in jedem update() Zyklus ausgewertet werden um beispielsweise eine Entity zu bewegen. Eine Entity kann beliebig viele Components besitzen. Die folgende Grafik bietet eine Übersicht der von EEA2 bereitgestellten Klassen die von EEAComponent erben.

![](https://github.com/sebastiankreutzer/eea/blob/master/documentation/eeaComponents.png?raw=true)

#### Besondere Components
Diese Components erfüllen einen besonderen Zweck, eine Entity kann immer nur eine Component dieser Art besitzen:

**EEARenderComponent**
Die ```EEARenderComponent``` bietet eine Vorlage für Components zur Darstellung einer Entity. Die vorgefertigten Klassen sind:
	*ImageRenderComponent - zum Rendern von Bildern
	*TextRenderComponent - zum Darstellen von Text
	*AnimationRenderComponent - für animierte Bildersequenzen
	*ShapeRenderComponent - zum Zeichnen von geometrischen Figuren

**EEACollisionTriggerComponent**
Eine ```EEACollisionTriggerComponent``` bestimmt das Kollisionsverhalten einer Entity, sind aber nicht für Kollisionserkennung oder Kollisionsbehandlung zuständig (sondern z.B. ein ```CollisionEvent``` und dessen ```EEAAction```). Die vorgefertigten Klassen sind:
	*NoCollisionComponent - keine Kollision, der Standardtyp
	*RectangleCollisionComponent/RectangleTriggerComponent - für rechteckige Entities
	*CircleCollisionComponent/CircleTriggerComponent - für runde Entities
	*BorderCollisionComponent/BorderTriggerComponent - für Entities die eine Begrenzung darstellen sollen
Dabei unterscheiden sich die Trigger und Collision Klassen das erstere nur einseitige Kollisionserkennung, d.h. der Trigger kann eine Kollision mit einem Collider feststellen aber nicht umgekehrt.

### Event
**Events lösen Actions aus**. Events sind spezielle Components und beispielsweise Tastatureingaben oder Mausbewegungen. Eine kleine Ausnahme ist das Loop-event, welches immer wieder auslöst. Ein Event kann aber auch bei Kollision von zwei Entities auslösen. Ein Event beinhaltet allerdings keine Logik, welche die Behandlung dieser Events beschreibt. Sogenannte Event-Handler werden in EEA2 mit Actions umgesetzt. Events können auch kombiniert und negiert werden. Ein AND-Event löst nur dann aus, wenn zwei ihm gegebenen Events zeitgleich auslösen. Analog verhalten sich OR und NOT Events. 

### Action
Eine Action kann an ein Event hinzugefügt werden. Die Action beschreibt, was passieren soll, wenn ein Event ausgelöst wird. So sorgt eine MoveAction dafür, dass eine Entity verschoben wird. Die folgende Grafik bietet eine Übersicht der von EEA2 bereitgestellten Klassen die von EEAAction erben.

![](https://github.com/sebastiankreutzer/eea/blob/master/documentation/actions.png?raw=true)

## Statische Klassen
Die folgenden Klassen werden von EEA2 während der Programmlaufzeit genau ein mal Instanziiert, auf sie kann über statische Methoden zugegriffen werden. Es ist nicht nötig weiter Instanzen zu erzeugen. Soweit möglich sind die Klassen von EEA2 so angelegt, dass die Verwendung der folgenden Klassen nicht nötig ist.

### ResourceManager
Diese Klasse ermöglicht das Laden von sogenannten Assets (Bilder, Audiodateien, etc.) sowie das Öffnen, Lesen und Schreiben von Textdateien. Die Instanz dieser Klasse ist über die statische Methode ```getResourceManager()``` der ```EEAGame``` Klasse zu erreichen.

### GraphicsEEA
Diese Klasse bietet einige Funktionen und Hilfsfunktionen, die mit der graphischen Darstellung zusammenhängen. Dies umfasst beispielsweise ShapeRendering, Koordinatentransformation und FPS-Ausgabe. Die Instanz dieser Klasse ist über die statische Methode ```getGraphics()``` der ```EEAGame``` Klasse zu erreichen.