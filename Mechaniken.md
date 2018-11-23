# Charakter

## Bewegung

#### Horizontal

![](https://imgur.com/9KzhH8P.png)

Der Spieler kann sich per Tastendruck nach links und rechts bewegen. Ist keine Taste gedrückt, bleibt er stehen. Sind beide Tasten gedrückt, bleibt er ebenfalls stehen.

#### Vertikal

![](https://imgur.com/QyAX0by.png)

Der Spieler ist der Schwerkraft unterworfen und kann per Tastendruck Springen. Steht er auf einem Objekt, bleibt er darauf stehen. Befindet sich unter ihm nichts, fällt er. Die Sprungaktion lässt eine Kraft auf ihn wirken, die ihn nach oben befördert. Durch die Schwerkraft wird die Aufwärtsbewegung gebremst bis er wieder fällt. Kollidiert er in der Aufwärtsbewegung mit einem Gegenstand, wird die Aufwärtsbewegung gestoppt.

## 3 Charaktere

#### Charakterwechsel

![](https://imgur.com/tgCBXU6.png)

Der Spieler kann per Tastendruck jederzeit zwischen den 3 Charakteren wechseln, solange der Charakter, auf den gewechselt werden soll, lebt.

### Ritter

#### Schildblock

![](https://imgur.com/90SZ9VK.png)

Der Ritter kann sein Schild vor sich in Richtung Mousecursor heben und Projektile blocken, die es treffen.

#### Objekte tragen & werfen

![](https://imgur.com/7YyAbt4.png)

Der Ritter kann tragbare Objekte aufnehmen und tragen. Er kann die Objekte wieder ablegen oder in eine Richtung werfen.

### Räuber

#### Grapple Hook

![](https://imgur.com/PWcz3sD.png)

Der Räuber kann einen Enterhaken samt Seil über sich feuern. Der Haken fliegt in Richtung des Mauscursors. Trifft er auf keine oder eine Oberfläche, an die er sich nicht klammern kann, verschwindet er und der Spieler kann erneut feuern. Trifft er auf eine passende Oberfläche, bleibt er stecken. Der Spieler hängt nun an dem Seil und kann das Seil verlängern und verkürzen. Er kann sich ebenfalls in eine Richtung schwingen und springen. Feuert oder springt er im hängenden Zustand, wird die bestehende Verbindung gelöst.

#### Steinschleuder

![](https://imgur.com/TmUctCE.png)

Der Räuber kann mit seiner Steinschleuder von Schwerkraft beeinflusste Projektile feuern. Hierzu hält er die Taste gedrückt, um den Schuss aufzuladen. Lässt er sie los, fliegt der Schuss in Richtung des Mauscursors. Je länger die Aufladephase, desto schneller der Schuss.

### Zauberer

#### Levitation

![](https://imgur.com/wziAmR6.png)

Der Zauberer kann tragbare Objekte mit Linksklick levitieren. Levitierte Objekte sind von Schwerkraft befreit. Ist der Mauscursor nicht direkt auf dem Objekt, bewegt eine Kraft das Objekt langsam in Richtung des Mauscursors. Wird die Maustaste losgelassen, wird die Levitation abgebrochen und die Schwerkraft wirkt wieder auf das Objekt ein.

#### Conjuration

![](https://imgur.com/G0C65Uw.png)

Der Zauberer kann eine Box, eine Plattform und ein Brett beschwören. Maximal ein Objekt je Typ kann gleichzeitig existieren.

# Objektinteraktionen

## Objekte

### Trigger

#### Druckplatte

![](https://imgur.com/Mipj8LF.png)

Befindet sich ein Gewicht auf der Druckplatte, sendet sie "true". Wenn nicht, "false".

#### Button

![](https://imgur.com/yaTGUHa.png)

Wird der Button manuell oder durch Beschuss durch Steinschleuder betätigt, sendet er für begrenzte Zeit "true". Ansonsten "false".

#### Hebel

![](https://imgur.com/160KMoz.png)

Sendet der Hebel "false" und wird manuell betätigt, sendet er danach "true". Sendet der Hebel "true" und wird manuell betätigt, sendet er danach "false". 

#### Keyhole

![](https://imgur.com/hz2DOiK.png)

Befindet sich der korrekte Schlüssel im Keyhole, sendet er "true". Wenn nicht, "false".

### Türen

#### Triggered

![](https://imgur.com/kZ3eEpP.png)

Die Tür ist geschlossen, wenn ihr dazugehöriger Trigger "false" sendet. Sie ist offen, wenn er "true" sendet.

#### Destructible

![](https://imgur.com/MnAgVfK.png)

Zerstörbare Türen haben keine Trigger die sie öffnen. Sie müssen zerstört werden, indem ein schweres Objekt mit genügend Momentum mit ihnen kollidiert.

## Physikalische Rätsel

#### Wippe/Waage

![](https://imgur.com/c6wrWDj.png)

Die Wippe ist eine Plattform mittig befestigt an einem Drehgelenk. Je nach Gewichtsverteilung kippt die Plattform nach links oder rechts. Trägheit wird durch Masse der Plattform und Reibung des Drehgelenks simuliert. Ein maximaler Auslenkungswinkel wirkt beschränkend.

#### Pendel

![](https://imgur.com/okDPkTU.png)

Das Pendel besteht aus 2 Seilverbindungen und einem Gewicht. Beide Seile arretieren das Gewicht mittig zwischen ihren Ankerpunkten. Seile sind zerstörbar. Wird ein Seil zerstört, bildet das übrig gebliebene Seil mit dem Gewicht ein physikalisches Pendel - mit entsprechendem Verhalten.

## Hazards

### Traps

#### Flamethrower

![](https://imgur.com/wDopqWt.png)

Der Flamethrower schießt ein Projektil in regelmäßigen Abständen nach vorne. Das Projektil bewegt sich linear in die gefeuerte Richtung, bis es auf ein Hindernis trifft. Trifft es den Spielercharakter, nimmt dieser Schaden.

#### Spikes

![](https://imgur.com/FakEaV0.png)

Spikes sind Objekte, die dem aktiven Spielercharakter bei Berührung Schaden zufügen.

### Environment

#### Lava

![](https://imgur.com/FakEaV0.png)

Lava ist ein Objekt, welches dem aktiven Spielercharakter bei Berührung erheblichen Schaden zufügt.

## Items

#### Health

![](https://imgur.com/iHOAiWi.png)

Health Pickups sind verbrauchbare Items, die den aktiven Spielercharakter bei Berührung heilen.

#### Checkpoint

![](https://imgur.com/6CUvczF.png)

Checkpoints sind Meilensteine innerhalb des Levels. Wurde ein Checkpoint aktiviert, bringt die Funktion "Continue" des Game Over Screens den Spieler an die Position des Checkpoints zurück, anstatt zum Anfang des Levels.