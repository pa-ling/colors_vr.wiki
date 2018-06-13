Präsentation am 12.06.18

offizieller Titel: Konzept Final & Prototyp Core-Concepts

Done:
* Teleport-Puzzle
* Color-Puzzle
* Cube-Puzzle
* neue Splat-Mechanik
* Begleitersteuerung

Fragen für Tester:
* Spielen? Ja, Nein, wie viel? Genre?
* VR? Ja, Nein?
* Anfällig für Motion Sickness/Seekrankheit
* Bitte laut denken
* Gefühl in der Welt, beschreibe deine Emotionen
* Was war gut/schlecht?
* angemessener Schwierigkeitsgrad.
* Wann wären Hilfestellungen angebracht gewesen?
* Zeit messen (Betreten des bis Lösung des Rätsels) -> vergleichen mit gefühlter Zeit von Tester?

Tutorial:
* Hallo und so, Rahmenhandlung erläutern (vom Begleiter)
* Schwarze Kugel + blaue Kugel
  * Schieße schwarz um Orientierung erlangen
  * Schieße blaue zum Bewegen/Teleportieren
  * Türrahmen entdecken und zum nächsten Raum gelangen
* Roter Kugel
  * Schieße um Schalter zu aktivieren, Physics anzuwenden...
  * Ziele treffen um in den nächsten Raum zu gelangen
* Grüne Kügel
  * hey, du kannst mir sagen wo ich hinsoll
    * schieße um Begleiter zu steuern
  * Begleiter muss auf eine Fläche gesteuert werden, damit sich die Tür öffnet.
Anmerkung: Die drei Tutorials müssen nicht zwingend hintereinander erfolgen




## Kommentar vom Dozenten


Anmerkungen:
* Orientierung besser als gedacht, keine Panik in komplett weißem Raum, keine Motion Sickness
* Zahlen evtl. nicht erkennbar, da digitale Zahlen höher als breiter sind (testen)
* letzter Teleport in TeleportationRoom (Loch in der Decke) evtl. schwierig zu erkennen, da vorher immer nur leicht nach oben/nach vorne eingefärbt wird (testen)
* evtl. Performance-Probleme bei zu vielen vertices -> mögliche Lösung: höhere vertex-Anzahl nur an Kanten der Objekte, in der Mitte normale Partikel-Splat-Mechanik
* Kleckse der Vertex-Splat-Mechanik "klecksiger" gestalten
* Fahrstuhl im TeleportationRoom von Anfang an grün einfärben, damit ersichtlich ist, dass man den Begleiter schicken muss

Next Steps:
* neue Splat-Mechanik
  * Collision Detection für mehrere Objekte
  * Bei Start zusätzliche vertices in alle Objekte einfügen (in Paintable-Skript) --> Mesh-Aufbau anschauen oder Möglichkeiten leicht zusätzliche vertices außerhalb von Unity zu erstellen
  * Alternative: Partikel-Splat-Mechanik mit Kantenerkennung und Abschneiden/Skalieren der Partikel wenn zu nah an Kante
* Shooting-Puzzle
* Tutorials
  * Portal nochmal analysieren (wie sind Rätsel/Tutorials aufgebaut, wann werden neue Mechaniken eingebaut, wie lange werden diese wiederholt, wie und wann werden sie mit alten Mechaniken verknüpft/wieder aufgegriffen)
* Eingabe für Zahlen
  * z.B. am Controller statt des Farbfeldes
  * oder etwas größer an der Wand und auf entsprechende Zahlen schießen
* Optisches Feedback für Farbauswahl (über Controller schwebende Kugel)
* Bugs fixen (ColorPuzzle max. 1 Collision, TeleportOrb sollte stärker von Wand abprallen)
* Usertests (1-2 Personen, Fragen vorbereiten, Tutorials vorher implementieren um selber nichts mehr erklären zu müssen)
* (optional) Audio (zB. Aufprall der Orbs, Animation der Flächen im TeleportationRoom, Companion Bewegung, Farbauswahl, Türen)
  * Kopfhörer besorgen (Laboringenieure?)