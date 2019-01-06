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


### Traps

#### Implementierung von Lava und Spikes

![lavaspike](https://user-images.githubusercontent.com/40355365/50737817-98bcf900-11cd-11e9-8a1f-94a63017465e.PNG)

Der Player bekommt Schaden, wenn er in Kontakt mit den Spikes und Lava kommt. Bei Lava verliert der Player sogar Damage over Time.

Beide Objekte sind gleich:

* Box Collider damit der Player eine Kollision feststellen kann mit der Trap

* Den Tag Trap

* Die Kollisionsabfrage macht aber der Character mit dem PlayerCollision Skript.

#### Turrets

![turret](https://user-images.githubusercontent.com/40355365/50737838-9bb7e980-11cd-11e9-906f-30672fec003b.PNG)

* Capsule Collider --> temporärer Collider bis das fertige Modell eine definiterte Form hat, aber für ein Dummy funktioniert der Capsule Collider am besten für einen Zylinder.

* Rigidbody

* Turret Skript --> Wird definiert wie die Firerate des Turrets sein soll und nicht die Geschwindigkeit der Bullet!!
  * Desweitern instanziiert es jedes Mal ein GameObject vom Prefab Bullet und über dessen das GameObject des Players, damit die Collisionabfrage mit dem Player ein Kontrollpunkt mit if(playerObject!=null) haben und keine Fehlern entstehen

* Turret hat das Child Firepoint wo jedes die Bullet spawnen werden

##### Bullet

![bullet](https://user-images.githubusercontent.com/40355365/50737818-98bcf900-11cd-11e9-9e4e-8054802eb652.PNG)

* Sphere Collider mit isTrigger an damit wird onTriggerEnter nutzen können

* Rigidbody

* Missile Skript: in diesem Skript wird die Geschwindigkeit der Bullets festgelegt. Desweitern nutzen wird hier OnTriggerEnter und nicht OnCollisionEnter damit der Character einen Knock-Back bekommt wegen der Unity Physik. Kollidiert die Bullet mit dem Player wird der Player 1 Leben verlieren. Kollidiert er mit dem Schild wird ein Block ausgelöst. Die beiden Kollision sowie alle anderen führen zu der Zerstörung des Objekts.

### Potion

![potion](https://user-images.githubusercontent.com/40355365/50737835-9b1f5300-11cd-11e9-815d-de573d744059.PNG)

* Capsule Collider

* Character hat das PlayerCollision Skript. In dem wird er checkt er ob in OnCollisionEnter, eine Kollision mit einem Objekt mit dem Tag „Item“ stattgefunden hat. Falls ja erhält er ein Level mehr und das Item wird zerstört.


Braucht eine Kontrolle ob der Spieler schon Full-Health hat, falls ja soll das Objekt nicht zerstört werden und der Code, dass der Player ein Leben dazu bekommt, nicht ausgeführt werden. 

Der isTrigger bei Capsule Collider soll später aktiv sein und die Kollisionsüberprüfung soll nicht mehr in OnCollisionEnter passieren, sondern in OnTriggerEnter. Damit wird der Player bei der Kollision mit dem Potion nicht kurz aufgehalten wird. 


### Destructible Wall, Pendel und Goal

![wallpendelgoal](https://user-images.githubusercontent.com/40355365/50737842-9bb7e980-11cd-11e9-96a4-1f55639a27aa.PNG)

Wall:

* Box Collider

* Despawn Wall Skript: Wenn eine Kollision mit einem Objekt mit dem Tag „Heavy“ festgestellt wurde, wird die Instanz Destructible Wall nach einer gewissen Zeit despawnt/gelöscht. Davor wird der Box Collider ausgeschaltet bei allen Bricks, damit der Player ohne Hinderung leicht durch die Bricks kommt, weil keine Kollisionen mehr stattfinden. Nach 4s werden alle isTrigger von den Bricks auf true gesetzt und isKinematic auf false, damit die Bricks durch den Boden fallen. Nach 2 weiteren Sekunden wird die Instanz gelöscht.

Bricks:

* Bei Rigidbody ist isKinematic auf true gesetzt, damit die Bricks nicht durch andere Physikalische Interaktion von der Wand fallen

* Box Collider

* DWG Collider Enabler Skript: Aktiviert den Box Collider falls das Objekt ein Box Collider besitzt

* Destructible als Tag


Pendel besteht aus mehreren Teilen:

* Rope --> Hält den Pendelcube an seiner Stelle

  * Capsule Collider mit isTrigger auf true

  * Rigidbody mit alle Constraints und isKinematic auf true

  * 2 Fixed Joints: Einmal Floor als Connected Body und einmal den PendelCube als Connected Body
    * Somit bleibt der Cube sicher und still an seiner Aufhängeposition und die Unity Gravitation wirkt auf ihn sodass es beginnt zu glitchen oder zu wackeln.

* Ist zerstörbar, durch Projektilen und Objekten mit dem Tag„Heavy“ 

* SwingRope

  * Capsule Collider im Fall falls man es brauchen würde

  * Rigidbody notwendig für die Physik des Pendelschwung und das Seil muss in z-Position gefreezt werden

  * Hinge Joint ist notwendig, da dies die Pendelbewegung durch diesen Joint simuliert werden kann. Der Connected Body ist wieder der Floor. Axis hat die Werte x =0, y=0 und z=-1, damit rotiert das Seil nur um die z Achse. Als Limit ist nur der Rotationswinkel festgelegt mit Min auf -180 und Max auf 180 somit kann das Seil eine volle Drehung ausführen, wenn eine solche Funktionalität im späteren Verlauf benötigt wird.

* Pendelcube ist identisch zu den anderen Cubes nur mit 2 weiteren Komponenten

  * DestroyObjects Skript: Dieses Skript wird auf den Bricks eine Kraft aus und isKinematic von den Bricks auf false setzt, sodass die Bricks aus der Destructible Wall geschlagen werden. Desweitern wird ein Sound abgespielt bei der Zerstörung der Wand.

  * Fixed Joint mit SwingRope als Connected Body, das Seil und der Cube als ein Element fungieren und gemeinsamen schwingen

  * Muss den Tag „Heavy“ haben sonst wird die Wand nicht verstört.

* Floor fungiert nur als Decke wo das Pendel aufgehängt wird

  * Box Collider

  * Rigidbody mit allen Limitierungen an und isKinematic auch

Goal:

* Ist momentan nur ein Block mit dem Tag „Victory“

* Box Collider

* Die Kollision mit dem Objekt wird beim Character in PlayerCollision überprüft und man verändert dann die Szene zum Winning Screen


### Menus

![menus](https://user-images.githubusercontent.com/40355365/50737815-98246280-11cd-11e9-98ca-07caf3e02b33.PNG)

Jeder Button hat eine Komponente Game State, die jeweils den GameState (Szene) wechselt je nachdem welche Szene man braucht.

### Implementierung vom Level für Milestone 3 nachdem die 3D Modelle bereit waren

![levelm3](https://user-images.githubusercontent.com/40355365/50737829-9a86bc80-11cd-11e9-93d2-3639663d1ae3.PNG)

![levelm3new](https://user-images.githubusercontent.com/40355365/50737821-99558f80-11cd-11e9-930a-fd2e310e19dd.PNG)

Komponentenweise kam nach diesem Level nichts mehr dazu, außer dass für jedes Modell der Collider manuell gesetzt werden muss, sonst fällt der Player einfach durch.


### Erweiterung der Komponenten

PlayerCollision, PlayerAbility und Knightfunctions wurden erweitert. In allen 3 wird nur kontrolliert welcher Player aktiv ist, die anderen 2 sind in dem Fall auf inactive gesetzt. 

* Knightfunctions

  * Alle Funktionen, die Knight ausführen soll, werden resettet, wenn der aktive Character nicht der Knight ist

* PlayerAbility

  * Je nachdem welcher Character aktiv ist, können nur die Character spezifischen Funktionen ausgeführt werden.

  * Desweitern wird über ein switch case verwaltet welcher Character aktiv ist. Characters die als tod gelten, können nicht mehr aktiv sein.

  * Inaktive, aktive und tote Character werden unterschiedlich gehighlightet

  * Wenn ein Character stirbt, kann der Player sich nicht bewegen bis ein neuer aktiver Character ausgewählt wurde

* PlayerMovement

  * Jeder Character hat nun seinen individuellen Healthbar. Der aktive Character bekommt nur Schaden, wenn eine Kollision mit einer Trap stattfindet

  * Die Healthbar vom Character wird immer geupdatet

  * MaxHealth von jedem Character ist 5 und kann nicht überschritten werden. Falls man einen Potion berührt wenn man noch 5 Leben hat, wird der Potion nicht zerstört und kann immer noch aufgehoben werden, wenn man Leben verliert.

  * Wenn alle Characters tod sind, ändern sich der GameState zum GameOver Screen

## Implementierungen für Milestone 4

Level nachdem die fertigen Modelle entgültig fertig waren

![levelm4](https://user-images.githubusercontent.com/40355365/50737816-98246280-11cd-11e9-81f4-a20a5fd7fde6.PNG)

### Veränderung seit Milestone 3

Im Level wurden ein paar Dinge verändert:

* Im Schrank sind nun Spikes drin anstatt Lava und es kam ein Turret dazu

* Im Regal sind nun 3 Turrets dazu gekommen die vertikal schießen

* Anstatt den 2 Nachttischen am Ende des Levels, ist nun eine Wippe gekommen

* Am Anfang des Levels steht der Button unter der Lampe und nicht mehr auf der Lampe

* Es wurde eine große Menge an Lichtquellen hinzugefügt, um das Gefühl eins Kinderzimmers bei Nacht wiederzugeben

* Buttons und Turrets haben Lichtquellen bekommen, damit die einfacher auffallen

Änderung des Objekts:

* Der Wreckingball(Pendelobjekt) hat keine Joints mehr, weil man nun bei Seile zerstören kann und die Kugel nachher bewegen soll

* Das nicht zerstörbare Seil wurde nun zerstörbar gemacht

* Die Wippen wurden steifer gemacht, damit die nicht zu schnell drehen

* Der WizardCube bekam eine neue Komponente das Particlesystem, welches nur aktiv ist, wenn der Cube levitiert und ein weiteres, wenn der Player den Cube spawnt

* Die Mousefunction ist optimiert für jeden Cube, in der Player z-Position wird eine Plane erstellt, in welches die Mouseposition überprüft wird. Auf dieser Plane bewegen sich die Cubes. Damit haben wir ein Problem gelöst, dass der Cube der Maus nicht folgt und durch die Cubes haben nun eine Trägheit

Änderung des Players:

* Characters haben unterschiedlichen Lebenswerte, mit denen die starten. Dadurch soll das Spiel schwieriger sein, muss aber getestet werden

* Sprung vom Player wird optimiert. PlayerCollision schaut nicht mehr ob der Player über dem Mittelpunkt der kollidierenden Plattform steht, sondern sendet nun einen Raycast vom Mittelpunkt des Players vertikal nach unten. Die Reichweite geht etwas unter den Füßen

  * Problem: Springen aus dem Laufen geht nicht, wenn man von der Kante springen will

* Alle Modelle haben ihre Animationen bekommen

* Fähigkeiten vom Character verhindern, wenn er stirbt

* Fertige Modell mit Textur

![charactersfinal](https://user-images.githubusercontent.com/40355365/50737846-9bb7e980-11cd-11e9-9806-9bc35cbadf8f.PNG)

Das Spiel kann nun anhand des Audiomanagers Musik und Soundeffekte abspielen lassen:

* Themesong

* Blocksound

* Button On Sound

* Button Off Sound

* Conjuration Sound

Neue Menu Screens und implementierung vom Credit Screen:

![menusfinal](https://user-images.githubusercontent.com/40355365/50737847-9c508000-11cd-11e9-8c9c-abe258c51160.PNG)


