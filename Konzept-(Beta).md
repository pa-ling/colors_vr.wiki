Präsentation am 29.05.18

offizieller Titel: Konzept-Beta und Paper-/Physical Prototype

### Ausgangsituation für den Spieler:
* Spieler ist in einer Testkammer (Science Fiction / Anlehnung an Portal)
* Im Experiment geht es um Out of Body Experience
* Der "Geist" des Spielers wurde in die Testkammer transferiert
* In Geistform ist die Sicht des Nutzers eingeschränkt. Er kann keine Formen wahrnehmen.
* Der Geist des Spielers wird durch ein Gerät ("Geistkugel") an die physische Welt gebunden. Er kann sich nicht weiter als 2 m von dieser entfernen.
* Des Weiteren hat der Spieler einen Begleiter, welcher das Tutorial führt und Tipps in späteren Rätsel gibt. Diese werden per Sprache dem Nuter vermittelt (s. [http://www.fromtexttospeech.com/](http://www.fromtexttospeech.com/))
* Über zwei Pistolen (den Controllern) kann der Spieler mit der Welt interagieren. Diese schießen große Farbkugeln, welche die Welt mit Farbklecksen einfärben.
  * **schwarz** hat keine weiteren Fähigkeiten. Färbt großen Bereich ein (größer als PhysicsOrb).
  * **blau** ist nur erfolgreich auf den Boden anwendbar. Beim Aufschlag teleportiert sich der Spieler und die "Geistkugel" an Aufschlagsort. Während des Flugs kann keine weitere Kugel abgefeuert werden. 
  * **rot** Fliegt schneller als die schwarze Kugel und löst Physics aus (TODO: Ist der Unterschied groß genug zu schwarz? Sollten wir die schwarze Kugel vielleicht lieber durch diese ersetzen?) Magazin?
  * **grün** Der Begleiter bewegt sich an diese Stelle. Cooldown (ähnlich wie blau).
  * _optional_ beliebige Farbe verhält sich wie Flüssigkeit, kann z.B. in Eimer gefüllt werden.

_alternative Ausgangsituation:_

1.)
* _Spieler befindet sich in einem Traum_
* _Er findet die Farbkugel-Waffe und ein Buch auf dem Boden, über welches ihm sein Traum "erzählt" wird._
* _Fähigkeiten/Einschränkungen ähnlich wie bei der anderen Ausgangsituation, allerdings werden diese lediglich beschrieben und nicht versucht zu erklären. Der Spieler muss diese dann einfach hinnehmen._
* _Das Tutorial und Tipps für Rätsel werden ihm über das Buch mitgeteilt, sobald ein neuer Eintrag im Buch ist, vibriert der Controller der das Buch trägt. Über das Touchpad kann der Nutzer im Buch blättern._

2.)
* _Spieler befindet sich in einem Traum, aufgebaut wie reales Traumszenario (Experiences): Verfolgung, verwirrend_
* _--> Keine Erklärung, wo Spieler ist, was er machen muss. Hinter sich ist Tür mit "Verfolgern"._
* _Rätsel und Fähigkeiten so aufgebaut wie bei anderen Ausgangssituationen._
* _Entdeckung der Räume soll das Fokussieren im Traum verdeutlichen. _
* _Ziel ist es "aufzuwachen". Cheaten und in Wände hineinschauen wird mit Alptraum bestraft. Rätsel lösen und "entkommen" mit positivem Traum._

### Rätsel
* Zahl erkennen (Tutorial für die Einfärbe-Mechanik)
  * Spieler deckt dreidimensionale Zahl mit Farbklecksen auf und muss diese Einfärben
* Teleportation über Schlucht (Tutorial für Teleportations-Mechanik)?
* kleines Labyrinth am Boden mit Druckplatte am Ende, reagiert nur auf Begleiter (Tutorial für grüne Farbe/Begleiterbewegung)
  * Spieler schaut von oben auf das Labyrinth, auf Gerüst oder Glas...
* vorhandenes Bild mit Farben nachfärben (Farben sind mischbar um neue Farben zu erhalten)
* Farbe als Leitung: 2 Punkte müssen mit Farbe verbunden werden
* Farbenpuzzle: 2D-Quadrat mit abgegrenzten einfärbbaren geometrischen Formen, keine zwei aneinanderliegende Formen dürfen gleiche Farbe haben (siehe u.a. http://de.layton.wikia.com/wiki/Farbenfrage)
* Zahlen in Würfeln erkennen
  * 3 Würfel bestehend aus 3x3x3 Würfeln (einige der Teilwürfel fehlen)
  * aus bestimmter Perspektive ergibt ein Würfel die Form einer Zahl
  * Zahlen müssen eingegeben werden
  * über Hinweise am Boden könnte der Nutzer Hilfe erhalten z.B. Pfeil der auf die richtige Seite zeigt
* Bewegende Ziele abschießen
  * jeder verfehlte Schuss deckt mehr auf
* Melodie nachspielen durch schießen auf Ziele
  * Jedes Ziel gibt einen Ton ab
* Jumping Puzzle mit Teleportkugel
* 6 Safes im Raum verteilt
  * Innenraum Koordinaten (Farben)
  * Müssen in Koordinatensytem übertragen werden


### verschachtelte Rätsel
_Lichter an Ausgangstür müssen aktiviert werden, Symbole verdeutlichen verbundene Rätsel_
* Druckplatte für Begleiter -> aktiviert Farbenpuzzle -> aktiviert Generator -> mit Farbe und Ausgangstür verbinden
* Rechenrätsel über Wände verteilen -> manche Bereiche mit Platte verdecken -> Platte mit PhysicsOrb entfernen -> Ergebnis der Rechnung eingeben...
* Labyrinth für Begleiter -> manche Passagen mit PhysicsOrb verschieben/Begleiter auf Erhöhung heben -> Ende: Begleiter auf Knopf


### Weitere Anmerkungen
* Startpunkt wird mit einem Farbklecks markiert, als Orientierung für den Nutzer
* Abgeschlossene Areale können nicht erneut betreten werden
* Spieler hat keine großen Interaktionsmöglichkeiten mit Händen (z.B. keine Gegenstände anfassen/tragen)
* Wie verhindern wir, dass der Spieler einfach wahllos rumschießt oder wie schränken wir das zumindest etwas ein?


## Kommentar vom Dozenten

Fragen:
*	Story erweitern: wieso kann Benutzer Farbkugeln in Geisterwelt schießen/werfen?

Anmerkungen:
*       Audio in VR gut für Story/Tipps
*       Begleiter evtl. überflüssig bzw. nicht sofort mit Spieler starten lassen, Spieler erst selbst erforschen lassen und nur helfen, wenn z.B. lange nicht bewegt
*       evtl. doch "natürliches" Greifen einbauen -> Stärke von VR
*       evtl. Teleportation an Wände mit Raumdrehung einbauen, ausprobieren

Next Steps:
*	3 unterschiedliche Rätsel umsetzen
*	Tutorials für Kugeln konzipieren + evtl. umsetzen (mit 1-2 Texten)
*	Testen... -> vorher konkrete Fragen vorbereiten, was man herausfinden will (z.B. Wie fühlt sich Person? Ist weißer Raum zu verwirrend, braucht es Anhaltspunkte, wie groß sollten Kleckse/Räume sein)
