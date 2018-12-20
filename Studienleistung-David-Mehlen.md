# Inhaltsverzeichnis
* Einleitung	
* Analyse des Jumps in Trine	
  * Grundprinzip des Jumps	
  * Mögliche Begrenzung des Jumps	
  * Jump in der Luft	
* Mögliche Jump Implementierungen	
  * Colliders und Trigger	
  * Koordinatenursprungsvergleich	
  * Raycast	
* Validitätsprüfung	
  * Schräge Plattform Problem (Colliders und Trigger)	
  * Höhenproblematik (Koordinatenursprungsvergleich)	
  * Raycast	
* Proof of Concept	
  * In der ersten Variante der Implementierung:	
  * Zweite Variante der Implementierung:	
  * Evaluation	
* Handlungsempfehlung	
* Quellenverzeichnis	

# Einleitung

Zu Beginn des Moduls haben wir uns für ein Spiel entschieden, welches wir analysieren und daraus nachher einen Klon davon entwickeln. Wir entschieden uns für Trine, ein physikbasierendes Puzzle Game mit Jump and Run Elementen. Trine legt das Gameplay sehr stark auf die Physik. In den Aspekten wie der Charakter damit interagiert und dementsprechend manipulieren kann. Da Trine ein physikbasierendes Spiel ist mit nicht horizontal flachen Plattformen ist, ist Betrachtung der fundamentalsten Mechanik in einem Jump and Run Spiel interessant.

Ist die Implementierung eines Jumps in einem Jump and Run so simpel wie man es sich denkt. Desweitern Trine kein 2D typisches Jump and Run Spiel mit nur horizontalen flachen Plattformen. Um diesen Trine-ähnlichen Jump reproduzieren müssen mehrere Bedingungen beachtet werden wie dieser Jump funktioniert.

# Analyse des Jumps in Trine

## Grundprinzip des Jumps

In Trine gibt es unterschiedlichen Arten von Plattform mit denen der Spieler interagieren kann und dementsprechend auch abspringen kann.

![Kräfte die beim Jump wirken](https://user-images.githubusercontent.com/40355365/50267350-48047c80-0427-11e9-9f80-81aba2da0de9.PNG)

	 Abb.(1)  Kräfte die beim Jump wirken 

Durch die unterschiedlichen interaktiven und Funktionalitäten der Plattformen in Welt, müssen diese kristallisiert werden. Um später jeden Fall zu betrachten in welchen Fällen ein Single Jump noch möglich wäre. In Trine gibt es etliche viele Plattformen wie bewegliche, schräge oder stationäre Plattformen, die Welt aufbauen. Bei stationären Plattformen kann der Player auf der geraden sowie geformten laufen und springen. An der simpelsten Ableitung einer Plattform, eine waagerechte Oberfläche kann der Jump stark runtergebrochen, die dieser funktioniert. 

Betrachtet wird erst der normale Jump aus dem Stand wie in der Abb.(1). Der Spieler bewirkt mit dem Jump einen Impuls in die vertikale positive Richtung. Dabei wirkt die Gravitation auf den Spielerfigur erst, wenn diese den Kontakt mit dem Boden verliert. Wäre dies nicht der Fall, so hätte die Spielerfigur eine permanente Beschleunigung, die auf ihn wirkt. Mit der Konsequenz, dass ein Jump nicht mehr ausführbar ist, weil der Impuls in Jump-Richtung zu gering ist im Vergleich zur Kraft, die die Figur nach unten zieht. 

![Reale Physik auf Spielfigur](https://user-images.githubusercontent.com/40355365/50267352-489d1300-0427-11e9-8e00-4a7e59178f50.PNG)

         Abb.(2) Reale Physik auf Spielerfigur

In Abb.(2) wird eine Situation dargestellt, die man in physikbasierten Spielen betrachten muss. Einen Großteil der roten Kontaktfläche der Spielfigur berührt keine Oberfläche. In der realen Physik würde auf der Spielfigur die Gravitationskraft wirken und ein Drehmoment würde dazu verleiten, dass die Spielfigur von der Plattform fehlt. In Trine wird auf die Spielfigur nur die Gravitationskraft angewendet, wenn die gesamte rote Kontaktfläche der Figur mit keiner Plattform kollidiert.


## Mögliche Begrenzung des Jumps

![Sprung auf schräger Oberfläche](https://user-images.githubusercontent.com/40355365/50267359-49ce4000-0427-11e9-8a4d-b18ef16d9357.png)

	 Abb.(3) Sprung auf schräger Oberfläche

In Trine gibt es zu stationären Plattformen noch schräge und bewegliche Plattformen, die Physik auf die Spielfigur wirken. Bei der schrägen Plattform (Bespiel der Wippe: Abb.(3)) ist der Spieler noch in der Lage bei einem sehr steilen Anhang von der Oberfläche abzuspringen. Ab ungefähr bei einer Drehung von 80° ist ein Jump von der Plattform nicht mehr möglich und die Spielfigur gleitet an der Seite der Plattform entlang. Desweitern ist ein Jump von jeder Seite einer Plattform möglich ist. Dies kann anhand der Wippe schnell reproduziert werden.

Mit dem vorherigen Punkt ist ein Jump durch eine Plattform, wie sie in der folgenden Abb.(4) nicht möglich. Eine Translation durch eine Plattform wird dadurch verhindert, dass die Spielfigur kontrolliert ob es mit einem Objekt kollidiert und dementsprechend wird die Bewegung in die gewollte Richtung verhindert.

![Kollision mit Plattform](https://user-images.githubusercontent.com/40355365/50267351-48047c80-0427-11e9-8726-e79e3a232883.PNG)

	 Abb.(4) Kollision mit Plattform

Mithilfe von der Abb.(2) können wir schlussfolgern, dass der Spieler die Fähigkeit wiederbekommt einen neuen Jump auszuführen wenn er mit einer Plattform oder Objekt kollidiert. Aber diese Kollision muss zwischen den Füßen der Spielfigur und der Plattform stattfinden, sonst wird der Jump einem Spieler verwehrt.   

## Jump in der Luft

![Verlauf des Jump Reset nach einem Jump](https://user-images.githubusercontent.com/40355365/50267353-489d1300-0427-11e9-9de5-d6375234aba9.PNG) 

	 Abb.(5) Verlauf des Jump Reset nach einem Jump

In Trine ist ein Jump in der Luft möglich, dies kann nur zur Stande kommen, wenn der Spieler in der Luft befindet, ohne ein Jump benutzt zu haben. Dieses deutet darauf hin, dass während dem Gameplay der Input der Jump mitverfolgt wird und sich merkt ob ein Jump zuvor ausgelöst wurde.

Somit können wir einen Ablauf erstellen wie die Jump Abfrage in Spiel abläuft. Nach jedem Sprung wird geschaut ob die Spielfigur auf einer Plattform ist oder in der Luft. Im ersten Fall wenn der Spieler in der Luft ist, wird der Jump Input verweigert und bei jedem Frame wird abgefragt, ob er auf der einer Plattform ist. Im anderen Fall, wenn er in auf einer Plattform ist, ist der Input für den Jump aktiv und kann wieder ausgelöst werden.

![Sprung nachdem Enterhackenschwung](https://user-images.githubusercontent.com/40355365/50267365-4a66d680-0427-11e9-8196-19c4c74b0c58.png)

	 Abb.(6) Sprung nachdem Enterhackenschwung

In Trine gibt es insgesamt 2 Situation wo ein Jump in der Luft ermöglicht wird. Ein Jump, der ausgeführt wird, wenn man von einer Plattform runterläuft. Ein weiterer Jump kann ausgeführt werden, wenn man als den „Thief“ Charakter sich mit dem Enterhacken schwingt und abspringt. In den beiden Fällen wird beim Auslösen des Jumps die Geschwindigkeit nach unten kurzfristig auf Null gesetzt. Die kurzfristige Nullsetzung ist daher wichtig damit ein Sprung nach oben nicht durch die Geschwindigkeit negiert wird.

# Mögliche Jump Implementierungen

## Colliders und Trigger

![Zusätzlicher Boxtrigger für Kollisioncheck](https://user-images.githubusercontent.com/40355365/50267366-4aff6d00-0427-11e9-876f-dc88d28c0d05.PNG)

	 Abb.(7) Zusätzlicher Boxtrigger für Kollisioncheck

Spieler und Plattformen haben alle einen Collider, somit diese Objekte miteinander interagieren können, wenn diese durch Physik miteinander kollidieren. Einerseits können wir über den Kollisionscheck feststellen ob Spieler mit einer Plattform interagiert. Jedoch zusätzlich dazu setzen wir eine Box auf die Oberfläche von denen man abspringen kann. Mit der Idee, dass beim Betreten der Box der Spieler wieder springen darf. Dabei darf die Box nicht ein Kollider sein, mit welches der Spieler eine physikalische Interaktion hat. Verlässt der Spieler die Box ohne einen Jump vorher ausgeführt zu haben, kann der Spieler immer noch den Sprung auslösen. Die Box gibt den Spieler nur die Möglichkeit wieder das nach einem beliebigen Zeitpunkt ein Jump wiederausgeführt werden kann und bedeutet auf nicht das ein Spieler nicht springen kann, wenn er keine Box berührt.

Schlussendlich wird bei dieser Idee zusätzlich zum üblichen Collider bei den Plattformen noch eine oder mehrere Triggerboxen angelegt, die den Jump für den Spieler resetten.


## Koordinatenursprungvergleich

![Spieler Position mit kollidierender Plattform vergleichen ](https://user-images.githubusercontent.com/40355365/50267360-49ce4000-0427-11e9-8da5-a1e96a8d6604.PNG)

	 Abb.(8) Spieler Position mit kollidierender Plattform vergleichen 

Jedes Objekt in der Szene des Spiels hat sein eigenes Koordinatensystem und zusätzlich dazu noch spezifisch in der Welt positioniert. Die Position in der Welt erfolgt jedoch in Weltkoordinaten. Mit der obigen Abbildung sieht man, dass jedes Objekt ein Koordinatensystem besitzt, an dem jedes Objekt sich orientiert. Dadurch werden die lokale Rotation, Skalierung und Position des Objektes bestimmt. Erst im Weltkoordinatensystem bekommt man erst eine Relation wo ein Objekt im Bezug zu einem anderen Objekt in der Welt positioniert ist. 

Den Bezug zu anderen Objekten in der Welt nutzen wir aus. Betrachten wir das Abb(8) genau, indem wir einfach annehmen, dass die Koordinatenachsen in positiver Richtung zeigen. Das würde bedeuten, dass die Spielfigur mit y1 einen größeren y-Wert hat als die Plattform mit y2. 

Ein Jump des Spielers wird immer resettet, wenn dieser auf eine Plattform landet, in anderen Worten, wenn der y-Wert des Spielers größer ist als die Plattform und der x-Wert Spieler innerhalb x1 und x2 befindet. In dem Fall darf der Spieler wieder springen, sonst nicht.


![Verlauf des Jump Reset beim Positionenvergleich](https://user-images.githubusercontent.com/40355365/50267361-4a66d680-0427-11e9-8625-d3f399d780bb.PNG)

	 Abb.(9) Verlauf des Jump Reset beim Positionenvergleich

## Raycast

Ein Raycast ist ein Vektor, der von einem Ursprungspunkt in einer gegebenen Länge in eine Richtung zeigt und dabei prüft der Raycast ob einen ein Collider trifft. Der Raycast untersucht über seine ganze Länge ob etwas getroffen wurde. Falls as getroffenen Obejkt ein Collider besitzt, wird dieser in einem Raycast hit Array gespeichert. Dies ist sehr vorteilhaft falls man mehrere Objekte kontrollieren will. Aber beim Jump spielt der allererste Collider nur eine Rolle, mit der der Raycast kollidert und die restlichen können komplett ignoriert werden.

Da der Raycast nur von einem Punkt ausgeht und müssen an der Spielfigur mehrere Raycasts angeheftet werden Abb(10). Somit verhindert man, dass das Spiel nicht denkt, dass man nicht mehr auf der Plattform ist. In Trine kann muss der komplette Charakter über die Kante der Plattform gehen bevor dieser runterfällt. Wenn man den Raycast nur an einer Stelle setzen würde und man den Charakter fast über die ganze Kante gehen lässt, kann ein folgende Situation vorkommen. 

![Raycast-Darstellung auf dem Spieler](https://user-images.githubusercontent.com/40355365/50267362-4a66d680-0427-11e9-88ac-35f6e0653103.PNG)

	 Abb.(10) Raycast-Darstellung auf dem Spieler

Wenn die Spielfigur springt und wieder an der Kante der Plattform landet, kann es sein, dass der Raycast an einer Stelle angebracht wird, wo der Raycast die Plattform nicht trifft. Der Spieler wird in dem Fall kein weiterer Sprung ausführen können, weil der Raycast keine Plattform trifft obwohl die Figur wieder auf der Plattform steht.
Deswegen sind mehrere Raycast, die vom Spieler ausgehen, von Nöten. Damit der Spieler immer noch seinen Jump bekommt, wenn dieser auf der Plattform steht. 

# Validitätsprüfung

## Schräge Plattform Problem (Colliders und Trigger)

Beim Collider wird der Check über eine zusätzliche Box kontrolliert. Das Problem taucht bei rotieren Plattformen auf. Abb.(11) Eine 360° drehbare Wippe muss an allen Seiten für den Spieler  als Sprungoberfläche genutzt werden können. Springt der Spieler von einer Plattform auf sehr steile Wippe, sollte der Spieler eigentlich nur unten fallen. Jedoch wenn er auf den Trigger der Wippe springt, kann er einen weiteren Jump ausführen. Dadurch hat man im Spiel eine Situation generiert, in welcher man als Spieler mehrere Jumps hintereinander ausführen kann. Der Spieler würde somit nicht mehr auf den Single Jump begrenzt sein.

![Boxtrigger auf Wippen](https://user-images.githubusercontent.com/40355365/50267358-4935a980-0427-11e9-93d2-67d2837d0030.PNG)

	 Abb.(11) Boxtrigger auf Wippen

Bei stationären Plattformen würde diese Jump Implementierung funktionieren, aber bei rotierenden Plattformen und Plattformen mit mehreren Trigger, ist man nicht mehr vom Single Jump begrenzt.

## Höhenproblematik (Koordinatenursprungsvergleich)

Die Überprüfung durch die Position der Objekte bringt mit sich mehrere Probleme. Einerseits kann man an der Kante der Objekte nicht nachweisen, ob der Player auf der Plattform steht und dabei innerhalb den Punkten x2 und x3 ist.

![](https://user-images.githubusercontent.com/40355365/50267363-4a66d680-0427-11e9-8ae4-4809f23fc9e4.PNG )

Anhand der obigen Bedingung kann der Spieler auf dem Kanten steht, dort einmal senkrecht hochspringen und beim Landen keinen neuen weiteren Jump bekommen. Zusätzlich dazu können Jumps bei zu sehr schrägen Plattformen gar nicht ausgeführt werden. Der Koordinatenursprung des Spielers kann ab einem gewissen Punkt unter dem Koordinatenursprung der Plattform verlagert sein und trotzdem auf der oberen Seite der Plattform stehen. 

![Positionenvergleich mit einer Wippe](https://user-images.githubusercontent.com/40355365/50268325-a121df80-042a-11e9-804f-8ea48804905c.png)

	 Abb.(12) Positionenvergleich mit einer Wippe

Die Positionen vergleichen funktioniert allgemein für wenn man nur einen Jump zu simulieren will, jedoch muss man bei der Anwendung beachten, dass diese Idee nicht für jeden Fall anwendbar ist. Bei schrägen und rotierenden Plattformen ist der Jump nicht anwendbar und sollte dementsprechend vermieden werden.

## Raycast

![Raycast-Darstellung auf dem Spieler](https://user-images.githubusercontent.com/40355365/50267362-4a66d680-0427-11e9-88ac-35f6e0653103.PNG)

	 Abb.(13) Raycast-Darstellung auf dem Spieler

Aus der Ideenfindung können wird annehmen, dass der Raycast in der Lage ist aus jeglicher Position festzustellen, ob ein Kontakt mit der Plattform Oberfläche vorhanden ist.

Zusätzlich dazu gibt es in Unity mehrere Versionen von Raycast Funktionen, mit denen man spezifische Kollisionen mit einem Objekt betrachten kann. Im Vergleich zu den anderen Ideen, wird am Spieler dieses Mal eine Komponente, die die Umgebung kontrolliert, angeheftet. Mit dem Vorteil, dass dieser die Abfrage nur an den Füßen ausführt. Beim Trigger ist es nicht möglich herauszufinden ob die Kollision bei den Füßen stattfindet. Der Positionenvergleich ist eher darauf angelegt, dass man nur horizontale flache Plattformen hat. Dies ist leider für unser Spiel keine valide Lösung, wenn der Klon ein physikbasierendes Puzzlespiel welche schräge und rotierende Plattformen beeinhalten.

Nach der näheren Durchlichtung der beiden vorherigen Punkte, bittet sich Raycast als einzig mögliche Option für die Simulierung des Jumps. 

# Proof of Concept

Wir haben uns für den Raycast entschieden. Jedoch müssen wir genauer betrachten wie wir diesen Raycast umsetzen. 

## In der ersten Variante der Implementierung

![Abb.(14) Ein Raycast-Strahl auf dem Spieler](https://user-images.githubusercontent.com/40355365/50268578-9ca9f680-042b-11e9-9f6d-178ef048c472.PNG)
	 
	 Abb.(14) Ein Raycast-Strahl auf dem Spieler

Es wird nur ein Raycast vom Ursprung des Koordinatensystems senkrecht nach unten ausgesendet. Dabei ist keine Reichweite des Raycasts erstmal sehr großgesetzt. Der Raycast erkennt alle Objekte sobald das Objekt vom Raycast berührt wird. Mit dem Raycast ermöglichen wir einen Reset vom Jump auf die jede Art der Plattform (stationäre, rotierende & schräge) solange man aus dem Stand vertikal hochspringt, ohne eine Bewegung in horizontaler Ebene zu haben.

**Probleme:**

* Die Länge des Raycast ist zu groß. Dadurch kann ein neuer Jump ausgeführt werden bevor der Spieler die Plattform -->                       einen Airjump nach deinem regulären Jump 
* Der Raycast ist rechenintensiv, deswegen soll dieser nur ein Objekt betrachten und das wäre in dem Fall immer der allererste. 
* Der Raycast soll nichts in einem Array speichern --> spart Performance
* Wenn man von der Kante läuft, kann kein neuer Jump ausgeführt werden, weil der Raycast keine Plattform trifft, wenn das Zentrum des Charakters schon über der Kante ist obwohl die andere Hälfte noch auf der Plattform ist.

## Zweite Variante der Implementierung:

![2 Raycast-Strahlen auf dem Spieler mit festdefinierter Länge](https://user-images.githubusercontent.com/40355365/50267355-489d1300-0427-11e9-9319-48315275b774.PNG)

	 Abb.(15)  2 Raycast-Strahlen auf dem Spieler mit festdefinierter Länge

Implementierung von 2 Raycast, die dieses Mal an den Seiten des Playercolliders gesetzt werden. Wenn man die Raycast an den Seiten anheftet kann man während dem Laufen von der Kante abspringen. Dies ist ein wichtiger Punkt um das intuitive Gefühl vom typischen Jump & Run wieder zu gegeben. Die Reichweite des Raycasts wurde so angepasst, dass diese kurz unter dem Playercollider rausragen. Damit hat man den Vorteil, dass der Raycast jeweils nur einen Collider wahrnimmt.

Wichtig Punkt ist und bleibt die Performance. Mit dem Hinzufügen eines weiteren Raycasts hat man die Performance auf dem ersten Blick nicht verbessert. Jedoch gewinnt man die Performance wieder indem wir keinen Array anlegen, in welche mehrfache Colliders reingesetzt werden sobald der Raycast ein Objekt mit einem Collider findet. Desweitern soll man meiden jeden Frame den Raycast zu verwenden und ihn nur zu verwenden, wenn man den Jump Input ausgeführt hat und der Spieler effektiv in der Luft ist. Ansonsten soll nie der Raycast angewendet werden.

## Evaluation

Von den vorherigen Punkten ist Raycast die beste Alternative, die wir nutzen können um einen funktionsähnlichen Jumpcheck wie bei Trine in unserem Klon nachzubilden. 

Für die Umsetzung haben wir zwei Varianten des Raycasts ausgebaut und verbessert. Im Vergleich zur ersten Variante löst die zweite Variante das Problem, dass an einigen Situationen wie Kanten, der Jump nicht resettet wird und nicht mehr ausführbar wäre.

 Desweitern wird die Performance dadurch beansprucht, weil ein 2. Raycast beigefügt wird. Dementsprechend könnte es im Spiel zu Lags führen wenn die Raycast jeden Frame ausgeführt werden. Deswegen muss als Ausgleich die Kontrolle nur in der Luft ausgeführt werden, wenn der Jump Input Button bereits gedrückt wurde.

# Handlungsempfehlung

Meine Handlungsempfehlung für dieses Projekt ist, den Jump mit dem Raycast zu implementieren. In den ersten Varianten des Prototyps wird die Bewegung des Charakters als erstes implementiert. Ohne ein gutes Gerüst in der Bewegung beispielsweise Jump des Charakters zu haben, können wir das Gefühl eines typischen Jump & Runs nicht hervorheben. Mit dem Raycast können wir alle Jump Situationen, die auch in Trine vorkommen implementieren.

![ Mögliche Implementierung des Raycasts](https://user-images.githubusercontent.com/40355365/50267364-4a66d680-0427-11e9-9f09-1c51e2257895.PNG)

	 Abb.(16)  Mögliche Implementierung des Raycasts

Anhand der Abb.(16) würde an beiden Enden des Kolliders  ein Raycast angelegt. Dieser soll immer in Richtung seiner Füße schauen ob der Raycast einen Kollider trifft. Jedoch ist die Länge des Raycasts nicht unendlich, sondern sie wurde auf eine Zahl begrenzt. Wird ein Kollider getroffen, wird der Boolean Wert isGrounded auf true gesetzt und das kann nur sein wenn der Spieler auf der Plattform ist.

Durch die Implementierung des Jumps soll der Spieler sich intuitive durch die Welt bewegen können, dies kann nur funktionieren, wenn der Jump an den intuitivsten Situationen immer beim Input den Jump visuell als Feedback auf dem Schirm sehen kann. 

 Eine mögliche Gefahr existiert desto trotz immer noch bei der Performance. Der Raycast ist schon rechenintensiv je nachdem wie oft er ausgeführt. Der Klon wird bei uns ein ganzes Level sein, welches Puzzles beinhalten, die man lösen müsste. Dementsprechend kommen im späteren Verlauf der Entwicklung neue Objekte hinzu, die die Performance auch beeinflussen, Lighting zum Beispiel.

Jedoch werden wir unser Spiel im Art Bereich auf den Low-Level beibehalten, sodass die Performance im Spiel nicht zu stark von den Modellen und Art runtergesetzt wird und es dementsprechend nicht so schlimm wäre, wenn der Jump mithilfe des Raycasts umgesetzt wird.

# Quellenverzeichnis

Trine – The Game

https://docs.unity3d.com/ScriptReference/Physics.Raycast.html

http://trine.wikia.com/wiki/Trine_Wiki

https://forum.unity.com/threads/raycast-on-colliders-without-rigidbodies.57913/

https://forum.unity.com/threads/raycast-ground-check.456800/

https://www.youtube.com/watch?v=yvX4ttbWLOQ

https://www.youtube.com/watch?v=7KiK0Aqtmzc

https://www.youtube.com/watch?v=jMu-p_Oy1pM

https://docs.unity3d.com/Manual/CollidersOverview.html
