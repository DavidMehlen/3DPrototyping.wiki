# Zielgruppenanalyse

## Das Bartle-Modell

![](https://imgur.com/Pq80nuM.png)

Das Bartle-Modell ist für uns aus folgendem Grund uninteressant:

**"Das Bartle-Modell stammt aus der Zeit, als Bartle an MUDs arbeitete - und bezieht sich nur auf diese, bzw. maximal auf Multiplayer-Spiele. Es auf Singleplayer-Spiele anzuwenden, ist fragwürdig." (Walk 2018)**

Die vier Personalities & Playstyles des Bartle-Diagramms lauten wie folgt:

* **Killers:** Stören die Funktion der Spielwelt oder die Spielerfahrung anderer Spieler.
* **Achievers:** Sammeln Statustokens durch Meistern der regelbasierten Herausforderungen der Spielwelt.
* **Explorers:** Entdecken die Systeme hinter der Spielwelt, die sie steuern.
* **Socializers:** Formen Beziehungen mit anderen Spielern durch das Erzählen von Geschichten innerhalb der Spielwelt.

Diesen Spielertypen wird nicht direkt ein Wert zugewiesen. Die Zuweisung erfolgt über die zwei Achsen **"Content"** und **"Control"**. "Content" beschreibt entweder das simple "Acting" auf Objekte innerhalb der Spielwelt oder ein komplexeres, tieferes "Interacting" mit ihren Systemen. "Control" beschreibt, wie die Spieler die Spielwelt erfahren wollen - entweder durch das dynamische Verhalten von anderen, menschlichen Spielern oder durch die relativ statische Welt des Spiels selbst.

Wir erkennen, dass die vier Bartle-Typen von ihrer Namensgebung schnell misinterpretiert werden können. "Killers" sind keine Spieler, die viele Dinge im Spiel töten wollen, sondern diejenigen, die versuchen, die Spielwelt und die Experience anderer Spieler zu stören. "Explorers" sind keine Spieler, die die Welt erforschen, sondern jene, die die Systeme _hinter_ dem Spiel selbst entdecken wollen. Sie sind Tester des Spiels und diejenigen, die Exploits aufdecken und benutzen, um neue, nicht vorgesehene Wege zu finden. "Achievers" sind schlicht alle Spieler, die das Spiel auf vorgesehene Weise spielen und "Socializer" spielen nicht aufgrund des Spiels selbst, sondern wegen den Interaktionen mit anderen Spielern. ([Stewart 2011](http://www.gamasutra.com/view/feature/134842/personality_and_play_styles_a_.php?page=1))

Selbst dem [Institut der Ludologie](https://www.ludologie.de/spielforschung/spielertypen/?fbclid=IwAR00LlvXOsB1OUvv7q8mvO4bDLlWnpHr4ID6RO22EQ9X8bjGRGOI_sHicoM) ist dieser Fehler unterlaufen, indem es die auf Gamasutra aufgeführten Punkte zwar übersetzt, beim Punkt "Explorers" jedoch das Erforschen der Welt unbegründet ergänzt; Was ist, wenn das Erforschen der Welt teil der Spielregeln sind? Ist das dann nicht doch "Acting" innerhalb der Regeln? Es führt ebenfalls die Socializer als Kombination der Achsen "Players" und "World" auf - ein und dieselbe Achse, deren Werte exklusiv zueinander sind. Zwei Inkonsistenzen in einem Absatz; Damit ist diese Quelle für uns nicht vertrauenswürdig.

Die obigen Erkenntnisse zeigen, dass eine direkte Ummünzung auf Singleplayer-Spiele wenig Sinn ergibt. Jedes Spiel, welches im Einzelspieler auf die vorgesehene Weise durchgespielt werden soll, wird einzig und allein den Typ "Achiever" als Zielgruppe angeben können, da "Socializer" und "Killer" durch den Wegfall von Mitspielern entfallen und für "Explorer" nicht designed werden kann - diese sind im Optimalfall die Tester unseres Spiels. _Tetris_ hätte nach diesem Modell dieselbe Zielgruppe wie _Doom_.

Aufgrund der Vielzahl verschiedener Interpretationen des Bartle-Modells und den Erkenntnissen aus der Originalquelle entschieden wir uns dazu, dieses Modell nicht zu benutzen. Das Bartle-Modell nach eigenen Vorstellungen so an unser Genre anzupassen, dass es die eigenen Aussagen untermauert - und somit nur eine weitere Misinterpretation in die Welt zu setzen - ist nicht wissenschaftlich und damit nicht zielführend. Wir müssen ein anderes Modell finden.

## Sinus-Milieus

![](https://imgur.com/kbQvN2k.png)

"Die Sinus-Milieus sind eine Gesellschafts- und Zielgruppentypologie, die Menschen nach Lebensauffassungen, Wertehaltungen und sozialer Lage in "Gruppen Gleichgesinnter" zusammenfasst." ([Sinus-Institut 2017](https://www.sinus-institut.de/sinus-loesungen/sinus-milieus-deutschland/))

Der Gegenstand der Sinus-Milieus ist folglich die Gesamtheit der Lebenswelt einer Person, dem individuellen, subjektiven Alltag. Dies ist für uns aus einem einfachen Grund völlig uninteressant:

**Die Sinus-Milieus sind zu allgemein und für Spieleentwicklung nicht fein genug.**

Interessant für uns wären in den allgemeinen Milieus "Deutschland 2018" die spaß- und erlebnisorientierten Hedonisten, in den digitalen Sinus-Milieus die Spaßorientierten oder, in den Sinus-Jugendmilieus, die materialistischen und experimentalistischen Hedonisten. Hier finden wir jedoch einzig und allein die Personen, die Videospiele kaufen würden. Welche Art von Videospielen ist jedoch nicht erkennbar, daher können wir uns in der Spieleentwicklung nicht an diesem Modell orientieren. Wir müssen ein anderes Modell finden.

## Unified Model nach Stewart

Bart Stewart schlägt in seinem 2011 auf Gamasutra veröffentlichten Paper ein Unified Model vor, welches Aspekte vieler Bartle-ähnlicher Modelle vereint, beispielsweise Kierseys Temperamente oder Batemans DGD-Typologie. Es versucht, diese Gemeinsamkeiten herauszuarbeiten und das für Game Design relevante zu destillieren - in ein Framework, welches das Denken an Motivationen von Spielern strukturieren soll. 

Aber selbst dieses Modell bringt durch seine Vierteilung, die fehlende Gewichtung/Priorisierung einzelner Teilbereiche und die unterschiedliche Interpretierbarkeit Probleme. Er führt beispielsweise das MMOG _Unreal Tournament_ als Spiel auf, welches Killers und Achievers anspricht; aber tut es das? Wieso Killers? Wegen der Action, oder wegen der Macht, die man auf andere Spieler ausüben kann? Wieso Achievers? Es gibt dort keine sammelbaren Statustokens, nur den eigenen Skill und die Competition mit anderen Spielern. Ist die Competition und  die Interaktion mit ihnen im sportlichen Wettbewerb nicht eher dem Socializer zuzuordnen?

Und selbst bei Beantwortung aller obigen Fragen sind viele Dinge nicht beachtet worden. Alle Modelle versuchen ungefähre und Wechseln unterworfene Vorlieben der Unterhaltung zu klassifizieren. Und werden tatsächlich alle Gamer erfasst? 

* Was ist mit Gamern, die einfach entspannen und einen Drachen steigen lassen wollen - ganz ohne Tokens zu sammeln, Adrenalinschub, soziale Interaktion oder eine großartige, offene Welt zum Erkunden? 
* Was ist mit den 50% der Jugendlichen, die von sich behaupten, sie spielen gar nicht? 
* Wer sagt, dass jemand, der gestern einen Shooter gespielt hat, heute nicht lieber Schach spielt?

Was wir brauchen ist kein Menschen klassifizierendes System, sondern ein Modell, welches uns hilft, Spiele zu designen. Es muss die Frage beantworten, welche menschlichen Bedürfnisse das Spiel erfüllt - oder im Falle des Game Designs erfüllen _soll_ - auf fundierte und differenzierte Art.

## Gamer Motivation Model nach Yee

![](https://imgur.com/jWepDe8.png)

Hierbei hilft uns das Gamer Motivation Model nach Yee. Auch dieses ist nicht perfekt, da es nicht alle oben genannten Fragen beantworten kann, jedoch wird hier der Interpretationszwang durch Wegfall von einschränkenden Kriterien vermindert. Eine gewisse Subjektivität bleibt immer vorhanden, jedoch kann hier viel differenzierter auf einzelne Bedürfnisse und Features eingegangen werden, ohne dass Details durch eine oberflächliche Klassifizierung verloren gehen.

Wir entschieden uns daher, für das jetzige Projekt dieses Modell heranzuziehen. Anstatt direkt für eine Zielgruppe zu designen, die wir mit den aktuellen Modellen nicht objektiv genug bestimmen können, werden wir schlicht die wichtigsten durch Trine gestillten Bedürfnisse und somit ebenfalls die Zielgruppe spiegeln.

## Legende:

Wir befüllen das Modell wie folgt:

* **Rot:** stark erfüllt
* **Gelb:** erfüllt
* **Grün:** weniger erfüllt
* **Grau:** nicht erfüllt

# Trine

![](https://imgur.com/GGAx0ti.png)

## Begründung

* **Destruction:** Durch das Zerstören von einigen Hindernissen mit Gewalt und das eingestreute Töten von Gegnern ist dieses Bedürfnis leicht erfüllt.
* **Excitement:** Dieses Bedürfnis ist nicht erfüllt. Gerade der stressfreie Spielstil kam bei der Zielgruppe gut an.
* **Competition:** Das Spiel hat keinen Highscore oder andere Möglichkeiten, seine Leistung mit der von anderen Spielern zu vergleichen. Jeglicher Multiplayer ist Co-op. Das Bedürfnis ist nicht erfüllt.
* **Community:** Leicht erfüllt, durch den lokalen Multiplayer.
* **Challenge:** Leicht erfüllt, durch den niedrigen Schwierigkeitsgrad der Puzzles.
* **Strategy:** Nicht erfüllt, da der Spieler keine sich langfristig auswirkenden Entscheidungen fällen muss.
* **Completion:** Das Lösen aller Rätsel und Meistern aller Level ist Kern des Spiels. Gemeinsam mit Collectables in Form von Secrets und Experience ist dieses Bedürfnis stark erfüllt.
* **Power:** Die Charaktere erhalten neue Fähigkeiten und mehr Tools, um Probleme zu lösen - beispielsweise brennende Schwerter oder Pfeile. Dieses Bedürfnis ist also erfüllt.
* **Fantasy:** Die Märchennarrative liegt ebenfalls im Kern des Spiels. Dieses Bedürfnis ist stark erfüllt.
* **Story:** Die Story erfindet das Rad nicht neu, ist aber vorhanden und funktioniert. Leicht erfüllt.
* **Design:** Es gibt keine Möglichkeiten für den Spieler, seine Persönlichkeit in das Spiel zu tragen und sich zu entfalten. Nicht erfüllt.
* **Discovery:** Das Finden von Lösungen durch Experimentieren (_Tinker. Experiment._) mit der interaktiven Physik ist Kern des Spiels, damit ist dieses Bedürfnis stark erfüllt.

# Manikins

![](https://imgur.com/Qr2pgV7.png)

## Begründung

* **Destruction:** Durch das Zerstören von einigen Hindernissen ist dieses Bedürfnis leicht erfüllt.
* **Excitement:** Dieses Bedürfnis ist nicht erfüllt. Gerade der stressfreie Spielstil kam bei der Zielgruppe gut an.
* **Competition:** Das Spiel hat keinen Highscore oder andere Möglichkeiten, seine Leistung mit der von anderen Spielern zu vergleichen. Das Bedürfnis ist nicht erfüllt.
* **Community:** Das Spiel hat keinen Multiplayer, das Bedürfnis ist damit nicht erfüllt.
* **Challenge:** Erfüllt, durch den designbedingten höheren möglichen Schwierigkeitsgrad der Rätsel im Vergleich zum Originalspiel.
* **Strategy:** Nicht erfüllt, da der Spieler keine sich langfristig auswirkenden Entscheidungen fällen muss.
* **Completion:** Das Lösen aller Rätsel und Meistern aller Level ist Kern des Spiels. Bedürfnis stark erfüllt.
* **Power:** Die Charaktere wachsen nicht in ihrer Macht, haben aber Tools und Fähigkeiten. Leicht erfüllt.
* **Fantasy:** Die Märchennarrative liegt ebenfalls im Kern des Spiels. Dieses Bedürfnis ist stark erfüllt.
* **Story:** Die Story erfindet das Rad nicht neu, ist aber vorhanden und funktioniert. Leicht erfüllt.
* **Design:** Es gibt keine Möglichkeiten für den Spieler, seine Persönlichkeit in das Spiel zu tragen und sich zu entfalten. Nicht erfüllt.
* **Discovery:** Das Finden von Lösungen durch Experimentieren (_Tinker. Experiment._) mit der interaktiven Physik ist Kern des Spiels, damit ist dieses Bedürfnis stark erfüllt.

## Vergleich zu "Trine"

Die Unterschiede zu Trine sind folgende:

* **Community** ist nicht erfüllt (war leicht erfüllt).
* **Challenge** ist erfüllt (war leicht erfüllt).
* **Power** ist leicht erfüllt (war erfüllt).

Wir erkennen die Fokussierung des Spiels auf die physikbasierten Puzzles und die Streichung der Gegner. Alle stark erfüllten Bedrüfnisse werden direkt gespiegelt, was unser Ziel war.

# Plattform

Trine wurde für den PC entwickelt und schließlich auf das PlayStation Network geportet. Aus dem Post Mortem geht hervor, das das Fehlen von Online Multiplayer schon ein sehr früher Kritikpunkt des Spiels war, besonders da der lokale Co-op den Wunsch nach Online Co-op katalysierte.

Die Portierung auf PSN war aufgrund von Publisherproblemen, Delays und unterschiedlichen Preisen ein Misserfolg. Besonders der lokale Co-op kommt auf Konsolen besser als auf dem PC - einfach, weil an einer Konsole statistisch häufiger mehrere Controller angeschlossen werden als an PCs. 

Statistisch ist der durchschnittliche Gamer 35 Jahre alt und 54% der Gamer spielen auf dem PC, besonders auf Laptops. In dieser Altersgruppe wohnt eine Nostalgie für Oldschool Games, welche Trine durch ihre Inspiration durch und ihr Marketing mit Blizzards _The Lost Vikings_ aufgreifen konnte. 

Die Zielgruppe für Jump'n'Runs sind traditionell zwar die Konsolen, jedoch sehen wir den Kern des Spiels im Puzzle und Adventure, wodurch der Zielgruppenbias entfällt. Trines Steuerung ist laut dem Game Manual für Maus und Keyboard designed worden. Unser Prototyp hat keine Multiplayerfunktion, weder lokal, noch Co-op. Daher und aus dem Wissen, dass uns sämtliche Tools zur Entwicklung auf dem PC zur Verfügung stehen, entscheiden wir uns dafür, den Prototypen für den PC allein zu entwickeln. Ein späterer Port auf Konsolen ist jedoch durchaus denkbar.

# Persona(s)

Aus den obigen Erkenntnissen leiten wir eine Persona mit Uses of Tech und Bedürfnissen ab. "Findet er gut" und "Findet er nicht gut" sind Stichpunkte, die in Reviews oft auftauchten.

## Timothy Rine

![](https://imgur.com/CLOmoJu.png)

**Alter:** 35

**Geschlecht:** männlich

Timothy ist Gamer und zockt auf seinem Laptop. Er sucht nach einem Spiel, das seinen PC nicht überfordert, bei dem er sich gedanklich aus dem Alltag entfernen kann und das ihn mental heraus- aber nicht überfordert.

### Findet er gut:

* Das Gefühl ein schweres Rätsel gelöst zu haben und endlich weiter zu kommen.
* Wenn er sich beim Zocken entspannen kann.
* Wenn er merkt, dass er in einem Spiel besser wird.

### Findet er nicht gut:

* Wenn er, um ein Rätsel zu lösen, googlen muss.
* Wenn Rätsel seinen Intellekt beleidigen.
* "Stumpfes Rumgeslashe".