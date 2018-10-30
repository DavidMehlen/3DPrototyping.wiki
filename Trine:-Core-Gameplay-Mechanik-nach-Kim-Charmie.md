![](https://imgur.com/WdpALgu.png)

# Gameplay Mechanics

_"Trine ist ein physikbasiertes Jump'n'Run Game von Frozenbyte. Es handelt von drei Charakteren auf ihrer Quest, das Fantasiekönigreich von dem Bösen zu befreien. Um den Zauber des Trines zu brechen, der sie in einem einzigen Körper gefangen hält, müssen die drei Helden die Herausforderungen, die die Welt ihnen in Form von lebensgefährlichen Puzzles und untoten Horden stellt, auf clevere Weise meistern. Das Gameplay basiert auf interaktiver Physik - jede Fähigkeit jedes Charakters kann dazu benutzt werden, neue Möglichkeiten zu erfinden, Hindernisse zu überwinden und das Königreich zu retten."_

Dies ist die Tagline von Trine. Aus ihr und den wichtigsten Punkten aus der [ausführlichen Spielanalyse](https://github.com/ChibiTaneki/3DPrototyping/wiki/Ausf%C3%BChrliche-Spielanalyse:-Trine) leiten wir folgende Core Gameplay Mechaniken ab:

## Core Mechanics

* Sidescroller
* Jump'n'Run
* vollständig interaktive Physik und darauf basierte Puzzles

## Secondary Mechanics (sortiert nach Wichtigkeit)

1. Fähigkeiten
2. Character wechseln
3. Hazards
4. Gegner töten
5. Character Death & Checkpoints
6. Pickups (Energy/Health)
7. Bosse

## Progession

* Collectables (PowerUp durch Skills und Items/Erfahrung)
* Ende immer schwierigerer Level erreichen
* Aufleveln & Fähigkeiten upgraden

## Narrative

* Das Trine 
* Fantasy Mittelalter
* Untote
* Märchenerzählung/Erzähler

## Was ist die USP?

* Das Wechseln der 3 Charakteren



# Begründung

"Was kann man nicht rausnehmen, weil sonst das Spiel nicht mehr funktioniert?" - dies ist die Frage, die man sich bei der Definition der Core Mechanic stellen sollte. Trine ist ein 2,5D-Sidescroller. Wir haben nur "Sidescroller" als Core definiert, da der 2,5D-Aspekt sich einzig und allein auf die 3D-Assets bezieht. Die Spielebene ist 2D, auf technischer Ebene ist das Spiel also absolut in 2D umsetzbar. Das Genre ist Jump'n'Run - ohne Jump und/oder Run würde das Spiel ebenfalls nicht funktionieren. Die vollständig interaktive Physik und die darauf basierten Puzzles machen Trine jedoch erst zu Trine - interessanterweise ist das weder der USP (Unique Selling Point), noch zentraler Punkt des Marketings; dazu später mehr.

Es folgen die Secondary Mechanics. Die wichtigsten 2 unter ihnen hätten bei einer großzügigeren Definition der Core Mechanics auch bei ihnen einen Platz gefunden, jedoch entschieden wir uns für einen erbarmungslosen Cut. Den Fähigkeiten der einzelnen Charaktere ist die Wichtigste unter ihnen, da sie das primäre Mittel der Interaktion mit der interaktiven Physik der Welt darstellen. 

Für diese Interaktion werden jedoch nicht mehrere Charaktere gebraucht, ein einzelner wäre theoretisch ausreichend. Die Drei Helden und der spontane Wechsel zwischen ihnen mitsamt ihren Toolkits sind jedoch das Alleinstellungsmerkmal Trines und bleiben bei Spielern am stärksten in Erinnerung. Auch wenn wir die Wichtigkeit für das Spiel selbst niedriger Einschätzen würden, ordnen wir das Feature des Charakterwechsels aufgrund dieses Wiedererkennungswerts an zweiter Stelle der Sekundärmechaniken ein.

Hier endet unseres Erachtens das Must-Have eines Trine Klons mit unmittelbarem Wiedererkennungswert. Alle folgenden Sekundärmechaniken dienen vielmehr als Quelle von Abwechslung und zur interessanteren Gestaltung des oben definierten Kerns.

Hazards und Gegner sind der Grund dafür, dass der Gesundheitsbalken der Charaktere existiert. Durch sie geht von der Welt und den Puzzles selbst Gefahr aus, was für ein stärkeres Glücksgefühl bei Bezwingen eines Levels oder einer schwierigen Zone sorgt. Ebenfalls werden dem Leveldesigner zusätzliche Tools an die Hand gegeben, da er bei intelligenter Platzierung von Hazards und Gegnern Timing-Elemente und zusätzliche andere Elemente in Puzzles einbauen kann, die es ohne sie nicht gäbe. Wir sehen Hazards und Gegner somit eher als "Gewürz", nicht als Kern des Spiels. Spiele, die sich entschieden auf Hazards in Jump'n'Runs oder das Töten von Gegnern spezialisieren implementieren diese Features oft besser als Trine.

Mit der Mechanik des Character Deaths & Checkpont ist gemeint, dass der Spieler, wenn ein Charakter stirbt, die Herausforderungen vor dem nächsten Checkpoint ohne diesen Charakter meistern muss. Zuerst bewunderten wir diese Mechanik dafür, dass Spielerfehler hier nicht unmittelbar zu einer Bestrafung führen, sondern zusätzliches Gameplay generieren. Das Erreichen eines Checkpoints trotz dieses Handicaps ist ein unheimlich befriedigendes Spielerlebnis. Bei genauerer Betrachtung entdeckten wir jedoch einen Designflaw: Durch dieses Feature muss jedes Level so designed werden, dass man es theoretisch mit einem drittel der Tools durchspielen kann, die einem eigentlich zur Verfügung stehen. Hieraus ergibt sich jedoch ein Dilemma: Entweder, die Puzzles sind durch das Dreifache an eigentlich notwendigen Tools zu einfach, um noch interessant zu sein, oder ein einzelner Charaktertod macht das Spiel unwinnable - und das Feature damit obsolet.

Pickup Items in Form von Gesundheit und Energie spielen mit dem Ressourcenmanagement der Charaktere. Das Spiel wäre auch ohne sie spielbar, es änderte sich einzig und allein der Schwierigkeitsgrad.

Bosse sind ein mächtiges narratives Mittel und bleiben meist am stärksten in Erinnerung, sind in diesem Spiel jedoch bei Weitem kein Fokus. Dies lässt sich am besten im letzten Boss erkennen. Sarek, der Skeleton Wizard, ist nicht mal angreifbar. Der ganze Fight spielt sich einzig und allein im Level ab. Das Entfernen der Bosse hätte für die Mehrzahl der Spieler keinen negativen Effekt auf das Spielerlebnis.

Die Formen der Progression des Spiels sind immer schwerer werdende, meist lineare Level und Collectables in Form von Verzauberungen und Erfahrung, die den Spieler stärker werden lassen, entweder direkt oder durch Upgrades der Fähigkeiten der Charaktere.

Die Narration zeichnet sich durch den märchenhaften Charakter aus - insbesondere aufgrund des großvaterähnlichen Erzählers. Untote Horden und Mittelalter sind in diesem Rahmen nichts Neues, aber es funktioniert.