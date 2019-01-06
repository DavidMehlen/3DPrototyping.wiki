## Erste Implementierung für Milestone 2

![firstLevel](https://user-images.githubusercontent.com/40355365/50737822-99ee2600-11cd-11e9-9530-2a0f3990fa80.PNG)

Für Milestone 2 haben wir versucht die wichtigsten Elemente unseres Klons darzustellen. Dies wäre das Puzzleelement anhand von Switches, Cubes und Doors, Plattformen für den Jump&Run Aspekt und den Wizard, der die Welt mit seiner Fähigkeit beeinflusst.

![ersterPlayer](https://user-images.githubusercontent.com/40355365/50737906-3c0e0e00-11ce-11e9-8cc4-025c3d4873f4.PNG)

Der Wizard hat sein vorläufiges Model ohne Textur/Material und Animation, weil die 3 Punkte bei uns nicht so einen Fokus haben für den Milestone 2. Unser Fokus liegt hier grundsätzlich auf die Implementierung der Core-Elemente des Klons.

Der Wizard hat folgende Komponente Capsule Collider, Rigidbody, Player Movement, Player Ability.

* Capsule Collider war der beste Collider auf den wir uns einigen konnten, weil der Player sich optisch sehr smooth über das Level bewegte. Dies geht nur wenn die Rotation in jedlicher Richtung unterbunden wird, dass der Player auf der z-Achse festgebunden ist und nicht verändern kann. Bei einem Cube Collider wird viel mehr Kraft in der Playerbewegung verlangt, weil der Cube Collider versucht um seine Kante zu drehen, um sich fortzubewegen. 


* Rigidbody ist von Nöten damit die Unity Physik auf den Player wirken kann.

* Player Movement ist ein Skript, welches dem Player ermöglicht sich horizontal zu bewegen und dabei sich immer in Laufrichtung zu drehen. Die horizontale Bewegung wird über Velocity erzeugt und die Rotation um die eigene Achse über ein Boolean (FacingRight / FacingLeft). Der Sprung ist wird durch Force.Impulse ausgelöst.

* Die Player Ability erlaubt es dem Player momentan nur den Wizardcube zu spawn oder despawnen. Dieses Skript wird in der folgenden Iteration dazu verwendet um alle Fähigkeiten der Charakteren auszulösen. Für Milestone 2 kann der Player nur die Funktion SpawnCube auslösen. Diese Funktion kontrolliert ob ein Cube schon „gespawnt “ ist oder nicht. Falls der Cube schon „gespawnt“ ist, wird der Cube hinter der Kamera versteckt. Umgedreht wird der Cube in Viewport gespawnt, wenn der Cube als despawnt markiert ist.

![wizardcube](https://user-images.githubusercontent.com/40355365/50737820-98bcf900-11cd-11e9-9742-07f1acca57f3.PNG)

* Der WizardCube sowie jeder andere Cube hat die Komponente Mouse Functions, die den Cube mit der Maus levitiert (bewegt). Dabei bewegt sich der Cube zu der aktuellen Position der Maus. Jedoch besteht ein Problem, dass die Position des Cubes sind immer mehr versetzt je länger die Levitation anhält.

* Die Cubes haben alle den Cube Tag

* Cube Collider --> weil der Cube ein Würfel ist

* Rigidbody --> damit physikalische Kollision ermöglicht werden

![buttondoor](https://user-images.githubusercontent.com/40355365/50737845-9bb7e980-11cd-11e9-8613-1f8ba5875993.PNG)

Im Spiel gibt es 2 Arten von Schaltern, einen temporären und permanenten Schalter. Der temporäre Schalter öffnet die Tür, solange ein Cube auf den Schalter liegt. Der permanente Schalter öffnet die Tür für immer sobald ein Cube einmal auf den Schalter war.


* Jeder Schalter hat einen Tag und die Door Trigger Komponente. Im Skript wird über den Objektnamen bestimmt, welcher der Schalter permanent ist. Heißt der Schalter Button1 bleibt die Tür permanent auf, sonst handelt es sich um eine temporäre. In späteren Iteration wird die Kontrolle über den Tag verlaufen und nicht über Objektnamen.

* Die Schalter haben einen Box Collider mit isTrigger aktiv. Das Öffnen der Tür beim OnTriggerEnter stattfindet. 

![wippe](https://user-images.githubusercontent.com/40355365/50737839-9bb7e980-11cd-11e9-99a2-bb05fa5237f4.PNG)

Die Wippe besteht aus 3 verschiedenen Elemente Seil, rotierende Plattform und feste horizontale Plattform. 

Feste horizontale Plattform:

* Hat ein Box Collider, damit der Spieler nicht einfach durchspringen kann

* Rigibody, damit die Unity Engine auf es wirken kann

  * Z-Position ist fest und nicht veränderbar

* Fixed Joint, das mit dem Seil verbunden ist. Die Plattform bewegt sich dahin wo das Seil sich bewegt

Seil:

* Rigibody damit die Unity Engine auf es wirken kann

  * Z-Position ist fest und nicht veränderbar

  * Z-Rotation ist fest und nicht veränderbar

* Hinge Joint, das mit der Wippe verbunden ist. Der Joint ist an der Kontaktfläche zwischen Wippe und Seil, und das Seil dreht sich um die z-Achse bei physikalischen Einflüssen


Wippe:

* Hat ein Box Collider damit der Spieler nicht einfach durchspringen kann

* Rigibody damit die Unity Engine auf es wirken kann

  * Z-Position ist fest und nicht veränderbar

* Hinge Joint ist in der Mitte der Wippe platziert und somit rotiert sich die Wippe um die z-Achse um die Mitte der Achse

![firstLevel](https://user-images.githubusercontent.com/40355365/50737822-99ee2600-11cd-11e9-9530-2a0f3990fa80.PNG)

Der Boden und die Wände haben alle eine Box Collider damit der Player nicht einfach durchfällt.

Die Kamera bekommt ein Skript (Camera Player), mit der die Kamera immer die aktuellste Position des Players bekommt und ihn somit verfolgen kann.

Nächste Schritte:

* Thief und Knight Modelle und Funktionen implementieren

* Jump auf Single Jump begrenzen

* Turret + Lava + Spike

* Pendel und zerstörbare Wand

* Menus 

* Win und Lose Bedingungen

* Demo Level 


***



## Implementierungen für Milestone 3

![characters](https://user-images.githubusercontent.com/40355365/50737844-9bb7e980-11cd-11e9-8d02-49ab373ae037.PNG)

Nach der Implementierung des Wizard, müssen die anderen 2 Charaktere implementiert werden. Um redundante Arbeit zu vermeiden, sind die Modelle des Thiefs, Knights und Wizard nun Child vom Objekt Character. Desweitern werden alle vorherige Komponente des Wizard auf das Objekt Character verlagert. Desweitern wird ein neues Objekt namens PLayerTools angelegt, dass die Objekte (Hook,Arrow,Shield,Cube) beinhalten. PlayerTools besitzt keine Komponente.

### PlayerTools

Jedes Objekt in PlayerTools hat seine Komponente:

Arrow: 

![arrow](https://user-images.githubusercontent.com/40355365/50737819-98bcf900-11cd-11e9-8891-b76751cf7ef2.PNG)

* Sphere Collider --> Weil der Arrow eine Kugel ist

* Rigidbody --> Damit physikalische Kollision ermöglicht werden

* Arrow Skript --> Es setzt ein Boolean im Bow Skript vom Character auf true wenn ein Kollision stattgefunden hat, desweitern wird das getroffene Objekt zerstört wenn es sich um ein Objekt mit dem Tag Rope handelt. Der Bow Skript vom Character wird informiert, weil im Bow Skript kontrolliert wird, ob der Player schon einen Pfeil abgeschossen hat oder nicht. Falls nicht, darf er schießen, sonst nicht. Oder wenn der Pfeil mit etwas kollidiert und wieder an der Default Position ist, darf wieder geschossen werden.

Hook:

![hook](https://user-images.githubusercontent.com/40355365/50737825-99ee2600-11cd-11e9-9f02-6417aa059af2.PNG)

* Sphere Collider --> Weil der Arrow eine Kugel ist

* Rigidbody --> Damit physikalische Kollision ermöglicht werden

* Line Renderer --> Zeichnet eine Linie zwischen Character und Hook (Stellt das Seil dar)

* Hook Checker Skript --> Checkt ob das Objekt den Tag Hookable hat. Falls das Objekt den Tag hat, wird ein Boolean im GrapplingHook Skript vom Character auf true gesetzt, sonst wird der Hook auf die Default Position gesetzt. Desweitern wird die Position der Kontaktfläche zwischen Objekt und Hook gespeichert und der Character auf Kinematic gesetzt damit er während dem Hochziehen sich nicht manuell bewegen kann. Dies erfolgt alles in OnCollisionEnter.

WizardCube:

![cube2](https://user-images.githubusercontent.com/40355365/50737823-99ee2600-11cd-11e9-8e6b-1cb7318016f9.PNG)

Die Komponenten blieben unverändert. Das Model wurde nur geupdatet.

KnightShield:

![shield](https://user-images.githubusercontent.com/40355365/50737837-9b1f5300-11cd-11e9-934f-0d6d6be6609d.PNG)

* Box Collider --> Die Kollisionsfläche, die das Schild ist ein gerade vertikale wie eine Wand halt, deswegen brauchen wir in dem Fall keinen komplexeren Collider. Desweitern ist unser Klon ein Sidescroller, also müssen wir uns keine Sorgen machen, wenn der Collider nicht rund ist und können mit dem Box Collider den Effekt erschaffen die wir brauchen

* Rigidbody --> damit physikalische Kollision ermöglicht werden

* Hat keine Skripte für seine Funktion. Die Funktionem sind beim Character zu finden, unter KnightFunctions

Weil Character und PlayerTools eng miteinander verbunden sind wegen ihren Funktionen, sind die beiden Childs eines Objektes names Player, welches keine extra Komponente besitzt außer die Default Komponente Transform.

### Character Komponente

Character bekam seit der letzten Implementierung mehrere Skripte

* Bow:
  * Es schießt mit der BowShot Funktion das Arrow Objekt in die Richtung wo die Maus gerade ist. Dabei wird ein Richtungsvektor erstellst zwischen der Defaultposition des Arrows und der Mausposition. Desweitern verhindert es einen 2. Schuss, wenn der Arrow noch fliegt. 

  * Unter 4s falls der Arrow nicht mit eine Collider kollidiert bewegt er sich gleichmäßig in die gleiche Richtung. Nach den 4s wird der Arrow resettet und wird wieder an seiner Defaultposition gesetzt.

* Grappling Hook

  * Wie bei Bow gibt es die GrapplingShoot Funktion, die den Grappling Hook abschießt

  * Wenn ein Schuss abgefeuert wurde, wird durch den Line Renderer eine Line zwischen Hook und Player gezeichnet

  * Falls der Hook mit nichts kollidiert und die maximale Reichweite von 22 nicht überschritten wird, fliegt der Hook immer weiter. Falls die max. Reichweite überschritten wird, wird der Hook resettet auf die Defaultposition

  * Falls der Hook mit etwas kollidiert, wird der Player in Richtung des Hooks gezogen. Wenn die Distanz zwischen Hook und Player kleiner 3 wird, wird der Hook resettet, mit dem Ergebnis, dass der Player fällt durch die Gravitation

* Player Collision

  * OnCollisionEnter checkt ob der Player mit eine GameObject mit den Tag „Lava“ oder „Victory“
    * Bei Victory wird die Szene zum Winning Screen verändert
    * Bei Lava läuft ein Timer und der Player verliert leben

  * OnCollisionStay, verliert der Player Lavaschaden nach jeder Sekunde falls der Timer läuft

  * OnCollisionExit wird der Timer resettet, wenn der Player die Lava verlässt

  * OnTriggerEnter bekommt der Player ein Leben dazu, wenn er mit einem Item kollidiert. Falls der Player in Spikes läuft, verliert er 1 Leben

* Knight Functions

  * OnCollisionEnter und OnCollisionStay wird gecheckt ob der Player mit einem Cube kollidiert und die linke Maustaste betätigt. In dem Fall wird der Cube vom Player aufgehoben

  * Das Skript hat Resetfunktionen für die Shield und Cubeposition, damit wieder in die Defaultpositionen versetzt werden

  * Es gibt 2 SetPositionen Funktionen, einmal für das Shield und einen für den Cube
    * Bei den beiden wird eine Plane erstellt in der z-Position des Players erstellt. Auf der Plane wird der Shield oder der Cube gespawnt und jede Bewegung der beiden Objekte passiert auf dieser Plane. Gehen eins der beiden Objekte über den Kopf des Players, dreht sich der Player um seine eigene Achse (y-Achse). Desweitern rotiert sich die Objekte um die z-Achse des Players, wenn die Maus bewegt wird.
