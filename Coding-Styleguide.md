* Syntax
  * Jede Variabelnname fängt mit einem Kleinbuchstaben an. Besteht der Variabelnname aus mehreren Wörtern, so beginnt das 2. Wort mit einem Großbuchstaben und untern den Wörtern gibt es kein Space
  * Funktionsnamen beginnen mit Großbuchstaben
  * Veränderbare Variabeln fürs Testen auf public setzen. Nach dem  Testen werden die Variabeln auf privat gesetzt, die auf privat gesetzt werden können
  * Funktions- und Variabelsähnliche Elemente in unterschiedlichen Skripten mit einzigartigen Name kennzeichnen
  * Variable in der Funktion Start() Werte zu teilen

* Layoutkonvention
  * Schreibe pro Zeile nur eine Deklaration oder Anweisung
  * Geschweifte Klammern immer untereinander schreiben
  * Zwischen Funktionen immer ein Zeile frei haben
  * Jede Variabel und Funktion kommentieren

* Skripts
  * Jede Main Funktion/Feature des Spiels in einem neuen Skript programmieren
  * Jedes Skript einzigartig und selbsterklärend mit einem Namen kennzeichnen
  * Nicht für Tests benötigte Variabel sofort auf privat setzen
  * Vermeide GameObject.Find("Object") zu nutzen

* Workflow
  * Jede Funktion muss anhand einer User-Stories oder UML dargestellt werden
  * Die Zugehörigkeit einer Funktion zum Spiel muss klar im UML/User-Stories klar definiert sein
  * Jede einzigartige Funktion soll so gut wie möglich in einzelne Skripts implementiert werden