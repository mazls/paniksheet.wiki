# Der Loot-Verlauf
Die Seite "Loot-Verlauf" dient dazu, die Verteilung von Gegenständen während unserer Raids transparent und nachvollziehbar zu dokumentieren. Sie bietet zwei Hauptansichten: eine detaillierte Liste pro Raid-Tag und eine übergreifende Spieler-Zusammenfassung.

### Ansicht 1: Loot-Details pro Raid-Tag
Dies ist die Standardansicht. Die Seite ist in zwei Bereiche aufgeteilt:

* Raid-Datum-Auswahl (links): In der linken Seitenleiste siehst du eine Liste aller Daten, für die Loot-Informationen importiert wurden. Klickst du auf ein Datum, werden rechts die entsprechenden Details geladen.

* Loot-Liste (rechts): Hier werden alle an diesem Tag vergebenen Gegenstände chronologisch aufgelistet. Für jeden Gegenstand siehst du:

  * Item-Name: Der Name des Gegenstands ist direkt mit der entsprechenden Seite auf Wowhead verlinkt, sodass du dir die Werte ansehen kannst.
  * Vergeben an: Der Spieler, der den Gegenstand erhalten hat, wird farblich hervorgehoben.
  * Würfe: Eine Liste aller Spieler, die auf den Gegenstand gewürfelt haben, inklusive ihres Wurfergebnisses und der Art des Wurfs (z.B. MS, OS, Transmog).

### Ansicht 2: Die Spieler-Zusammenfassung
Dies ist ein mächtiges Analyse-Werkzeug, das du über den Button "Spieler-Zusammenfassung" oben rechts erreichst.

* Zweck: Diese Ansicht zeigt, wie viele Items einzelne Spieler über einen frei wählbaren Zeitraum erhalten haben.

* Funktionsweise:

  1. Daten auswählen: Du kannst über Checkboxen einen oder mehrere Raid-Tage auswählen, die in die Analyse einbezogen werden sollen.
  2. Zusammenfassungs-Tabelle: Die Tabelle zeigt eine Liste aller Spieler, die in diesem Zeitraum Loot erhalten haben. Du siehst die Gesamtzahl der Items sowie eine Aufschlüsselung nach MS, OS und Transmog. Die Spalten sind klickbar, um die Liste zu sortieren.
  3. Detailansicht: Wenn du auf den Namen eines Spielers klickst, klappt eine detaillierte Liste aller Items auf, die diese Person im ausgewählten Zeitraum bekommen hat.

### Loot-Daten importieren (Nur für Gildenräte)
Die Loot-Daten werden nicht manuell eingepflegt. Dieser Prozess ist den Gildenräten vorbehalten.

* Import-Sektion: Nur für eingeloggte Gildenräte ist oben auf der Seite ein Bereich sichtbar, in den ein JSON-String aus dem entsprechenden Addon eingefügt werden kann.
* Import-Button: Nach dem Klick auf "Loot importieren" liest das Tool die Daten aus, ordnet sie automatisch dem korrekten Raid-Datum zu und speichert sie in der Datenbank, wodurch sie für alle sichtbar werden.

**Wichtiger Hinweis:** Damit Gargul die korrekten Daten für den Export erzeugt, muss der Loot im Roll-Fenster des Addons über den **"Award"-Button** an den Gewinner vergeben werden. Nur so wird der Wurf als abgeschlossen registriert und in den JSON-String für den Export aufgenommen.

Import-Button: Nach dem Klick auf "Loot importieren" liest das Tool die Daten aus, ordnet sie automatisch dem korrekten Raid-Datum zu und speichert sie in der Datenbank, wodurch sie für alle sichtbar werden.