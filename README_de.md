# Focus File Manager

[English](README.md) | [繁體中文](README.zh-TW.md) | [簡體中文](README.zh-CN.md) | [日本語](README.ja.md) | **Deutsch** | [Русский](README.ru.md)

Ein Dateiverwaltungs-Plugin für Obsidian: Die Dateien, die du gerade brauchst, liegen griffbereit, statt dass du sie ständig im Ordnerbaum suchen musst.

- **Dateimanager** und **Fokusbereich**: Der Fokusbereich enthält Verknüpfungen zu Dateien und Ordnern; du kannst mehrere benannte Bereiche anlegen.
- **Fünf Layouts**: Dateimanager, Dateilisten-Manager, doppelter Dateimanager, Fokusbereich sowie Dateimanager & Fokusbereich. Du kannst auch selbst festlegen, was links und rechts erscheint.
- **Drei Verwaltungspanels**: Tags, Eigenschaften und Anhänge, dazu Aktivitätsprotokoll und Papierkorb.
- **Stapelverarbeitung**: Stapelumbenennen, Stapelerstellen, YAML-Stapelbearbeitung, Inhalte hinzufügen, Dateien zusammenführen/teilen, Dateien nach Tag oder YAML verschieben, doppelte/ähnliche Dateien finden.
- **Automatisierung**: Dateien nach Regeln (automatisch oder nach Rückfrage) verschieben, kopieren und sichern; externe Pfade außerhalb des Vaults verwalten (lokal, Netzlaufwerk, NAS, WebDAV).
- **Export**: HTML-Webseiten, Markdown, EPUB.
- **Bildeditor**: Zuschneiden, Anpassen, Filter, Beschriften, Zusammenfügen, Freistellen, GIF u. a.
- **Tableiste, Tastaturbedienung, Vim-artige Tasten, Kontextmenü-Verwaltung**.

<div style="
  display: grid;
  grid-template-columns: 1.65fr 1fr;
  gap: 8px;
  height: 1000px;
">

  <!-- Hauptbild (links) -->
  <div style="height: 100%; overflow: hidden;">
    <img src="attachments/Pasted%20image%2020261211115712.png"
         style="width:100%; height:100%; object-fit:cover; border-radius:8px;">
  </div>

  <!-- Kleine Bilder (rechts) -->
  <div style="
    display:grid;
    grid-template-rows:repeat(3, 1fr);
    gap:8px;
    min-height:0;
  ">
    <img src="attachments/SnowAir_2026-12-11_12-03-02.png" style="width:100%;height:100%;object-fit:cover;border-radius:8px;">
    <img src="attachments/SnowAir_2026-12-11_12-03-05.png" style="width:100%;height:100%;object-fit:cover;border-radius:8px;">
    <img src="attachments/SnowAir_2026-12-11_12-03-11.png" style="width:100%;height:100%;object-fit:cover;border-radius:8px;">
  </div>

</div>

## Gesamtaufbau

```mermaid
flowchart LR
    subgraph Werkzeugleiste
        T1["Layout-Schaltflächen<br/>(durchschalten oder getrennt)"]
        T2["Tag-Verwaltung"]
        T3["Eigenschaften-Verwaltung"]
        T4["Anhang-Verwaltung"]
        T5["Aktivitätsprotokoll / Papierkorb"]
        T6["Plugin-Einstellungen"]
    end
    subgraph Links["Linker Bereich (Standard)"]
        L1["Dateimanager"]
        L2["Dateilisten-Manager"]
        L3["Tag- / Eigenschaften- / Anhang-Verwaltung"]
    end
    subgraph Rechts["Rechter Bereich (Standard)"]
        R1["Fokusbereich"]
        R2["Zweiter Dateimanager"]
    end
    T1 --> L1
    T1 --> L2
    T1 --> R1
    T2 --> L3
    T3 --> L3
    T4 --> L3
    T5 --> LOG["Protokollfenster<br/>Protokoll / Meldungen / Papierkorb"]
    L1 -- hineinziehen --> R1
    L1 -- Stapelaktionen per Rechtsklick --> BATCH["Umbenennen / YAML / Verschieben / Export…"]
    AUTO["Automatisierungsregeln"] --> LOG
```

## Versionsverlauf

### 3.1.0

Diese Version erweitert Automatisierung und Bildeditor erheblich, **bindet lokale externe Ordner jetzt als „Mounts“ in den Vault ein**, erlaubt eigene Stile für jedes Infoelement, zeigt das Änderungsdatum, ergänzt die Tableiste um Scroll-Schaltflächen, einen Schalter für die Tab-Verwaltung und vier Anzeigearten und beschleunigt das Auf- und Zuklappen vieler Dateien deutlich. Zum Abschluss wurde das gesamte Projekt geprüft: Doppeltes, Totes und Inkonsistentes wurde entfernt, Übersetzungen und Wortwahl wurden korrigiert. Die Änderungen sind unten nach Themen geordnet; Details stehen unter „Funktionen“ und „Anleitung“.

**Automatisierung**
- Die Regelliste besteht nun aus **Übersichtskarten** mit Bedingung, Quelle, Ziel, Ausführungsart und **Ausführungsverlauf** (letzte Ausführung, Anzahl, verarbeitete Dateien). Jede Karte lässt sich ein-/ausschalten, bearbeiten, verschieben, duplizieren und löschen; manuelle Regeln haben eine Schaltfläche „Ausführen“. Gilt für die Tabs „Verschieben“ und „Sichern“.
- Neues **Bearbeitungsfenster** mit fünf Abschnitten: Grundlegendes, Bedingungen, Quelle, Ziel, Ausführungsart. Es arbeitet mit einem Entwurf, der erst mit „Speichern“ geschrieben und mit „Abbrechen“ verworfen wird; es lässt sich **verschieben und skalieren** und merkt sich die Größe.
- Ziele:
  - Neue Regeln haben „Ziel 1 (verschieben)“ und „Ziel 2 (kopieren)“; ein Ziel ohne Pfad wird nicht ausgeführt.
  - Eine Regel kann **nur ein „Verschieben“** haben; wird ein anderes Ziel darauf gesetzt, werden die übrigen automatisch zu Kopien, um Konflikte zu vermeiden.
  - „YAML-Wert ändern“ kann **mehrfach hinzugefügt** werden.
- Zwei Anhang-Optionen: „Anhänge beim Verschieben/Kopieren von Notizen mitverschieben“ (standardmäßig aus) und „Anhangpfade beim Verschieben/Kopieren anpassen“ (standardmäßig an; ausgegraut, solange die erste an ist). Beim Kopieren werden relative Anhanglinks so umgeschrieben, dass sie am neuen Ort gültig bleiben.
- „Jetzt einmal prüfen“ heißt jetzt „**Jetzt alle einmal ausführen**“, „Jetzt sichern“ heißt „**Jetzt alle einmal sichern**“.
- Die **erste Prüfung** nach dem Start wartet, bis Obsidian den Index aufgebaut hat und die Oberfläche frei ist, und durchsucht den Vault abschnittsweise; der Start wird nicht mehr gebremst.

**Externe Pfade: lokale Ordner werden jetzt „gemountet“**
- Lokale Ordner, Laufwerke und Netzfreigaben (IP/UNC/NAS) erscheinen nicht mehr als eigener virtueller Baum. Stattdessen wird im Vault ein **Link** angelegt (Junction unter Windows, sonst symbolischer Link), standardmäßig unter `External/<Anzeigename>`; der Ort ist im Bearbeitungsfenster änderbar.
- Nach dem Mounten ist es ein **normaler Ordner im Vault**: Verschieben, Bearbeiten, Umbenennen, Suche, Stapelumbenennen, Tags und Eigenschaften, automatische Link-Aktualisierung, Fokusbereich, Sortierung und Markierungen funktionieren direkt, ohne eigene Funktionen für externe Pfade. Lokale Einträge bieten daher die früheren externen Funktionen zum Verschieben/Kopieren/Bearbeiten/Importieren nicht mehr.
- Beim Start werden die Mounts geprüft, **wobei nur der Link im Vault betrachtet und der externe Ordner nicht angefasst wird**; ein getrenntes Laufwerk oder NAS blockiert die Oberfläche nicht. Erst „Mounts erneut prüfen“ in den Einstellungen testet die Erreichbarkeit (asynchron, mit Zeitlimit).
- Der Schalter auf der Karte eines externen Pfads legt den Link an (an) oder entfernt ihn (aus; nur der Link, externe Dateien bleiben unberührt). Das Bearbeitungsfenster hat „Mounten / Aushängen“ und eine Statusanzeige.
- Gemountete Ordner zeigen ein kleines Link-Symbol und bieten per Rechtsklick „Externen Ordner aushängen“. **Schutz**: Ein gemounteter Ordner (und jeder übergeordnete Ordner, der ihn enthält) kann im Vault nicht als Ganzes gelöscht werden, weil Obsidian sonst dem Link folgen und die echten externen Dateien löschen würde. Beim Umbenennen oder Verschieben werden die Einstellungen automatisch angepasst.
- Bestehende Automatisierungs- und Sicherungsregeln mit lokalen externen Pfaden **müssen nicht geändert werden**; sie zeigen automatisch auf den Pfad im Vault.
- Lokale Einträge haben keine Berechtigungsschalter „Ändern / Schreiben / Löschen“ mehr (nach dem Mounten übernimmt Obsidian die Operationen, das Plugin kann sie nicht abfangen).
- **WebDAV-/URL-Pfade bleiben unverändert**: eigener Bereich für externe Pfade mit Durchsuchen, Bearbeiten, Anlegen, Umbenennen, Löschen, Verschieben/Kopieren, Import in den Vault und allen Berechtigungen, auch mobil.

**Fortschrittsfenster und Stapelwarteschlange**
- HTML-, Markdown- und EPUB-Export sowie das Speichern mehrerer Bilder nutzen ein gemeinsames **Fortschrittsfenster**: Balken, aktuelles Element, verstrichene und geschätzte Restzeit, mit **Pause, Fortsetzen und Abbrechen**. Ausgaben werden laufend aufgelistet; ein Klick springt hin und hebt sie hervor. Das Fenster bleibt standardmäßig offen, kann aber nach Abschluss automatisch schließen. Beim Abbrechen bleiben fertige Dateien erhalten.
- Stapellöschen, Stapelumbenennen, YAML-Stapelbearbeitung, Eigenschaften-Stapelbearbeitung, Stapelerstellen, Duplikatbereinigung sowie Verschieben/Kopieren auf WebDAV laufen als **Warteschlange in Abschnitten**: Element für Element, mit regelmäßigen Pausen für die Oberfläche; ab 25 Elementen erscheint automatisch das Fortschrittsfenster.

**Große Vaults und Leistung**
- **Auf- und Zuklappen zeichnet nur den angeklickten Ordner neu**, nicht mehr den ganzen Baum; die Geschwindigkeit sinkt nicht mehr mit der Dateizahl (ein Ordner mit 1.368 Dateien stockte früher bei jedem Aufklappen 1–2 Sekunden).
- Ordner mit vielen Einträgen werden **portionsweise gerendert**: zuerst 150, dann je 200, nachgeladen kurz vor dem Ende. Beim Lokalisieren eines noch nicht geladenen Eintrags wird dessen Portion zuerst geladen; „Alle auswählen“ lädt vorher alles.
- **Sortierergebnisse werden zwischengespeichert**: Bleiben Inhalt, Sortiereinstellungen, angeheftete Einträge und manuelle Reihenfolge gleich, wird die letzte Sortierung übernommen. Zerlegung und Vergleichsfunktion für die Namenssortierung werden nur einmal erzeugt (in der Testumgebung sank das Sortieren von ca. 1.400 „Kapitel N“-Namen von etwa 100 ms auf 2 ms).
- Änderungen in Editor oder Vorschau (Tippen, Ansichtswechsel) lösen keine Neuberechnung der Tableiste mehr aus.
- Anhang-Verwaltung: Nachladen erfolgt automatisch, Video-Vorschaubilder erst bei Sichtbarkeit, Zeilen und Karten außerhalb des Bildschirms werden nicht layoutet.
- Vault-weite Durchläufe für Automatisierung und Sicherung laufen abschnittsweise.

**Angezeigte Informationen**
- **Jedes Element hat einen eigenen Stil**: Erweiterung, Erstellzeit, Änderungszeit, Größe, Statistik und YAML-Infos können „Standard folgen“, „Nur Text“ oder „Rahmen“ verwenden. Der bisherige „Infostil“ ist nun deren Standardwert.
- Neu: „**Dateien: Änderungszeit anzeigen**“ (standardmäßig aus), auch in der benutzerdefinierten Anordnung nutzbar.
- Erstellzeit und Größe teilten sich bisher die Darstellung und sind jetzt **unabhängig** (Farbe, Position, Verhalten bei Platzmangel). Alte Einstellungen werden automatisch aufgeteilt.
- Ordnerstatistik lautet nun „19 Dateien · 1 Ordner“.

**Tableiste**
- Neue Schalter „**Scroll-Schaltflächen links/rechts anzeigen**“ und „**Tab-Verwaltung aktivieren**“ (beide an); seitliche Tableisten haben Schaltflächen nach oben/unten.
- Neue Einstellung „**Tab-Anzeige**“ (obere/untere Tableiste):
  - **Responsiv** (Standard): Obsidians ursprüngliche Darstellung.
  - **Vollständig**: Jeder Tab zeigt den ganzen Titel; bei Platzmangel mit Mausrad oder Schaltflächen scrollen. Beim Wechsel wird der Tab sichtbar gescrollt.
  - **Überlauf**: Die Leiste wird möglichst gefüllt, der Rest landet im Menü „Mehr“ (mit Anzahl); der aktive Tab bleibt immer sichtbar. „Maximal angezeigte Tabs“ ist einstellbar.
  - **Dynamisches Kürzen**: Inaktive Tabs haben feste Breite und werden mit … gekürzt, der aktive zeigt den ganzen Titel, der beim Klicken mitwandert. Breite einstellbar.

**HTML-Export**
- Die **Oberflächensprache** wanderte von der Navigationsleiste ins Einstellungsmenü (Zahnrad); links neben der Auswahl der Inhaltssprache steht nun „Inhaltssprache“.
- Das Einstellungsmenü ist in „Oberfläche, Lesen, Seitenleiste, Themenwechsel-Animation“ gegliedert, mit neuer **Schriftgröße** (70–200 %, Regler oder −/＋, zurücksetzbar, wird gemerkt). Die Zurücksetzen-Schaltflächen sind jetzt Symbole.

**Aktivitätsprotokoll**
- Drei neue Eintragsarten: „**Kopieren**“ (Kopien der Automatisierung, auch extern), „**Export**“ und „**Fehler**“ (fehlgeschlagene Automatisierung oder Sicherung mit Ursache). Verschieben und Kopieren auf WebDAV wird ebenfalls protokolliert.
- Neue Darstellungsoption „**Farben der Protokollaktionen**“: je Aktion anpassbar und zurücksetzbar.

**Bildeditor**
- Neue Werkzeuge:
  - **Perspektivkorrektur**: vier Ecken ziehen, mit kleiner Live-Vorschau im Panel.
  - **Vergrößern / Super-Resolution**: hochwertiges Vergrößern mit Schärfen oder per KI; mit „Skalieren“ zum Werkzeug „Skalieren & Vergrößern“ mit Tabs zusammengefasst.
  - **Wasserzeichen entfernen**: Auswahl per Pinsel oder Rechteck; eingebautes Auffüllen aus Nachbarpixeln oder KI. Mit „Wasserzeichen hinzufügen“ zum Werkzeug „Wasserzeichen“ zusammengefasst.
  - **Filter**: 14 Voreinstellungen mit Stärke, Vignette und Körnung.
  - **Schwarzweiß**: Graustufen (mit Kanalmischung), reines Schwarzweiß (optional gerastert), Duoton, Invertieren.
  - **Weichzeichnen**: Gauß, Bewegung, Zoom; Mitte oder horizontaler Streifen können scharf bleiben (Tilt-Shift).
  - **Verpixeln**: mit Paletten wie Game Boy, CGA, PICO-8 und Dithering.
  - **Rahmen und runde Ecken**: durchgezogen, doppelt, gestrichelt, Schatten; Ecken bis zum Kreis.
  - **Transparenz**: eine Farbe transparent machen, Transparenz nach Helligkeit, Gesamtdeckkraft, transparente Stellen füllen.
  - **Sticker**: eingebaute Emojis oder eigene Bilder; ziehen, drehen, spiegeln, Deckkraft ändern.
  - **Bildinfo und EXIF**: Maße, Format, Dateigröße, Hauptfarben sowie EXIF-Daten wie Kamera, Blende, ISO und GPS, mit einem Klick kopierbar. Beim Speichern wird neu kodiert, EXIF bleibt in der neuen Datei nicht erhalten.
- **Zusammengelegte Werkzeuge**: „Anpassen + Farbkanäle + Filter“, „Zeichnen + Mosaik + Sticker“, „Skalieren + Vergrößern/Super-Resolution“ (Name „Skalieren & Vergrößern“) und „Wasserzeichen hinzufügen + entfernen“ (Name „Wasserzeichen“) sind je ein Werkzeug mit Tabs.
- **Eigene KI anbinden**: KI-Freistellen, Super-Resolution und Wasserzeichenentfernung nutzen jetzt deine eigene HTTP-API oder ein lokales ONNX-Modell, eingerichtet im Fenster „KI-Einstellungen“; standardmäßig keine Verbindung und kein Download. Das Fenster listet Links zu Open-Source-Projekten, deren LICENSE als MIT bestätigt ist (rembg, BiRefNet, Real-CUGAN, waifu2x, nunif, MI-GAN, ONNX Runtime). Die Schaltflächen öffnen nur die Projektseite; Modelle wählst und lädst du selbst (Lizenz je Modell bitte gesondert prüfen). Der frühere eingebaute Modell-Download wurde entfernt. API-Schlüssel werden im Klartext in der Plugin-Datendatei gespeichert.

**Sprachen**
- Japanisch vervollständigt: Alle neuen Zeichenketten sind übersetzt; Japanisch, traditionelles und vereinfachtes Chinesisch haben gleich viele Zeichenketten.
- Vereinfachtes Chinesisch verwendet einheitlich festlandchinesische Begriffe (z. B. 文件夹、文件、设置、菜单、默认、质量、缓存、记录、保存、链接、窗口); verbliebene traditionelle Zeichen wurden korrigiert (z. B. 「專注区」「右鍵選单」「貼上」).
- Traditionelles Chinesisch verwendet die festgelegten Begriffe 「文件夾、文件、文件名、擴展名、庫、搜索、插件、窗口、音頻」; „Convert“ ist einheitlich 「轉化」, und „Colors / Line / Filter“, die je nach Bildschirm Verschiedenes bedeuten, werden getrennt übersetzt.
- Der Befehl „Ansicht umschalten (Dateimanager → Fokusbereich → beide)“ heißt jetzt „**Layouts durchschalten**“ (fünf Layouts, Reihenfolge anpassbar).

**Projektweite Prüfung**
- Übersetzungen: 239 durch spätere Definitionen überschriebene Duplikate und 22 Übersetzungen entfernter Funktionen gelöscht; 97 traditionelle und 202 vereinfachte chinesische Einträge überarbeitet (Wortwahl und Zeichen); 6 ergänzt (nach Kontext getrennte Zeichenketten und zusammengelegte Werkzeuge).
- Begriffe: Traditionelles Chinesisch nutzt durchgehend 「**文件名、擴展名**」 ohne Mischung mit 「檔」-Formen; 「保險庫」 wurde zu 「庫」; 「浮水印」 im vereinfachten Chinesisch zum üblichen 「水印」.
- Code: 6 ungenutzte Funktionen und Variablen entfernt; 13 Sortiervergleiche nutzen nun einen gemeinsamen (`localeCompare` mit Optionen erzeugt ihn sonst jedes Mal neu); 2 zeilenweise DOM-Suchen durch direkte Zugriffe ersetzt; der globale Listener der Schnellsuche wird beim Schließen der Ansicht entfernt; die Mac-Erkennung für Kürzel nutzt Obsidians `Platform`; Zeilen werden nicht mehr per `innerHTML` geleert.
- **Freundlicher für das Obsidian-Review**: Der HTML-Export weist `innerHTML` nichts mehr zu (stattdessen `DOMParser`); Lesen-und-Ändern nutzt `Vault.process` (Tag-Bearbeitung, Inhaltsverzeichnis geteilter Notizen); das veraltete `workspace.activeLeaf` und das globale `window.app` werden nicht mehr verwendet; Protokollfarben nutzen CSS-Variablen statt dynamischer `<style>`-Elemente.
- Stile: 2 leere Regeln sowie `scrollbar-width` und `!important` entfernt (das Obsidian-Review warnt davor).
- Dokumentation: Veraltetes zu KI-Freistellen, Hinweisen, Namen der Sicherungsschaltflächen und Wortwahl korrigiert.

**Oberfläche und Feinschliff**
- Die Fenster für Automatisierung, externe Pfade, KI-Einstellungen und Ortsauswahl haben feste Standardgrößen und springen beim Umschalten nicht mehr; sie lassen sich skalieren. Die Fenster für Stapelumbenennen und YAML haben ebenfalls feste Höhe.

**Fehlerbehebungen**
- Die **nicht schließbare Vorschau** der Perspektivkorrektur behoben (jetzt kleine Vorschau im Panel, die Hauptansicht bleibt unverändert).
- Zweizeiligen Text der Schaltfläche „Zurücksetzen“ im Einstellungsmenü des HTML-Exports behoben.
- Zu kleines Eingabefeld für Ausschlussregeln im Automatisierungsfenster behoben.
- Die Erklärung im Tab „Export“ des Videoeditors verwendete ein anderes chinesisches Wort als der Tabname; behoben.

### 3.0.0

Diese Version bringt seit 2.1.0 viele neue Funktionen und behebt und ordnet zahlreiche alte Probleme. Die Änderungen sind unten nach Themen geordnet; Details stehen unter „Funktionen“ und „Anleitung“.

**Layouts und Oberfläche**
- **Fünf Layouts**: Dateimanager, Dateilisten-Manager, doppelter Dateimanager, Fokusbereich, Dateimanager & Fokusbereich. Umschalten mit einer **Durchschalt-Schaltfläche** (Auswahl und Reihenfolge einstellbar) oder mit getrennten Schaltflächen.
- Neue Einstellung „Stil des Dateimanager-Bereichs“: **Durchschalten** (Standard) oder **Eigene Bereiche** mit festem linken und rechten Bereich und je einem Auswahlmenü: Dateimanager, Ordnerbaum, Dateiliste, zweiter Dateimanager, Fokusbereich, Tags, Eigenschaften, Anhänge.
- **Dateilisten-Manager**: links nur Ordnerbaum und angeheftete/gemerkte Ordner, rechts die Dateien des angeklickten Ordners.
- **Doppelter Dateimanager**: zwei nebeneinander; Ziehen verschiebt, mit Shift wird kopiert.
- Der Trenner kann auf **Aufklappen beim Überfahren** gestellt werden: Ein Bereich wird zum schmalen Streifen und öffnet sich unter der Maus; die Breite wird gemerkt.
- Neues **Suchfeld** über dem Dateimanager mit `tag:` `file:` `path:` `ext:` `content:`, `/Pfad` und `//im ganzen Vault finden`.
- **Animationen** beim Aufklappen (vertikal gleiten, Wasserfall, Einblenden, Zoom, von links, Umklappen) mit einstellbarer Dauer, Kurve und Zeilenversatz.
- Einrückungslinien mit neuem Modus „**Theme folgen**“ (Standard): Theme bzw. Obsidian zeichnet alles; dazu eine Vorlage „Baumlinien“ (`│ ├── └──`).
- Einrückung, Auswahlrahmen und Position der Aufklappsymbole nutzen nun dieselbe Struktur wie Obsidians Datei-Explorer, sodass Themes (z. B. Steampunk-Zahnräder) direkt greifen.

**Anzeige und Markierungen**
- „**Darstellung und Position der Elemente**“: Dateiname, Ordnername, Dateiinfos, Statistik und YAML-Infos haben eigene Position (hinter dem Namen, darunter, ganz rechts), Farbe und Verhalten bei Platzmangel (kürzen, umbrechen, zu … verkleinern). Infostil: **Nur Text** oder **Rahmen**.
- „Eigene Sortierposition“: Zeile und Reihenfolge jedes Elements per Ziehen oder Rechtsklick ändern.
- **YAML-Eigenschaften neben Notizen anzeigen**: Namen und Beschriftung wählen, Pfade begrenzen oder ausschließen.
- **Pfad fokussieren**: Nur die Pfade der aktuellen und verlinkten Notizen bleiben normal, der Rest wird grau; die aktuelle Notiz kann automatisch verfolgt werden.
- **Symbole nach Dateityp** (Bild, Video, Audio, PDF, Code, Archiv, Office…) oder je Erweiterung.
- Das Öffnen-Symbol kann „über der Datei schweben“ oder „der Info-Reihenfolge folgen“.
- **Hervorhebungshintergrund und -rahmen**: für neue Einträge (nach Rechtsklick-Erstellen, Stapelerstellen, Export), für Auswahlfenster und ausgewählte Einträge, je mit Schalter und Farbe; leere Farbe folgt dem Theme.
- Alle Farbeinstellungen haben einen **Farbwähler**: HEX/RGB, häufige und eigene Farben, Bildschirmpipette.

**Anhang-Verwaltung (neu)**
- „Anhang-Verwaltung“ in der Werkzeugleiste listet alle Nicht-Markdown-Dateien nach **Pfad** oder **eigenen Kategorien**, mit vier Ansichten (Details, Vorschau + Details, Bildraster, Bildzeile), Typfiltern, Suche und Spaltenwahl.
- Anhänge können **Tags**, **Beschreibung** und **Kategorien** erhalten; sie liegen nur in den Plugin-Daten, Dateien werden nicht verändert.
- Beim Verschieben ist wählbar, ob **Links in Notizen aktualisiert** werden; bei Namenskonflikten: fragen, nummerieren, überschreiben oder beide behalten.

**Aktivitätsprotokoll und Papierkorb (neu)**
- Protokoll: Erstellen, Ändern, Verschieben, Umbenennen, Löschen und Sichern; bei Textdateien lassen sich **Änderungen vergleichen**; Suche, Sortierung, Export.
- Tab „Meldungen“: sammelt Aktionen halbautomatischer Regeln, die auf Bestätigung warten.
- **Papierkorb** (`.trash`): Vorschau, Wiederherstellen, endgültig löschen, leeren, Suche (`before:` `after:` `larger:` `smaller:`), auch im System-Dateimanager öffnen.

**Automatisierung und externe Pfade (neu)**
- **Automatisierung**: „Verschieben“-Regeln (verschieben, kopieren oder beides, mehrere Ziele) und „Sicherungs“-Regeln; halbautomatisch (mit Rückfrage) oder vollautomatisch, auf Wochentage und Zeiten begrenzbar.
- **Externe Pfade**: Ordner außerhalb des Vaults im Dateimanager: lokal, Laufwerke, Netzfreigaben (IP/UNC), NAS, WebDAV. Je Pfad Rechte für Lesen/Ändern/Schreiben/Löschen; Passwörter im Klartext, verschlüsselt oder bei jeder Nutzung eingeben.

**Export**
- **HTML-Export**: einzeln oder zusammengefasst; sieben Themestile (Schlicht, Basis, GitHub-ähnlich, Steampunk; drei davon jeweils als „Seitenleiste + Inhalt“ und „Seitenleiste + Inhaltswechsel“); Navigationsleiste, Volltextsuche, Inhaltssprache, hell/dunkel/automatisch mit Animation, Bild-Lightbox, einbettbare Anhänge.
- **MD-/EPUB-Export**: Markdown oder EPUB (optionales Titelbild, verschieb- und skalierbar passend zur empfohlenen Größe).

**Stapel- und Dateiwerkzeuge**
- **Zusammenführen/Teilen**: Zusammenführen mit Sortieren, Vorschau und Bearbeiten; Teilen nach Überschriftenebene oder Trennzeile, jeder Teil einzeln prüf- und bearbeitbar.
- **Inhalte stapelweise hinzufügen**: am Anfang, am Ende, unter einer Überschrift, an einer Zeile u. a., mit Variablen und Templater.
- **Eigenes Kopieren**: Formate für Pfade und Namen (absolut, relativ, Baum, eingerückter Baum).
- **Eigene Struktur**: Baum-, Einrückungs- oder Pfadliste einfügen und alle Ordner und Dateien auf einmal anlegen.
- **Doppelte/ähnliche Dateien finden**: identischer Inhalt, gleiche oder ähnliche Namen, ähnlicher Text, ähnliche Bilder, ähnliche Videos/Audios; Originalpfad festlegen, vergleichen, löschen oder verschieben.
- „**Mit anderer App öffnen…**“, **Dateien oder Ordner aus dem System hineinziehen**, **in eine Notiz ziehen fügt einen Link ein** (Format je Dateityp).
- „**An bestimmte Stelle verschieben…**“: Ziel in einer Vorschau wählen, mit Suche und Pfeiltasten.

**Bildeditor (neu)**
- Ein oder mehrere Bilder bearbeiten: Zuschneiden, Drehen und Spiegeln, Anpassen, Filter, Text- und Formbeschriftung, Nummernmarken, Mosaik und Verpixeln, Wasserzeichen, Freistellen (auch KI), Zusammenfügen und Teilen, Komposition und Stapeln, GIF erstellen; als neue Datei speichern oder überschreiben.

**Tableiste (neu)**
- Oben, unten, links oder rechts; seitlich auch nur Symbole. Rahmenfarben bei geteiltem Notizbereich, Neuer-Tab-Seite, Position neuer Tabs, Verhalten beim Schließen und **Einblenden beim Überfahren** für Tab- und Titelleiste.
- Fenster „**Tab-Verwaltung**“: Suche, Mehrfachauswahl, Anheften, Lesezeichen, Teilen, in neues Fenster verschieben, andere Tabs schließen.

**Tastaturbedienung und Kontextmenü-Verwaltung**
- Tastatur: Dateimanager fokussieren, zwischen Blöcken wechseln (Tab/Shift+Tab), Panels umschalten, oberstes Fenster schließen, dazu ein yazi-ähnlicher Tastenmodus.
- Menüverwaltung: Dateimanager, Tag-, Eigenschaften- und Anhang-Verwaltung haben **je eine eigene** Konfiguration; nummerierte Einträge; Export/Import; die Listen von „An bestimmte Stelle verschieben“ als Vorschau.

**Verbesserungen und Aufräumen**
- Einstellungen in zehn Kategorien: Allgemein, Anzeige und Markierungen, Tableiste, Darstellung, Kontextmenü-Verwaltung, Tastaturbedienung, Stapel und Vorlagen, HTML-Export, Automatisierung, Externe Pfade.
- Abhängige Einstellungen sind eingerückt und farbig markiert; bei ausgeschaltetem Schalter ausgegraut und gesperrt.
- Reste des abgeschafften „Tab-Stapelns“ und alte Übersetzungen entfernt, Begriffe im traditionellen Chinesisch vereinheitlicht (文件夾、搜索、窗口、插件), fehlende Übersetzungen in traditionellem und vereinfachtem Chinesisch und Japanisch ergänzt.
- Die Trennlinien in „An bestimmte Stelle verschieben“ entsprechen den Einstellungen: eine einzelne Linie.
- Der Bildeditor fragt vor dem Löschen eigener Collage-Vorlagen nach.

**Fehlerbehebungen**
- **Versetzte Einrückungslinien** im Dateimanager behoben (jetzt wie im Obsidian-Explorer).
- **Falsche Anzeige** beim Wechsel zwischen Dateimanager, Tag- und Eigenschaften-Verwaltung behoben, ebenso der Wechsel des Layouts zu „Dateimanager & Fokusbereich“ nach dem Fokusbereich.
- Leere Layouts nach dem Durchschalten (erst nach Neustart wieder gefüllt) behoben.

### 2.1.0

Diese Version erneuert das Stapelumbenennen, ergänzt Vim-artige Tasten, Untermenüs und verschiebbare Fenster und gliedert die Einstellungen in Kategorien, statt alles auf einmal zu rendern.

**Stapelumbenennen und Stapelerstellen**
- „Schemata“ heißen jetzt **Vorlagen**, standardmäßig ist keine aktiv; alte Schemata werden automatisch umgewandelt.
- Neue **Bearbeitungsformate**: Namensformat/Nummerierung, Namensformat/Nummer entfernen, Groß-/Kleinschreibung, Zeichen/Zeichenketten (ersetzen, löschen, verschieben), Listenersetzung. Mehrere Schritte kombinierbar: „Umwandeln“ fügt einen Schritt hinzu, erst „Anwenden“ benennt um.
- Die Vorschau **aktualisiert sich live** (auch noch nicht umgewandelte Einstellungen, mit Hinweis).
- Nummerierung mit Startwert, Schrittweite (auch absteigend), führenden Nullen, ausgelassenen Nummern, zyklischem Überspringen (`1 3 5 7`), Buchstabenfolgen (`a b c`, `Z Y X`), Gruppen (`A1 A2 A3 B1 B2 B3`), chinesischen Zahlen (`一二三`, `壹貳參`), Zeit und Ordner.
- Das Format kann am Anfang oder Ende oder vor/nach/zwischen dem N-ten Zeichen stehen, auch vom Ende gezählt.
- Entfernen löscht Nummern am Anfang/Ende, Datum, Uhrzeit, Klammerinhalte und überflüssige Leerzeichen; für reguläre Ausdrücke und Zeichenketten gibt es anklickbare **gängige Muster**.
- **Kontrollkästchen** je Datei, dazu alle, keine, umkehren und Auswahl nach eingegebenen Begriffen.
- **Stapelerstellen** vergibt jetzt erst die Namen und erstellt dann.

**Einfügen, Erstellen, Verschieben**
- Bei manueller Sortierung kann **über oder unter** der gewählten Datei eingefügt werden.
- Neu im Kontextmenü: „**Hier erstellen**: Notiz / Ordner / Base / Canvas / Vorlagen-Tagesnotiz“ und „Hier stapelweise erstellen…“.
- „**Schnell nach oben/unten…**“ verschiebt die Auswahl über oder unter einen Eintrag.
- Angeheftete Einträge können untereinander tauschen.

**Kontextmenü**
- **Untermenüs**: eigener Name und Symbol, verschachtelbar, einzeln aktivierbar.
- Die Verwaltung listet **Obsidian-eigene** und **von anderen Plugins** hinzugefügte Einträge.
- „Andere Dateitypen per Rechtsklick erstellen“ entfernt: Einträge anderer Plugins erscheinen jetzt automatisch.
- „Vollständigen Pfad kopieren“ heißt jetzt „**Gerätepfad kopieren**“.

**Vim-artige Tasten und Kürzel**
- Dateimanager, Tag- und Eigenschaften-Verwaltung sind damit bedienbar, folgen Obsidians Vim-Einstellung und lesen `.obsidian.vimrc`.
- Neue Befehle: Dateimanager fokussieren / Notizeditor fokussieren / Fokus wechseln.
- Einstellung „Taste für das Kontextmenü“ (Standard `Alt+M`).

**Sonstiges**
- Große Fenster sind jetzt **verschiebbar**.
- Namenssortierung unterstützt **chinesische Zahlen**.
- Neu: **＋** in der Werkzeugleiste (in neuem Tab öffnen), „Beim Schließen eines Tabs“, „Zuletzt geändert“.
- Die Einstellungen sind in Kategorien gegliedert; nur die aktuelle wird aufgebaut.

**Fehlerbehebungen**
- Klick auf „oben/unten“ bei „Einfügen“ und „Hier erstellen“ reagierte nicht.
- Nummerierungseinstellungen blieben nach Entfernen von `{n}` sichtbar.

### 2.0.0

Diese Version ergänzt Werkzeuge für Tags und Eigenschaften, Stapelverarbeitung und weitere Sortier- und Menüeinstellungen.

- **Tag-Verwaltung** und **Eigenschaften-Verwaltung** für den ganzen Vault (sortieren, verschachteln, suchen, umbenennen, zusammenführen, löschen, Ordnerkategorien, doppelte Tags entfernen, Typen stapelweise ändern…).
- **YAML-Stapelbearbeitung**, **Stapelerstellen**, **Listenersetzung** beim Umbenennen, **Verschieben nach Tag**, **Verschieben nach YAML**, **Namen kopieren**.
- **Kontextmenü-Verwaltung**, **Diesen Ordner sortieren…**, **Ordnerposition**, **Dateien ausblenden/ausschließen**, „Im Fokus-Dateimanager anzeigen“ im Tab-Kontextmenü.
- Behoben: Öffnen-Symbole wurden trotz deaktiviertem „Öffnen-Symbol anzeigen“ erzwungen.
- Schaltfläche „Aktualisieren“ entfernt (Markierungen aktualisieren sich selbst).

### 1.0.0

Erstveröffentlichung: Dateimanager und Fokusbereich, Stapelumbenennen, manuelle Sortierung, Öffnen-Markierungen und Lesezeichen-Abgleich, Theme-Kompatibilität, Einrückungslinien, Mehrsprachigkeit.

## Funktionen

### Layouts und Ansichten
- **Fünf Layouts**

| Layout | Inhalt |
| --- | --- |
| Dateimanager | Nur der Dateimanager |
| Dateilisten-Manager | Links Ordnerbaum + angeheftete/gemerkte Ordner, rechts die Dateien des gewählten Ordners (nur Dateien, keine Unterordner) |
| Doppelter Dateimanager | Zwei nebeneinander; Ziehen verschiebt, mit Shift wird kopiert |
| Fokusbereich | Nur der Fokusbereich |
| Dateimanager & Fokusbereich | Beide nebeneinander |

- **Stil des Dateimanager-Bereichs** (Einstellung): „Durchschalten“ wechselt per Werkzeugleiste zwischen den Layouts; „Eigene Bereiche“ legt links und rechts fest, je mit Auswahlmenü für Dateimanager, Ordnerbaum, Dateiliste, zweiten Dateimanager, Fokusbereich, Tags, Eigenschaften und Anhänge.
- **Panels per Klick wechseln**: Auswahl und Reihenfolge der Layouts für die Durchschalt-Schaltfläche (nur bei „Durchschalt-Schaltfläche (kombiniert)“).
- **Aufklappbarer Trenner** (bei zwei Bereichen): Ein Bereich wird zum Streifen und klappt beim Überfahren über den anderen; die Breite wird durch Ziehen am Rand eingestellt und gemerkt. Der normale Trenner ist ebenfalls ziehbar (Doppelklick setzt zurück).
- In der linken Seitenleiste oder im Hauptbereich öffnen; optional beim Aktivieren automatisch links. Schaltflächen mit Text, Symbol oder beidem.
- Zwei Stile: **Baum** (aufklappbare Ordner) und **Computer** (Pfadleiste, zurück/vor/hoch, anklickbare Pfadteile, Rechtsklick kopiert den Pfad, Maustasten zurück/vor, Alt+←/→, Backspace).
- Über Dateimanager, Dateiliste, doppeltem Manager und Fokusbereich kann ein **Suchfeld** erscheinen (siehe „Suche“).
- Das **＋** rechts in der ersten Zeile öffnet den Dateimanager in einem neuen Tab (im Hauptbereich ausgeblendet).
- Die Einstellungen haben zehn Kategorien; das Suchfeld durchsucht alle; `#` listet alle Abschnitte zum Springen. Abhängige Optionen sind eingerückt, markiert und bei ausgeschaltetem Schalter ausgegraut.

### Suche
Das Suchfeld unterstützt folgende Syntax (alle Begriffe müssen passen; `-` davor schließt aus):

| Schreibweise | Bedeutung |
| --- | --- |
| `Stichwort` | Unscharfe Suche in Datei-/Ordnernamen |
| `"ganze Wendung"` | In Anführungszeichen als eine Wendung |
| `file:` `path:` | Name enthält / ganzer Pfad enthält |
| `ext:png,jpg` | Erweiterungen (durch Komma getrennt) |
| `tag:project` | Notizen mit diesem Tag (inkl. Unter-Tags) |
| `content:` | Inhalt von Textdateien (in großen Vaults evtl. langsam) |
| `/Projects/2026/` | Pfadmodus: nach Pfad browsen, Ordnerinhalt anzeigen, Tab vervollständigt |
| `//proj notes` | Überall finden: unscharfe Pfadsuche, Enter zeigt in der Liste |
| `-tag:draft` | Ausschließen |

Tab springt zu den Treffern (dann `j` `k`), Shift/Ctrl+Enter öffnet in neuem Tab, Esc schließt die Treffer (nochmals: Suchfeld verlassen).

### Fokusbereich
- Mehrere benannte Bereiche (Tabs) anlegen, umbenennen, löschen, sortieren.
- Hinzufügen per „Zum Fokusbereich hinzufügen…“ oder Ziehen aus dem Dateimanager; Entfernen per Rechtsklick oder Zurückziehen.
- Ordner: „alle Ebenen einschließen“ oder „nur aktuelle Ebene“.
- **Temporäre Ordner**: virtuelle Ordner nur im Fokusbereich zum Ordnen der Verknüpfungen; es wird kein echter Ordner erstellt.

### Auswählen, Kopieren, Verschieben
- Mehrfachauswahl mit Ctrl/Shift, alles auswählen, Kopieren/Ausschneiden/Einfügen (Kürzel oder Kontextmenü), auf dem Desktop auch **zwischen Vaults**; relativen Pfad, Gerätepfad oder **Namen** kopieren (mehrere, je Zeile einer).
- **Eigenes Kopieren…**: absoluter Pfad, relativer Pfad, Baum oder eingerückter Baum, mit Einrückbreite und optionalem „/“ nach Ordnern.
- Auswahlmodus: Desktop per Rechtsklick „Auswahlmodus“; mobil **nach rechts wischen**, dann weitere antippen oder auf einem tieferen Eintrag erneut wischen, um alles dazwischen zu wählen.
- Verschieben per Ziehen. Der Schalter **ebenenübergreifendes Verschieben** kann das Ziehen auf eine Ebene beschränken; ist er aus, werden andere Ebenen beim Ziehen grau.
- Umbenennen mit Doppelklick (oder F2).
- **Einfügeposition**: bei manueller Sortierung über oder unter der gewählten Datei (Einstellung „Beim Einfügen“: unter / über / fragen).
- **Schnell nach oben/unten…**, **An bestimmte Stelle verschieben…**: Position in einer Vorschauliste wählen, mit Suche und Pfeiltasten, dazu „ganz nach oben / eins hoch / eins runter / ganz nach unten“.
- **Aus dem System hineinziehen** (Einstellung, standardmäßig aus): Elemente aus dem System-Explorer in den Dateimanager ziehen und Verschieben oder Kopieren wählen.
- **In Notizen ziehen**: Notizen und Dateien fügen `[Name](Pfad)` ein, Bilder `![Name](Pfad)`; das Linkformat je Typ (Bild, Video, Audio, Notiz, PDF, andere) ist anpassbar oder folgt Obsidians Einstellung.

### Stapelverarbeitung
- **Stapelumbenennen**: Schritte kombinieren mit Live-Vorschau; „Umwandeln“ fügt hinzu, erst „Anwenden“ benennt um.
  - Fünf Formate: Namensformat/Nummerierung, Namensformat/Nummer entfernen, Groß-/Kleinschreibung, Zeichen/Zeichenketten, Listenersetzung.
  - Platzhalter: `{n}` Nummer, `{a}`/`{A}` Buchstabe, `{name}` aktueller Name, `{i}` Reihenfolge, `{time}` Zeit, `{folder}` Ordnername, `{ext}` Erweiterung; Gruppen `{n1}` `{n2}` `{a1}` `{A1}` `{a2}` `{A2}`.
  - Nummerierung: Startwert (Zahl, Buchstabe, chinesische Zahl), Schrittweite, führende Nullen, ausgelassene Nummern, zyklisches Überspringen, Gruppengröße, Zahlenstil (automatisch / arabisch / 一二三 / 壹貳參). Zeit: jetzt, Erstell- oder Änderungszeit.
  - Kontrollkästchen je Datei; als **Vorlage** speicherbar; per Ordner-Rechtsklick auch die enthaltenen Dateien umbenennen.
- **Stapelerstellen**: Typ (Notiz, Ordner, Vorlagen-Tagesnotiz, Base, Canvas…), Anzahl und Namen wählen, in der Vorschau benennen, dann „Erstellen“. Standardlimit 10, bis 50 einstellbar.
- **Eigene Struktur…**: Baum (`├── └── │`), Einrückung (Leerzeichen/Tab), relative oder absolute Pfade einfügen. Sofortige Prüfung mit Anzahl der Ordner und Dateien; `/` am Ende bedeutet Ordner, ohne Erweiterung `.md`, nur Texttypen. Bei vorhandenen Namen: alle überschreiben (alte in den Papierkorb), alle überspringen oder einzeln.
- **YAML-Stapelbearbeitung**: Eigenschaften hinzufügen, bearbeiten, löschen, sortieren, für alle oder einige Dateien; Datums- und Datum-Zeit-Typen, eigene Werte je Datei, Vorschau (mit Quelltextvergleich) und gespeicherte Schemata.
- **Inhalte hinzufügen…**: in angehakte Dateien am Dateianfang, am Textanfang (nach YAML), am Ende, unter einer Überschrift, nach einer Zeilennummer oder nach Zeilen mit bestimmtem Text. Variablen (`{{name}}` `{{filename}}` `{{path}}` `{{folder}}` `{{ext}}` `{{index}}` `{{count}}` `{{date}}` `{{time}}` `{{datetime}}` `{{date:YYYY/MM/DD}}`) und **Templater**-Syntax; eigener Inhalt je Datei, bereits enthaltende Dateien werden übersprungen; erst Vorschau.
- **Zusammenführen/Teilen…**
  - Zusammenführen: Reihenfolge (⋮⋮ ziehen oder ↑↓), Trenner (Linie, Leerzeile, Dateiname als Überschrift…), YAML (nur erstes / alle / keines), nach Vorschau bearbeitbar; Originale behalten oder in den Papierkorb.
  - Teilen: nach Überschriftenebene oder passender Trennzeile (gleich / enthält / Regex); Überschriftzeile, Vorspann und Dateinamen wählbar; jeder Teil einzeln prüfbar. Originale behalten, durch Links ersetzen oder in den Papierkorb.
- **Dateien nach Tag / YAML verschieben**: siehe unten.
- **Doppelte/ähnliche Dateien finden…**: siehe unten.

### Doppelte/ähnliche Dateien finden
- Umfang: ganzer Vault, gewählter Ordner oder mehrere eigene Pfade; optional nur bestimmte Erweiterungen.
- Methoden (kombinierbar): identischer Inhalt (Größe und Hash), gleiche/ähnliche Namen (inkl. „(1)“, „copy“, „副本“), ähnlicher Text, ähnliche Bilder, ähnliche Videos/Audios (gleiche Dauer, ähnliche Größe).
- Ergebnisse gruppiert, nach Speicher oder Anzahl sortierbar; je Gruppe „Diese behalten, Rest markieren“. Ab zwei Pfaden kann einer **Originalpfad** sein, alles andere gilt als Duplikat.
- Nebeneinander vergleichen, dann markierte Dateien löschen (Papierkorb) oder verschieben; mindestens eine je Gruppe bleibt.

### Tag-Verwaltung
- Alle Tags mit Nummer, Status, Name, Notiz, zuletzt verwendet und Anzahl; Spaltenbreiten ziehbar.
- Erste Zeile: Sortierung (Name A→Z / Z→A, zuletzt verwendet neu→alt / alt→neu, manuell), verschachtelte Tags, alles auf-/zuklappen, Suche, doppelte Tags entfernen, **＋** für Tab.
- **Status (Sperre)**: gesperrte Tags können nicht umbenannt, gelöscht oder zusammengeführt werden.
- **Tag-Notizen**; **zuletzt verwendet** als `m`/`h`/`d`/`y`.
- Kontextmenü: Tag erstellen, Suche (einschließen/ausschließen, sammelbar), Namen kopieren (optional mit #), umbenennen, Auswahlmodus, zusammenführen, löschen, sperren, Ordnerkategorien, Dateien mit Tag aufklappen, hoch/runter/Ebene höher/tiefer.
- **Doppelte Tags entfernen**: findet ähnliche Namen; du wählst, welchen du behältst, dann zusammenführen oder löschen. Schwelle einstellbar.
- **⌄** links vom Namen klappt die Notizen mit diesem Tag auf.

### Eigenschaften-Verwaltung
- Alle Eigenschaften mit Nummer, Typsymbol, Name und Anzahl; das Symbol folgt dem in Obsidian festgelegten Typ.
- Erste Zeile: Sortierung (Name A→Z / Z→A, manuell), auf-/zuklappen, Suche, **＋** für Tab.
- Listentypen lassen sich aufklappen (Werte mit Häufigkeit); Werte per Rechtsklick umbenennen oder löschen (in allen Notizen).
- Kontextmenü: Typ (stapelweise), umbenennen, löschen, Auswahlmodus, kopieren (Name / Typ + Name / mit Werten), Wert hinzufügen, Suche, Eigenschaft erstellen, Ordnerkategorien, hoch/runter/Ebene.
- Hier angelegte Ordner dienen auch als Kategorien in der YAML-Stapelbearbeitung.

### Anhang-Verwaltung
„Anhang-Verwaltung“ listet **alle Nicht-Markdown-Dateien** im Vault.

- **Darstellung**: nach Pfad (Baum) oder eigenen Kategorien; Ansichten: Details, Vorschau + Details, Bildraster, Bildzeile.
- **Filter**: Anhangtypen (Bild, Video, Audio, PDF…, Standard: Bilder). Erweiterungen je Typ editierbar, eigene Typen möglich.
- **Suche**: Name, Erweiterung (`.png`), Tag (`#Tag`), Beschreibung.
- **Spalten**: wählbar und sortierbar; „Spaltenformat…“ auch im Spalten-Kontextmenü.
- **Tags, Beschreibungen, Kategorien**: nur in den Plugin-Daten; Dateien bleiben unverändert. Kategorien mit Name, Hintergrund- und Textfarbe.
- Kontextmenü: in neuem Tab öffnen, mit Systemprogramm öffnen, im Dateimanager zeigen, Link kopieren (relativ/absolut), Kategorie zuweisen/entfernen, Beschreibung und Kategorie bearbeiten, Stapelumbenennen, Bild bearbeiten, löschen (Papierkorb).
- **Externe Pfade einschließen** (Einstellung): nur lokale Ordner; standardmäßig aus.
- **Beim Verschieben** (Einstellung): Links „automatisch aktualisieren (Standard) / jedes Mal fragen / nicht aktualisieren“; bei gleichem Namen fragen, nummerieren, überschreiben oder beide behalten. Mit „Anhänge mitverschieben“ werden auch anderweitig genutzte Anhänge kopiert statt verschoben.
- Vorschau für Bilder, Video, Audio u. a.; bei zu großen oder nicht unterstützten Dateien Hinweis auf das Systemprogramm.

<div style="
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  grid-template-rows: repeat(2, 1fr);
  gap: 10px;
  width: 100%;
  height: 500px;
">

  <img src="attachments/SnowAir_2026-12-11_12-52-33.png"
       style="width:100%;height:100%;object-fit:cover;border-radius:8px;">

  <img src="attachments/SnowAir_2026-12-11_12-52-42.png"
       style="width:100%;height:100%;object-fit:cover;border-radius:8px;">

  <img src="attachments/SnowAir_2026-12-11_12-52-50.png"
       style="width:100%;height:100%;object-fit:cover;border-radius:8px;">

  <img src="attachments/SnowAir_2026-12-11_12-53-04.png"
       style="width:100%;height:100%;object-fit:cover;border-radius:8px;">

</div>

### Aktivitätsprotokoll und Papierkorb
Über die Schaltfläche links neben „Plugin-Einstellungen“ in der Werkzeugleiste. Drei Tabs:

| Tab | Inhalt |
| --- | --- |
| Protokoll | Erstellen, Ändern, Verschieben, Umbenennen, Löschen, Sichern. Suche (Name, Pfad, Erweiterung, Datum, Uhrzeit), Sortierung (neu→alt / alt→neu), Export, Leeren; bei „Ändern“ von Textdateien zeigt **Vergleichen** die Unterschiede. Protokollierung abschaltbar, Höchstzahl einstellbar (500–50000) |
| Meldungen | Wartende Aktionen halbautomatischer Regeln; einzeln oder alle bestätigen/ignorieren; unbeantwortete landen nach Zeitablauf hier |
| Papierkorb | `.trash` durchsuchen: Vorschau, Wiederherstellen (Ordner wählbar), endgültig löschen, leeren; Syntax `file:` `path:` `ext:` `before:` `after:` `larger:` `smaller:` und `-Ausschluss`; auch im System-Dateimanager |

> Der Papierkorb hat nur Inhalt, wenn Obsidians Einstellung „Gelöschte Dateien“ auf den Ordner `.trash` steht.

### Automatisierung
Einstellungen → „Automatisierung“. Zwei Regeltypen: **Verschieben** und **Sichern**.

```mermaid
flowchart TD
    A["Zeitgesteuerte Prüfung<br/>(Intervall, Uhrzeiten, Wochentage)"] --> B{"Regel erfüllt?"}
    B -- Nein --> A
    B -- Ja --> C{"Modus"}
    C -- Vollautomatisch --> E["Aktion direkt ausführen"]
    C -- Halbautomatisch --> D["Hinweis zeigen / in „Meldungen“"]
    D -- Du bestätigst --> E
    D -- Ignoriert oder Zeitablauf --> F["Überspringen oder nach „Meldungen“"]
    E --> G["Ins Protokoll schreiben"]
    F --> G
```

- **Verschiebe-Regeln**: „verschieben“, „kopieren“ oder beides, mit **mehreren Zielen** (nur das erste „Verschieben“ verschiebt wirklich, die übrigen gelten als Kopie).
  - Typ **Notizen (YAML-Eigenschaften)**: Bedingungen mit „enthält“, „=“, `> < ≥ ≤` (Zahlen, Datum `2026-12-05`, Uhrzeit `09:30`, relativ wie `today`, `now+3d`, `today-1w`) und Bereichen (links ≤ Eigenschaft ≤ rechts), mit AND/OR kombinierbar. Je Notiz greift nur die erste passende Regel.
  - Typ **Dateien (externe Pfade möglich)**: nach Name, Erweiterung (`jpg, png, *.pdf, report*`) oder Pfad.
  - Ziele können „in neuen Ordner legen“ und Namensregeln nutzen (`{name}` `{ext}` `{date}` `{time}` `{datetime}` `{date:YYYYMMDD}` `{seq}` `{prop:Eigenschaft}` `{folder}`); bei Namenskonflikt fragen, nummerieren, überschreiben, überspringen oder beide behalten.
- **Sicherungsregeln**: kopieren Dateien, die „seit Anlegen der Regel (oder seit der letzten Sicherung) geändert“ wurden; vorhandene Sicherungen überschreiben oder beide behalten (mit Zeitstempel).
- Je Regel: aktiv, Modus, Such- und Ausschlusspfade, Intervall (Monate, Tage, Stunden, Minuten, Sekunden, Millisekunden, mindestens 200 ms; **zu kurze Intervalle durchsuchen ständig den ganzen Vault und können Ruckeln verursachen**), Zeitfenster (Wochentage, Uhrzeiten, Monatstage), nur die bearbeitete Notiz prüfen.
- Der Befehl „Automatisierungsprüfung jetzt ausführen“ startet sie manuell.

### Externe Pfade
Einstellungen → „Externe Pfade“: Orte außerhalb des Vaults in den Dateimanager holen. Je nach Pfadtyp:

```mermaid
flowchart LR
    A["Lokaler Ordner / Laufwerk<br/>Netzfreigabe (UNC) / NAS"] -- Mounten (Link anlegen) --> B["Im Vault: External/Name"]
    B --> C["Wie ein normaler Vault-Ordner<br/>Verschieben, Bearbeiten, Suche, Tags, Links…"]
    D["WebDAV / URL"] --> E["Eigener Bereich „Externe Pfade“"]
    E --> F["Durchsuchen, Bearbeiten, Anlegen, Verschieben, Kopieren<br/>Import in den Vault (auch mobil)"]
```

**Lokal, Laufwerke, Netzfreigaben (gemountet)**
- Im Vault entsteht ein Link (Junction unter Windows, sonst symbolischer Link), standardmäßig `External/<Anzeigename>`, änderbar unter „Mount-Ort im Vault“; doppelte Namen erhalten eine Nummer. Danach ist es ein normaler Ordner mit allen Funktionen, ohne getrenntes Verhalten für „extern“.
- Der Schalter der Pfadkarte mountet (Link anlegen) oder hängt aus (nur den Link entfernen; externe Dateien bleiben). Das Bearbeitungsfenster zeigt „Mounten / Aushängen“ und den Status: gemountet, nicht gemountet, verlinkt aber externer Ordner nicht erreichbar (Laufwerk/Netz getrennt), Name bereits anderweitig verlinkt, oder echter Ordner gleichen Namens im Vault vorhanden.
- Beim Start wird nur der Link betrachtet, ein getrenntes Laufwerk blockiert Obsidian nicht. „Mounts erneut prüfen“ neben der Überschrift testet die Erreichbarkeit (asynchron, mit Zeitlimit).
- Gemountete Ordner haben ein Link-Symbol; „Externen Ordner aushängen“ entfernt den Link und deaktiviert den Pfad. **Gemountete Ordner und ihre übergeordneten Ordner können im Vault nicht als Ganzes gelöscht werden** (stattdessen aushängen), sonst würde Obsidian über den Link die echten Dateien löschen. Umbenennen oder Verschieben passt die Einstellungen an.
- Regeln, die diesen Pfad verwenden, zeigen automatisch auf den Mount-Pfad.
- Obsidians eigene Operationen verwalten die Dateien, daher gibt es keine Schalter „Ändern / Schreiben / Löschen“; die Symbole der Systemrechte werden weiterhin angezeigt.
- Nur Desktop. Windows-Junctions zeigen nur auf lokale Datenträger; für Netzfreigaben (UNC) wird ein symbolischer Link versucht, der ggf. Entwicklermodus oder Administratorrechte braucht. Obsidian indiziert den ganzen externen Ordner; mounte bei großen lieber einen Unterordner. Obsidian Sync, Git und andere Sync-/Backup-Werkzeuge behandeln Links ggf. anders; externe Änderungen erscheinen evtl. leicht verzögert.

**WebDAV-/URL-Pfade (eigener Bereich)**
- Im Bereich „Externe Pfade“: durchsuchen, Notizen/Dateien/Ordner anlegen, umbenennen, löschen, verschieben und kopieren (in den Vault oder einen anderen Pfad), externe md- und Textdateien bearbeiten (Ctrl+S speichert); Vault-Dateien haben „In externen Pfad verschieben/kopieren…“, und **Import in den Vault** ist möglich. Auch mobil.
- Je Pfad Konto und **Passwortspeicherung**: Klartext in den Plugin-Daten, **verschlüsselt** (Schlüssel bleibt auf diesem Gerät, nicht im Vault, nicht synchronisiert) oder **jedes Mal eingeben** (nur im Speicher).
- **Rechte**: Symbole für Lesen, Ändern, Schreiben, Löschen: hell = erlaubt, dunkel = nicht erlaubt, gestrichelt = unbekannt; im Plugin zusätzlich sperrbar (nur Lesen). Regeln beachten diese Rechte.
- „Verbindung testen“ prüft den Pfad.

### Export
Notizen oder Ordner wählen, Rechtsklick: „HTML exportieren…“ oder „MD/EPUB exportieren…“.

```mermaid
flowchart LR
    S["Notizen / Ordner wählen"] --> M{"Exportart"}
    M -- Einzeln --> A["Eine Datei je Notiz<br/>Ordnerstruktur optional"]
    M -- Zusammengefasst --> B["Alles in eine Datei<br/>Ordner werden Überschriften"]
    A --> F{"Format"}
    B --> F
    F -- HTML --> H["Themestil + Navigation + Anhänge"]
    F -- MD --> MD["Markdown + Anhangordner"]
    F -- EPUB --> E["Ein Kapitel je Notiz + Titelbild"]
```

- **HTML-Export**
  - Themestile: Schlicht (ohne Seiten- und Navigationsleiste), Basis, GitHub-ähnlich, Steampunk; die letzten drei als „Seitenleiste + Inhalt“ (alles fortlaufend) und „Seitenleiste + Inhaltswechsel“ (eine Notiz). Stile duplizier- und anpassbar (eingebaute nutzen CSS-Variablen wie `--bg`, `--fg`, `--accent`).
  - Seitenfunktionen (je Stil): Navigationsleiste, Volltextsuche (vor/zurück, Sprung zu Nummer, Hervorhebung), Inhaltssprache (gleichnamige Notizen mit Sprachsuffix wie `name.zh-TW.md`, `name.en.md` werden vereint), hell/dunkel/automatisch mit Animation, Position der Seitenleisten-Schaltfläche (auch frei ziehbar), Seitenleiste beim Klick auf den Inhalt einklappen, Bild-Lightbox (Mausrad oder Zweifinger-Zoom), Baumlinien und Symbolstile.
  - Anhänge: Bilder, Video, Audio **einbettbar** (base64, HTML funktioniert allein); nicht exportierte bleiben Links. Links zu nicht exportierten Notizen zeigen „Diese Datei ist nicht im Export enthalten“ oder führen zum Original; verlinkte Notizen können mitexportiert werden.
  - Zusammengefasst: Ordner als Überschrift oder Übersichtsseite (Klick in der Seitenleiste zeigt alle Notizen).
- **MD-/EPUB-Export**
  - Markdown: einzeln mit Ordnerstruktur; zusammengefasst wahlweise mit YAML-Eigenschaften je Notiz (sonst entfernt). Verwendete Bilder, Video, Audio u. a. können in einen Anhangordner kopiert und die Links angepasst werden.
  - EPUB: jede Notiz ein Kapitel (mit Bildern, ohne Video und Audio). Einzeln = ein Buch je Notiz, zusammengefasst = ein Buch. Autor und **Titelbild** einstellbar (empfohlen 1600 × 2560 px, 5:8, mindestens 625 × 1000 px; verschieben, skalieren, drehen).
- Einstellungen: Standardordner, nach Export öffnen, Umgang mit vorhandenen Dateien, neue Einträge hervorheben.

### Bildeditor
„Bild bearbeiten“ im Kontextmenü der Anhang-Verwaltung oder des Dateimanagers. Mehrere Bilder ladbar; die meisten Änderungen gelten für alle angehakten.

| Kategorie | Werkzeuge |
| --- | --- |
| Transformieren | Zuschneiden (Rechteck, Ellipse, eigenes Polygon, **umgekehrt**, gleiche Größe an verschiedenen Stellen), Drehen und Spiegeln, **Skalieren & Vergrößern** (inkl. KI-Super-Resolution), Leinwand erweitern |
| Anpassen | Helligkeit, Kontrast, Belichtung, Farbtemperatur, Tönung, Farbton, Sättigung, Luminanz, Farbkanäle, Einfärben, Farbe ersetzen |
| Effekte | Weichzeichnen, Mosaik, Verpixeln, Spiegelsymmetrie, Farbreduktion (Dithering) u. a. |
| Beschriften | Pinsel, Textmarker, Radierer, Text, Pfeile und Formen, **Nummernmarken** (neu nummerierbar), **Wasserzeichen** (Text/Bild hinzufügen oder entfernen), Rahmen |
| Hintergrund | **Freistellen**: Farb-/Kantenerkennung oder eigene KI (HTTP-API oder lokales `.onnx`-Modell, siehe unten) |
| Zusammenfügen und Teilen | horizontal/vertikal, Raster, **eigenes Layout** (Felder in der Vorschau zeichnen, verschiedene Formen), in Kacheln teilen |
| Komposition und Stapeln | Mischmodi, Ebenenposition und -reihenfolge, automatische Leinwandvergrößerung |
| Ausgabe | aktuelles oder angehakte Bilder speichern, überschreiben oder neu, Format und Qualität, **Zielgröße (KB)**, PNG-8, **GIF erstellen**, in die Zwischenablage |

- Transformationen zeigen zuerst eine „noch nicht umgewandelte“ Vorschau und gelten nach Anwenden, mit Rückgängig/Wiederholen; Zusammenfügen, Komposition und Teilen aktualisieren **live**.
- Eigene Collagen als Vorlage speicherbar; Löschen mit ✕ oben rechts (mit Rückfrage).
- **KI-Funktionen verbinden und laden standardmäßig nichts**: In „KI-Einstellungen“ eigene HTTP-API-Adresse eintragen oder lokales `.onnx`-Modell wählen. Lokale Modelle laden die ONNX-Laufzeit von jsDelivr und brauchen den Desktop; Modelle werden nie automatisch geladen.

### Tableiste und Tab-Verwaltung
Einstellungen → „Tableiste“.

- **Position**: oben, unten, links, rechts; seitlich nur Symbole möglich, Breite einstellbar.
- **Rahmen bei geteiltem Notizbereich**: eine Farbe je Fensterbereich (1 → Farbe 1, 2 → Farbe 2, danach zyklisch); seitliche Leisten können je Bereich in Segmente mit gleicher Farbe geteilt werden.
- **Neuer Tab**: leerer Tab mit Obsidians Standard oder gewählter Notiz; Position neuer und duplizierter Tabs einstellbar; nur für Plugin-Menüs oder alle neuen Tabs.
- **Tab schließen**: zum zuletzt genutzten, linken oder rechten Tab, oder Obsidian-Standard.
- Pfad unter der Tableiste (Ordnerpfad vor dem Titel); Klick lokalisiert, Doppelklick benennt um.
- **Einblenden beim Überfahren**: Tableiste und Titelleiste darunter (zurück/vor, Titel und Pfad) verstecken sich und gleiten am Rand heraus; „überlagern“ oder „Inhalt verschieben“, Ausblendverzögerung einstellbar.
- Hintergrundfarbe der Tableiste (leer = Obsidians Seitenleistenfarbe), Schaltflächen zum Umschalten der Seitenleisten.
- **Scroll-Schaltflächen** (an): links/rechts neben der Leiste, seitlich hoch/runter; Mausrad scrollt ebenfalls. Abschaltbar; bei Überlauf nicht benutzt.
- **Tab-Verwaltung** (an): Schaltfläche und Eintrag im Tab-Kontextmenü; ganz abschaltbar.
- **Tab-Anzeige** (nur oben/unten):
  - **Responsiv** (Standard): Titel schrumpfen bei vielen Tabs.
  - **Vollständig**: ganze Titel; scrollen per Rad oder Schaltfläche; neue oder gewählte Tabs werden sichtbar.
  - **Überlauf**: passende Tabs vollständig, Rest im Menü „Mehr“ (mit Anzahl); aktiver Tab bleibt. „Maximal angezeigte Tabs“: 0 = möglichst füllen, sonst Obergrenze.
  - **Dynamisches Kürzen**: inaktive mit fester Breite (einstellbar, Standard 110 px) und …, nur der aktive vollständig.
- Fenster **Tab-Verwaltung**: Titelsuche; alle/keine; anheften, Lesezeichen (Obsidians Core-Plugin), rechts/unten teilen, in neues Fenster, ausgewählte/andere/rechte schließen, im Dateimanager zeigen; jeder Tab „ganz nach oben / unten / an diese Nummer“, mit Ladestatus.

### Sortierung
- Standard (Obsidian), manuell, Name A→Z / Z→A, geändert neu→alt / alt→neu, erstellt neu→alt / alt→neu. Namenssortierung kennt **chinesische Zahlen** (`第二章` vor `第十章`).
- **Ordnerposition**: oben, unten oder nach Name mit gleichnamigen Dateien gemischt.
- Manuell: hoch, runter, Ebene höher/tiefer, anheften, ziehen, zurücksetzen (mit Rückfrage). „Diesen Ordner sortieren…“ ordnet nach Name oder Zeit, optional mit allen Unterordnern.

### Angezeigte Informationen
- Ordner: Dateianzahl (zählbare Erweiterungen wählbar, rekursiv möglich) und Unterordner („19 Dateien · 1 Ordner“); Dateien: Erweiterung, Erstellzeit, **Änderungszeit**, Größe; dazu gewählte **YAML-Eigenschaften**.
- **Darstellung und Position**: jedes Element (Dateiname, Ordnername, Erweiterung, Erstellzeit, Änderungszeit, Größe, Statistik, YAML) hat **eigene** Position (hinter dem Namen, darunter, ganz rechts), Farbe und Verhalten bei Platzmangel (belassen, zu … verkleinern, nächste Zeile). Erweiterung, Zeiten, Größe, Statistik und YAML haben zudem **eigenen Stil**: Standard, Nur Text, Rahmen (abgerundet, in Elementfarbe). „Infostil“ ist der Standardwert.
- **Eigene Sortierposition**: Elemente ziehen oder per Rechtsklick ordnen; Zeile 1 ist die Namenszeile, weitere stehen darunter. Die „Position“-Einstellungen gelten dann nicht.
- Namen: mit … kürzen, vollständig mit Umbruch oder ohne Umbruch (horizontal scrollen); Schriftgröße folgt standardmäßig Obsidian.
- Größenformat: automatische Einheit oder eigene Einheit/Dezimalstellen/Basis.
- Hover zeigt Änderungs- und Erstellzeit; „Eigenschaften…“ zeigt Größe, Zeiten und Ordnersummen, je Zeile mit Kopierschaltfläche.
- **Pfad der aktuellen Notiz fokussieren**: nur dieser Pfad bleibt normal; optional auch die verlinkter Notizen. „Automatisch zur Notiz folgen“ ist an (auch im Menü der Werkzeugleiste); Schaltfläche links vom Protokoll.

### Dateien öffnen
- Einfachklick öffnet; abschaltbar zugunsten eines Öffnen-Symbols neben der Datei.
- Im aktuellen oder neuen Tab; Kontextmenü: öffnen, neuer Tab rechts, rechts teilen, neues Fenster, im Ordner zeigen, **Mit anderer App öffnen…** (Desktop).
- Klick auf Ordner wählt nur, erst der Pfeil klappt (einstellbar). „Alle auf-/zuklappen“ als eine Schaltfläche möglich, mit Ausschlussliste.
- **Vom Tab lokalisieren**: Tab-Kontextmenü → „Im Fokus-Dateimanager anzeigen“; oder Dateiname unter der Tableiste anklicken (Doppelklick benennt um).
- Beim Öffnen und Notizwechsel kann automatisch zur aktuellen Notiz gescrollt und aufgeklappt werden (an).

### Markierungen und Hervorhebungen
- Öffnen-Markierungen für sichtbare und Hintergrund-Tabs; Zeichen, Symbol oder Emoji und Farbe anpassbar. Symbol „über der Datei schweben“ oder „der Info-Reihenfolge folgen“.
- Anheftmarken und **Abgleich mit Obsidian-Lesezeichen**.
- **Hervorhebungen** (Einstellungen → Allgemein):

| Element | Standard |
| --- | --- |
| Hintergrund nach dem Hinzufügen (Rechtsklick-Erstellen, Stapelerstellen, Export) | An |
| Rahmen für Auswahlfenster (Dateimanager, Kontextmenü, Dialoge) | Aus |
| Rahmen für ausgewählte Einträge | Aus |
| Hintergrund für ausgewählte Einträge | An |

  Jeweils mit Farbe; leer folgt der Akzentfarbe des Themes; bei ausgeschaltetem Schalter ausgegraut.

### Neue Dateien
- „**Hier erstellen**“: Notiz, Ordner, Base, Canvas, Vorlagen-Tagesnotiz, „Hier stapelweise erstellen…“, „Eigene Struktur…“. Bei Ordnern darin, bei Dateien in manueller Sortierung darüber oder darunter. Der neue Eintrag kann automatisch angezeigt werden.
- Vorlagen-Tagesnotizen: mehrere Vorlagenpfade (Dateien oder Ordner) und Namensformat.
- „Neu…“-Einträge anderer Plugins (z. B. Excalidraw) erscheinen automatisch.

### Dateien ausblenden / ausschließen
- Kontextmenü „Ausblenden / einblenden (ausschließen)“; Liste in den Einstellungen editierbar (Namen, Pfade, Platzhalter).
- Die Augen-Schaltfläche zeigt ausgeschlossene Einträge (standardmäßig verborgen, sonst blass). Gilt nur für den Dateimanager, nicht für den Fokusbereich.

### Kontextmenü-Verwaltung
Einstellungen → „Kontextmenü-Verwaltung“.

```mermaid
flowchart LR
    A["Menü wählen<br/>Datei- / Tag- / Eigenschaften- / Anhang-Verwaltung"] --> B["Liste (nummeriert)"]
    B --> C["Ein/Aus"]
    B --> D["Symbol ändern"]
    B --> E["An bestimmte Stelle verschieben…"]
    B --> F["In Untermenü / Untermenü anlegen"]
    B --> G["Trennlinie<br/>(verschieben, entfernen, hinzufügen)"]
    B --> H["JSON exportieren/importieren"]
```

- Die vier Bereiche haben **je eigene** Menüeinstellungen.
- Jeder Eintrag: ein/aus, verschieben, anderes Symbol oder „**An bestimmte Stelle verschieben…**“ per Vorschau. Trennlinien sind eine Linie und verschieb-, entfern- und hinzufügbar.
- Die Liste zeigt **Obsidian-eigene Funktionen** und Einträge **anderer Plugins** (mit Quelle). Letztere erscheinen nach einmaligem Rechtsklick oder über „Einträge anderer Plugins suchen“; die Anzeige ist abschaltbar.
- **Untermenüs**: Name und Symbol, verschachtelbar, einzeln aktivierbar; deaktiviert wandern die Funktionen zurück; Überfahren klappt auf.
- **Export/Import**: Reihenfolge, Schalter, Symbole und Untermenüs aller vier Menüs als JSON.

### Tastaturbedienung und Vim-artige Tasten
Einstellungen → „Tastaturbedienung“.

- **Fokus und Blockwechsel**: Ein Kürzel setzt den Fokus in den Dateimanager (z. B. `Alt+1`); dort wechselt `Tab`/`Shift+Tab` den Block (Leiste, Suche, Liste…); `Shift+1`…`Shift+5` schaltet Panels (Dateien, Tags, Eigenschaften, Anhänge, Protokoll); Fokus in per Menü geöffnete Fenster, `Alt+Q` schließt das oberste (Windows belegt `Win+Q`). Alle Kürzel anpassbar, leer = aus.
- **Vim-artige Tasten**: Obsidians Vim-Einstellung folgen (Standard), immer an oder aus. Standardbelegung:

| Taste | Funktion |
| --- | --- |
| `j` `k` `h` `l`, Pfeile | Runter, hoch, zuklappen oder zum Elternordner, aufklappen oder öffnen |
| `gg` `G`, `3G` | Erster, letzter, dritter Eintrag |
| `Ctrl+d` `Ctrl+u` | Halbe Seite runter, hoch |
| `Enter` `t` `s` | Öffnen, in neuem Tab, rechts |
| `zo` `zc` `zR` `zM` | Auf-, zuklappen, alle auf, alle zu |
| `v` `V` `Space` `Esc` | Visueller Modus, alles wählen, Eintrag (de)markieren, abbrechen |
| `yy` `dd` `p` `P` | Kopieren, Ausschneiden (in Tag-/Eigenschaften-Verwaltung: Löschen), Einfügen, darüber einfügen |
| `D` `r` `a` `A` | Löschen, Umbenennen, neue Notiz, neuer Ordner |
| `J` `K` | In manueller Sortierung runter, hoch |
| `yp` `yn` | Pfad kopieren, Name kopieren |
| `m` `L` `/` | Tags zusammenführen, (ent)sperren, Suche (Tag-Verwaltung) |
| `Ctrl+w w` | Zurück zum Editor |
| `.` | Kontextmenü öffnen |
| `?` | Tastenhilfe |

  Befehle akzeptieren Zahlen davor (`5j`); Folgen wie `gg`, `dd` nacheinander (Wartezeit einstellbar). Eingabefelder werden nicht abgefangen. In der „Tastenzuordnung“ hinzufügen, entfernen, zurücksetzen oder per „Aufnehmen“ die Taste drücken; `.obsidian.vimrc` wird gelesen (`nmap` `nnoremap` `map` `noremap` `unmap` `let mapleader`, nur Taste-auf-Taste).
- **yazi-ähnlicher Modus** (optional): `h j k l` bewegen, `Space`/`v` wählen, `y` kopieren, `x` ausschneiden, `p` einfügen, `d` löschen, `r` umbenennen, `a` erstellen, `m` Kontextmenü, `/` suchen, `Tab` Block, `~` Hilfe; in Datei-, Tag-, Eigenschaften- und Anhang-Panel.
- **Taste für das Kontextmenü** (Standard `Alt+M`) des gewählten Eintrags.

### Darstellung und Themes
- Nutzt Obsidians native Klassen und Baumstruktur, sodass Themes und CSS-Snippets direkt wirken; Einrückung und Pfeilposition bestimmt das Theme („Einrückungslinien“: Theme / Plugin-Stil / keine).
- Aufklappsymbole sowie Ordner- und Dateisymbole (nach Typ oder Erweiterung) durch Symbolnamen oder Emoji ersetzbar; Auswahl mit Kategorien, „Alle“ und Suche.
- Je Eintrag Symbol, Text- und Hintergrundfarbe, Deckkraft; mehrere Darstellungsvorlagen speicherbar.
- Einrückungslinien (Plugin-Stil): Schalter, Farbe, Deckkraft, Stärke, Abstand, Vorlagen (inkl. „Baumlinien“), eigenes CSS, Export/Import.
- Aufklappanimationen: vertikal gleiten, Wasserfall, Einblenden, Hineinzoomen, von links, Umklappen; je eigene Parameter; lange Listen animieren nur die ersten Zeilen.
- Farbwähler: HEX/RGB/Farbname, häufige und eigene Farben, Pipette.

### Sprachen
- Eingebaut: English, 繁體中文, 簡體中文, 日本語, Deutsch, Русский. Folgt standardmäßig der Systemsprache, sonst Englisch.
- Traditionelles Chinesisch ist die hauptsächlich gepflegte Sprache (Begriffe 「文件夾、文件、文件名、擴展名、庫、搜索、插件、窗口、添加」); vereinfachtes Chinesisch und Japanisch sind maschinell übersetzt, alle drei mit gleich vielen Zeichenketten; Deutsch und Russisch decken nur gut 10 % ab (der Rest erscheint auf Englisch). Maschinenübersetzungen können ungenau sein.
- Englische Vorlage als JSON exportieren, übersetzen, importieren; importierte Sprachen erscheinen mit Dateinamen und sind entfernbar.

## Anleitung

### Layouts und Panels wechseln
1. Die Layout-Schaltfläche (Durchschalten) wechselt zum nächsten Layout; „Tag-“, „Eigenschaften-“ und „Anhang-Verwaltung“ rechts schalten den linken Bereich um, erneutes Klicken führt zurück zum Dateimanager.
2. Ein Panel als eigenen Tab: das **＋** ganz rechts in seiner ersten Zeile oder der Befehl „… in einem Tab öffnen“.
3. Links und rechts selbst belegen: Einstellungen → „Stil des Dateimanager-Bereichs“ auf „Eigene Bereiche“.

### Tags ordnen
1. **Umbenennen**: Tag doppelklicken (oder wählen und F2). Beim Umbenennen eines übergeordneten Tags ändern sich die untergeordneten mit.
2. **Zusammenführen**: Tags wählen → „Tags zusammenführen…“. Vorhandenes Tag = aufgehen lassen; neuer Name = umbenennen und zusammenführen; dann wählen, ob die Tags in Notizen „durch den neuen Namen ersetzt“, „ganz gelöscht“ oder „nur das # entfernt“ werden.
3. **Löschen**: „Tag löschen…“, „ganz löschen“ oder „nur # entfernen“.
4. **Suchen**: „Suche (einschließen/ausschließen)“ springt zur Obsidian-Suche; für Kombinationen erst „Zu Suchbedingungen hinzufügen“, dann „Suche ausführen“.
5. **Doppelte Tags entfernen**: Schaltfläche in der ersten Zeile, Schwelle anpassen, je Gruppe ein Tag behalten, dann „Zusammenführen“ oder „Löschen“.
6. Gesperrte Tags bleiben unverändert.

### Eigenschaften ordnen
1. Eigenschaften wählen (`Ctrl`/`Shift` oder „Auswahlmodus“) → Rechtsklick: Typ ändern, umbenennen, löschen, kopieren, Werte hinzufügen.
2. Listeneigenschaft aufklappen; Rechtsklick auf einen Wert zum Umbenennen oder Löschen (alle Notizen werden aktualisiert).
3. „Eigenschaft erstellen“ legt sie mit Typ an; „Ordner erstellen“ kategorisiert, sodass die YAML-Stapelbearbeitung danach filtern kann.

### Stapelumbenennen
1. Dateien (oder Ordner) wählen → „Stapelumbenennen…“.
2. Unter „Bearbeitungsformat“ eine Operation wählen und ausfüllen; die Vorschau aktualisiert sich.
3. „Umwandeln“ fügt den Schritt hinzu, ggf. weitere (z. B. erst alte Nummern entfernen, dann neue vergeben).
4. Mit Kontrollkästchen, alle/keine/umkehren oder Stichwörtern die Dateien bestimmen.
5. „Anwenden“. Häufige Kombinationen „Als Vorlage speichern“.

```mermaid
flowchart LR
    A["Bearbeitungsformat<br/>(eines von fünf)"] -- Umwandeln --> B["Ausstehende Schritte<br/>(↑↓, ✎, ✕)"]
    B -- weiteren Schritt --> A
    B --> C["Vorschau<br/>(Dateien anhaken)"]
    C -- Anwenden --> D["Wirklich umbenannt"]
    B -- Als Vorlage speichern --> T["Vorlage"]
```

### YAML stapelweise bearbeiten
1. Dateien (oder Ordner) wählen → „YAML stapelweise bearbeiten…“.
2. Oben zwischen „Hinzufügen / Bearbeiten / Löschen / Sortieren“ wechseln und den Umfang wählen.
3. **Hinzufügen**: ein Name je Zeile oder `Name=Wert`; Werttyp wählen und ob Vorhandenes übersprungen, überschrieben oder zur Liste zusammengeführt wird.
4. **Wertbereich**: „Dem Umfang folgen“ (eine Eingabe) oder „Jeden Wert einzeln eingeben“.
5. „Umwandeln“ stellt in die Warteschlange; Vorschau oder Quelltextvergleich prüfen, dann „Anwenden“.

### Dateien nach Tag / YAML verschieben
1. Dateien oder Ordner wählen → „Nach Tag verschieben…“ oder „Nach YAML verschieben…“.
2. Ein-/Ausschlussbedingungen setzen (Datumstypen mit Bereichen); Treffer erscheinen sofort und lassen sich abwählen.
3. Ziel eingeben oder wählen, „Verschieben“; fehlende Ziele werden angelegt, gleichnamige Dateien übersprungen.

### Externen Ordner mounten
1. Einstellungen → „Externe Pfade“ → „Externen Pfad hinzufügen“; Ordner, Laufwerk oder Freigabe eintragen (z. B. `D:\Novel`, `\\NAS\media`).
2. „Speichern“: Es entsteht der Link `External/<Anzeigename>`; erscheint er nicht sofort, kurz warten oder Obsidian neu laden.
3. Wie jeder Vault-Ordner nutzen; das Link-Symbol kennzeichnet ihn.
4. Nicht mehr anzeigen: „Externen Ordner aushängen“ oder Schalter ausschalten. Externe Dateien bleiben unberührt.
5. Ist Laufwerk oder NAS offline, bleibt der Link, lässt sich aber nicht öffnen; nach dem Verbinden funktioniert er wieder. Prüfen mit „Mounts erneut prüfen“.

### Automatische Sicherung einrichten
1. Einstellungen → „Automatisierung“ → „Regel hinzufügen“, Typ „Sichern“.
2. Quellen unter „Zu sichernde Ordner/Dateien“ (Vault oder extern), Ziel unter „Sicherungspfad“, dann „Prüfen, ob der Ort gültig ist“.
3. Modus, Intervall und Umgang mit vorhandenen Sicherungen festlegen.
4. Im Tab „Protokoll“ kontrollieren; manuell mit „Jetzt alle einmal sichern“.

### Als Webseite exportieren
1. Notizen oder Ordner wählen → „HTML exportieren…“.
2. Einzeln oder zusammengefasst, Themestil (Schlicht / Basis / GitHub-ähnlich / Steampunk), Anhänge einbetten oder verlinken.
3. Mit „Erste Notiz als Vorschau“ prüfen, dann „Exportieren“.

### Kontextmenü anpassen
1. Einstellungen → „Kontextmenü-Verwaltung“, Bereich wählen.
2. Je Zeile: ein/aus, Symbol ändern, in Untermenü, an bestimmte Stelle, hoch/runter.
3. „Untermenü hinzufügen“; auch Einträge anderer Plugins und von Obsidian stehen in der Liste.
4. „Standardreihenfolge und -schalter wiederherstellen“ löscht auch eigene Symbole, Trennlinien und Untermenüs.

### Spalten anpassen
- Rechtsklick auf Kopf oder Zelle in Tag-, Eigenschaften- oder Anhang-Verwaltung → „Spaltenformat…“: links/zentriert/rechts, eigener Versatz, Umbruch, automatische Breite (diese / alle), eigene Breite, zurücksetzen.
- Spaltentrenner zum Ändern der Breite ziehen.

## Befehle

| Befehl | Beschreibung |
| --- | --- |
| Fokus-Dateimanager in der Seitenleiste öffnen | Öffnet in der Seitenleiste |
| Fokus-Dateimanager im Hauptbereich öffnen | Öffnet im Hauptbereich |
| Nur Dateimanager / nur Fokusbereich / beide / durchschalten | Layout wechseln (keine Standardkürzel; selbst festlegen) |
| Dateimanager / Tag-Verwaltung / Eigenschaften-Verwaltung links anzeigen | Inhalt des linken Bereichs wechseln |
| Tag-Verwaltung / Eigenschaften-Verwaltung in Tab öffnen | Panel in neuem Tab öffnen |
| Dateimanager fokussieren / Notizeditor fokussieren | Fokus in den Dateimanager oder zurück zur letzten Notiz |
| Fokus zwischen Notiz und Dateimanager wechseln | Ein Kürzel hin und zurück |
| Automatisierungsprüfung jetzt ausführen | Regeln manuell prüfen |

## Installation

**Manuell:** `main.js`, `manifest.json` und `styles.css` aus dem neuesten [Release](../../releases) laden, nach `<Vault>/.obsidian/plugins/focus-file-manager/` legen und das Plugin in den Einstellungen aktivieren.

**BRAT:** Die URL dieses Repositorys im BRAT-Plugin hinzufügen.

Öffnen über das Ribbon-Symbol oder die Befehlspalette („Fokus-Dateimanager in der Seitenleiste / im Hauptbereich öffnen“).

## Hinweise

- **Keine Telemetrie, keine Kosten, keine eigenmächtigen Verbindungen.** Nur diese Funktionen verbinden sich, und nur, wenn du sie nutzt:
  - **WebDAV-Pfade**: verbinden sich mit dem von dir eingetragenen Server.
  - **KI-Funktionen des Bildeditors**: nur, wenn du in „KI-Einstellungen“ eine HTTP-API eingetragen (Bilder werden dorthin gesendet) oder ein lokales ONNX-Modell gewählt hast (die Laufzeit kommt von jsDelivr); Modelle werden nicht automatisch geladen. Ohne Nutzung keine Verbindung.
- **Das Mounten** legt nur einen Link an (keine Kopie): Die Dateien darin sind die echten externen Dateien; Löschen oder Ändern im Vault löscht oder ändert sie. Das Plugin verhindert das Löschen des ganzen gemounteten Ordners, kann aber Operationen an den Dateien darin nicht einschränken.
- Dateien außerhalb des Vaults werden nur durch deine Aktionen berührt: Kopieren/Ausschneiden/Einfügen zwischen Vaults (Zwischenablage und eine kleine Datei `obsidian-ffm-clipboard.json` im Temp-Ordner des Betriebssystems), externe Pfade (WebDAV), Verschieben und Sichern durch Regeln, Export/Import von Stil- oder Sprachdateien an absolute Pfade, „Im Ordner zeigen“, „Mit anderer App öffnen“.
- **Tags, Eigenschaften, YAML, Inhalte hinzufügen, Zusammenführen/Teilen, Verschieben und Regeln ändern oder verschieben deine Dateien direkt.** Sichere vorher den Vault und prüfe große Änderungen in der Vorschau.
  - Umbenennen, Zusammenführen und Löschen von Tags ändert `#Tag` im Text und `tags` im Frontmatter (dort als Liste neu geschrieben); `#Text` in Codeblöcken ist kein Tag und bleibt.
  - YAML-Stapelbearbeitung und Eigenschaftsaktionen schreiben über Obsidians Frontmatter-Schnittstelle; Kommentare und Formatierung im YAML können verloren gehen.
  - Tag-Notizen, Sperren, Ordner, „zuletzt verwendet“ sowie Anhang-Tags, -Beschreibungen und -Kategorien liegen nur in den Plugin-Einstellungen, nicht in Notizen.
  - Passwörter als „Klartext“ liegen unverändert in `data.json`; empfohlen: „verschlüsselt“ oder „jedes Mal eingeben“.
- „Verschieben“-Regeln können Dateien vom Ursprungsort entfernen; wichtige Regeln zuerst eine Weile halbautomatisch betreiben.
- Einige nicht dokumentierte Obsidian-Interna werden genutzt (Core-Plugin Lesezeichen, Kürzel-Einstellungsseite, Core-Suche, Eigenschaftstypen, Handler-Liste des Dateimenüs, Tab-Schließen und Aufbau der Tableiste); sie können sich mit Obsidian-Versionen ändern.
- Um Einträge anderer Plugins aufzulisten, ruft das Plugin beim Rechtsklick deren registrierte Dateimenü-Handler auf und liest nur die Einträge; die Funktion läuft erst beim Anklicken.
- „Zuletzt geändert“ (standardmäßig aus) schreibt, wenn aktiviert, eine Eigenschaft ins Frontmatter bearbeiteter Notizen.
- Mobil ist noch experimentell: Funktionen zwischen Vaults, Mounten lokaler Ordner und lokale ONNX-Modelle gibt es nur am Desktop; Ziehen wird auf Touchscreens nicht unterstützt.

## Rückmeldungen

Bei Problemen oder Vorschlägen [eröffne ein Issue](https://github.com/yuri55448/Focus-File-Manager/issues) im GitHub-Projekt. Angaben zu Obsidian-Version, Plugin-Version, Theme und Schritten zum Nachstellen (oder Screenshots) erleichtern die Bearbeitung.
