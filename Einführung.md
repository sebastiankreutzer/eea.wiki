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
* ImageRenderComponent - zum Rendern von Bildern
* TextRenderComponent - zum Darstellen von Text
* AnimationRenderComponent - für animierte Bildersequenzen
* ShapeRenderComponent - zum Zeichnen von geometrischen Figuren

**EEACollisionComponent**
Eine ```EEACollisionComponent``` bestimmt das Kollisionsverhalten einer Entity, sind aber nicht für Kollisionserkennung oder Kollisionsbehandlung zuständig (sondern z.B. ein ```CollisionEvent``` und dessen ```EEAAction```). Die vorgefertigten Klassen sind:
* NoCollisionComponent - keine Kollision, der Standardtyp
* RectangleColliderComponent/RectangleTriggerComponent - für rechteckige Entities
* CircleColliderComponent/CircleTriggerComponent - für runde Entities
* BorderColliderComponent/BorderTriggerComponent - für Entities die eine Begrenzung darstellen sollen
Dabei unterscheiden sich die Trigger und Collider Klassen das erstere nur einseitige Kollisionserkennung, d.h. der Trigger kann eine Kollision mit einem Collider feststellen aber nicht umgekehrt.

![](https://github.com/sebastiankreutzer/eea.wiki/blob/master/resources/EEACollisionComponents.png?raw=true)


### EEAEvent
**Events lösen Actions aus**. ```EEAEvents``` sind spezielle ```EEAComponents``` die auf Ereignisse auslösen, beispielsweise Tastatureingaben, Mausbewegungen, nach einem Zeitinterval oder bei detektierung einer Kollision. Eine kleine Ausnahme ist das ```LoopEvent```, welches immer wieder auslöst.
Ein Event selbst beinhaltet allerdings keine Logik, welche die Behandlung dieser Events, das sogennante Event Handling, beschreibt. Dies wird in EEA2 mit ```EEAAction``` die dem Event hinzugefügt werden umgesetzt.
Events können auch kombiniert und negiert werden. Ein AND-Event löst nur dann aus, wenn zwei ihm gegebenen Events zeitgleich auslösen. Analog verhalten sich OR und NOT Events. 

### EEAInputEvent
Diese Klasse bietet Methoden um Infomationen bezüglich der Eingabe abzufragen, etwa die ob eine bestimmte Taste gedrückt ist oder die Maus bewegt wurde.

### EEAAction
Eine ```EEAAction``` kann an ein ```EEAEvent``` hinzugefügt werden. Sie beschreibt dann, was passieren soll, wenn das Event ausgelöst wird. So sorgt eine MoveAction dafür, dass eine Entity verschoben wird.
Besondere Actions sind ```DestroyEntityAction```, welche die Entity zerstört, und ```ChangeStateAction```, welche den Wechsel in einen neuen ```EEAGameState``` ausgelöst. Bei diesen Actions wird die Evaluation der restlichen Events und im zweiten Fall auch der restlichen Entities unterbrochen. Dies sollte bei der Reihenfolge des Hinzufügens, die auch die Reihenfolge der Auswertung bestimmt, beachtet werden.
Die folgende Grafik bietet eine Übersicht der von EEA2 bereitgestellten Klassen die von EEAAction erben.

![](https://github.com/sebastiankreutzer/eea/blob/master/documentation/actions.png?raw=true)

## Statische Klassen
Die folgenden Klassen werden von EEA2 während der Programmlaufzeit genau ein mal Instanziiert, auf sie kann über statische Methoden zugegriffen werden. Es ist nicht nötig weiter Instanzen zu erzeugen. Soweit möglich sind die Klassen von EEA2 so angelegt, dass die Verwendung der folgenden Klassen nicht nötig ist.

### ResourceManager
Diese Klasse ermöglicht das Laden von sogenannten Assets (Bilder, Audiodateien, etc.) sowie das Öffnen, Lesen und Schreiben von Textdateien. Die Instanz dieser Klasse ist über die statische Methode ```getResourceManager()``` der ```EEAGame``` Klasse zu erreichen.

### GraphicsEEA
Diese Klasse bietet einige Funktionen und Hilfsfunktionen, die mit der graphischen Darstellung zusammenhängen. Dies umfasst beispielsweise ShapeRendering, Koordinatentransformation und FPS-Ausgabe. Die Instanz dieser Klasse ist über die statische Methode ```getGraphics()``` der ```EEAGame``` Klasse zu erreichen.