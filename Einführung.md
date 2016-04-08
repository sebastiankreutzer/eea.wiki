# Das modifizierte libGDX-Framework
## eea2 **e**ntity **e**vent **a**ction **2**

LibGdx ist ein sehr umfangreiches und mächtiges 3D-Rendering Framework. Es unterstützt neben unterschiedlichen Betriebssystemen auch mehrere Platformen. Mittels OpenGL für Windows und Linux sowie WebGL für Android oder Browser und diversen Libraries bspw. zum Abspielen von Sounds, laden von Assets und Netzwerkhandlings, ist LibGDX ein Rundumpaket zum Erstellen von umfangreichen Spielen. Das insbesonders für das an der TU Darmstadt angebotene Praktikum in der Veranstaltung (GDI 1 ToDo anpassen an neue GO) erstellte Framework eea2 kapselt libgdx in dem Sinn, dass Stundenten im ersten Semester mit wenigen Programmiervorerfahrungen möglichst intuitiv und produktiv Spiele programmieren und testen können.

## Warum EEA2
EEA ist in der Version 2. Die Vorgängerversion wurde von Alexander Jandousek und Timo Bähr geschrieben.
Die Konzepte aus EEA wurden übernommen. Anders als EEA setzt EEA2 nicht mehr auf Slick, sondern auf libgdx.

## Überblick über das Framework

![](https://github.com/sebastiankreutzer/eea/blob/master/cd.png?raw=true)

![](https://github.com/sebastiankreutzer/eea/blob/master/actions.png?raw=true)

### Entity
Eine Entity ist im Grunde erstmal nur eine langweilige Einheit. Sie wird als solche noch nicht gemalt und hat auch noch keine Logik.
Allerdings ist die Entity bereits positionier- und skallierbar.

### Components

Components erweitern Entities um ihre gewünschten Funktionen. Sie können in jedem update() Zyklus ausgewertet werden um beispielsweise eine Entity zu bewegen. Eine Entity kann beliebig viele Components besitzen.

#### Besondere Components

Diese Components erfüllen einen besonderen Zweck, eine Entity kann immer nur eine Component dieser Art besitzen:

**EEARenderComponents** für die Darstellung von Grafiken oder Texten

**EEACollisionTriggerComponents** zur Detektion von Kollisionen

### Event
**Events lösen Actions aus**. Events sind spezielle Components und beispielsweise Tastatureingaben oder Mausbewegungen. Eine kleine Ausnahme ist das Loop-event, welches immer wieder auslöst. Ein Event kann aber auch bei Kollision von zwei Entities auslösen. Ein Event beinhaltet allerdings keine Logik, welche die Behandlung dieser Events beschreibt. Sogenannte Event-Handler werden in EEA2 mit Actions umgesetzt. Events können auch kombiniert und negiert werden. Ein AND-Event löst nur dann aus, wenn zwei ihm gegebenen Events zeitgleich auslösen. Analog verhalten sich OR und NOT Events. 

### Action
Eine Action kann an ein Event hinzugefügt werden. Die Action beschreibt, was passieren soll, wenn ein Event ausgelöst wird. So sorgt eine MoveAction dafür, dass eine Entity verschoben wird. 


