# Pipeline

![](https://imgur.com/1ocM4LS.png)

Der Workflow für die Asseterstellung richtet sich nach folgenden Schritten:

1. **Dummymodell erstellen:** Zuallererst wird ein Dummymodell erstellt. Durch das Dummymodell wird die Funktionalität im Prototypen implementiert und die Größenskalierung festgelegt.

2. **Concept Art:** Nun wird 2D-Concept-Art für das Asset erstellt. Aus mindestens 2, besser 3 Varianten wird sich in der Gruppe für eine Variante entschieden. Kann dadurch keine Entscheidung erzielt werden, entscheidet die Person, die das Asset modelliert und animiert.

3. **Modelling & Texturing:** Nun wird das Asset modelliert und texturiert. Das fertige Modell wird der TD übergeben.

4. **Animation, Sound, Polishing:** Falls nötig, wird das Asset nun animiert, mit Sound versehen oder anderweitig gepolished. Das fertige Asset wird nun der TD übergeben. _Schritt 4 eines Assets findet erst statt, wenn alle Schritte 1-3 aller Assets derselben Priorität erfüllt wurden._

# Polygon-Count

Maximal 1000 Polygone pro Asset. Charaktermodels bis zu 5000 Polygonen.

# Asset List

## Menu Button

* **Models:**
  * 2D-Grafik
* **Effekte:**
  * Highlight
* **Sounds:**
  * Hover
  * Click
* **Animationen:**
  * keine

Hiermit ist die Grafik, das Aussehen der Buttons in jedem Menü gemeint. Der textuelle Inhalt wird in Unity eingefügt. Sein Aussehen soll sich an Buchstaben-Holzwürfeln orientieren.

![](https://imgur.com/ijcTg8Z.png)

## Hauptmenü

* **Models:**
  * 2D-Hintergrund
* **Effekte:**
  * keine
* **Sounds:**
  * Theme-Song
* **Animationen:**
  * keine

Das Hauptmenü begrüßt den Spieler bei Starten des Spiels. Im Hintergrund soll das Level sichtbar sein, jedoch aus einem anderen Blickwinkel als im Spiel selbst. Ein Rendering der Spielwelt bietet sich hier an. Es besteht aus dem Game Logo und 4 Buttons.

## Credits

* **Models:**
  * 2D-Hintergrund
  * Text
* **Effekte:**
  * keine
* **Sounds:**
  * keine
* **Animationen:**
  * keine

Die Credits bestehen aus einer verschwommenen Version des Hauptmenü-Hintergunds, auf die der Credit Text gelegt wird.

## Game Over

* **Models:**
  * 2D-Hintergrund
* **Effekte:**
  * keine
* **Sounds:**
  * Sad Fanfare
* **Animationen:**
  * keine

Der Game Over Screen zeigt die zerstörten Spielercharaktere.

## Charakterwechsel-Effekt

* **Models:**
  * keine
* **Effekte:**
  * Wolkige Explosion
* **Sounds:**
  * "Puff!"
* **Animationen:**
  * keine

Eine wolkige Explosion verdeckt die Charaktere im Moment des Charakterwechsels. Hierdurch wird der plötzliche Wechsel des Cahraktermodels retuschiert und die Immersion gewahrt.

## Räuber

* **Models:**
  * Charakter
  * Slingshot
  * Slingshot-Projektil
  * Grappling Hook
* **Effekte:**
  * keine
* **Sounds:**
  * keine
* **Animationen:**
  * Laufen
  * Springen
  * Schießen

Der Körper des Räubers besteht aus der Grundform "Zylinder". Seine Detailfarbe ist ein sattes Grün. Er soll eine stark abstrahierte Form von Robin Hood darstellen. Er besteht, wie alle Charaktere, nur aus Grundformen. Nichtfarbige Elemente zeigen eine einfache, helle Holztextur.

![](https://imgur.com/OuxnOSS.png)

Die Slingshot ist die primäre Waffe des Räubers. Sie verschießt kleine Bauklötze.

![](https://imgur.com/4pWg2TJ.png)

Der Grappling Hook ermöglicht dem Räuber, für andere unerreichbare Plätze zu erreichen. Er kann sich damit wie Spiderman über Schluchten schwingen oder an Wänden hinaufklettern. Er besteht aus einer Schnur und einem Haken.

![](https://imgur.com/cKeiJhv.png)

Die Lauf- und Sprunganimation soll an Rayman erinnern und bedient sich der Absenz von Gliedmaßen.

In der Schussanimation zieht der Räuber seine Schleuder, zieht und lässt los.

## Ritter

* **Models:**
  * Charakter
  * Schild
* **Effekte:**
  * keine
* **Sounds:**
  * Block (Feuerballexplosion)
* **Animationen:**
  * Laufen
  * Springen
  * Tragen

Der Körper des Ritters besteht aus der Grundform "Kugel". Seine Detailfarbe ist ein sattes Rot. Das Cahraktermodel hat nur eine Hand, da die zweite Hand Teil des Schildes ist. Er trägt einen roten Helm.

![](https://imgur.com/AIz2XUX.png)

Mit seinem Schild kann der Ritter Feuerbälle blocken. Es hat dieselben Grundfarben wie der Ritter. Das Schild und die Hand, die es trägt, teilen sich ein Modell.

![](https://imgur.com/6MBn9Hl.png)

## Zauberer

* **Models:**
  * Charakter
  * Box
* **Effekte:**
  * Levitation
  * Conjuration
* **Sounds:**
  * Levitation
  * Conjuration
* **Animationen:**
  * Cast

Der Körper des Zauberers besteht aus der Grundform "abgeschnittener Konus". Seine Detailfarbe ist ein sattes Blau. Er trägt einen großen, blauen Zauberhut.

![](https://imgur.com/p5JPeqz.png)

Der Zauberer kann eine Box beschwören. Diese Box dient als interaktives Objekt und kann bewegt, getragen und levitiert werden.

![](https://imgur.com/0Pjzqdn.png)

Die Zauber des Zauberers sind in Form von hellblauen, glitzernden Wolken sichtbar. Die Beschwörung der Box verursacht eine kleine Explosion dessen, ein Puffen. Levitation verursacht einen gleichmäßigen Nebel um das Objekt und hinterlässt eine glitzernde Spur.

In der Zauberanimation hält der Zauberer seine Hände nach oben.

## Heiltrank

* **Models:**
  * Heiltrank
* **Effekte:**
  * Heal
* **Sounds:**
  * Heal
* **Animationen:**
  * keine

Der Heiltrank ist ein Pickup Item, welches den aktiven Spielercharakter heilt. Es sieht aus wie ein Heiltrank, angelehnt an RPGs. Bei Aufsammeln gibt ein roter Glitzernebel samt passendem Sound Feedback.

![](https://imgur.com/dbxVb7R.png)

## Plattformen

* **Models:**
  * Holzbaustein, in rot, blau, grün, gelb, türkis, lila, farblos (Holztextur)
* **Effekte:**
  * keine
* **Sounds:**
  * keine
* **Animationen:**
  * keine

Die Plattformen sind farbige (lackierte Holzbauklötze) oder mit einer einfachen Holztextur versehene Quader. Sie dienen als interaktive Objekte und sind Hauptbetandteil der physikbasierten Rätsel.

![](https://imgur.com/3WcrAs7.png)

## Holzperle an Schnur

* **Models:**
  * Holzperle mit Schnurknoten
* **Effekte:**
  * keine
* **Sounds:**
  * keine
* **Animationen:**
  * keine

Die Holzperle an der Schnur dient als realistisches Verbindungsglied zwischen einem Holzbaustein und einer Verbindungsschnur. Es soll der Eindruck erweckt werden, die Schnur ginge durch den Holzbaustein hindurch und würde durch die Perle und einen Knoten an Ort und Stelle gehalten werden.

![](https://imgur.com/vmiY9sV.png)

## Schnur

* **Models:**
  * Schnur
* **Effekte:**
  * keine
* **Sounds:**
  * keine
* **Animationen:**
  * keine

Die Schnur ist Teil des Pendelrätsels und verbindet eine Plattform mit einem schweren Gewicht.

![](https://imgur.com/02cHWyq.png)

## Gewichte

* **Models:**
  * Alphabet-Holzwürfel in 3 Varianten
  * Metallgewicht
* **Effekte:**
  * keine
* **Sounds:**
  * keine
* **Animationen:**
  * keine

Es gibt 2 Arten von Gewichten, leicht und schwer. Das leichte Gewicht dient primär als Stufe und als Objekt, welches auf einer Druckplatte platziert wird, um sie auszulösen. Sie richten sich nach Alphabet-Holzwürfeln.

![](https://imgur.com/nhU9xvc.png)

Die schweren Gewichte haben die Zusatzfunktion, dass sie geworfen oder an Pendeln zerstörbare Legowände einreißen können. Sie sehen aus wie schwere, metallene Gewichte aus Cartoons.

![](https://imgur.com/RFCx2QH.png)

## Türen

* **Models:**
  * Buch
  * Legowand aus einzelnen Bausteinen in rot, gelb, grün und blau
* **Effekte:**
  * keine
* **Sounds:**
  * keine
* **Animationen:**
  * keine

Es gibt 2 Arten von Türen, zerstörbare und jene, die durch einen Auslöser geöffnet werden. Zerstörbare Wände bestehen aus vielen, einzelnen Legosteinen aus Plastik.

![](https://imgur.com/zHgXg21.png)

Ausgelöste Türen werden durch Bücher dargestellt.

![](https://imgur.com/NJDIpaX.png)

## Auslöser

* **Models:**
  * Druckplatte, rot
  * Button, grün
* **Effekte:**
  * keine
* **Sounds:**
  * "Click!"
* **Animationen:**
  * keine

Es gibt 2 Arten von Auslösern: Druckplatten und Buttons. Beide Auslöser dienen dazu, ihre zugehörige Tür zu öffnen.

Druckplatten werden dadurch ausgelöst, dass ein Gewicht beliebiger Form auf ihnen platziert wird. Sie liegen auf dem Boden auf.

![](https://imgur.com/fScLrFS.png)

Buttons sind ähnlich wie Druckplatten, jedoch hängen diese vertikal an der Wand. Sie werden durch Beschuss ausgelöst. Ihre Farbe ist Grün, dass sie intuitiv mit dem Räuber in Verbindung gebracht werden.

![](https://imgur.com/5D5zlr1.png)

## Spikes

* **Models:**
  * Bleistift-Spikes
* **Effekte:**
  * keine
* **Sounds:**
  * "Stab"
* **Animationen:**
  * keine

Spikes sind gefährliche Objekte, die der Spieler nicht berühren darf. Fällt er in Spikes, nimmt er Schaden. Spikes können auch an Wänden platziert werden. Sie sehen aus wie Bleistiftspitzen oder andere, scharfe Gegenstände, vor denen sich Kinder fernhalten sollten.

![](https://imgur.com/23abdnO.png)

## Flammenwerfer

* **Models:**
  * Flammenwerferrohr
  * Feuerball
* **Effekte:**
  * Feuerballexplosion
* **Sounds:**
  * keine
* **Animationen:**
  * keine

Der Flammenwerfer spuckt in regelmäßigen Abständen einen Feuerball in eine Richtung. Dieser Feuerball verursacht schaden und kann geblockt werden. Er kollidiert mit der Umgebung, dem Spieler oder seinem Schild und wird dadurch zerstört.

Der Feuerball explodiert bei Zerstörung in einer feurigen Explosion.

![](https://imgur.com/dsofGq9.png)

## Lava

* **Models:**
  * Lava
* **Effekte:**
  * Lighting, rot-orange
* **Sounds:**
  * keine
* **Animationen:**
  * Flüssigkeitsverhalten

Die Lava ist die omnipräsente Gefahr des Spiels. Sie soll extrem auffällig sein und in einem hellen rot-orange aufleuchten.

![](https://media.giphy.com/media/QIPSaFqygVJXa/giphy.gif)

## User Interface

* **Models:**
  * 2D-Charakterportraits, Ritter, Räuber, Zauberer
  * 2D-Rahmen für Gesundheitsbalken
* **Effekte:**
  * keine
* **Sounds:**
  * keine
* **Animationen:**
  * keine

Das User Interface besteht aus 3 Cahrakterportraits und grünen Gesundheitsbalken. Der aktive Charakter wird gehighlightet, tote Charaktere werden ausgegraut.

![](https://imgur.com/a9QPF9o.png)

## 3D-Umgebung

Die 3D-Umgebung ist das Kinderzimmer. Objekte der 3D-Umgebung sind nicht rechtwinklig, haben jedoch eine Ebene Oberfläche, um ihren Plattformcharakter nicht zu stören.

### Wand

* **Models:**
  * Wand mit Tapete
* **Effekte:**
  * keine
* **Sounds:**
  * keine
* **Animationen:**
  * keine

Die Wand ist, falls nicht von anderen Assets verdeckt, der Hintergrund des Spiels. Sie soll nicht vom Spielgeschehen ablenken und ist tapeziert.

### Decke

* **Models:**
  * Decke
  * Holzleiste
* **Effekte:**
  * keine
* **Sounds:**
  * keine
* **Animationen:**
  * keine

Die Decke des Zimmers hindert den Spieler daran, Abschnitte des Levels zu überspringen. Sie besteht aus Holz. Sie ist mit der Wand durch eine Holzleiste verbunden, um einen rechten Winkel zu vermeiden.

### Nachttisch

* **Models:**
  * Nachttisch
* **Effekte:**
  * keine
* **Sounds:**
  * keine
* **Animationen:**
  * keine

Der Nachttisch ist der Startpunkt des Spiels. Er ist aus Holz und hat 1-3 Schubladen.

### Leuchte

* **Models:**
  * Leuchte
* **Effekte:**
  * Lighting, gelb-orange
* **Sounds:**
  * keine
* **Animationen:**
  * keine

Die Leuchten befinden sich auf dem Nachttisch und dem Schreibtisch. Sie dienen als diegetische Plattform und als Lichtquelle.

### Bett

* **Models:**
  * Bett
* **Effekte:**
  * keine
* **Sounds:**
  * keine
* **Animationen:**
  * keine

Das Bett ist eine tiefliegende, große Plattform. Es soll Klischees bedienen. Eine Möglichkeit wäre ein Rennwagen-Bett.

### Bild

* **Models:**
  * Bild
* **Effekte:**
  * keine
* **Sounds:**
  * keine
* **Animationen:**
  * keine

Das Bild hängt über dem Bett und dient als Plattformursprung und zur Dekoration.

### Fenster

* **Models:**
  * Fenster
* **Effekte:**
  * Lighting, blau
* **Sounds:**
  * keine
* **Animationen:**
  * keine

Plattformbestandteil des Fensters ist die Fensterbank. Durch das Fenster lässt sich die Skybox erblicken. Das Fenster besteht aus einem Rahmen und einem vierteilenden Fensterkreuz.

### Bücherregal

* **Models:**
  * Bücherregal
* **Effekte:**
  * keine
* **Sounds:**
  * keine
* **Animationen:**
  * keine

Das Bücherregal ist ein hoch liegender, dünner Tunnel. Er besteht aus einem oberen, einem unteren Brett und einer Hintergrundplatte aus Holz.

### Schreibtisch

* **Models:**
  * Schreibtisch
* **Effekte:**
  * keine
* **Sounds:**
  * keine
* **Animationen:**
  * keine

Der Schreibtisch ist aus Holz. Er kann mit Gegenständen aus dem Zimmer dekoriert werden, jedoch muss die Spielebene frei bleiben.

### Schrank

* **Models:**
  * Schrank
* **Effekte:**
  * keine
* **Sounds:**
  * keine
* **Animationen:**
  * keine

Der Schrank ist ein großes, labyrinthartiges Möbelstück. Er besteht aus Holz und einer dunkleren Hintergrundplatte. Die Form ist unbedingt zu übernehmen, da das Leveldesign davon abhängig ist.