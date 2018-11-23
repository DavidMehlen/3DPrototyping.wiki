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


## Dateiformate

* Unity Scenes         - .unity
* Skripte              - .cs
* 3D Modelle           - .fbx
* Songmusik            - .ogg / .mp3
* Soundeffekte         - .wav / .mp3
* Texture/BilderAssets - .png
* Shader               - .shader
* Material             - .mat

