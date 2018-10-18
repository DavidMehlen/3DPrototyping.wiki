# Kriterien & Gewichtung

## Unser Potenzial

Persönliche Wünsche, was möchte ich an diesem Projekt für Erfahrungszuwachs sammeln, warum sitze ich hier und Rollen übernehmen /klar erklären. Fern- und Nahziele  aufschreiben. Was möchte ich und in 10 Jahren erreichen?
Was muss ich eigentlich alles tun, um dieses Spiel umzusetzen? Haben wir Grafiker/Designer/Programmierer auf diesem Niveau/
Was kann man besonders gut? Was kann ich nicht ? Wohin kann ich mit entwickeln?

## Fragestellung: Was benötigen wir für die Umsetzung?

### Technologie:

Dem Technologieaspekt wird die höchste Gewichtung zugesprochen.

Die Umgebung ist 3D gerendert. Die Spielebene ist 2D. Die Core Mechanik ist physikbasiert, wir benötigen also eine solide Physikengine.

Hier stellt sich nun die Frage, mit was wir die technische Umsetzung realisieren wollen. Im Rahmen des Studiums erlangten wir Kenntnisse in C++, C#, SDL 2 und Monogame. Dass es 3D-Spiele in Monogame gibt ist uns bewusst, jedoch denken wir, dass der zeitliche Aufwand hier zu hoch wäre, bis ein funktionierender Prototyp bereitstehen würde.
Wir richten unseren Blick also eher Richtung Engines. Hier stehen am prominentesten die Unreal Engine, Unity und CryEngine zur Auswahl.

Unitys Vorteile liegen zum einen in der Vielzahl der Tools und den im Vergleich zu anderen Engines einfacheren Einstieg. Die Unity Community ist groß, daher stehen zahlreiche Hilfequellen zur Verfügung: Mentoren, Guides, Beispielprojekte, Tutorials, etc. Unity supportet ebenfalls viele Dateiformate der beliebtesten 3D Programme, wie 3D Max, Blender oder Maya. Der gut ausgestattete und preiswerte Asset Store würde unser Skilldefizit auf gestalterischer Seite kompensieren. Ebenfalls nutzt Unity C#, die Programmiersprache, mit der wir zu diesem Zeitpunkt am besten bewandert sind.

Die Unreal Engine 4 hat eine bessere Grafikleistung, besonders für realistisch anmutende Spiele, durch Features wie Advanced Dynamic Lighting und ein Partikelsystem, welches bis zu Millionen verschiedener Partikel gleichzeitig erlaubt. Ein Vorteil hier ist der Preis. Die Engine ist bei Einnahmen unter 3000$ pro Quartal gratis bis auf eine Abgabe von 5% auf alle Einnahmen. Ebenfalls könnten Games durch Blueprint Visual Scripting auch ohne jegliche Programmierkenntnis erstellt werden.

Die CryEngine zählt zu den graphisch stärksten Engines auf dem Markt. Ihre Grafikleistung ist der von Unreal mindestens ebenbürtig, jedoch ist man sich einig, dass der Einstieg in die Engine schwieriger ist. Sie unterstützt VR. Es gibt keine prozentuale Abgabe, jedoch einen einmaligen Preis und monatliche Gebühr von $ 9,90. 

Unser Spiel wird grafisch nicht aufwendig sein, daher sind die stärkeren Grafikleistungen von Unreal Engine und CryEngine nicht relevant. Der schwierige Einstieg und Fixpreis im Vergleich zur gratis Nutzung der anderen Engines disqualifizert die CryEngine für uns. Blueprint Visual Scripting der Unreal Engine ist für uns nicht relevant, da wir Programmierkenntnisse besitzen. Unity bietet jedoch den Asset Store, eine größere Community, mehr Tutorials, zahlreiche Beispielprojekte im 2,5D-Sidescroller Genre und eine eigene Physikengine, weshalb unsere Wahl auf Unity fällt.

### Kreation:

![](https://i.imgur.com/XgEJkoq.png)

Im Core findet sich das Genre und die Physikbasiertheit des Spiels. Die zwei wichtigsten Sekundärmechaniken, physikbasierte Puzzles und Fähigkeiten, mit denen man diese löst, machen zudem Trine erst zu Trine. Hier liegt der Fokus, das müssen wir machen. Wahlweise könnten diese Sekundärmechaniken sogar dem Core zugeordnet werden.

**Wir brauchen also:**<br/>
Seitliche Bewegung nach links und rechts, Jumps und physikbasierte Fähigkeiten und Puzzles, sowie die USP (wechselbare Charaktere).

Alles weitere, also der Hack&Slash-Teil oder Bosskämpfe sorgen zwar für Abwechslung, sind jedoch nicht wichtig für unseren Prototypen.

Unsere erste Überlegung bis jetzt ist, dass wir die Core Mechanik und wichtigsten Sekundärmechaniken in einem einzelnen Level umsetzen.

### Gestaltung:

Art ist der Aspekt des Games der uns Anfangs am meisten Sorgen bereitete. Die Qualität der Assets ist hoch, besonders die dynamische Belichtung der Modelle.

Die Gestaltung ist jedoch unseres Erachtens nicht unmittelbar notwendig für unseren Prototypen. Wir uns in der Lage, die Essenz des Spiels mit simplistischen Assets einfangen zu können, entweder selbst erstellt oder durch Unitys Asset Store.

