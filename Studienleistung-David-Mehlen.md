# Inhaltsverzeichnis
* Einleitung	
* Analyse des Jumps in Trine	
  * Grundprinzip des Jumps	
  * Mögliche Begrenzung des Jumps	
  * Jump in der Luft	
* Mögliche Jump Implementierungen	
  * Colliders und Trigger	
  * Koordinatenursprungsvergleich	
  * Raycast	
* Validitätsprüfung	
  * Schräge Plattform Problem (Colliders und Trigger)	
  * Höhenproblematik (Koordinatenursprungsvergleich)	
  * Raycast	
* Proof of Concept	
  * In der ersten Variante der Implementierung:	
  * Zweite Variante der Implementierung:	
  * Evaluation	
* Handlungsempfehlung	
* Quellenverzeichnis	

# Einleitung

Zu Beginn des Moduls haben wir uns für ein Spiel entschieden welches analysieren und nachher einen Klon davon entwickeln. Wir entschieden uns für Trine, ein physikbasierendes Puzzle Game mit Jump and Run Elementen. Trine legt das Gameplay sehr stark auf die Physik. Wie der Charakter damit interagiert und dementsprechend manipulieren kann. Da Trine ein physikbasierendes Spiel ist mit nicht horizontal flachen Plattformen ist, ist Betrachtung der fundamentalsten Mechanik in einem Jump and Run Spiel interessant.

Ist die Implementierung eines Jumps in einem Jump and Run so simpel wie man es sich denkt. Desweitern Trine kein 2D typisches Jump and Run Spiel mit nur horizontalen flachen Plattformen. Um diesen Trine-ähnlichen Jump reproduzieren müssen mehrere Bedingungen beachtet werden wie dieser Jump funktioniert.

# Analyse des Jumps in Trine

## Grundprinzip des Jumps

In Trine gibt es unterschiedlichen Arten von Plattform mit denen der Spieler interagieren kann und dementsprechend auch abspringen kann.

![Kräfte die beim Jump wirken](https://user-images.githubusercontent.com/40355365/50267350-48047c80-0427-11e9-9f80-81aba2da0de9.PNG)