# Feature Set:

* Game World
* interaktive Physik
* 2,5D
* Setting
* Plot & Storyline
* Fantasy-Mittelalter
* Märchennarrative
  - Erzähler
* verschiedene Locations
* Levels
* physikbasierte Puzzles
* Secrets
* 3 playable Characters
  - Wizard (Intelligence, Magic, World Manipulation)
  - Knight (Strength, Body & Brawl, Raw Power)
  - Thief (Agility, Acrobatics, Ranged Combat)
* chrakterspezifische Fähigkeiten
  - Schwert/Schild, Charge, Objekte heben/tragen/werfen, Sturmhammer, Hindernisse zerstören
  - Bogen/Grappling Hook, Feuerpfeile
  - Gegenstände beschwören/manipulieren
    - Box
    - Plank
    - Floating Platform
* Fähigkeitenbaum mit freischaltbaren Fähigkeiten
* Inventar
* Stats
* Charaktere sterben vereinzelt
* Hazards
  - Environmental: Chasm, Crystal Formations, Darkness, Fumes, Lava, Thron Plant, Toxic Water, Water
  - Traps: Fire Pit, Flamethrower, Lockout Post, Pendulum Blade, Spike, Spikeball, Stake, Trapdoor
* Obstacles
  - Moving: Chariot, Elevator, Moving Platform
  - Pivoting: Balance, Drawbridge, Hanging Platform, Hinged Board, Hinged Platform, Pendulum Log, Crane, Swing, Rocker
  - Rotating: Bucket Wheel, Cog, Drum, Spinner, Spinning Platform, Platform Wheel, Tilting Board
  - Stationary: Barrier, Bridge, Gate, Lever, Perch, Portcullis, Pressure Switch, Puzzle, Stone Door, Timber Gate
* Gegner
  - Kreaturen: Fledermaus, Spinne
  - Untote: Skelette (Bogenschütze, Feueratmer, Schwert, Schwert & Schild, Rüstungen)
  - Mini-Bosse: großes Skelett, Glowback
  - Boss: Sarek (Skelettwizard)
* Items
  - Artefakte
  - Checkpoints
  - Kisten
  - Collectables (Experience, Secrets, Abilities, Artifacts)
  - Experience
  - Inventory Items 
  - Pickup Items (HP, Energy)
* Use Items (Objekte)
  - Beam
  - Block (frei und angekettet)
  - Crate (frei und angekettet)
  - Steinfaust
  - Glowing Rock Sphere
  - Lantern
  - Rock
  - Spikeball (frei und angekettet)
  - Torch

# Mind Map

![](https://imgur.com/u0RQHFY.png)

# Reduktion

Die Begründung der Reduktion erfolgt systematisch durch die Mind Map.

## Genre

Weiter bei "2,5D-Sidescroller". Die Spielebene ist zweidimensional. Durch die Einschränkung aus der Aufgabenstellung, einen 3D-Prototypen zu erstellen, wird die Spielwelt jedoch 3D-modelliert. Das Feature bleibt folglich erhalten. Durch das Wegfallen der Gegner fällt das Feature "Action" weg. Wir kreieren also einen 2,5D-Adventure-Platformer-Puzzle-Jump'n'Run-Sidescroller.

## Hauptmenü

Die Features "Neues Spiel", "Credits" und "Quit" bleiben erhalten, da diese einerseits aus formellen Gründen, andererseits zum starten und schließen des Prototypen notwendig sind. Das Feature "Continue" ist nur notwendig, wenn wir auch eine Speicherfunktion einbauen. Da unser Prototyp keine Speicherfunktion besitzt, kann sie gekürzt werden. Das Feature "Optionen" mit seinen Subfeatures "Lautstärke anpassen" und "Steuerung anpassen" ist nicht notwendig, um den Kern des Spiels darzustellen, wird daher ebenfalls gestrichen. Das Feature "Schwierigkeitsstufen" kann ebenfalls gestrichen werden, da der Schwierigkeitsgrad sich nicht auf die Essenz des Spiels auswirkt.

## Character

### 3 spielbare Charaktere

Abstrakt betrachtet sind 3 wechselbare Charaktere nichts anderes als das wechseln zwischen 3 Toolkits. Dies könnte ohne Probleme in einem Charakter realisiert werden, beispielsweise durch das Wechseln von Waffen oder das Ändern seiner Gestalt. Den Drei Helden wohnt jedoch ein enormer Wiedererkennungswert inne - sie stellen die USP von Trine dar. Aus diesem Grund entschieden wir uns dafür, dieses Feature beizubehalten.

Das "Inventar" fällt weg. Items existieren nicht mehr, daher braucht es auch kein Menü, in dem sie verwaltet werden können. Upgrades der Fähigkeiten fallen ebenfalls weg, da Jump'n'Runs traditionell auch ohne Rollenspielelemente auskommen und ihr Wegfall unseres Erachtens dem Kern des Spielspaßes - den physikbasierten Puzzles - nicht schadet. Die Upgrades sorgen in vielen Fällen sogar für ein schlechteres Spielerlebnis: Ein voll ausgebauter Bogen der Diebin macht mehr Schaden als das Schwert des Ritters. Nicht nur das, die Diebin ist in ihrem Angriff sogar in sicherer Distanz zum Gegner. Die Rolle des Ritters wird damit völlig ausgehebelt und das Spiel verliert an Tiefe.

"Charakterspezifischer Tod" wird ebenfalls gestrichen. Das Erreichen eines Checkpoints trotz dieses Handicaps ist ein unheimlich befriedigendes Spielerlebnis, jedoch entdeckten wir einen Designflaw: Durch dieses Feature muss jedes Level so designed werden, dass man es theoretisch mit einem drittel der Tools durchspielen kann, die einem eigentlich zur Verfügung stehen. Hieraus ergibt sich ein Dilemma: Entweder, die Puzzles sind durch das Dreifache an eigentlich notwendigen Tools zu einfach, um noch interessant zu sein, oder ein einzelner Charaktertod macht das Spiel unwinnable - und das Feature damit obsolet.

"Stats" der einzelnen Charaktere werden weiterhin benötigt. Mindestens Gesundheit und Gewicht sind noch immer Teil des Spiels.

### Charakterspezifische Fähigkeiten

"Freischaltbare Fähigkeiten" entfallen. Sie zielen nur darauf ab, die Lernkurve zu glätten und sind nicht notwendig für den Kern des Spiels.

Der Knight erfüllt den Archetype des robusten Bodys. Seine offensiven Features "Schwert", "Sturmhammer" und "Charge" fallen durch das Fehlen von Gegnern weg. "Schild" erfüllt den Achetype, bleibt also erhalten. "Objekte heben, tragen & werfen" ist in physikbasierten Puzzles von großem Nutzen - geworfene Objekte zerstören Hindernisse - und bleibt ebenfalls erhalten.

Der Thief erfüllt den Archetype des mobilen Distanzkämpfers. Seine offensiven Features "Feuerpfeile" und "Schnellziehköcher" sind in einer Welt ohne Gegner nutzlos, fallen also weg. "Pfeil & Bogen" kann dazu benutzt werden, kleine Ziele auf Distanz auszulösen, beispielsweise Schalter für Türen. Dies ist wertvolles Puzzle Gameplay und soll erhalten bleiben. Wir wollen "Pfeil & Bogen" jedoch mit etwas ersetzen, das der neuen Funktion gerechter wird: einer Steinschleuder. Pfeil und Bogen ist in einer Welt ohne Gegner zu aggressiv. "Grapple Hook" ist staple des Thiefs und für den Kern unbedingt notwendig; bleibt erhalten.

Der Wizard bleibt beinahe unverändert. Mit dem Wegfall der Upgrades hat er keine direkt offensiven Fähigkeiten, die durch den Wegfall der Gegner gestrichen werden müssten. Streitpunkt ist die Fähigkeit der "Conjuration" und in welchem Umfang ("Box", "Plank" & "Floating Platform") sie erhalten bleiben soll. Die Essenz des Spiels kommt auch ohne sie aus, jedoch sorgt die Fähigkeit für hohen Spielspaß, da sie die kreativsten Lösungsansätze fördert. "Levitation" könnte "Objekte heben, tragen & werfen" des Ritters obsolet machen, jedoch kann der Wizard dadurch keine Hindernisse zerstören. In beiden Fällen wird das Balancing eine entscheidende Rolle spielen. Wir behalten sie vorerst bei, da sie dem Archetype und der Fantasy des Wizards, der Lösungen aus seinem Hut zieht und Dinge schweben lassen kann, gerecht wird.

## Save Game

Der Prototyp benötigt kein Save Game, da er nicht darauf abzielt, über mehrere Sitzungen durchgespielt zu werden.

## Game World

Wir behalten die "Märchennarrative" und den "Erzähler" bei. Durch seine frequenten Interludes zwischen den Leveln blieb der großvaterähnliche Erzähler den meisten Spielern sehr positiv in Erinnerung und zählt für viele zur USP Trines. Wir streichen jedoch "Cutscenes", "15 Level" und "15 Locations". Märchen können auch an einem Ort erzählt werden und für einen Prototypen reicht ein Level völlig aus. Cutscenes sind nur Dekoration und nicht notwendig.

Die vollständig "interaktive Physik" ist absolutes Muss. Ohne sie sind physikbasierte Puzzles nicht umsetzbar.

## Puzzles

### Enemies

Kommen wir nur zur wohl umfangreichsten Reduktion, der vollständigen Streichung der Gegner. Gegner sorgen in Spielen vor allem für eines: Stress - sie setzen den Spieler unter Druck. Das kann sich positiv auf die Spielerfahrung auswirken, besonders dann, wenn das Spiel darauf abzielt, den Adrenalinpegel anzuheben und den Spieler zu spontanen Entscheidungen zu zwingen. Die Gegner in Trine haben diesbezüglich eine äußerst interessante Legacy.

Die Entwickler von Trine hatten durch den chaotischen Entwicklungsprozess, in dem die Zeit für ausgiebiges Testing fehlte, ein anderes Verständnis vom Kern des Spiels als die Spieler. Nirgendwo ist dies so intensiv zu beobachten wie im letzten Level, welches die Trine-Skills des Spielers dem ultimativen Test unterziehen soll (so die Entwickler). Der Spieler soll das, was er in den 14 vorherigen Levels gelernt hat, unter erheblichem Zeitdruck umsetzen. Dadurch, dass die Entwickler von Trine das Spiel jedoch über Jahre hinweg selbst spielten, den 14 Levels jedoch keinerlei Zeitdruck innewohnte, überraschte das Level die meisten Spieler negativ; denn gerade das stressfreie Gameplay, durch das jeder Spieler mit seiner eigenen Geschwindigkeit voranschreiten durfte, kam bei Testern und Spielern des Spiels gut an. Negatives Feedback über das Level wurde nicht ernst genommen, da da die Tester angeblich durch ihre geringe Spielerfahrung in Trine die "Essenz des Spiels" noch nicht verstanden hätten. Wir haben hier also verschiedene, subjektive Gewichtungen des Action-Teils des Sidescrollers.

Die Gegner fallen in die selbe Schublade. Sie sollen den Spieler unter Druck setzen und für Action & Abwechslung sorgen. Leider sind die Gegner keineswegs herausfordernd, sondern werden, wenn sie in Kritiken erwähnt werden, eher als Verzögerung oder Frustquelle wahrgenommen. An manchen Stellen werden sie geschickt als Timing-Element der Puzzles eingesetzt, jedoch erfüllen die Hazards und Traps des Spiels diese Funktion bereits, und besser. Das von ihnen generierte Gameplay beschränkt sich meistens darauf, dass erst die Gegner entfernt werden müssen, bevor man sich an die Puzzles wagen kann - den eigentlichen Kern des Spiels. Aus diesem Grund sehen wir nicht nur keinen Schaden in der Streichung der Gegner, sondern sogar eine Verbesserung des Spiels.

Bosse haben wir ebenfalls gestrichen. Sie sind zwar ein mächtiges narratives Mittel und bleiben in den meisten Spielen am stärksten in Erinnerung, jedoch sind sie in Trine bei Weitem kein Fokus. Dies lässt sich am besten im letzten Boss erkennen. Sarek, der Skeleton Wizard, ist nicht mal angreifbar und der Fight spielt sich in Gänze im Level ab - Sarek ist nur Dekoration. Das Entfernen der Bosse hat folglich keinen negativen Effekt auf das Spielerlebnis.

### Objects (Use Items)

Objekte sind Dinge, die der Spieler in irgendeiner Weise benutzen kann. Sie können getragen, oft geworfen werden, in manchen Fällen (Fackel) sogar angezündet werden, um Dunkelheit zu erhellen. Mit ihnen Löst der Spieler die physikbasierten Puzzles. Jedes Objekt ist entweder aus Holz oder aus Stein (hat dadurch eine andere Masse) und erscheint in verschiedenen Größen. Wirklich notwendig sind nur der "Block" aus Stein und die quadratische "Crate" aus Holz, "Rock Fist" oder "Rock" sind nur "Blocks" in anderen Formen. Die "Glowing Rock Sphere" fungiert wie ein Schlüssel, sorgt somit für ein wichtiges Puzzleelement.  Wir streichen die "Torch" und "Lantern", da sie durch den Wegfall von Dunkelheit obsolet sind.

## Hazards

### Environmental

Unterwasserzonen sind für physikbasierte Puzzles eher uninteressant und sind für unseren Prototypen nicht relevant. "Water" und "Toxic Water" fallen hiermit weg. Die Funktion von "Thorn Plant" und "Crystal Formations" wird durch "Traps/Spikes" bereits abgedeckt, sie sind also - wenn auch dekorativ - obsolet. "Darkness", dunkle Zonen, die erst beleuchtet werden müssen, haben eher explorativen Charakter und tragen nichts zu physikbasierten Puzzles bei. Giftige Gase, "Fumes", die langsam das Leben des Charakters senken und "Lava" als Hazard erhöhen die Gefährlichkeit von Puzzles und funktionieren intuitiv. Diese behalten wir bei.

### Traps

"Lookout Post" und "Fire Pit" sind Locations für Enemies; sie sind ohne Enemies folglich obsolet. "Stakes" sind "Spikes" aus Holz, haben also ebenfalls keine Daseinsberechtigung. Die Timing-Funktion der "Pendulum Blades" wird durch vertikal platzierte "Flamethrower" abgedeckt, "Pendulum Blades" können hiermit ebenfalls gestrichen werden. "Trapdoors" klingen im ersten Moment interessant, werden im Spiel jedoch nur dazu benutzt, um plötzlich Spikeballs auf den Spieler regnen zu lassen - werden gestrichen. "Spikes" erfüllen zwar dieselbe Funktion wie "Lava", jedoch können diese auch an Wänden befestigt werden und bestrafen weniger stark. "Spikeballs" haben die einzigartige Funktion, dass sie gleichzeitig Hazards und Use Items sind.

## Obstacles

Hindernisse sind Hauptbestandteil der physikbasierten Puzzles. Hier versuchen wir, nur dort zu streichen, wo wir direkte Redundanzen erkennen.

**Moving**

Es existieren nur 3 bewegliche Hindernisse: "Moving Platform", "Elevator" und "Chariot". Die Funktion des "Chariot" kann auch durch eine "Moving Platform" realisiert werden, wir streichen ihn also für diesen Prototypen.

**Pivoting**

"Drawbridge" dient als Eingang zu Dungeons. Wir haben keine Dungeons, sie wird somit gestrichen.

**Rotating**

"Cog", "Drum" und "Bucket Wheels" erfüllen ohne "Water" die selbe Funktion, daher streichen wir "Drum" und "Bucket Wheel".

**Stationary**

"Barrier" hat außerhalb von Verzögerung keine Funktion und wird daher gestrichen.

## Co-op

Co-op Play hat keine Bedeutung für unseren Prototypen und kann daher gestrichen werden.

## Items

Ohne Items, die gefunden und ausgerüstet werden können, erfüllen "Chests" keine Funktion und können entfernt werden. "Energy" ist als Sekundäre Ressource nicht notwendig, um die Essenz des Spiels einzufangen. "Artefakte" sind Items aus dem Plot und werden, da der Plot nicht direkt übernommen wird, nicht mehr benötigt. "Secrets/Inventory Items" verbessern nur die Statistiken der Charaktere, beispielsweise ihre Fähigkeiten (meist kämpferischer Natur) oder ihr Ressourcenmanagement. Beides ist für den Prototypen nicht unmittelbar wichtig und wird daher gestrichen.

## User Interface

Der "Energie"-Balken wird nicht mehr benötigt, da wir ohne Sekundäre Ressource auskommen. "Tote Charaktere dunkel" wird ebenfalls nicht mehr benötigt, da wir keine einzelnen Charaktertode in den Prototypen einbauen.

# Reduzierte Mind Map

Die wegreduzierten Features sind grau unterlegt.

![](https://imgur.com/Aqas7Yk.png)