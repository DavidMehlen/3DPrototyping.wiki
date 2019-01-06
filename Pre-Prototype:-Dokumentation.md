# Erste Implementierung für Milestone 2

![firstLevel](https://user-images.githubusercontent.com/40355365/50737822-99ee2600-11cd-11e9-9530-2a0f3990fa80.PNG)

Für Milestone 2 haben wir versucht die wichtigsten Elemente unseres Klons darzustellen. Dies wäre das Puzzleelement anhand von Switches, Cubes und Doors, Plattformen für den Jump&Run Aspekt und den Wizard, der die Welt mit seiner Fähigkeit beeinflusst.

![ersterPlayer](https://user-images.githubusercontent.com/40355365/50737906-3c0e0e00-11ce-11e9-8cc4-025c3d4873f4.PNG)

Der Wizard hat sein vorläufiges Model ohne Textur/Material und Animation, weil die 3 Punkte bei uns nicht so einen Fokus haben für den Milestone 2. Unser Fokus liegt hier grundsätzlich auf die Implementierung der Core-Elemente des Klons.

Der Wizard hat folgende Komponente Capsule Collider, Rigidbody, Player Movement, Player Ability.

* Capsule Collider war der beste Collider auf den wir uns einigen konnten, weil der Player sich optisch sehr smooth über das Level bewegte. Dies geht nur wenn die Rotation in jedlicher Richtung unterbunden wird, dass der Player auf der z-Achse festgebunden ist und nicht verändern kann. Bei einem Cube Collider wird viel mehr Kraft in der Playerbewegung verlangt, weil der Cube Collider versucht um seine Kante zu drehen, um sich fortzubewegen. 


* Rigidbody ist von Nöten damit die Unity Physik auf den Player wirken kann.

* Player Movement ist ein Skript, welches dem Player ermöglicht sich horizontal zu bewegen und dabei sich immer in Laufrichtung zu drehen. Die horizontale Bewegung wird über Velocity erzeugt und die Rotation um die eigene Achse über ein Boolean (FacingRight / FacingLeft). Der Sprung ist wird durch Force.Impulse ausgelöst.

* Die Player Ability erlaubt es dem Player momentan nur den Wizardcube zu spawn oder despawnen. Dieses Skript wird in der folgenden Iteration dazu verwendet um alle Fähigkeiten der Charakteren auszulösen. Für Milestone 2 kann der Player nur die Funktion SpawnCube auslösen. Diese Funktion kontrolliert ob ein Cube schon „gespawnt “ ist oder nicht. Falls der Cube schon „gespawnt“ ist, wird der Cube hinter der Kamera versteckt. Umgedreht wird der Cube in Viewport gespawnt, wenn der Cube als despawnt markiert ist.

