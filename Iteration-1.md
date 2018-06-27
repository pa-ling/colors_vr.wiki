Präsentation am 26.06.16

offizieller Titel: Iteration I und Ergebnisse User Tests

### Done:
* Describe your game to an asshole
  * Kläcks ist ein VR-Erkundungs- und Rätselspiel, wo Sie mit Hilfe von Farben die Welt erforschen. Sie sind eine Testperson in einem Versuchslabor.
* Vereinfachung des Farbrätsels
* Keypad dem Zahlenrätsel hinzugefügt
* Soundeffekte eingefügt
* Optisches Feedback für die Farbkugeln
* Bugfixes
  * Teleportorbs funktioniert jetzt nur als Farbe beim Farbrätsel
  * Orbs hinterlassen keine Kleckse hinter dem Rätsel
  * einige Lücken beim Jumping Puzzle wurden geschlossen
* Ausmustern der Vertex-Splashes
* Portal angeschaut --> grobe Idee für Spielaufbau (Schwierigkeitsgrade)
* Usertest durchgeführt

### Ergebnisse des Usertests (25.06.):
Wie haben Sie sich in der Welt gefühlt?
* Erst verloren, färben hat es fassbar gemacht. Escape Room.

Was war gut?
* Verschiedene orbtypen -> nach kurzer Testphase selbsterklärend, eigene Strategie mit Eigenschaften der Typen (rot für erste Streuung/entfernte Ziele, schwarz zum allgemeinen Einfärben/Abschätzen für TeleportOrb)
* Spritzer sagen auch etwas über die Welt aus (besser an Kanten als überstehende Kleckse)
* super Konzept, guter Prototyp

War war schlecht?
* kein Dauerfeuermodus (für rote Kugel)
* kein Löschball -> überstehende Kleckse als Glitch erkannt (ohne evtl. nicht nötig)
* zu oft in Wand teleportiert (Bildschirm dunkel -> erst nicht verstanden wieso es auf einmal dunkel ist, Erklärung nötig)
* schwarze Kleckse zu klein, größere Flächen auf einmal einfärben
* keine Abbruchsoption für TeleportOrb -> schon beim Flug gesehen, dass es neben Plattform geht (2. Raum) -> ohne Cooldown konnte direkt eine zweite Teleport Kugel abgeschossen werden um evtl. direkt nach 1. Teleportation wieder richtig zu landen

War der Schwierigkeitsgrad angemessen?
* Erster/Dritter Raum war gut
* Zweiter Raum zu lang, ab Hälfte nichts neues mehr

Wann wären Hilfestellungen angebracht gewesen?
* Tutorial für mindestens Teleportation
* Errorsound für Farbrätsel
* kleine Zielhilfe (besonders für Farbrätsel), Fadenkreuz/kurzer Richtungsstrahl

Sonstiges:
* Zahlen waren recht schnell klar (wahrscheinlich ist das Keypad eine große Hilfe)
* vieles selbsterklärend gewesen (Ziel: Tür, Türöffnungssound wenn Rätsel gelöst)
* gefühlte Zeit: halbe Stunde

Raum 1 (Farbrätsel):
Zeit: 6:03 Minuten
* erst nicht verstanden, versucht alles einfarbig zu markieren -> ohne Tipp dann verstanden, Schwierigkeiten beim Einfärben der Bereiche

Raum 2 (Teleporträtsel):
Zeit: 22:53 Minuten
* Lift für Begleiter als Druckplatte verstanden, Belgeiter erst nach Tipp geholt
* beim Hochfahren des Begleiters das Ziel des Raums verstanden, besser wäre dennoch eine Art "Hilfeschrei" vom Begleiter, um Ziel zu verdeutlichen
* "runterfallen" durch falsch platzierte TeleportOrbs war frustrierend, aber durch noch vorhandene Einfärbungen schnell wieder auf vorherigem Stand
* letztes Hindernis (Loch in der Decke) von selbst gefunden

Raum 3 (Zahlenrätsel):
Zeit: 6:07 Minuten
* Zahlentafel hat verdeutlicht, dass Code gesucht wird, wurde aber nicht sofort ausprobiert
* Zahlen wurden sofort erkannt, auch mit überstehenden Klecksen
* Schluss: erst Zahl falsch eingegeben ("verklickt"), Errorsound sofort verstanden


## Kommentar vom Dozenten


Anmerkungen:
* "Describe your game to an asshole" weiter ausführen (Kontext, Beispiel): Vorlage Splatoon/Portal, "Jump'n'Run erkunden ohne die Plattformen zu sehen"
  * 1 für Publisher
  * 1 für Gamer
* Farbrätsel noch kleiner gestalten (Tutorial: evtl. erst ein Feld, pro Raum immer größer werden lassen)
* Sound für Teleportation
* evtl. verschiedene Sounds für verschiedene Orbs
* Kleckse + Sounds auch für nicht funktionierende Orbs beim Keypad
* 2 weitere Usertests (für nächste Präsentation Folien aufbereiten + evtl. Statistik)
  * mehr Emotionen erfragen
* FadeOut in Wand verbessern (Fokusverlust, Sterben)

### Next Steps:
* Shooting-Puzzle
* Spiellevelaufbau basierend auf Portal umsetzen (7 Level)
* Neues Begleiter-Model