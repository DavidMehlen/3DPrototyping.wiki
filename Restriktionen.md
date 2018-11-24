# Restriktionen

## Modellierung & Performance

* 1 skinned Mesh Renderer pro Objekt
* so wenige Materialien wie möglich (Faustregel: maximal 2, und auch nur, wenn Transparenz notwendig)
* so wenige Bones wie möglich (15-60 Bones pro Character)
* je Mesh maximal 1500-4000 Polygone
* inverse Kinematik separieren

## Unity

* obsolete Funktionen vermeiden, lieber selbst schreiben
* auf Version 2018.2.15f1 Personal (64bit) verharren, Updates zerstören Projekt
* keine Inputabfragen in FixedUpdate
* Ineffiziente Pipeline durch Prozesse, die zu lange dauern oder zu viele Daten durch die Pipeline geht (Render Problem)
* Lighting kostet viel Performance, deswegen so viel Lighting baken wie möglich
* CPU Performance sinkt wegen der Anzahl der Draw Calls()
* CPU Performance sinkt erheblich wenn die Anzahl der Lichtquellen sich erhöht 
  ** Anzahl der Lichtquellen minimieren
  ** Licht mit Texturbaking simulieren



## Git

* Merge Conflicts
* Jeder muss die gleiche Software in der gleichen Version benutzen

## Namenskonventionen

* Characters
  * Charakterbezogene Objektmodelle mit dem jeweiligen Charakter-Typen und den Objektm spezifizieren.
     * knightShield.fbx
     * wizardCube.fbx
     * thiefHook.fbx
     * thiefProjectile.fbx
  * Characterbezogene UI Icon
     * knightIcon.png
     * wizardIcon.png
     * thiefIcon.png 
* Möbeln
  * Name des Möbelstück mit der Endung -modell (z.B. fensterModell.fbx)
* Environment Traps (Lava/Spike/Flamethrower/Flamethrower-Projectile)
  * Name der Fall mit der Endung -trap (z.B. Spiketrap.fbx)
* Pendel
  * Pendel spezifische Teile beginnen mit dem Objektnamen und enden mit -pendel.fbx (z.B. Seilpendel.fbx)
* Destructible Objects
  * Destructible Objects beginnen mit "Destructible-" und enden mit ihren Objektnamen (z.B. DestructibleRope.fbx)
* Pickup Item
  * Beginnen mit den Objektnamen und enden mit -item (z.B. HealthItem.fbx)
* Menu
  * Name des Menus(GameOver/MainMenu/usw..) + Name der Funktionalität (z.B. mainMenuMusic.mp3)
    * Für Buttons / Music
* Ingame-Music / Ingame-Soundeffects
  * Name des Objekts/Funktionalität des Sounds/Music + SoundType (music / SFX) (z.B. blockSFX.wav)
* Unity Scene
  * Namensgebung spezifische nach ihrer Funktionalität/Darstellung (z.B. MainMenu)
* Materials
  * Name des Objektes/Objektteils für welches das Material benutzt wird + Endung Mat (z.B. wizardCubeMat) 
*Skripte
  * Name der Funktionalität im Projekt (z.B. PlayerMovement.cs)

## Dateiformate

* Unity Scenes         - .unity
* Skripte              - .cs
* 3D Modelle           - .fbx
* Songmusik            - .ogg / .mp3
* Soundeffekte         - .wav / .mp3
* Texture/BilderAssets - .png
* Shader               - .shader
* Material             - .mat

