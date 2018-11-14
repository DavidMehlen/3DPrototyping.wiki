# Rätseltypen

Der FPP soll folgende Rätseltypen beinhalten:

### Wippe

Die Wippe ist eine lange Plattform an einem Drehgelenk. Ihre Funktion gleicht der eines Ventils: Je nach Ausrichtung ist dem Spieler ein anderer Weg zugänglich.

### Waage

Eine Waage ist eine Wippe mit 2 von ihr hängenden Plattformen. Durch austarieren der Waage können die Plattformen wie Fahrstühle benutzt werden.

### Brückenbau

Der Spieler muss eine Schlucht überqueren. Hierzu baut er sich eine Brücke mit den ihm zur Verfügung stehenden Ressourcen.

### Klettern

Der Spieler muss in die Höhe. Hierzu baut er sich einen Turm, an dem er hinaufklettern kann.

### Türöffner

Der Spieler steht vor einer verschlossenen Türe. Um die Türe zu öffnen, muss er den dazugehörigen Trigger finden. Folgende Triggertypen sind vorhanden:

* **Schlüssel:** Wird der Schlüssel in das Schlüsselloch gesteckt, öffnet sich die Tür.
* **Hebel:** Der Hebel wird manuell betätigt. Steht er auf "1", ist die Tür offen. Auf "0" ist sie geschlossen.
* **Gewalt:** Die Tür kann durch schiere Gewalt geöffnet werden. Hierzu muss ein schweres Gewicht mit hoher Geschwindigkeit auf sie treffen. Die Tür wird zerstört, ist danach dauerhaft geöffnet.
* **Druckplatte:** Liegt ein Gewicht auf der Druckplatte, ist die Tür offen. Wird es entfernt, schließt sie sich wieder.
* **Button:** Wird der Button gedrückt, manuell oder durch Beschuss, steht die Tür für eine begrenzte Zeit offen.

# Leveldesign

Der FPP beinhaltet ein einzelnes Level, in dem alle Rätseltypen vorkommen. Wir haben folgendes Leveldesign entwickelt:

![](https://imgur.com/OS3KIzu.png)

Der Spieler startet am linken Ende des Levels auf einem Nachtschrank. Auf dem Nachtschrank befindet sich eine Lampe mit einem Hebel. Der Hebel ist prominent platziert. Der Spieler soll erkennen, dass er diesen Hebel betätigen soll. Er kann die Plattform mit dem Hebel jedoch nicht erreichen, sondern muss nach rechts.

Auf dem Bett befindet sich ein Cube (leicht) und eine Waage, das erste Rätsel. Mithilfe des Cubes und der Waage gelangt er auf eine Plattform links, von der er den Hebel erreichen kann. Zurück auf der Waage erreicht er die Plattform auf dem Bild. Auf ihr befindet sich ein Health Pickup.

Der Spieler kann nun nach rechts auf das Fensterbrett. Auf dem Fensterbrett stehen ihm durch die Wippe zwei WEge zur Verfügung: Hoch auf das Regal oder hinunter auf den Schreibtisch. Hat er den Hebel 1 betätigt, steht Tür 1 offen. Tür 2 ist geschlossen. Um Tür 2 zu öffnen, muss der Spieler ein Gewicht auf Druckplatte 2 auf dem Schreibtisch platzieren. Hierzu bietet sich Cube (leicht) aus dem ersten Rätsel an, jedoch kann er auch Cube 4 (schwer) oder einen durch den Wizard beschworenen Cube benutzen. 

Über das Regal erreicht er den oberen Abschnitt des Schranks. Hier findet er Button 5, der Tür 5 im unteren Abschnitt des Schranks öffnet. Um den Button zu betätigen, muss er einen Cube in der Lava platzieren, sich auf diesen Cube stellen und den Button mit der Steinschleuder des Banditen treffen.

Nun muss der Spieler zurück auf den Schreibtisch. Tür 4 kann durch Cube 4 (schwer) geöffnet werden, indem entweder das linke Seil durch die Steinschleuder zerstört wird (der Cube schwingt sich nun in die zerstörbare Tür 4) oder indem Cube 4 (schwer) durch den Knight in die Tür geworfen wird. Der Spieler erreicht nun den unteren Abschnitt des Schrankes.

Er entdeckt die vor ihm verschlossene Tür 3 und einen Weg nach unten, der einzige ihm noch unbekannte Weg. Hat er Button  betätigt, ist Tür 5 offen. Daraufhin kann er Druckplatte 3 nach einem Brückenbaurätsel unter der Schreibtischplatte erreichen und rechts aus dem Schrank hinaus progressen.

Mithilfe der Fensterbank und einem weiteren Brückenbaurätsel erreicht der Spieler nun die Spielzeugecke, in der sich der Baukasten befindet. Die Spielzeugecke ist ein Abschnitt, an dem Spielzeuge wild auf dem Boden verteilt herumliegen. Die Gefahr, in Lava zu stürzen ist hier am größten. Die Spielzeugecke ist noch nicht ausgearbeitet, um uns kreativen Freiraum zu gewährleisten.