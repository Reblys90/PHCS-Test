<img src="icon.png" width="96" align="right" alt="Char Organizer">

# Char Organizer

**Deutsch** | [English](README.en.md)

Dalamud-Plugin für FINAL FANTASY XIV, das Ordnung in deine Charaktere bringt: Leisten, Makros, HUD und Ausrüstungssets verwalten, zwischen Chars abgleichen und sichern.

> **Nutzung auf eigenes Risiko.** Das Plugin ändert Leisten, Makros und HUD-Layout. Sichere vorher alles (Reiter „Sicherung“). Drittprogramme verstoßen gegen die Nutzungsbedingungen von FF14.

## Installation

1. Im Spiel mit **Esc** das Systemmenü öffnen und **Dalamud-Einstellungen** wählen (oder `/xlsettings` eingeben). Dort in den Reiter **Experimentell** gehen, auf Englisch „Experimental“.
2. Unter **Drittanbieter-Quellen** („Custom Plugin Repositories“) diese Adresse eintragen, mit **+** hinzufügen und speichern:
   ```
   https://raw.githubusercontent.com/Reblys90/PluginControl/main/repo.json
   ```
3. Im Systemmenü **Dalamud Plugins** wählen (oder `/xlplugins` eingeben), nach **Char Organizer** suchen und installieren.

> **Eine Adresse für alles:** Über diese Adresse findest du [alle Plugins von Reblys](https://github.com/Reblys90/PluginControl#alle-plugins-von-reblys) im Installer, auch neue. Jedes lässt sich einzeln installieren. Mit [Plugin Control](https://github.com/Reblys90/PluginControl) kannst du sie alle an einem Ort verwalten, sie erscheinen dort automatisch.

**Öffnen:** im Plugin-Installer unter „Installierte Plugins“ bei Char Organizer auf den Knopf zum Öffnen klicken, oder `/charorg` eingeben.

Mit [Plugin Control](https://github.com/Reblys90/PluginControl) kannst du Char Organizer auch ganz in dessen Reiter bedienen, ohne eigenes Fenster.

**Aktualisieren:** im Plugin-Installer auf „Plugins aktualisieren“ klicken.

Eine Kurzanleitung gibt es auch im Spiel: **?** in der Titelzeile oder „Einstellungen“ → „Anleitung öffnen“.

## Erste Schritte

1. **Sichern:** „Sicherung“ → „Chars“, dort „Speichern unter …“ wählen, auf „Alle“ klicken und speichern.
2. **Namen lernen lassen:** Logge dich mit jedem Char einmal ein, dann zeigt das Plugin Namen statt Ordnernummern.
3. **Quelle wählen:** Unter „Chars“ den Char voreinstellen, von dem kopiert werden soll.

## Funktionen

| Reiter | Was er kann |
|---|---|
| **Sync** | Leisten, Makros, Tastenbelegung und HUD von einem Char, einer Vorlage oder einer Sicherung auf andere Chars kopieren: alles, einzeln ausgewählt oder nur für bestimmte Berufe und Rollen. Tastenbelegung nur bei Chars, die nicht eingeloggt sind |
| **Chars** | Bekannte Chars und die voreingestellte Quelle |
| **Anzeigen** | Leisten ein- und ausblenden, Leisten und HUD-Elemente mit der Maus verschieben, ausrichten und in der Form ändern, Zwischenstände speichern |
| **Makros** | Leisten-, Craft- und Klassen-Makros anlegen (Leisten-Makros wahlweise für alle Chars oder nur für einen, die Quellklasse ist je Char wählbar und wird nach dem Sync abgefragt), Makros sortieren und bearbeiten |
| **Sets** | Ausrüstungssets sortieren und mit der Maus zwischen Gruppen verschieben (**Sets** → **Gruppen** → **Gruppen verwalten**) |
| **Sicherung** | Chars sichern, wiederherstellen und auf einem anderen PC einspielen, installierte Dalamud-Plugins sichern und zurückholen |

Reiter, die du nicht brauchst, blendest du unter „Einstellungen“ aus. Dort stellst du auch die Größe für alles ein, jede Seite kann zusätzlich ihre eigene haben.

Die Bilder sind Beispiele, Einzelheiten können in der aktuellen Version anders aussehen.

### Sync

<a href="bilder/sync.png"><img src="bilder/sync.png" width="380" alt="Sync, Einzelauswahl"></a><br>
<sub>Beispielbild, zum Vergrößern anklicken</sub>

1. Quelle: ein Char, eine Vorlage oder eine Sicherung
2. Ziel: der Char, der alles bekommt
3. Auswählen, was kopiert wird
4. Vorschau: was beim Ziel ersetzt wird
5. Kopieren starten

### Craft-Makros

<a href="bilder/craft-makros.png"><img src="bilder/craft-makros.png" width="240" alt="Craft-Makro bearbeiten"></a><br>
<sub>Beispielbild, zum Vergrößern anklicken</sub>

1. Rotation einfügen oder den ganzen Code löschen
2. Ansicht: alles am Stück oder nach Teilen
3. Einzelnen Teil entfernen
4. Fertige Makros mit Zeilenzahl, Klick auf das Symbol ändert es
5. Auf Wunsch gleich auf eine Leiste legen
6. Rotation für Teamcraft kopieren
7. Makros im Spiel anlegen

- Rotation aus der Zwischenablage einfügen, zum Beispiel aus Teamcraft. Namen aus anderen Spielsprachen werden übersetzt.
- „Prüfen und aufräumen“ entfernt Überschriften, Leerzeilen und fremden Text. Bei unpassenden Zeilen wirst du gefragt.
- Lange Rotationen werden auf mehrere Makros mit höchstens 15 Zeilen verteilt. Die Vorschau zeigt vorher, was angelegt wird.
- Je Makro ein eigenes Symbol: Fähigkeiten, Gegenstände, Handwerker- und Sammlerscheine und mehr.

Es entstehen normale Spiel-Makros. Sie laufen auch ohne das Plugin, und jeden Teil drückst du selbst.

### Makros sortieren

<a href="bilder/makros-sortieren.png"><img src="bilder/makros-sortieren.png" width="380" alt="Makros sortieren"></a><br>
<sub>Beispielbild, zum Vergrößern anklicken</sub>

1. Was passiert, wenn das Zielfeld schon belegt ist
2. Makros von der Quelle übernehmen
3. Makros mit der Maus verschieben, Rechtsklick ändert das Symbol
4. Angeklicktes Makro direkt bearbeiten
5. Änderung speichern oder verwerfen

### Leisten bearbeiten

- **Strg + Ziehen** verschiebt, tauscht oder entfernt Inhalte einer Leiste.
- **Ziehen aus dem Spiel**, etwa aus dem Makro- oder Kommandomenü: Leiste und Zielfeld werden umrandet, auch bei geschlossenem Fenster. Abschaltbar unter „Anzeigen“ → „Optionen“.
- **„Bearbeiten: an / aus“** in der Titelzeile bestimmt, ob die Leistensperre des Spiels beachtet wird.
- Änderungen an den Leisten sind sofort gespeichert. **„Rückgängig“** nimmt bis zu 10 davon zurück.

### Sicherung

Seite „Chars“: Chars anhaken, wählen, was gesichert wird und wohin, dann auf den grünen Knopf klicken.

- **im Plugin:** bleibt auf diesem PC, zum schnellen Zurückholen
- **Speichern unter …:** eine ZIP an einem Ort deiner Wahl, zum Beispiel für einen anderen PC

Unter „Zurückholen“ auf derselben Seite spielst du beides wieder ein. „Sicherungen verwalten …“ zeigt alle Sicherungen im Plugin, auch die automatischen: mehrere auf einmal anhaken, als ZIP speichern oder löschen.

### Plugins sichern und zurückholen

Für PC-Wechsel oder Neuinstallation: Reiter „Sicherung“, Seite „Plugins“. Die Liste bleibt im Plugin oder landet mit „Speichern unter …“ in einer Datei, auf Wunsch auch in der ZIP mit den Chars. Auf dem neuen PC unter „Zurückholen“ laden, Fehlendes anhaken und auf einen Schlag installieren. Fehlende Adressen werden nach einer Rückfrage mit eingetragen. Bestätige nur Adressen, denen du vertraust. „Prüfen, ob noch verfügbar“ zeigt je Plugin, ob es für die aktuelle Dalamud-Version noch angeboten wird. In der Datei kannst du je Plugin „Einstellungen“ anhaken, dann wird es eine ZIP. Sie werden einmal gelesen und nur in deine Datei geschrieben. Beim Zurückholen liegen sie bereit, bevor das Plugin zum ersten Mal startet. Ordnerpfade darin musst du auf einem anderen PC eventuell neu wählen. Bietet ein Plugin gesammelte Daten an, werden sie mitgesichert und beim Zurückholen dazugenommen, ohne Vorhandenes zu ersetzen. Adressen und Einstellungen können persönliche Zugangsdaten enthalten, gib die Datei nicht weiter.

### Einstellungen

- **Größe:** global für alle Seiten. Oben auf jeder Seite lässt sich eine eigene Größe wählen, die vorgeht.
- **Reiter anzeigen:** Reiter und Unterreiter ein- und ausblenden.
- **Schalter in der Server-Infoleiste:** „CO: an/aus“ neben Uhrzeit und Welt, um das Bearbeiten ohne Fenster umzuschalten.
- **Beim Einloggen fragen:** meldet sich, wenn ein Char von der Quelle abweicht.
- **Beim Ausloggen automatisch kopieren:** überträgt ohne Rückfrage, sobald du den Quell-Char ausloggst.

## Alle Plugins von Reblys

**[Zur Liste aller Plugins](https://github.com/Reblys90/PluginControl#alle-plugins-von-reblys)**, sie wird automatisch aktualisiert.

## Neuigkeiten

<!-- neu:start (kommt automatisch aus CHANGELOG.md) -->

**Letzte Anpassungen** (30.12.2026)
- **Neu:** Leisten-Makros je Makro für alle Chars oder nur für einen Char, nach dem Sync Abfrage, aus welcher Klasse der Char seine Leisten holt, Gesammelte Daten anderer Plugins mitsichern und wieder dazunehmen, wenn das Plugin es anbietet, Im Reiter "Sicherung" die Liste der installierten Dalamud-Plugins sichern und nach einem PC-Wechsel samt Adressen und auf Wunsch Einstellungen auf Knopfdruck wieder installieren, mit Prüfung, ob sie noch verfügbar sind, Leisten im Plugin ein- und ausblenden, auch per Rechtsklick, ganz im Reiter von Plugin Control bedienbar, Sets mit der Maus in eine andere Gruppe ziehen und Gruppen umordnen, Zielfeld wird beim Ziehen aus dem Makro- oder Kommandomenü umrandet, Kurzanleitung im Spiel
- **Verbesserungen:** Sichern und Zurückholen von Chars und Plugins auf je einer Seite, wahlweise im Plugin oder als Datei, Leistenänderungen sind sofort gespeichert und mit "Rückgängig" zurücknehmbar, Einblende-Makros zeigen die Leiste jetzt standardmäßig 5 Sekunden, Übersichtlichere Set-Liste und Oberfläche, Größe je Seite und Fenster einstellbar, Reiter "Set-Menüs" entfernt (angelegte Makros bleiben)
- **Hotfix:** Einzelne Plugins lassen sich beim Zurückholen jetzt auch wirklich anhaken, Umrandung beim Ziehen aus Spielfenstern erscheint jetzt auch wirklich, abgeschnittene Knöpfe und schiefe Beschriftungen korrigiert

<!-- neu:ende -->

## Fehler oder Wunsch?

Bitte als [Issue](https://github.com/Reblys90/CharOrganizer/issues) melden, am besten mit Versionsnummer und Bild.

---

Kein offizielles Produkt von SQUARE ENIX. FINAL FANTASY XIV © SQUARE ENIX
