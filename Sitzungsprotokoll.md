# Woche 1

## 16.10.2018

### Quick Summary:

Gruppe eingeteilt, Wiki aufgesetzt, Spiel ausgesucht, Recherche zum Spiel und Spielanalyse gemeinsam.

### Dokumentation:

Nach der Gruppeneinteilung, mussten wir uns für ein Spiel entscheiden. Die Tier 1 & 2 Games haben wir abgewiesen, aus dem einfachen Grund, dass wir im Team sehr ergeizig sind und uns selbst herausfordern wollen. Schlussendlich haben wir uns für Trine entschieden, weil 2 Teams schon CounterSpy sich ausgesucht haben. In diesem Modul haben wir die Möglichkeit eine 3D-Game Engine zu nutzen und deshalb schien Dark Matter auf dem ersten Blick sehr uninteressant, weil es vom codemäßigen Aufwand nicht he­r­aus­for­dernd erschien. Daher fiel die Wahl auf Trine, weil wir hier eine Physik-Engine nutzen können um das Spiel zu klonen. 

Nachdem wir uns für Trine entschieden hatten, hatten wir uns die Trine Enchanted Edition auf Steam besorgt. Diese Edition beinhaltete einmal die Remastered Version des Spiels, welche die Trine 2 Engine nutzte und die Original Version des Spiels von 2009.

### Erste Eindrücke des Spiels nach den ersten +-20min Gameplay:

Das Spiel fängt grundsätzlich mit Cutscenes und Narration an um den Spieler in die Welt von Trine einzubinden.
Der Schritt des Spiels wird über eine Weltkarte aufgezeichnet, aber diese Weltkarte fungiert nicht als Hub-World. Desweitern gibt es nichts im Spiel was als Hub-World fungiert, sodass ein Replay eines Levels nicht möglich wäre ohne den Spielstand zu löschen. Diese Designentscheidung macht jedoch Sinn, wenn man im Kopf behält das dieses Spiel ein Märchen ist, sodass das Wiederspielen eines Levels narrativ unsinnig wäre.

Die Steuerung des Spiels ist sehr simple und nicht alt zu komplex. Da es sich um einen Jump & Run handelt, kann der Spieler sich links und rechts bewegen. Mit den Tasten 1,2,3 werden die Charaktere immer gewechselt und mit Left- und Rightclick die Fähigkeiten des jeweiligen Charakters ausgeführt. Die UI hat einen recht simpleres Design, welches die Health- und Manabar von allen Charakter gleichzeitig anzeigt und highlightet mit welchem Charakter gespielt wird.

Intuitiv versteht man welche Rolle jeder Charakter im Spiel haben soll. Der Ritter ist der Charakter, der sich um den Hack & Slash Aspekte des Spiels kümmern soll. Der Magier beeinflusst die Welt mit seinen Fähigkeiten und die Diebin ist ein mobiler Charakter mit Angriff.

Die Gegner sind für die Abwechselung zum Puzzle Element des Spiels da. Man merkt das in den ersten Leveln der Hack & Slash Part des Spiels umgehen kann, indem man an einfach durch das Level durchsprintet. Wodurch der Hack & Slash in den ersten Level vielleicht unnötig sind.  

Man hat aber das Gefühl, dass am Gameplay etwas fehlt oder eher unvollständig ist.
Nach weiterer Recherche konnten wir ein Postmortem, welches die ganze Entwicklung des Spiels als chaotisch beschreibt, gefunden. 


## 17.10.2018

Erster Betreuter Kontakt.

### Folgende Aufgabenstellung erhalten:

1. Analyse verfeinern & schriftlich
2. Core Gameplay Mechanik nach Kim Charmie zu definieren (Zwiebel) 18.10.
3. Entscheidungskriterien für Spielwahl begründen
4. Machbarkeit und Potentialanalyse + persönliche Wünsche/Rolle
5. Feature Set + Mind Map + ggf. Reduktion
6. Papierprotoyp
7. Entscheidungswege/Kompetenzen klären + Stakeholder
8. Zielgruppe/Persona(s) entwickeln

Besprechung für Folgetag, Mittagessen im Hans im Glück ;)
Materialien von Herrn Maltry besorgt (Stromleisten & Monitore) und eigene (Whiteboard, Marker, Wischer).

## 18.10.2018

### Quick Summary:

Aufgaben 1-5 wurden gemeinsam bis auf die persönlichen Teile der Aufgaben bearbeitet. Analyse, Core, Feature Set und Mind Map wurden als vorläufig markiert, da Recherche noch nicht abgeschlossen ist. Es wurde das Ziel gesetzt, bis Montag das Spiel durchgespielt und eine detailliertere Analyse des Spiels fertiggestellt zu haben. Wenn notwendig, werden Core, Feature Set und Mind Map daraufhin angepasst.

### Dokumentation:

Wir erstellten eine erste Version des Kim Charmie Schalenmodells, indem wir der Meinung sind, dass die Core Mechanik die Jump&Run, Physik und Puzzle Aspekte des Spiels sind. Fähigkeiten, Gegner töten (Hack&Slash), Charakter wechseln, Charakter Death/Checkpoint, Collectibles in Form von Mana/Health und Bosse nur sekundäre Mechaniks wären. Einen Progress im Spiel erlangt man nur, indem man das Ende der Level erreicht, Collectibles in Form von PowerUps oder Erfahrungspunkte einsammelt oder sich auflevelt und Fähigkeiten freischaltet.

![](https://imgur.com/uwTyuWz.png)

Das Narrative in dem Spiel wäre eine Märchengeschichte, die in einem Fantasy-Mittelalter Setting abläuft. In welches 3 Helden im Trine gefangen sind und versuche durch eine Horde von Untoten durchzukämpfen mit dem Ziel das Trine zu lösen.

Wir stellten uns die Frage wie wir als Team brauchen um eine Klonumsetzung des Spiel Trine umzusetzen. Dies unterteilen wir in 3 große Punkte, die wir benötigt, damit die Umsetzung wäre. Die Punkte sind in dem Fall Technologie, Kreation und Gestaltung. Bei Technologie haben wir 3 Engines verglichen und argumentiert warum wir uns für Unity entschieden.

Mit dem Schalenmodell von Kim Charmie haben wir zusammengefasst, aus welchen Mechaniken Trine besteht und stellten uns die Frage was Trine überhaupt zu Trine macht. 

Im Gestaltungsteil haben wir nochmal bewusst erläutert, dass das Spiel für unsere Art Fähigkeiten schon sehr ist, jedoch sind wir der Meinung, dass die Essenz des Spiels auch ohne hohe Qualität der Assets erreicht werden können. 

Desweitern entschieden wir uns für einen Vertical Slice, da wir für den Klon jedes notwendige Feature in einer Demo einbauen wollen, die Trine als Trine ausmacht. Das ist nur mit dem Vertical Slice möglich wenn wir Gameplay, Art, usw… in Form von einer Demo darstellen wollen.

Für die erste Mind Map Version haben wir eine simplere Version zusammengesetzt, damit wir die wichtigsten Hauptpunkte schon zusammenhaben und die Beziehungen zwischen den wichtigsten Haupt- und Unterpunkten darstellen können. Gefolgt von einer Reduktion der Map Mind, wo nach unserer Interpretation Trine immer noch Trine ist, wenn der Hack & Slash Aspekt des Spiels mit allen beziehenden Hack & Slash beziehende Elemente (Mana,Exp,PowerUp,Inventory,usw) komplett wegfallen. Diese Mind Map wird in den kommenden Tagen noch verändert und erweitert.




![](https://i.imgur.com/kjRq0q0.jpg)

## 19.10.2018

Erhebliche Reduktion der vorläufigen Feature Set Mind Map.

![](https://imgur.com/Wpn2PUD.jpg)

Übriggeblieben sind einzig und allein die Game World mit ihrer Physik und die darauf basierten Puzzles, und Character samt Fähigkeiten und Toolkitwechsel. Das Toolkit wurde verallgemeinert.

Der obere Teil des Baumes wurde detaillierter ausgearbeitet und für sich reduziert.

### Dokumentation:

Die Reduktion Mind Map vom letzten Tag wurde nochmal erweitert, indem wir mal die Charakter durch ihre Funktion im Spiel ersetzt haben. Der Ritter ist im Grunde der Charakter im Spiel, der die Angriffe tanken soll mit seinem Schild und dementsprechend leben soll. Die Diebin ist dementsprechend für die schnelle Mobility im Level zuständig und der Magier für die Game World Manipulation. Mit der neuen Definition von dem Toolkit haben wir Trine so runtergebrochen, dass was Trine ausmacht eigentlich nur das physikbasierte Puzzle, 2.5D Slidescroller Jump&Runner und das Medium mit den unterschiedlichen Toolkits ist. 

Mehrere Levels sind nur notwendig für das Abenteuer der Story. Die Anzahl der Levels machen Trine nicht zu einem anderen Spiel, sondern dienen nur Progress Punkte im Spiel, in welches der Spieler mit der Zeit immer mehr Fähigkeiten bekommt für ein mehr abwechslungsreiches Gameplay. Aber ob der Spieler am Anfang alle Fähigkeiten oder erst im Laufe des Spiels freischaltet, macht keinen Unterschied in den Aspekt, da Trine im Grunde ein Spiel ist, wo der Spieler ein Medium kontrolliert mit unterschiedlichen Fähigkeiten. 

Wenn man das Spiel spielt wird man sofort in die Märchennarrative eingebunden, jedoch ist der sense of wonder Effekt zu der Welt das wichtigere, was Trine interessant macht. Die Narrative ist nur oberflächlich und unterstützt nur dieses sense of wonder.
Da wir die Gegner sowie die Fallen rausgenommen haben, ist es nicht mehr essensiel für die Charaktere eine Lebensanzeige zu haben, weil ein Charakter-Death nicht mehr möglich wäre.



![](https://i.imgur.com/vJovq3D.png)

Physik/Puzzle wurde detaillierter unterbrochen und dazu wurde wieder eine Reduktion gemacht.

Zu allererst haben wir Physik in 3 Punkte unterteilt; Gravity, Mass und Velocity. Gravity ist offensichtlich, da dies ein physikbasierendes Spiel ist, wirkt auf jedes Objekt die Schwerkraft. Masse und Geschwindigkeit sind vom Game World Manipulation Toolkit/Gravity erkennbar. Die Objekte haben eine Trägheit wenn die manipuliert werden mit dem Magier Charakter.

Da wir vorhin festgestellt haben, dass der Wizard im Grunde der Charakter für die Game World Manipulation verantwortlich ist, ist es für das Spiel nicht wichtig ob man eigene Objekte beschwört oder nicht. Der wichtige Punkt dabei ist es, dass der Spieler mit dem Charakter Objekte in der Welt manipulieren kann. Ein Objekt in die Welt zu setzen und manipulieren oder ein Objekt in die Welt zu beschwören macht in der Hinsicht kein Unterschied für das Gameplay und Trine aus.

Objekt Typen von Door oder ein Objekt zerstörbar ist oder nicht, sind in einem physikbasierten Spiel semi-wichtig. Jedoch benutzt Trine dieses Doors um das Puzzle nur ein bisschen abwechslungsreicher zu machen. Die sind jedoch nur ein Teil des Puzzles und beinhalten in der Hinsicht nichts Neues/Außergewöhnliches, die das Puzzle in Trine interessanter oder spezieller machen. 

Es gibt verschieden Oberflächen, die die Mobility der Diebin einschränken, weil der Grappling Hook die Oberfläche nicht greifen kann. Aber da der Diebin als Mobility runtergebrochen wurde, aber die Mobility muss nicht so definiert sein wie in Trine. Man kann die Mobility anders implementieren und einschränken ohne die Oberfläche dazu verwendet werden müssen um den Spieler an seiner Mobility einzuschränken.

Schlussendlich sind nicht jedes bewegliche Objekt notwendig, weil Planks sowie Karussell durch einfachere Objekte wie Cubes und Waagen ersetzt werden können ohne das Gefühl an Trine zu ändern.


### Erstellung des Papierprototypen

Wir haben einen ersten Papier-Prototypen erstellt, der unser Mind Map simulieren soll. In dieser Version ist es gibt es nur physikbasierende Puzzles mit den Toolkits und versuchen zu schauen ob dieser Prototype ein Trine-Feeling von sich gibt.

![](https://i.imgur.com/eUSEsyk.png)

Während des Durchspielens des Papierprototypen fiel uns auf, dass das Toolkit "Body" nicht mehr nötig ist, es wurde also gestrichen. Überlegungen wurden angestellt, ob der Klon dem Typ "Body" neue Funktionalität geben könnte. Recherche fand diesen Design-Flaw auch in Trine, was uns zeigte, dass wir auf dem richtigen Weg sind.

Bei weiterem Durchspielen haben wir unsere Entscheidung, Gegner und Fallen (Projektile, Spikes, etc) herauszunehmen nochmal überdacht. Wir sind immer noch nicht der Meinung, dass sie essenziell für das Spiel sind, sie machen das Spiel jedoch viel interessanter. Bei Wiedereinführung müsste der Charakter auch wieder Lebenspunkte besitzen. Weitere Tests sind nötig, nach der detaillierteren Analyse werden wir uns diese Frage erneut stellen.

Danach wurde die Zielgruppe nach Bartle erstellt.

# Woche 2

## 22.10.2018

### Spielanalyse:

Für die detaillierte Spielanalyse haben wir uns gefragt ob wir die einfach Information aus Wiki übernehmen können, indem wir das Wiki verlinken oder es "abschreiben" sollen. 
Wir haben uns dazu entschieden die Kerninformation runterzuschreiben und daraus die Featureliste zu erweitern, Mind Map dementsprechend anpassen falls nötig und tiefere Spielanalyse zu haben.

***


Nachdem das Wiki von Trine für die ausführliche Analyse verwendet wurde, haben wir ein Trine Manual gefunden, was dieses Analyse nochmal ergänzt. Mit dieser ausführlichen Analyse haben wir dann die Featureliste erweitern bzw. ergänzt und unser Kim Charmie Schalenmodell nochmal bearbeitet, weil uns auffiel dass Hazard komplett fehlte. Daraus konnten wir endlich die Begründungen in der Feature Liste verfassen, warum einzelne Punkte in den Bereichen liegen.

Währenddessen wurde das Anfangsdesign einer Webseite schon erstellt, welche mit der unser Wiki-Seite verbinden ist. Weitere Bearbeitung der Webseite erfolgen in den kommenden Tagen.

Schlussendlich wurde ein Pitch zu Trine verfasst.

### Pitch (IST):

_Trine erzählt ein Märchen – von drei Helden, auf magische Weise gefangen in einem Körper, auf ihrer Quest ihr Königreich aus den Fängen der Untoten Armee zu befreien, das Gleichgewicht von Gut und Böse wiederherzustellen und den Zauber zu brechen, der ihre Seelen miteinander verbindet. Um diese Quest zu erfüllen müsst ihr als Spieler alle drei Helden steuern und ihre unterschiedlichen Fähigkeiten dazu benutzen, nicht nur um Skelette und Monster mit purer Gewalt zu zerkloppen, sondern auch um mit Hirn die völlig physikbasierten Rätsel auf möglichst kreative Weise zu lösen. Schwingt ihr euch mit einem Enterhaken wie Spiderman über die Schlucht, beschwört ihr eine Brücke mit eurer Magie oder rennt ihr in voller Rüstung mit dem Kopf durch die Wand? Die Wahl steht euch frei, tobt euch aus._

### Pitch (SOLL):

_Unser Spiel erzählt ein Märchen – von Helden, auf magische Weise gefangen in einem Körper, auf ihrer Quest den Zauber zu brechen, der ihre Seelen miteinander verbindet. Um diese Quest zu erfüllen müsst ihr als Spieler alle Helden steuern und ihre unterschiedlichen Fähigkeiten dazu benutzen, die völlig physikbasierten Rätsel auf möglichst kreative Weise zu lösen. Schwingt ihr euch mit einem Enterhaken wie Spiderman über die Schlucht, beschwört ihr eine Brücke mit eurer Magie oder rennt ihr in voller Rüstung mit dem Kopf durch die Wand? Die Wahl steht euch frei, tobt euch aus._

## 23.10.2018

### Vorlesung

In der Vorlesung wurde 2 Arten von Pitches präsentiert:

Pitch (IST)
* Ein Pitch, welches die Core Mechanik des Original Spiels preisgeben soll

Pitch (SOLL)
* Ein Pitch, welches die Essenz des Original Spiels in einem Klon wiedergeben soll.

### Aufgaben von heute
1. Erweiterung von Logline zu Tagline
2. Unternehmen Namen, Slogan und Game Namen festsetzen
3. Vision (persönliche Wünsche) -> Ziele + Massnahmen
4. PBS + WBS erstellen
5. Zeitschätzung ("Aus dem Bauch")
6. Priorisierung nach MosSCow

Die ausführliche Analyse wurde erweitert, indem die Computer Steuerung von Trine hinzugefügt wurde.

Der Artikel zur Zielgruppe wurde ergänzt, aber wir uns entschieden, dass wir das Bartle Model nochmal neu anpassen mussten, weil es sinnvoller ist, dass der Explorer-Typ mehr eingebunden wird. Der Grund bezieht sich auf den Aspekt, dass der Spieler mit der Welt in mehreren Möglichkeiten interagieren kann (z.B. Puzzles mit verschiedenen Methoden erfolgreich meistern).

Die Mind Map wird mithilfe von yEd erstellt und nachher ins Wiki eingetragen. 
 

## 24.10.2018

In der Gruppensitzung wurde unsere Feature Liste anhand von der Mind Map präsentiert. Dabei wurde uns hingewiesen, dass die Obstacles keine Unterklasse von Hazards sind. Sondern ein eigener Ast, der von Puzzle abgeleitet wird, ist. Desweitern müssen Punkte wie Action, 2.5D Sidescroller usw. (Genre) aus der Mind Map entfernt werden, weil Genres keine Features sind.

Obstacles wurde in den einzelnen Teilen wie Moving, Stationary, Rotating und Pivoting untergebrochen. Jedoch der wichtigere Punkt, der in der Mind Map fehlt, sind die unterschiedlichen Puzzletypen. Die Unterteilung in Moving, Stationary, Rotating und Pivoting ist schön und gut, aber darunter kann man sich kein Puzzle vorstellen.

Zielgruppe/Persona Analyse muss nochmal bearbeitet werden, da wir den Fehler begangen einen Persona erstellten ohne jedliche Begründung/Quellen, die unsere Aussagen nachweisen. Desweitern müssen wir die Plattform betrachten, für welche Trine entwickelt wurde und warum wir für eine gewisse Plattform entwickeln wollen.

***

Die Erweiterung der Logline zur Tagline vom Original Trine wurde recherchiert und in der Wiki eingefügt. Bei der Tagline haben wir verschiedene Versionen gesehen. Eine Version kommt aus der Press-kit auf der offiziellen Frostbyte-Seite, eine PS3 Version und eine aus der CD PC (Steam) Version.

Wir haben uns für ein  Teamname festgelegt und wir nennen uns **Team GG** und mit dem folgenden Slogan "**works>looks;**".

Schlussendlich für die Namensgebung haben wir etliche Name für unser Klon wie Trinkety, Trinitoy, usw... 

Jedoch haben wir uns für den temporären Namen "**Manikins**" festgesetzt.

***

Erstellen unserer Vision

### Vision

Unsere Absicht ist es, ein Spiel zu kreieren, welches unser Wachstum als Game Developer während der Entwicklung antreibt und danach im persönlichen Portfolio als Meilenstein dokumentiert. 

### Ziele

* Gute Programmierkenntnisse in einer 3D-Engine erlangen, Routine aufbauen
* Grundkenntnisse in 3D-Modelling erlangen
* Erfahrungen in agilem Projektmanagement sammeln
* Das Modul gut bestehen

### Maßnahmen 

* möglichst viel Übungszeit in die ausgewählte Engine investieren
* Crashkurse in 3D-Modelling-Programmen besuchen
* keine Skrupel vor Fehlern, aktiv bohren und herausfordern
* Modulhandbuch nicht außer Acht lassen

## 25.10.2018

Mind Map wurde nach den gestrigen Feedback geupdatet.
* Obstacles von Hazards trennen und an Puzzle anbinden
* Genre: 2.5D Sidescrollers, Action, Puzzle, Adventure, Jump'n'Run entfernt
* Objekte werden die Blöcke in Gewicht umgeändert, somit werden die Holz und Stein in Gewichtstypen unterteilt. Somit ist jedes Objekt (außer Schlüssel) mit den Eigenschaften Gewichtstypen, Größen und (nicht-)gekettet gekennzeichnet werden.

Pick-up Health müssen im Spiel bleiben, ohne dieses Item haben wir ein Hardcore Puzzle Game, wo jeder Treffer von einer Falle zum Instant-Tod führt. Trine ist aber kein Hardcore-Puzzle Spiel, sondern ein Spiel, in welches der Spieler entspannt durch das Spiel spielt

### Erstellung der PBS

Unserer PBS wird sofort aus unserer reduzierten upgedaten Mind Map hergeleitet. (Genres verfallen schon in unserer reduzierten Mind Map, aber Genre hat in der PBS allgemein nichts zu suchen, da Genre keine Arbeit verlangen)

### Erstellung der WBS 

**WBS Legende**
 
* **Rote --> Must**
* **Gelb --> Should**
* **Grün --> Could**
* **Grau --> Wont**

## 26.10.2018

Während der Entwicklung der WBS ist uns aufgefällt, dass bei uns noch ein paar Elemente/Features gefehlt. Diese Feature wurden im WBS hinzugefügt und wurde dementsprechend sofort nach WBS erweitert.

* Enviroment wurde eingeführt, diese umfasst das Design der Game World (Skybox / 3D-Umgebung)
* Flamethrower erweitert, da das Gerät Flamethrower und das Projectile vom Flamethrower unterschiedliche Funktionen haben.
  * Flamethrower Projectile müssen spawnen, Schaden bei Collision zufügen und dementsprechend sich irgendwann selbst
zerstört.
* Unter Objects(use items) kam der neue Oberbegriff Tragbare Objekte dazu, weil die folgende Punkte tragbar sind:
  * Kugelförmiger Schlüssel
  * Gewicht
* Einfügen vom Oberpunkt Plattform, ein wichtiger Punkt, den man bei einem Jump'n'Run Spiel vergessen haben
  * Stationäre  (feste Plattformen)
  * An Drehgelenk (sich drehende Bretter)
  * An Kette (Die Plattformen werden an Ketten aufgehängt und können nach der Physik schaukeln)
* Trigger sind Parts eines Puzzles, die das Hindernis Door öffnen
  * Switch 
  * Lever
  * Button
  * Keyhole
* Door sind entfernbare Hindernisse, nachdem der Spieler einen Trigger auslöst oder ein Pendel / Objekt mit genug Masse die Stone Wall zerstört.
  * Stone
  * Steel
* Bei Menus kommt ein zusätzlicher Unterpunkt Game Over dazu
  * zum Hauptmenu (Vom Game Over screen wieder zum Hauptmenu)
  * zum letzten Checkpoint (Vom Game Over screen zum letzten Checkpoint)
* Knight bekommt die weitere Funktion "Schieben"
