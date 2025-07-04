# 📖 Wiki: Das Raid-Sheet im Detail

Dieses Dokument bietet einen tieferen Einblick in die technischen Zusammenhänge unseres Raid-Sheets. Es richtet sich an alle, die das Projekt verstehen, anpassen oder erweitern möchten.

---

### I. Die Kernkomponenten: `index.html`

Die Datei `index.html` ist das Herzstück des gesamten Tools. Sie enthält nicht nur das Grundgerüst der Seite, sondern auch die gesamte Logik zur Steuerung der Anwendung.

#### **Dynamische Seitennavigation und Inhaltsladung**

Das Tool lädt die Inhalte für die Boss-Seiten dynamisch, ohne dass die Seite bei jedem Klick neu geladen werden muss.

1.  **Registrierung der Bosse:** In der `index.html` gibt es eine JavaScript-Variable namens `raidData`. Hier sind alle Raids und die zugehörigen Bosse mit einer **`id`** und einem **`name`** hinterlegt.
    * Die **`id`** (z.B. `'garajal'`) ist entscheidend. Sie dient als eindeutiger Bezeichner und als Name für die zugehörige HTML-Datei (z.B. `garajal.html`).
    * Der **`name`** (z.B. `'Gara'jal der Geisterbinder'`) ist der Text, der auf dem Navigations-Button angezeigt wird.

2.  **Generierung der Navigation:** Wenn du einen Raid aus dem Dropdown-Menü auswählst, wird die Funktion `updateBossNav` aufgerufen. Diese Funktion liest die `raidData`-Variable aus und erstellt dynamisch die Navigationsleiste für alle Bosse des gewählten Raids. Jeder Button erhält einen Link, der auf die entsprechende Boss-ID verweist (z.B. `#garajal`).

3.  **Laden des Inhalts:** Ein Klick auf einen Boss-Button ändert den Hash in der URL (z.B. `.../index.html#garajal`). Das Skript erkennt diese Änderung und nutzt die Funktion `loadContent`, um die passende HTML-Datei (z.B. `garajal.html`) zu laden und deren Inhalt in den Hauptcontainer `#content-container` einzufügen.

#### **Spieler- und Einteilungsmanagement**

Das Herzstück für die Taktiken sind die dynamischen Einteilungen. Das Skript in `index.html` kümmert sich um die Logik, während die Boss-Seiten nur die "Platzhalter" bereitstellen.

* **Spieler-Aufstellung (`Roster`):** Die aktuelle Aufstellung wird in der Firestore-Datenbank gespeichert und beim Laden der "Übersicht & Comp"-Seite (`comp.html`) abgerufen.
* **Füllen der Dropdowns:** Wenn eine Boss-Seite geladen wird (`initBossPage`), passiert Folgendes:
    1.  Das Skript holt sich die aktuelle Spielerliste aus der Datenbank.
    2.  Es durchläuft alle `<select>`-Elemente auf der Seite, die ein `data-assignment-id`-Attribut haben.
    3.  Je nach ID (z.B. ob sie "tank", "healer" oder "dps" enthält), werden die Dropdowns nur mit den Spielern der entsprechenden Rolle gefüllt.
    4.  Anschließend werden die gespeicherten Zuweisungen für genau diesen Boss aus der Datenbank geladen und die Dropdowns auf den richtigen Spieler voreingestellt.

* **Speichern einer Einteilung:** Sobald ein Gildenrat einen Spieler in einem Dropdown-Menü auswählst, wird das `change`-Event ausgelöst. Die Funktion `handleAssignmentChange` speichert dann den Namen des Spielers zusammen mit der `data-assignment-id` des Dropdowns in der Datenbank. So bleibt die Auswahl erhalten.

---

### II. Aufbau einer Boss-Seite: `boss-template.html` & `steinwache.html`

Jede Boss-Seite ist eine eigenständige HTML-Datei, die jedoch einem konsistenten Aufbau folgt, um die Funktionalität zu gewährleisten.

#### **Das Template (`boss-template.html`)**

Die `boss-template.html` ist die perfekte Vorlage für neue Bosse. Es enthält alle wichtigen Strukturelemente:

* **Größen-Umschalter:** Der Button-Umschalter für 10- und 25-Spieler-Modi ist bereits vorhanden. Inhalte, die nur für eine bestimmte Größe gelten sollen, müssen mit dem Attribut `data-size="10"` oder `data-size="25"` versehen werden. Das Skript sorgt dann für das Ein- und Ausblenden.
* **Einteilungs-Boxen:** Das Template liefert Beispiele für Tank-, Heiler- und DD-Zuweisungen. Das wichtigste Element hier ist das `data-assignment-id` Attribut in jedem `<select>`-Dropdown.
    * **Wichtig:** Diese ID **muss einzigartig** für jeden Boss sein! Eine gute Konvention ist `bossID-aufgabe-nummer`, zum Beispiel `garajal-voodoo-1`.

---

### III. Erweiterte Seitengestaltung: Einteilungen & Interaktive Elemente

Anhand der Datei `steinwache.html` lassen sich die fortgeschrittenen Funktionen des Tools gut erklären.

#### **Dropdown-Typen und Vorfilterung**

Das System kann automatisch erkennen, welche Optionen in einem Dropdown angezeigt werden sollen. Dies geschieht durch eine simple Namenskonvention in der `data-assignment-id`.

* **Standard-Spieler (gefiltert nach Rolle):**
    * Das Skript prüft, ob die `data-assignment-id` die Schlüsselwörter "tank", "healer" oder "dps" enthält.
    * Ist dies der Fall, wird das Dropdown automatisch nur mit Spielern gefüllt, denen diese Rolle in der Comp zugewiesen ist.
    * *Beispiel aus `steinwache.html`*:
        ```html
        <select data-assignment-id="steinwache-tank1" class="assignment-select"></select>
        ```
        Hier wird das Skript nur Spieler mit der Rolle "TANK" anzeigen.

* **Cooldown-Dropdowns:**
    * Enthält die `data-assignment-id` das Schlüsselwort "cooldown", wird das Dropdown nicht mit Spielern, sondern mit einer vordefinierten Liste von Raid-Cooldowns (z.B. "Gotteshymne", "Geistverbindungstotem") gefüllt.
    * Diese Liste ist in der Variable `healerCooldowns` in `index.html` definiert.
    * *Beispiel aus `steinwache.html`*:
        ```html
        <select data-assignment-id="steinwache-healer-cd-1-cooldown" class="assignment-select"></select>
        ```
        Dieses Dropdown zeigt eine Liste aller verfügbaren Heil- und Utility-Cooldowns an.

#### **Strukturierte Einteilungsblöcke erstellen**

Um Einteilungen übersichtlich und einheitlich darzustellen, wie in `steinwache.html`, kannst du vorgefertigte CSS-Klassen verwenden.

* **`.assignment-block`**: Dies ist der Hauptcontainer für einen Zuweisungsblock (z.B. "Tank-Zuweisungen"). Er erzeugt den Hintergrund und den Rahmen.
* **`h4` im Block**: Dient als Titel des Blocks (z.B. "🛡️ Tank-Zuweisungen").
* **`.assignment-header`**: Ein `div`-Container, der die Spaltenüberschriften ("Aufgabe", "Spieler") enthält.
* **`.assignment-list`**: Eine `<ul>`-Liste, die die eigentlichen Zuweisungszeilen enthält.
* **`li` in der Liste**: Jedes `<li>`-Element stellt eine Zeile dar. Durch CSS Grid werden die Inhalte automatisch in die richtigen Spalten aufgeteilt.

*Beispielstruktur aus `steinwache.html`*:
```html
<div class="assignment-block">
    <h4 class="text-lg font-bold">🛡️ Tank-Zuweisungen</h4>
    <div class="assignment-header">
        <span>Aufgabe</span>
        <span>Spieler</span>
    </div>
    <ul class="assignment-list">
        <li>
            <span>Tank1:</span>
            <select data-assignment-id="steinwache-tank1" class="assignment-select"></select>
        </li>
        </ul>
</div>
```
#### Umschaltbare Bilder und Texte (Positionierungs-Hilfen)

In `steinwache.html` gibt es eine Funktion, um zwischen verschiedenen Phasen-Bildern und zugehörigen Texten umzuschalten. Das funktioniert so:

1.  **Die Steuerung (Buttons):**
    * Erstelle einen Container mit der ID `positioning-toggle`.
    * Platziere darin Buttons mit der Klasse `positioning-btn`.
    * Gib jedem Button ein `data-phase`-Attribut (z.B. `data-phase="1"`). Dieser Wert ist der Schlüssel für die Umschaltung.

2.  **Der Text:**
    * Erstelle Text-Elemente (z.B. `<p>`) mit der Klasse `positioning-text`.
    * Gib jedem Text-Element ebenfalls das `data-phase`-Attribut, das zu einem Button passt.

3.  **Das Bild:**
    * Platziere deine `<img>`-Tags. Gib ihnen die Klasse `positioning-image`.
    * Vergib auch hier das passende `data-phase`-Attribut.
    * **Lightbox-Funktion:** Füge zusätzlich die Klasse `lightbox-trigger` hinzu. Dadurch wird das Bild beim Anklicken automatisch in einer bildschirmfüllenden Lightbox geöffnet.

Das Skript in `index.html` erkennt Klicks auf die `positioning-btn`s, liest deren `data-phase` aus und zeigt dann nur die Text- und Bild-Elemente an, die denselben `data-phase`-Wert haben. Alle anderen werden ausgeblendet.

*Beispielstruktur aus `steinwache.html`*:
```<div id="positioning-toggle">
    <button data-phase="1" class="positioning-btn">Phase 1</button>
    <button data-phase="2" class="positioning-btn">Phase 2</button>
</div>

<p class="positioning-text" data-phase="1">Bla Bla Bla</p>
<p class="positioning-text" data-phase="2" style="display: none;">Noch mehr Bla und Bla Bla!</p>

<img src="mogushan/Steinwache_Phase1.png" 
     class="positioning-image lightbox-trigger" 
     data-phase="1">
<img src="mogushan/Steinwache_Phase2.png" 
     class="positioning-image lightbox-trigger" 
     data-phase="2" style="display: none;">```
