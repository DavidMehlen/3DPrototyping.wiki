# Charakter

## Health Values

* **Ritter:** 5
* **Räuber:** 3
* **Zauberer:** 3

## Bewegung

Die Bewegungs- und Fallgeschwindigkeit soll schnell genug sein, dass der Spieler sich nicht durch die Bewegungsgeschwindigkeit eingeschränkt fühlt. Die Fallgeschwindigkeit soll so gewählt sein, dass ein Sprung von Absprung bis Landung etwa eine Sekunde Zeit beansprucht. "Floatyness", also das Gefühl, zu schwimmen, ist zu vermeiden.

Auch wenn das Spiel auf physikalischem Realismus basiert, entschieden wir uns für eine Arcade-Steuerung: Die Bewegungsgeschwindigkeit nach links und rechts ist statisch. Der Charakter bleibt bei Loslassen der Taste sofort stehen. Dies gibt dem Spieler Kontrolle über seine Handlungen und minimalisiert Frust.

Die Bewegung des Charakters soll möglichst intuitiv sein. Sie soll es dem Spieler vereinfachen, sich durch das Level zu bewegen, nicht erschweren. Ungenauigkeiten sollen folglich möglichst zu Gunsten des Spielers ausfallen.

## Charakterwechsel & Fähigkeiten

Der Spieler soll den Charakterwechsel oft, strategisch sowie taktisch durchführen. Er geschieht unmittelbar und kostet keine Ressourcen.

Die Charaktere und ihre Fähigkeiten erfüllen stets **eine** Rolle:
* Der Ritter ist der "Muskel" der Manikins. Er symbolisiert Kraft und Körper, kann Projektile mit seinem Schild blocken und Gegenstände tragen sowie werfen. Spielt der Spieler den Ritter, soll er sich sicher und stark, jedoch unmobil fühlen.
* Der Räuber symbolisiert Akrobatik. Er kann mit seinem Enterhaken klettern, sich wie Spiderman durch das Level schwingen und mit seiner Steinschleuder Projektile verschießen, die Schalter betätigen können, die weit entfernt liegen. Der Spieler soll sich als Räuber schnell und mobil, jedoch verletzlich fühlen.
* Der Zauberer manipuliert die Spielwelt. Er kann Gegenstände (eine Box und ein Brett) beschwören und diese sowie andere Objekte der Spielwelt levitieren. Der Spieler soll sich als Zauberer "magisch" fühlen - als könnte er mithilfe des Zauberers die Spielwelt nach Belieben verändern und sich den Weg freiräumen - jedoch auch unmobil und verletzlich.

Im Spielfluss sollen die Fähigkeiten der Charaktere sich gegenseitig unterstützen und nicht gegenseitig in ihrer Funktion ausstechen. Beispielsweise benötigt die Levitation des Zauberers benötigt eine Maximalgeschwindigkeit, sodass der Objektwurf des Ritters nicht obsolet wird. Die Levitation des Zauberers darf dem Zauberer ebenfalls in keinster Weise die Option geben, sich selbst zu levitieren; beispielsweise wenn er auf einem Gegenstand steht, den er levitiert. Hierdurch entsteht die Gefahr, dass die Mobilität des Räubers an Bedeutung verliert. Gleichzeitig darf der Grapple Hook des Räubers jedoch auch nicht so viel Mobilität verleihen, dass das Level durch den Räuber alleine durchquert werden kann, ohne dass der Zauberer es manipulieren muss.

# Objekte & Rätsel

## Trigger

Die Triggerrätsel sind so designed, dass es für jeden Trigger mindestens ein interaktives Spielobjekt (Gewicht) zur Verfügung steht. Welches der Spieler benutzt, steht im frei, jedoch darf nicht die Situation entstehen, dass der Spieler zur Lösung des Rätsels seine Zauberer-Box permanent auf dem Trigger parken muss - temporär ist akzeptabel.

Der Spieler darf durch die Triggerrätsel leicht verwirrt werden. Herauszufinden, welcher Trigger welche Tür öffnet, ist Teil der gewollten Spielerfahrung.

## Physikalische Rätsel

Die physikalischen Rätsel sollen eine vorgesehene Lösungsstrategie besitzen, jedoch auch auf andere Weisen lösbar sein. Finden Tester mehrere Lösungen für ein Rätsel, ist dies vorerst als Teil der gewollten Spielerfahrung zu interpretieren. Ob eine Lösung legitim ist oder nicht, muss von Fall zu Fall entschieden werden. Beispielkriterium für eine nicht legitime Lösung wäre beispielsweise das vollständige Überspringen eines Abschnittes durch eine nicht vorhergesehene Route.

### Wippe/Waage

Wichtig bei der Wippe und der Waage ist, dass sie ein gewisses Maß an Trägheit haben. Der Spieler soll die Zeit haben, auf Änderungen, die sich aus seinen Handlungen ergeben, reagieren zu können.

### Zerstörbare Wand

Zerstörung von zerstörbaren Wänden soll nur durch den Ritter und von Pendeln möglich sein. Hierzu wird ein Gewicht schweren Typs benötigt. Der Zauberer darf nicht in der Lage sein, die Wand durch Levitation eines schweren Gewichtes zu zerstören.

# Hazards

## Lava

Lava ist ein zentrales Feature des Spiels. Sie soll das gefährlichste Hindernis für den Spieler darstellen und omnipräsent sein. Ein Schritt in Lava verursacht 2 Schaden.

## Flamethrower

Die Flamethrower und ihre Projektile sollen den Rätseln eine zusätzliche Ebene verleihen. Die Bewegungsgeschwindigkeit der Feuerbälle soll schnell genug sein, dass man nicht vor ihnen davonlaufen kann, jedoch auch langsam genug, dass der Spieler Zeit hat zu reagieren, sollte ein Feuerball auf ihn zu fliegen. Die Kadenz der Flamethrower ist so zu wählen, dass der Spieler sich mit etwas Geschick zwischen den Feuerbällen hindurchbewegen kann. Er soll jedoch trotzdem dazu angehalten sein, sich den Weg freizuräumen (beispielsweise durch sein Schild des Ritters), statt es durch schieres Ausweichen zu versuchen. Feuerbälle kollidieren mit der Spielumgebung und interaktiven Objekten und werden daraufhin zerstört. Ein Treffer verursacht 1 Schaden.

## Health Pickup

Es gibt zwei Variablen, die bei Health Pickups eine Rolle spielen: ihre Häufigkeit und ihre Stärke. Health Pickups sollen in Manikins etwas Besonderes sein - eine Chance, einen vorhergehenden Fehler rückgängig zu machen. Sie sollen jedoch nicht so stark und zahlreich sein, dass das Spiel sämtliche Schwierigkeit und die für die Vision so wichtige Lava an Bedeutung verliert. Ein Health Pickup heilt 1 Leben, also einen einzelnen Feuerballtreffer und weniger, als ein Schritt in Lava. Im Level sollen ebenfalls Maximal 3 Health Pickups vorhanden sein, dass der Spieler spätestens bei der vierten Berührung mit Lava stirbt.