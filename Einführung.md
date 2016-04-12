## Überblick über das Framework

EEA2 bietet verschiedene vorgefertigte Klassen die es dem Nutzer erlauben schnell und einfach eine lauffähige Applikation zu erstellen und zu füllen. Eine Reihe von abstrakten Klassen, in der Regel durch das Präfix "EEA" gekennzeichnte, können dazu als Vorlage für die eigene, konkrete Implementation genutzt werden.
Die folgenden Abschnitte sollen einen Überblick über die unterschiedlichen Klassentypen und deren Anwendungszweck geben.

### EEAGame
Die ```EEAGame``` Klasse dient als Vorlage für ein mit dem EEA2 Framework erstelltes Spiel. Sie initialisiert die von libGDX bereitgstellte Objekte beziehungsweise die darauf aufbauende EEA2 Klassen, dies sind insbesonder ```GraphicsEEA``` und ```ResourceManager```. Sie bietet einen statischen Zugriff auf die Instanzen dieser Klasse.

### Entity
Eine Entity ist im Grunde erstmal ein leeres Hüllenobjekt. Sie wird als solche noch nicht gemalt und hat auch noch keine Logik. Dies wird durch hinzufügen von Components, Events und Actions erreicht.
Allerdings ist die Entity bereits positionier- und skallierbar.

### Components
Components erweitern Entities um ihre gewünschten Funktionen. Sie können in jedem update() Zyklus ausgewertet werden um beispielsweise eine Entity zu bewegen. Eine Entity kann beliebig viele Components besitzen. Die folgende Grafik bietet eine Übersicht der von EEA2 bereitgestellten Klassen die von EEAComponent erben.

![](https://github.com/sebastiankreutzer/eea/blob/master/documentation/eeaComponents.png?raw=true)

#### Besondere Components
Diese Components erfüllen einen besonderen Zweck, eine Entity kann immer nur eine Component dieser Art besitzen:

**EEARenderComponents** für die Darstellung von Grafiken oder Texten

**EEACollisionTriggerComponents** zur Detektion von Kollisionen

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