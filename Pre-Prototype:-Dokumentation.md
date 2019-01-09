## Erste Implementierung für Milestone 2

![firstLevel](https://user-images.githubusercontent.com/40355365/50737822-99ee2600-11cd-11e9-9530-2a0f3990fa80.PNG)

Für Milestone 2 haben wir versucht die wichtigsten Elemente unseres Klons darzustellen. Dies wäre das Puzzleelement anhand von Switches, Cubes und Doors, Plattformen für den Jump&Run Aspekt und den Wizard, der die Welt mit seiner Fähigkeit beeinflusst.

![ersterPlayer](https://user-images.githubusercontent.com/40355365/50737906-3c0e0e00-11ce-11e9-8cc4-025c3d4873f4.PNG)

Der Wizard hat sein vorläufiges Modell ohne Textur/Material und Animation, weil die 3 Punkte bei uns nicht so einen Fokus haben für den Milestone 2. Unser Fokus liegt hier grundsätzlich auf die Implementierung der Core-Elemente des Klons.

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

* Jump auf Single Jump begrenzen, weil es momentan keine Begrenzung festgesetzt ist

* Turret + Lava + Spike

* Pendel und zerstörbare Wand

* Menus 

* Win und Lose Bedingungen

* Demo Level 

* Wippe verbessern! Es darf nur die Wippe sich rotieren, das Seil soll star bleiben

### Bevorzugte Änderung:

* Aktuelle Implementierung des Jumps: Es wird jedes Mal kontrolliert, ob der Player auf einer Plattform steht, indem eine Kollision zwischen Player und Plattform überprüft wird. Findet eine Kollision anhand von OnCollisionEnter und OnCollisionStay statt, so wird die Boolean isGrounded auf true gesetzt. Problem von dieser Implementierung ist, dass der Player immer noch unbegrenzte Anzahl von Jumps bekommt. Dieser unendlich Jump wird ausgelöst, wenn der Player gegen eine Wand springt. Dadurch wird eine Kollision mit einer Plattform festgestellt und man kann wieder mal springen. Es darf nur eine Kollision mit den Füßen des Players überprüft werden um den unendlichen Jump zu vermeiden.

![Unendlich Jump](https://user-images.githubusercontent.com/40355365/50267356-4935a980-0427-11e9-8eba-7790e09582b9.PNG)

![jump diagramm](https://user-images.githubusercontent.com/40355365/50267353-489d1300-0427-11e9-9de5-d6375234aba9.PNG)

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

  * OnCollisionStay, verliert der Player Lavaschaden nach alle 3 Sekunden falls der Timer läuft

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

### Iterationen seit Milestone 2

Seil:

* Die Z-Rotation beim Rigidbody ist fest und nicht veränderbar. Dadurch bleibt das Seil star

Character:

* Man nicht mehr unendliche viele Sprünge, sondern nur noch 1 

### Bevorzugte Änderungen

* Lava muss mehr Schaden machen, damit Lava das Gefühl von Gefahr richtig vermittelt. Unsere Vision ist "Der Boden ist Lava" und bei der Vision soll der Player den Kontakt mit Lava vermeiden. Falls der Schaden zu gering ist, kann der Player über die Lava laufen und dadurch Elemente aus dem Level überspringen. Um das Aspekt der Gefahr zu verwirklichen  soll der Player mehr Schaden bekommen.

* Der Single Jump wird nicht immer ausgeführt:

![coordinatecomparison](https://user-images.githubusercontent.com/40355365/50267360-49ce4000-0427-11e9-8da5-a1e96a8d6604.PNG)

![coordinatecomparisondiagramm](https://user-images.githubusercontent.com/40355365/50267361-4a66d680-0427-11e9-8625-d3f399d780bb.PNG)

Der Player bekommt nach jeden Sprung einen neuen Jump, wenn der Player auf eine Plattform landet. Daher kam die folgende Veränderung des Jumps, indem man bei der Kollision überprüft ob der Spieler auf einer Plattform steht. In dieser Variante werden die y-Koordinaten des Pivot-Points der Plattform mit den vom Player verglichen. Ist der y-Koordinate des Players größer als die der Plattform so wie der Boolean isGrounded in Character auf true gesetzt. Dementsprechend kann der Player einen neuen Jump ausführen.

![coordinatecomparisonproblem](https://user-images.githubusercontent.com/40355365/50268325-a121df80-042a-11e9-804f-8ea48804905c.png)

Es taucht bei dieser Variant ein Problem bei schrägen Plattformen auf. Bei schrägen Plattformen kann der Player physisch auf einer Plattform stehen nach einem Jump und beim Landen wird der Boolean isGrounded nicht auf true gesetzt.(Obige Abbildung) Die Ursache für dieses ungewollte Verhalten ist die Position des Pivot-Point. Je nach Ausrichtung des Plattform kann die y-Koordinate des Pivot-Point des Players unterhalb die der Plattform sein wodurch der Boolean nicht verändert wird und der Player nie mehr springen kann. 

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

![raycast](https://user-images.githubusercontent.com/40355365/50267354-489d1300-0427-11e9-9dca-f7d2a0fb789e.PNG)

Diese Variante um zu überprüfen ob der Player auf einer Plattform steht ist viel genauer und effektiver als die vorherige Variante.

  * Problem: Springen aus dem Laufen geht nicht, wenn man von der Kante springen will

![raycast problem](https://user-images.githubusercontent.com/40355365/50267352-489d1300-0427-11e9-8e00-4a7e59178f50.PNG)

Das Problem wird wie in der obigen Abbildung dargestellt. Der Raycast ist nur ein Strahl. Deswegen kommt es vor, dass an Kanten der Player keinen Jump bekommt. Dies kann nur passieren wenn der Raycast an der Plattform vorbei geht, obwohl der Player noch auf der Plattform steht.


Mögliche Lösung:

Dies Problem kann aufbehoben werden, indem man an den Seiten des Players jeweils einen Raycast Strahl ansetzt. Dadurch trifft die Raycast immer die Plattform, wenn der Player auch auf einer Plattform steht. Die Performance kann durch diese Implementierung etwas leiden, jedoch kann man es optimiert werden, wenn der Raycast nicht permanent ausgeführt werden, sondern nur nachdem der Player nur gesprungen ist.

![raycst optimierung](https://user-images.githubusercontent.com/40355365/50267355-489d1300-0427-11e9-9319-48315275b774.PNG)

![raycastcode](https://user-images.githubusercontent.com/40355365/50267364-4a66d680-0427-11e9-9f09-1c51e2257895.PNG)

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

* Balancing implementiert:
  * Flamethrower
    * Decreased firing rate to every 2s (was every 0.5s)
    * Increased projectile speed to 700 (was 50)
  * Lava
    * Increased damage per tick to 2 (was 1)
    * Decreased periodic damage delay to 1s (was 3s)
  * Character
    * Jump
      * Reduced floatiness
    * Knight
      * Block
        * Decreased Block range multiplier to 1.5 (was 2)
      * Throw
        * Decreased Throw force by 75%
    * Thief
      * Hook
        * Increased maximum range to 22 (was 20)
    * Wizard
      * Box
        * Decreased mass to 2 (was 20)
   * Cubes
      * Cube (light)
        * Decreased mass to 2 (was 5)
      * Cube (heavy)
        * Decreased mass to 5 (was 20)
  * Camera
    * Increased camera Z-distance to 15 (was 10)


***


## Implementierung nach Spieltesten

Nach den Spieletesten müssen wir das Level etwas überarbeiten, damit es intuitiver wird was der Spieler zu tun hat, Hook neu überarbeiten, da dessen Funktion nicht klar ist, Jump fixen und Wizard-Surfing entfernen.

Neuerungen:

* Anzeigen eines Help Screens weil die Controls nicht klar sind

* Help Screen kann jederzeit im Canvas/Interface an und ausgeschaltet werden wenn man den Fragenzeichen anklickt

Änderungen am Level:

![feedbacklevel](https://user-images.githubusercontent.com/40355365/50737831-9a86bc80-11cd-11e9-985b-ff7a82070879.PNG)

![feedbacklevelnew](https://user-images.githubusercontent.com/40355365/50737832-9a86bc80-11cd-11e9-9a98-df1d6e3989d8.PNG)

Playeränderung:

* Ein Raycast reicht nicht aus, weil der Player auf der Kante springen kann und die Raycast knapp der Kante vorbei geht und dadurch beim Landen der isGrounded Boolean auf false bleibt. Die Lösung ist simpel man fügt an den Seiten des Players nun 2 weitere Raycast dazu, damit der Player in jedem Fall richtig checkt ob er auf einer Plattform ist oder nicht. Wenn der Player seinen Jump erst in der Luft ausführt, wird die Velocity nach unten auf 0 gesetzt, sodass ein Air Jump möglich ist.

* Wizard-Surfing ist keine implementierte Funktion! Es ist ein Nebeneffekt, der durch die Mousefunction kombiniert mit der Unity Engine entsteht. Wir wollen nicht, dass der Wizard sich auf den Cube stellen kann und der Cube in hochhebt

  * Der Character bekommt ein neues Objekts als Child namens WizardRange. Dieses Objekt hat die Komponente CubeDetection Skript und eine Sphere Collider mit isTrigger an. 

  * Bei isTriggerEnter und isTriggerStay wird der Character isKinematic auf true gesetzt, wenn der Collider ein Objekt mit dem Tag „Cube“ ist und der Wizard ein Cube levitiert (isDragging true ist). Damit kann der Character nicht von der Stelle bewegt werden solange ein Cube levitiert

* Neue Hook Implementierung

* HookChecker und GrapplingHook sind noch existierende Komponente

HookChecker:

* Die Funktion wurde von OnCollisionEnter zu OnTriggerEnter verlagert, weil der Collider vom Hook nun den Boolean von isTrigger auf true gesetzt wird

* Die Idee vom neuen Hook ist es nun einen Configurable Joint anstatt von eine Fixed Joint benutzt. Dieser Joint hat einen Attribut LinearLimit, mit welcher der Abstand zwischen dem Aufhängpunkt (Hook) und dem Aufhängobjekt (Player) bestimmen kann. Der Joint wird der Laufzeit immer erstellt und zerstört, wenn der Hook resettet wird. Wenn der Hook auf ein Objekt mit dem Tag „Hookable“ kollidiert, werden folgende Punkt ausgelöst:

  * GrapplingHook Skript: HookOnObject auf true setzen

  * GrapplingHook Skript: HookedSpot speichert die Kollisionsposition vom Hook mit dem Objekt.

  * Der Hook selbst wird noch auf isKinematic true gesetzt, sodass dieser fest an seiner Position stehen bleibt und nicht durch die Physik von seiner Position verschoben wird

  * Der Hook bekommt die Komponente Configurable Joint

  * Der Conntected Body ist der Player

  * Auto Configurable Connected Anchor muss auf false sein, sonst kann man die Idee des LinearLimits des Joints nicht nutzen. 

  * Connected Anchor bekommt die Werte Vector(0.5f,-0.5f,0)

  * X-, Y-Motion und AngularXMotion, AngularYMotion sind Limited

  * Z Motion und AngularZMotion sind Locked, sodass der Player nicht seine Z-Position verändern kann.

  * Schlussendlich die Distanz zwischen Player und Hook wird berechnet und der Wert wird als Defaultwert für LinearLimit übergeben.

  * Die Funktion bevor der Hook mit einem Objekt kollidiert, bleibt gleich wie vor der neuen Implementierung

  * Wenn der Hook gehookt ist, können die Funktionen im PlayerMovement nicht ausgeführt werden

  * Mit A und D wird der Pendelschwung simuliert, wodurch auf den Player eine AddForce wirkt

  * Mit W und S wird der LinearLimit die Zahl des Limits erhöht oder verringert, wodurch der Player sich nun hochzieht und runtergleiten lässt. Das Limit kann nie kleiner als 3 oder größer als 22 sein

  * Schlussendlich kann man nur durch einen Jump Input aus dem Hook State kommen und die Configurable Joint Komponente wird vom Hook Objekt gelöscht.

### Implementierung eine Tutoriallevels

![tutoriallevel](https://user-images.githubusercontent.com/40355365/50739097-6914ed80-11db-11e9-9a34-f1a4f6b9ddaf.PNG)

In dem Level kann der Player sich mit allen Funktionen des Spiels vertraut machen.

Letzte optische Änderung:

Das Goal bekam nun eine Schatzkiste als Modell und die Wippen hängen nun an Seilen.

![lastadjustment](https://user-images.githubusercontent.com/40355365/50737848-9c508000-11cd-11e9-8128-4c2c2df55b27.PNG)

