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

Hiermit ist die Grafik, das Aussehen der Buttons in jedem Menü gemeint. Der textuelle Inhalt wird in Unity eingefügt. Sein Aussehen soll sich an Buchstaben-Holzwürfeln orientieren.

## Hauptmenü-Background

Das Hauptmenü begrüßt den Spieler bei Starten des Spiels. Im Hintergrund soll das Level sichtbar sein, jedoch aus einem anderen Blickwinkel als im Spiel selbst. Ein Rendering der Spielwelt bietet sich hier an. Es besteht aus dem Game Logo und 4 Buttons.

## Credits-Background

Die Credits bestehen aus einer verschwommenen Version des Hauptmenü-Hintergunds, auf die der Credit Text gelegt wird.

## Game Over

Der Game Over Screen zeigt die zerstörten Spielercharaktere.

## Charakterwechsel-Effekt

Eine wolkige Explosion verdeckt die Charaktere im Moment des Charakterwechsels. Hierdurch wird der plötzliche Wechsel des Cahraktermodels retuschiert und die Immersion gewahrt.

## Räuber

Der Körper des Räubers besteht aus der Grundform "Zylinder". Seine Detailfarbe ist ein sattes Grün. Er soll eine stark abstrahierte Form von Robin Hood darstellen. Er besteht, wie alle Charaktere, nur aus Grundformen. Nichtfarbige Elemente zeigen eine einfache, helle Holztextur.

### Slingshot

Die Slingshot ist die primäre Waffe des Räubers. Sie verschießt kleine Bauklötze.

### Grappling Hook

Der Grappling Hook ermöglicht dem Räuber, für andere unerreichbare Plätze zu erreichen. Er kann sich damit wie Spiderman über Schluchten schwingen oder an Wänden hinaufklettern. Er besteht aus einer Schnur und einem Haken.

### Animationen

* Laufen
* Springen
* Schießen

Die Lauf- und Sprunganimation soll an Rayman erinnern und bedient sich der Absenz von Gliedmaßen.

In der Schussanimation zieht der Räuber seine Schleuder, zieht und lässt los.

## Ritter

Der Körper des Ritters besteht aus der Grundform "Kugel". Seine Detailfarbe ist ein sattes Rot. Das Cahraktermodel hat nur eine Hand, da die zweite Hand Teil des Schildes ist. Er trägt einen roten Helm.

### Schild

Mit seinem Schild kann der Ritter Feuerbälle blocken. Es hat dieselben Grundfarben wie der Ritter. Das Schild und die Hand, die es trägt, teilen sich ein Modell.

### Animationen

* Laufen (siehe Räuber)
* Springen (siehe Räuber)

## Zauberer

Der Körper des Zauberers besteht aus der Grundform "abgeschnittener Konus". Seine Detailfarbe ist ein sattes Blau. Er trägt einen großen, blauen Zauberhut.

### Box

Der Zauberer kann eine Box beschwören. Diese Box dient als interaktives Objekt und kann bewegt, getragen und levitiert werden.

### Zaubereieffekte

* Box beschwören
* Levitation

Die Zauber des Zauberers sind in Form von hellblauen, glitzernden Wolken sichtbar. Die Beschwörung der Box verursacht eine kleine Explosion dessen, ein Puffen. Levitation verursacht einen gleichmäßigen Nebel um das Objekt und hinterlässt eine glitzernde Spur.

### Animationen

* Laufen (siehe Räuber)
* Springen (siehe Räuber)
* Zaubern

In der Zauberanimation hält der Zauberer seine Hände nach oben.

## Heiltrank

Der Heiltrank ist ein Pickup Item, welches den aktiven Spielercharakter heilt. Es sieht aus wie ein Heiltrank, angelehnt an RPGs. Bei Aufsammeln gibt ein roter Glitzernebel Feedback.

## Sounds