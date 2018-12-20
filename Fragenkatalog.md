# Allgemein:

Website selbst schreiben oder Template benutzen?

Fühlt sich das Papier-Prototyp nach Trine an?

Brauchen wir in der Mind Map Querverbindung zwischen den Punkten?

Für welche Plattform Zielgruppe entwickeln wir?

Ist Cola vegan?

Potentielles Game-Icon Schild+Zauberstab+Steinschleuder?

Screenshot aus dem original Spiel um Prototype Argumente zu begründen!

Muss die Website online sein?

Was dürfen / können wir noch nach Milestone 5 ändern bearbeiten?

___________________________________________________________________________________________________________

# Kreativ-Direktion:

Was macht Trine zu Trine? Gibt es verschiedene Meinungen?

Brauchen wir Gegner und Fallen? Und damit Health?

Lassen wir Gegner auf jeden Fall weg, oder lassen wir sie uns als Option offen, wenn noch Zeit ist? Selbe Frage: Fallen?

Was könnten wir besser machen?

Was ist ein Klon? Was eine Kopie?

Ist der Erzähler unersetzlich?

Müssen es mehrere Charaktere sein oder reicht ein Charakter mit wechselbaren Toolkits?

Haben wir zu viel weggeschnitten?

Gehen wir den sicheren Weg oder riskieren wir etwas und sind kreativ?

# Art-Direktion:

Ist Unity's Toon Shader für uns nützlich?

Ist das Setting wichtig?

Wie kriegen wir dieses "Märchengefühl" mit unserem niedrigen gestalterischen Niveau hin?

Wie schaffen wir es, dass das Spiel mit seinem Kinderzimmersetting nicht als Spiel für Kinder gesehen wird?

Wie sprechen wir die Nostalgie vwon "Der Boden ist Lava" an?

Zimmer bei Nacht oder Tag?

Realistisch oder cartoony?

Soll das Zimmer der Hintergrund sein, oder die Spielebene? Wenn Spielebene, schaut man dann auf die Wand wie in Toy Story 1?

# Technische Direktion:

Wie soll der Jump implementiert werden?

Wie implementiert man den Animation Manager + wie funktioniert es in Unity?

Müssen wir unsere eigene Physikengine schreiben?

Können wir Unitys Physikengine nutzen?

Können wir die Unity Physikengine ausbauen?

Hat Unity einen Animation Manager?

Wie checkt man die geometrischen Formen des Wizards ab bevor die spawnen(Left click)?

Benutzen wir eine Engine? Wenn ja, welche?

Der Rigibody von Player kann mit `rb.AddForce(0, playermovement * Time.deltaTime, 0)` oder mit `GetComponent<Rigidbody>().velocity = Vector3.up * jumpVelocity;` bewegt werden, aber warum haben wir uns für `GetComponent<Rigidbody>().velocity = Vector3.up * jumpVelocity;` entschieden?

Warum wurde die `GetComponent<Rigidbody>().velocity = Vector3.up * jumpVelocity;` Codezeile nachträglich mit  `GetComponent<Rigidbody>().AddForce( Vector3.up * jumpVelocity, ForceMode.Impulse);` ersetzt?

Wie bekommt man die hängenden Plattformen dazu dass die nicht mitschwingen? Warum wirkt eine horizontale Kraft auf die Plattformen?

Wenn der Pivot Point eines Models im Blender nicht im Center des Models gesetzt wird, was passiert mit der Rotation im Unity? Beispielsweise wie behebt man das Problem in Unity?

Wie kann man einen Cube in Laufzeit spawnen?

Warum kann man einfach nicht `summonableCubeRay = mainCamera.ScreenToWorldPoint(Input.mousePosition);` nutzen um den Cube die Position der Maus zu übergeben? Warum spawn der Cube immer auf den Player?

Was ist die Lösung zu dem obigen Problem?

Der Schalter, der die OnTriggerExit() Funktion besitzt, kann wenn nicht ausgelöst wenn der SummonableCube auf inaktiv gesetzt wird. Warum ist das so und wie wurde das Problem gelöst?

Wie werden die Animationen eines Models im Unity gehandhabt?

Importierte Model die ein Rigibody und eine Collisionbox verfügen, rotieren und fällt zu Seite? Warum ? 

Könnte individuelle Seiten eines Cube per Code angesprochen werden?

Soll die Funktion der Wippe per Code definiert werden oder kann die Unity Physik es über Modelle lösen?

Wie werden Blender Animationen in Unity angenommen?

Sollen "trockene" Animationen verwendet werden? Beispielsweise warum nicht?

Können vorgegebene Unity Events umgehen werden? (Bsp. OnMouseDown(),usw...)

Wie werden beim Spawnen des Cubes(per Wizard) Partikeleffekte eingebaut werden?

Wie können wir die Grabbable Öberflachen der Plattformen definieren/bestimmen?