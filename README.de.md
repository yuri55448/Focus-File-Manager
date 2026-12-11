# Focus File Manager

[English](Focus%20File%20Manager/README.md) | [繁體中文](README.zh-TW.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | **Deutsch** | [Русский](README.ru.md)

Ein Dateiverwaltungs-Plugin für Obsidian, das „das, was du gerade brauchst" griffbereit hält – statt dich immer wieder durch den Ordnerbaum zu schicken.

- **Dateiverwaltung** und **Fokuszonen**: Eine Fokuszone enthält Verknüpfungen zu Dateien und Ordnern; du kannst mehrere benannte Zonen anlegen.
- **Fünf Layouts**: Dateiverwaltung, Dateilisten-Verwaltung, doppelte Dateiverwaltung, Fokuszone, Dateiverwaltung & Fokuszone. Du kannst auch selbst festlegen, was der linke und der rechte Bereich zeigen.
- **Drei Verwaltungspanels**: Tag-Verwaltung, Eigenschaftsverwaltung und Anhangsverwaltung, dazu ein Aktivitätsprotokoll und ein Papierkorb.
- **Stapelwerkzeuge**: Stapel-Umbenennen, Stapel-Erstellen, YAML stapelweise bearbeiten, Inhalt stapelweise hinzufügen, Dateien zusammenführen / teilen, Dateien nach Tags oder YAML verschieben, doppelte / ähnliche Dateien finden.
- **Automatisierung**: Dateien automatisch (oder nach Rückfrage) verschieben, kopieren oder sichern – und externe Pfade außerhalb des Vaults verwalten (lokale Ordner, Netzlaufwerke, NAS, WebDAV).
- **Export**: HTML-Seiten, Markdown und EPUB.
- **Bildeditor**: Zuschneiden, Anpassen, Filter, Anmerkungen, Zusammenfügen, Hintergrund entfernen, GIF und mehr.
- **Tableiste, Tastaturbedienung, Vim-ähnliche Tasten, Verwaltung des Kontextmenüs**.

> **Hinweis zur Sprache:** Die deutsche Oberfläche ist nur teilweise übersetzt. Texte ohne deutsche Übersetzung erscheinen im Plugin auf Englisch; in dieser Anleitung stehen sie dann ebenfalls auf Englisch in Anführungszeichen.

<div style="
  display: grid;
  grid-template-columns: 1.65fr 1fr;
  gap: 8px;
  height: 1000px;
">

  <!-- 左側主圖 -->
  <div style="height: 100%; overflow: hidden;">
    <img src="attachments/Pasted%20image%2020261211115712.png"
         style="width:100%; height:100%; object-fit:cover; border-radius:8px;">
  </div>

  <!-- 右側小圖 -->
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

![SnowAir_Video_2026-12-11_12-40-32_00-00_01-24.mp4](attachments/SnowAir_Video_2026-12-11_12-40-32_00-00_01-24.mp4)

![SnowAir_Video_2026-12-11_13-23-28.mp4](attachments/SnowAir_Video_2026-12-11_13-23-28.mp4)

## Überblick

```mermaid
flowchart LR
    subgraph Toolbar["Werkzeugleiste"]
        T1["Layout-Schaltfläche<br/>(durchschalten oder einzeln)"]
        T2["Tag-Verwaltung"]
        T3["Eigenschaftsverwaltung"]
        T4["Anhangsverwaltung"]
        T5["Aktivitätsprotokoll / Papierkorb"]
        T6["Plugin-Einstellungen"]
    end
    subgraph LeftArea["Linker Bereich (Standard)"]
        L1["Dateiverwaltung"]
        L2["Dateilisten-Verwaltung"]
        L3["Tag- / Eigenschafts- / Anhangsverwaltung"]
    end
    subgraph RightArea["Rechter Bereich (Standard)"]
        R1["Fokuszone"]
        R2["Zweite Dateiverwaltung"]
    end
    T1 --> L1
    T1 --> L2
    T1 --> R1
    T2 --> L3
    T3 --> L3
    T4 --> L3
    T5 --> LOG["Fenster des Aktivitätsprotokolls<br/>Einträge / Meldungen / Papierkorb"]
    L1 -- per Ziehen hinzufügen --> R1
    L1 -- Rechtsklick: Stapelwerkzeuge --> BATCH["Umbenennen / YAML / Verschieben / Export…"]
    AUTO["Automatisierungsregeln"] --> LOG
```

## Änderungsverlauf

### 3.0.0

Diese Version bringt gegenüber 2.1.0 sehr viele neue Funktionen und behebt oder bereinigt mehrere ältere Probleme. Die folgende Liste ist nach Themen geordnet; Details stehen unter „Funktionen" und „Anleitungen".

**Layouts und Oberfläche**
- **Fünf Layouts**: Dateiverwaltung, Dateilisten-Verwaltung, doppelte Dateiverwaltung, Fokuszone, Dateiverwaltung & Fokuszone. Die Werkzeugleiste schaltet mit **einer Schaltfläche** durch (du wählst, welche Layouts in welcher Reihenfolge dazugehören) – oder du nutzt einzelne Schaltflächen.
- Einstellung „File manager area style": **Cycle** (Standard) oder **Custom areas** – zwei feste Bereiche (links und rechts), jeweils mit einer Auswahlliste für Dateiverwaltung, Ordnerbaum, Dateiliste, zweite Dateiverwaltung, Fokuszone, Tags, Eigenschaften oder Anhänge.
- **Dateilisten-Verwaltung**: Links nur der Ordnerbaum samt angehefteten / mit Lesezeichen versehenen Ordnern, rechts die Dateien des angeklickten Ordners.
- **Doppelte Dateiverwaltung**: Zwei Dateiverwaltungen nebeneinander. Ziehen dazwischen verschiebt, mit Shift wird kopiert.
- Der Trenner zwischen zwei Bereichen kann sich **beim Überfahren aufklappen**: Ein Bereich schrumpft zu einem schmalen Streifen und klappt auf, wenn der Zeiger ihn berührt; die Breite wird gemerkt.
- Ein **Suchfeld** über der Dateiverwaltung versteht `tag:` `file:` `path:` `ext:` `content:` sowie `/Pfad` und `//im ganzen Vault finden`.
- Ordner klappen mit einer **Animation** auf (vertikales Gleiten, Kaskade, Einblenden, Zoom, Gleiten von links, Falten); Dauer, Verlauf und Verzögerung pro Zeile sind einstellbar.
- Die Einrückungslinien haben einen neuen Modus „**Design folgen**" (Standard): Einrückung und Linien zeichnet allein das Theme oder Obsidian. Neu ist außerdem die Vorlage „Tree lines" (`│ ├── └──`).
- Einrückung, Auswahlrahmen und Position des Aufklapp-Symbols der Baumzeilen nutzen jetzt dieselbe Struktur wie Obsidians eigener Datei-Explorer, sodass Themes (zum Beispiel die Zahnrad-Symbole eines Steampunk-Themes) direkt greifen.

**Anzeige und Markierungen**
- „**Elementdarstellung**": Dateiname, Ordnername, Dateiinfo, Statistik und YAML-Info haben jeweils eine eigene Position (hinter dem Namen, unter dem Namen, rechtes Zeilenende), Farbe und ein Verhalten bei Platzmangel (kürzen, umbrechen, auf … verkleinern). Der Info-Stil kann **Reiner Text** oder **umrahmt** sein.
- Mit einer eigenen Reihenfolge (Ziehen oder Rechtsklick) ordnest du die Elemente nach Zeile und Position.
- **YAML-Eigenschaften neben Notizen anzeigen**: Eigenschaftsnamen und Anzeigebezeichnungen festlegen, Pfade ein- oder ausschließen.
- **Pfad fokussieren**: Nur der Pfad der aktuellen Notiz und ihrer verlinkten Notizen bleibt normal, alles andere wird abgedunkelt; das kann der aktuellen Notiz automatisch folgen.
- **Dateisymbole nach Typ** (Bilder, Video, Audio, PDF, Code, Archive, Office …) und Symbole für einzelne Endungen.
- Das „Geöffnet"-Symbol kann „über der Datei schweben" oder „der Reihenfolge der Dateiinfo folgen".
- **Hervorhebung von Hintergründen und Rahmen**: Hintergrundhervorhebung nach neuen Elementen (gilt für Erstellen per Rechtsklick, Stapel-Erstellen und Export), ein Rahmen für das ausgewählte Fenster sowie Rahmen und Hintergrund für ausgewählte Elemente – jeweils mit Schalter und Farbe; eine leere Farbe folgt dem Theme.
- Jede Farbeinstellung hat jetzt eine **Farbauswahl**: HEX- / RGB-Eingabe, häufige Farben, eigene Farben und eine Bildschirm-Pipette.

**Anhangsverwaltung (neu)**
- Die neue „Anhangsverwaltung" listet alle Nicht-Markdown-Dateien des Vaults, gruppiert **nach Pfad** oder nach **eigenen Kategorien**, mit vier Ansichten (Details, Vorschaubild + Details, Bilder nebeneinander, Bilder einspaltig), Typfiltern, Suche und Spaltenauswahl.
- Jeder Anhang kann **Tags**, eine **Beschreibung** und **Kategorien** haben. Sie liegen nur in den Plugin-Daten und verändern die Datei nie.
- Beim Verschieben von Anhängen kannst du wählen, ob die **Links in Notizen aktualisiert** werden; bei Namenskonflikten kann gefragt, nummeriert, überschrieben oder beides behalten werden.

**Aktivitätsprotokoll und Papierkorb (neu)**
- Aktivitätsprotokoll: Es zeichnet Erstellen, Ändern, Verschieben, Umbenennen, Löschen und Sichern von Dateien auf; bei Textdateien kannst du die **Änderungen vergleichen**; durchsuchbar, sortierbar und exportierbar.
- Reiter „Meldungen": sammelt die Aktionen, die halbautomatische Regeln von dir bestätigt haben möchten.
- **Papierkorb** (`.trash`): Vorschau, Wiederherstellen, endgültig löschen, leeren, suchen (`before:` `after:` `larger:` `smaller:`) oder den Ordner im Datei-Manager des Systems öffnen.

**Automatisierung und externe Pfade (neu)**
- **Automatisierung**: Regeln „Verschieben" (verschieben, kopieren oder beides, mit mehreren Zielen) und „Sicherung"; wähle halbautomatisch (erst fragen) oder vollautomatisch und beschränke auf bestimmte Wochentage und Zeiten.
- **Externe Pfade**: Ordner außerhalb des Vaults erscheinen in der Dateiverwaltung – lokale Ordner, Laufwerke, Netzfreigaben (IP / UNC), NAS, WebDAV. Jeder Pfad hat Rechte für Lesen / Ändern / Schreiben / Löschen, und das Passwort lässt sich als Klartext, verschlüsselt oder bei jeder Nutzung abfragen speichern.

**Export**
- **HTML exportieren**: getrennter oder zusammengeführter Export; sieben Theme-Stile (einfach, Basis, GitHub-artig, Steampunk, drei davon jeweils als „Seitenleiste + Inhalt" und „Seitenleiste + Inhalt (umschaltbar)"); Navigationsleiste, Volltextsuche, Umschalter für die Inhaltssprache, helles / dunkles / automatisches Theme mit Wechselanimation, Bild-Lightbox, eingebettete Anhänge.
- **MD/EPUB exportieren**: Markdown oder EPUB (mit optionalem Titelbild, das du verschieben und zoomen kannst, um die empfohlene Größe zu treffen).

**Stapel- und Dateiwerkzeuge**
- **Dateien zusammenführen / teilen**: Beim Zusammenführen kannst du ordnen, in der Vorschau ansehen und das Ergebnis bearbeiten; geteilt wird nach Überschriftsebene oder einer eigenen Trennzeile, und jeder Teil lässt sich einzeln ansehen und bearbeiten.
- **Inhalt stapelweise hinzufügen**: Inhalt am Anfang, am Ende, unter einer Überschrift, nach einer bestimmten Zeile usw. einfügen; mit Variablen und Templater.
- **Benutzerdefiniert kopieren**: Pfade und Namen in einem Format deiner Wahl kopieren (absoluter Pfad, relativer Pfad, Baum, eingerückter Baum).
- **Custom structure**: Einen Baum, eine eingerückte Liste oder eine Pfadliste einfügen und ganze Ordner- und Dateistrukturen auf einmal anlegen.
- **Doppelte / ähnliche Dateien finden**: identischer Inhalt, gleiche oder ähnliche Namen, ähnlicher Text, ähnliche Bilder, ähnliche Videos / Audios; einen Originalpfad festlegen, in der Vorschau vergleichen, löschen oder verschieben.
- „**Open with another app…**", **Dateien und Ordner vom System hineinziehen** und **Ziehen in eine Notiz fügt einen Link ein** (das Format ist je Dateityp einstellbar).
- „**An eine Position verschieben…**": die Position in einer Vorschauliste wählen; durchsuchbar, mit Pfeiltasten bedienbar.

**Bildeditor (neu)**
- Ein oder mehrere Bilder bearbeiten: zuschneiden, drehen und spiegeln, anpassen, Filter, Text- und Formanmerkungen, nummerierte Markierungen, Mosaik und Verpixeln, Wasserzeichen, Hintergrund entfernen (auch per KI), zusammenfügen und teilen, überlagern und stapeln, GIF erstellen; als neue Datei speichern oder das Original überschreiben.

**Tableiste (neu)**
- Die Tableiste kann oben, unten, links oder rechts stehen; seitlich zeigt sie auf Wunsch nur Symbole. Dazu kommen Rahmenfarben bei geteiltem Notizbereich, eine Seite für neue Tabs, die Position neuer Tabs, das Verhalten beim Schließen von Tabs und **Einblenden beim Überfahren** für Tableiste und Titelleiste.
- Ein Fenster „**Tab manager**": suchen, mehrfach auswählen, anheften, Lesezeichen setzen, teilen, in ein neues Fenster verschieben, andere Tabs schließen.

**Tastaturbedienung und Verwaltung des Kontextmenüs**
- Tastaturbedienung: Fokus auf die Dateiverwaltung, Wechsel zwischen Blöcken (Tab / Shift+Tab), Panels wechseln, oberstes Fenster schließen, dazu ein Tastenmodus im Stil von yazi.
- Verwaltung des Kontextmenüs: Dateiverwaltung, Tag-Verwaltung, Eigenschaftsverwaltung und Anhangsverwaltung haben **jeweils eigene** Menüeinstellungen; die Einträge sind nummeriert, die Einstellungen lassen sich exportieren / importieren, und die Liste „An eine Position verschieben" wird als Vorschau angezeigt.

**Verbesserungen und Aufräumen**
- Die Einstellungsseite ist in zehn Kategorien gegliedert: Allgemein, Anzeige & Markierungen, Tableiste, Darstellung, Kontextmenü, Tastaturbedienung, Stapel & Vorlagen, HTML exportieren, Automatisierung, Externe Pfade.
- Optionen, die von einem anderen Schalter abhängen, sind eingerückt und mit einer farbigen Linie versehen; bei ausgeschaltetem Schalter sind sie ausgegraut und nicht bearbeitbar.
- Reste der eingestellten Funktion „Tab-Stapel" und alte Übersetzungen wurden entfernt, die traditionell-chinesische Wortwahl vereinheitlicht und fehlende Übersetzungen (traditionell, vereinfacht, Japanisch) ergänzt.
- Der Trenner in „An eine Position verschieben" wird jetzt wie auf der Einstellungsseite als einzelne Linie gezeichnet.
- Der Bildeditor fragt nach, bevor eine eigene Collage-Vorlage gelöscht wird.
- Im Suchfeld wechselt **Tab** jetzt zur Ergebnisliste (danach `j` / `k`), statt von „zum nächsten Block wechseln" abgefangen zu werden.

**Korrekturen**
- Die **versetzten Einrückungslinien** der Dateiverwaltung wurden behoben (jetzt wie im Datei-Explorer von Obsidian).
- Behoben: **falsche Anzeige beim Wechsel** zwischen Dateiverwaltung / Tag-Verwaltung / Eigenschaftsverwaltung, und das Layout wurde nach dem Wechsel von der Fokuszone zu „Dateiverwaltung & Fokuszone".
- Behoben: Nach dem Durchschalten der Layouts blieben die anderen Layouts leer, bis Obsidian neu gestartet wurde.

### 2.1.0

Diese Version hat das Stapel-Umbenennen überarbeitet, Vim-ähnliche Tasten, Untermenüs im Rechtsklick-Menü und verschiebbare Fenster ergänzt und die Einstellungsseite in Kategorien geteilt, sodass nicht mehr alles auf einmal aufgebaut wird.

**Stapel-Umbenennen und Stapel-Erstellen**
- „Voreinstellungen" heißen jetzt **Vorlagen**; standardmäßig wird keine Vorlage benutzt, alte Voreinstellungen werden automatisch umgewandelt.
- Neue **Formate**: Namensformat / Nummerierung, Namensformat / Nummerierung entfernen, Groß-/Kleinschreibung ändern, Zeichen / Zeichenketten (ersetzen, löschen, verschieben), Listenersetzung. Schritte lassen sich stapeln: „Convert" fügt einen Schritt hinzu, erst „Anwenden" benennt wirklich um.
- Die Vorschau darunter **aktualisiert sich live**, während du Parameter änderst (auch Einstellungen, die noch nicht umgewandelt sind, mit Hinweis).
- Die Nummerierung kennt Startwert, Schrittweite (auch absteigend), Nullauffüllung, zu überspringende Nummern, zyklisches Überspringen (`1 3 5 7`), Buchstabenfolgen (`a b c`, `Z Y X`), Gruppenstile (`A1 A2 A3 B1 B2 B3`), chinesische Zahlen (`一二三`, `壹貳參`), Zeit und Ordnername.
- Das Namensformat kann am Anfang, am Ende oder vor / nach / zwischen dem N-ten Zeichen stehen, auf Wunsch vom Ende gezählt.
- Beim Entfernen lassen sich führende / abschließende Nummern, Datum, Uhrzeit, Text in Klammern und überflüssige Leerzeichen entfernen; für eigene Muster und Zeichen / Zeichenketten gibt es **häufige Formate** zum Anklicken.
- Jede Datei hat ein **Kontrollkästchen**, dazu alle / keine / umkehren sowie ein Eingabefeld für mehrere Wörter mit „Bestätigen", um Dateien anzuhaken, deren Namen sie enthalten.
- **Stapel-Erstellen** vergibt jetzt erst die Namen und legt danach an.

**Einfügen, Erstellen und Verschieben**
- Bei manueller Sortierung kann das Einfügen nach der Auswahl eines Eintrags die Dateien **darüber oder darunter** platzieren.
- Neue Rechtsklick-Einträge „**Hier erstellen** Notiz / Ordner / Base / Canvas / Tagesnotiz aus Vorlage" und „Hier stapelweise erstellen…".
- Rechtsklick „**Schnell nach oben / unten verschieben…**": Die ausgewählten Elemente über oder unter ein gewähltes Element verschieben.
- Angeheftete Elemente können untereinander ihre Plätze tauschen.

**Kontextmenü**
- **Untermenüs**: eigener Name und eigenes Symbol, mehrfach verschachtelbar, einzeln aktivierbar.
- Die Verwaltung des Kontextmenüs listet Einträge, die **in Obsidian eingebaut** sind, und solche, die **von anderen Plugins hinzugefügt** wurden.
- „Andere Dateitypen per Rechtsklick erstellen" entfällt: Einträge anderer Plugins (Excalidraw, Templater …) erscheinen jetzt automatisch.
- „Vollständigen Pfad kopieren" heißt jetzt „**Gerätepfad kopieren**".

**Vim-ähnliche Tasten und Tastenkürzel**
- Dateiverwaltung, Tag-Verwaltung und Eigenschaftsverwaltung lassen sich mit Vim-ähnlichen Tasten bedienen; sie folgen Obsidians Vim-Einstellung, und `.obsidian.vimrc` kann gelesen werden.
- Neue Befehle: Fokus auf die Dateiverwaltung / Fokus auf den Notiz-Editor / Fokus zwischen beiden wechseln.
- Einstellung „Key to open the right-click menu" (Standard `Alt+M`).

**Sonstiges**
- Große Dialoge sind jetzt **verschiebbare, schwebende Fenster**.
- Die Namenssortierung versteht **chinesische Zahlen**.
- Neu in der Werkzeugleiste: **＋** (in einem Tab öffnen), die Einstellungen „Beim Schließen eines Tabs" und „Zuletzt geändert".
- Die Einstellungsseite ist in Kategorien geteilt und baut nur die aktuelle auf.

**Korrekturen**
- Rechtsklick „Einfügen" und „Hier erstellen" taten nichts mehr, nachdem sie gefragt hatten, ob darüber oder darunter – behoben.
- Die Nummerierungsoptionen blieben sichtbar, nachdem `{n}` aus dem Format des Stapel-Umbenennens entfernt wurde – behoben.

### 2.0.0

Diese Version brachte Werkzeuge für Tags und Eigenschaften, Stapelverarbeitung und weitere Sortier- und Menüeinstellungen.

- **Tag-Verwaltung** und **Eigenschaftsverwaltung**: alle Tags und Eigenschaften des Vaults verwalten (sortieren, verschachteln, suchen, umbenennen, zusammenführen, löschen, Ordner, doppelte Tags entfernen, Typ stapelweise ändern …).
- **YAML stapelweise bearbeiten**, **Stapel-Erstellen**, **Listenersetzung** beim Stapel-Umbenennen, **Dateien nach Tags verschieben**, **Dateien nach YAML verschieben**, **Namen kopieren**.
- **Kontextmenü verwalten**, **Diesen Ordner sortieren…**, **Ordnerposition**, **Dateien ausblenden / ausschließen**, Tab-Rechtsklick „In Focus File Manager anzeigen".
- Korrektur: Das „Geöffnet"-Symbol blieb sichtbar, obwohl „Show open icon" ausgeschaltet war.
- Die Schaltfläche „Aktualisieren" wurde aus der Werkzeugleiste entfernt (Öffnen-Markierungen werden automatisch aktualisiert).

### 1.0.0

Erste Veröffentlichung: Dateiverwaltung und Fokuszonen, Stapel-Umbenennen, manuelle Sortierung, Öffnen-Markierungen und Lesezeichen-Abgleich, Theme-Kompatibilität, Einrückungslinien, mehrere Sprachen.

## Funktionen

### Layouts und Ansichten
- **Fünf Layouts**

| Layout                      | Inhalt                                                                                                                                            |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Dateiverwaltung             | Nur die Dateiverwaltung                                                                                                                           |
| Dateilisten-Verwaltung      | Links: Ordnerbaum + angeheftete / mit Lesezeichen versehene Ordner. Rechts: die Dateien des angeklickten Ordners (nur Dateien, keine Unterordner) |
| Doppelte Dateiverwaltung    | Zwei Dateiverwaltungen nebeneinander; Ziehen dazwischen verschiebt, mit Shift wird kopiert                                                        |
| Fokuszone                   | Nur die Fokuszone                                                                                                                                 |
| Dateiverwaltung & Fokuszone | Beide nebeneinander                                                                                                                               |

- **File manager area style** (Einstellung): „Cycle" lässt die Schaltfläche der Werkzeugleiste zwischen diesen Layouts wechseln; „Custom areas" legt zwei Bereiche fest, und die Auswahlliste über jedem wählt Dateiverwaltung, Ordnerbaum, Dateiliste, zweite Dateiverwaltung, Fokuszone, Tags, Eigenschaften oder Anhänge.
- **Klick wechselt das Panel**: Welche Layouts die Durchschalt-Schaltfläche durchläuft und in welcher Reihenfolge, lässt sich ankreuzen und anordnen (wird nur benutzt, wenn die obere Schaltfläche „Cycle button (merged)" ist).
- **Trenner mit Aufklappen beim Überfahren** (bei zwei Bereichen): Ein Bereich schrumpft zu einem schmalen Streifen; fährt der Zeiger darüber, klappt er über den anderen auf. Ziehe am Rand des aufgeklappten Bereichs, um die Breite zu ändern; sie wird gemerkt. Der normale Trenner lässt sich ebenfalls ziehen (Doppelklick setzt zurück).
- In der linken Seitenleiste oder im Hauptbereich öffnen; beim Aktivieren des Plugins kann es sich automatisch in der linken Seitenleiste öffnen. Die oberen Schaltflächen zeigen Text, Symbole oder beides.
- Zwei Stile der Dateiverwaltung: **Baum** (Ordner aufklappbar) und **Computer-artig** (Pfadleiste oben, zurück / vor / hoch, anklickbare Pfadsegmente, Rechtsklick zum Kopieren des Pfads, Maus-Zurück/-Vor, Alt+←/→, Rücktaste).
- Über Dateiverwaltung, Dateiliste, doppelter Dateiverwaltung und Fokuszone kann ein **Suchfeld** stehen (siehe „Suche").
- Das **＋** rechts in der ersten Zeile der Werkzeugleiste öffnet die Dateiverwaltung in einem neuen Tab (ausgeblendet, wenn sie schon im Hauptbereich ist).
- Die Einstellungsseite hat zehn Kategorien; das Suchfeld oben durchsucht alle, und `#` listet alle Abschnitte zum schnellen Springen auf. Optionen, die von einem anderen Schalter abhängen, sind eingerückt und mit einer farbigen Linie versehen und bei ausgeschaltetem Schalter ausgegraut.

### Suche
Das Suchfeld über der Dateiverwaltung versteht folgende Syntax (mehrere Wörter müssen alle passen; ein `-` vor einem Wort schließt es aus):

| Schreibweise | Bedeutung |
| --- | --- |
| `Stichwort` | Unscharfer Treffer auf Datei- / Ordnernamen |
| `"genaue Wendung"` | In Anführungszeichen wird alles als eine Wendung gesucht |
| `file:` `path:` | Name enthält / der ganze Pfad enthält |
| `ext:png,jpg` | Endung (mehrere durch Komma getrennt) |
| `tag:project` | Notizen mit diesem Tag (Untertags eingeschlossen) |
| `content:` | In Textdateien suchen (in großen Vaults langsam) |
| `/Projects/2026/` | Pfadmodus: nach Pfad durchsuchen, listet den Ordnerinhalt, Tab vervollständigt |
| `//proj notes` | Überall finden: den ganzen Vault unscharf nach Pfad durchsuchen, Enter zeigt in der Liste |
| `-tag:draft` | Ausschließen |

**Tab** wechselt zur Ergebnisliste (danach `j` `k`), Shift oder Strg+Enter öffnet in einem neuen Tab, Esc schließt die Ergebnisse (nochmals drücken verlässt das Feld).

### Fokuszonen
- Mehrere benannte Fokuszonen (Reiter) anlegen; umbenennen, löschen und neu ordnen.
- Hinzufügen per Rechtsklick „Zur Fokuszone hinzufügen…" oder durch Ziehen aus der Dateiverwaltung; entfernen per Rechtsklick oder durch Zurückziehen in die Dateiverwaltung.
- Ordner können „Include all sublevels" oder „nur die aktuelle Ebene" enthalten.
- **Temporäre Ordner**: virtuelle Ordner, die nur in einer Fokuszone existieren, um Verknüpfungen zu ordnen, ohne echte Ordner anzulegen.

### Auswählen, Kopieren und Verschieben
- Mehrfachauswahl mit Strg / Shift, alles auswählen, Kopieren / Ausschneiden / Einfügen (Tastenkürzel oder Rechtsklick), am Desktop auch **zwischen Vaults**; kopiere den relativen Pfad, den Gerätepfad oder **Namen** (stapelweise, einer pro Zeile).
- **Benutzerdefiniert kopieren…**: das Kopierformat wählen – absoluter Pfad, relativer Pfad, Baumstruktur, eingerückte Baumstruktur; mit Einrückungsbreite und optionalem „/" hinter Ordnernamen.
- Auswahlmodus: am Desktop per Rechtsklick „Enter selection mode"; mobil **nach rechts wischen**, dann weitere Elemente antippen oder bei einem weiter unten liegenden Element nach rechts wischen, um alles dazwischen auszuwählen.
- Zum Verschieben ziehen. Der Schalter **Ebenen überspringen** beschränkt das Ziehen auf dieselbe Ebene; ist er aus, werden die anderen Ebenen beim Ziehen abgedunkelt.
- Doppelklick (oder F2) zum Umbenennen.
- **Einfügeposition**: Bei manueller Sortierung können Dateien über oder unter dem ausgewählten Element eingefügt werden (Einstellung „Beim Einfügen": darunter / darüber / fragen).
- **Schnell nach oben / unten verschieben…**, **An eine Position verschieben…**: die Position in einer Vorschauliste wählen, durchsuchbar, mit Pfeiltasten und „Ganz nach oben / Eins hoch / Eins runter / Ganz nach unten".
- **Dateien oder Ordner vom System hineinziehen** (Einstellung, standardmäßig aus): Elemente aus dem Datei-Explorer des Systems auf die Dateiverwaltung ziehen und wählen, ob sie in den Vault verschoben oder kopiert werden.
- **Ziehen in eine Notiz fügt einen Link ein**: aus der Dateiverwaltung oder Anhangsverwaltung in den Editor; Notizen und Dateien fügen `[Name](Pfad)` ein, Bilder `![Name](Pfad)`. Das Linkformat je Typ (Bild, Video, Audio, Notiz, PDF, andere) ist anpassbar oder folgt Obsidians Link-Einstellungen.

### Stapelverarbeitung
- **Stapel-Umbenennen**: mehrere Schritte stapeln; die Vorschau aktualisiert sich live; „Convert" fügt den Schritt hinzu, erst „Anwenden" benennt wirklich um.
  - Fünf Formate: Namensformat / Nummerierung, Namensformat / Nummerierung entfernen, Groß-/Kleinschreibung ändern, Zeichen / Zeichenketten (ersetzen, löschen, verschieben), Listenersetzung.
  - Tokens des Namensformats: `{n}` Nummer, `{a}` / `{A}` Buchstaben, `{name}` aktueller Name, `{i}` Reihenfolge, `{time}` Zeit, `{folder}` Ordnername, `{ext}` Endung; Gruppen mit `{n1}` `{n2}` `{a1}` `{A1}` `{a2}` `{A2}`.
  - Nummerierung: Startwert (Zahl, Buchstabe oder chinesische Zahl), Schrittweite, Nullauffüllung, übersprungene Nummern, zyklisches Überspringen, Gruppengröße, Zahlenstil (automatisch / arabisch / 一二三 / 壹貳參). Die Zeit kann „jetzt", Erstellungs- oder Änderungszeit sein.
  - Ein Kontrollkästchen vor jeder Datei; eine Schrittfolge als **Vorlage** speichern; Rechtsklick auf einen Ordner benennt die Dateien darin stapelweise um.
- **Stapel-Erstellen**: Typ (Notiz, Ordner, Tagesnotiz aus Vorlage, Base, Canvas …), Anzahl und Namen wählen; erst in der Vorschau benennen, dann „Erstellen". Das Limit pro Durchlauf ist standardmäßig 10 und lässt sich bis 50 erhöhen.
- **Custom structure…**: einen Baum (`├── └── │`), eine eingerückte Liste (Leerzeichen / Tabs) oder eine Liste relativer oder absoluter Pfade einfügen. Es wird beim Tippen geprüft und zeigt, wie viele Ordner und Dateien entstehen; ein `/` am Ende bedeutet Ordner, ohne Endung gilt `.md`, und nur Textformate sind erlaubt. Bei Namenskonflikten kannst du alles überschreiben (alte Dateien kommen in den Papierkorb), alles überspringen oder einzeln entscheiden.
- **YAML stapelweise bearbeiten**: Eigenschaften hinzufügen, bearbeiten, löschen und sortieren, für alle oder einige Dateien; Datums- und Datum-Uhrzeit-Typen, je Datei ein anderer Wert, Vorschau (mit Quelltextvergleich) und Voreinstellungen.
- **Inhalt stapelweise hinzufügen…**: Inhalt zu den angehakten Dateien hinzufügen – ganz am Anfang, am Anfang des Textes (nach dem YAML), am Ende, unter einer Überschrift, nach einer Zeilennummer oder nach einer Zeile, die einen Text enthält. Variablen stehen zur Verfügung (`{{name}}` `{{filename}}` `{{path}}` `{{folder}}` `{{ext}}` `{{index}}` `{{count}}` `{{date}}` `{{time}}` `{{datetime}}` `{{date:YYYY/MM/DD}}`), **Templater**-Syntax kann ausgeführt werden, jede Datei kann einen „Eigenen Inhalt" haben, und Dateien, die den Text schon enthalten, werden übersprungen. Du siehst erst eine Vorschau; nichts wird direkt geändert.
- **Dateien zusammenführen / teilen…**
  - Zusammenführen: Reihenfolge festlegen (⋮⋮ ziehen oder ↑↓), Trenner zwischen den Dateien (horizontale Linie, Leerzeile, Dateiname als Überschrift …), YAML-Behandlung (nur die erste behalten / alle behalten / alle entfernen), das Ergebnis in der Vorschau bearbeiten; die Originale bleiben erhalten oder wandern in den Papierkorb.
  - Teilen: nach Überschriftsebene oder an Zeilen, die eine Bedingung erfüllen (gleich / enthält / Regex); festlegen, ob die Überschriftzeile bleibt, was mit dem Text vor der ersten Überschrift passiert und wie die Dateien heißen; jeden Teil einzeln ansehen und bearbeiten; das Original bleibt, wird durch Links auf die neuen Dateien ersetzt oder kommt in den Papierkorb.
- **Dateien nach Tags / YAML verschieben**: siehe unten.
- **Doppelte / ähnliche Dateien finden…**: siehe unten.

### Doppelte / ähnliche Dateien finden
- Bereich: der ganze Vault, die per Rechtsklick gewählten Ordner oder mehrere selbst hinzugefügte Pfade; auf Wunsch nur bestimmte Endungen.
- Vergleichsmethoden (mehrere lassen sich kombinieren): identischer Inhalt (Größe und Hash), gleiche oder ähnliche Namen (auch „(1)", „copy"), ähnlicher Textinhalt, ähnliche Bilder, ähnliche Videos / Audios (gleiche Länge und ähnliche Größe).
- Die Ergebnisse erscheinen in Gruppen, sortierbar nach belegtem Platz oder Dateianzahl; jede Gruppe hat „Keep this one, mark the others"; bei zwei oder mehr Pfaden kannst du einen als **Originalpfad** festlegen und alles andere als Duplikat behandeln.
- Nach dem Vergleich in der Vorschau nebeneinander kannst du markierte Dateien löschen (in den Papierkorb) oder verschieben; in jeder Gruppe bleibt immer mindestens eine Datei erhalten.

### Tag-Verwaltung
- Listet alle Tags mit den Spalten Nummer, Status, Tag-Name, Tag-Notiz, zuletzt verwendet und Anzahl; die Spaltenbreiten lassen sich ziehen.
- Schaltflächen der ersten Zeile: Sortierung (Name A→Z / Z→A, zuletzt verwendet neu / alt, manuell), verschachtelte Tags anzeigen, alles auf- / zuklappen, Suche, doppelte Tags entfernen und **＋** zum Öffnen in einem Tab.
- **Status (Schloss)**: Ein gesperrtes Tag lässt sich nicht umbenennen, löschen oder zusammenführen.
- **Tag-Notiz**; **zuletzt verwendet** wird mit `m` / `h` / `d` / `y` angezeigt.
- Rechtsklick: Tag erstellen, Suche (einschließen / ausschließen, mehrere Bedingungen sammelbar), Namen kopieren (auch mit #), umbenennen, Auswahlmodus, zusammenführen, löschen, sperren, Ordner, die Notizen mit dem Tag aufklappen, nach oben / unten / auf die obere / auf die untere Ebene verschieben.
- **Doppelte Tags entfernen**: findet ähnliche Tags anhand der Namensähnlichkeit, du wählst je Gruppe, welches bleibt, und führst dann zusammen oder löschst; die Ähnlichkeitsschwelle ist einstellbar.
- Das **⌄** neben dem Tag-Namen klappt die Notizen auf, die das Tag verwenden.

### Eigenschaftsverwaltung
- Listet alle Eigenschaften mit Nummer, Typsymbol, Name und Anzahl; das Symbol folgt dem Typ, den Obsidian der Eigenschaft zugewiesen hat.
- Schaltflächen der ersten Zeile: Sortierung (Name A→Z / Z→A, manuell), alles auf- / zuklappen, Suche und **＋** zum Öffnen in einem Tab.
- Eigenschaften vom Typ Liste klappen auf und zeigen jeden Wert mit seiner Verwendungszahl; Rechtsklick auf einen Wert zum Umbenennen oder Löschen (wirkt auf alle Notizen).
- Rechtsklick: Eigenschaftstyp (stapelweise), umbenennen (stapelweise), löschen (stapelweise), Auswahlmodus, kopieren (Name / Typ + Name / mit Werten), Werte hinzufügen (stapelweise), Suche, Eigenschaft erstellen, Ordner, nach oben / unten / obere / untere Ebene.
- Die hier angelegten Ordner sind zugleich die Kategorien, mit denen in „YAML stapelweise bearbeiten" die Vault-Eigenschaften gefiltert werden.

### Anhangsverwaltung
Die „Anhangsverwaltung" in der Werkzeugleiste listet **alle Nicht-Markdown-Dateien** des Vaults.

- **Display mode**: nach Pfad (Baum) oder nach eigenen Kategorien; Ansichten sind Details, Vorschaubild + Details, Bilder nebeneinander, Bilder einspaltig.
- **Filter**: Anhangstyp (Bilder, Video, Audio, PDF …; standardmäßig Bilder). In den Einstellungen bearbeitest du die Endungen jedes Typs und fügst eigene Typen hinzu.
- **Suche**: Name, Endung (`.png`), Tag (`#tag`), Beschreibung.
- **Spalten**: Welche Spalten erscheinen und in welcher Reihenfolge, ist wählbar; das Rechtsklick-Menü einer Spalte enthält auch „Column format…".
- **Tags, Beschreibung und Kategorien**: Jeder Anhang kann Tags, eine Beschreibung und eigene Kategorien haben; sie liegen nur in den Plugin-Daten und verändern die Datei nie. Kategorien haben eigenen Namen, Hintergrund- und Textfarbe.
- Rechtsklick: in neuem Tab öffnen, mit dem Systemprogramm öffnen, in der Dateiverwaltung anzeigen, Link kopieren (relativer oder absoluter Pfad), zu Kategorie hinzufügen / daraus entfernen, Beschreibung und Kategorien bearbeiten, stapelweise umbenennen, Bild bearbeiten, löschen (in den Papierkorb).
- **Externe Pfade einbeziehen** (Einstellung): listet auch Anhänge in externen Pfaden (nur lokale Ordner); standardmäßig aus.
- **Anhänge verschieben** (Einstellung): Links in Notizen können „automatisch aktualisiert (Standard) / jedes Mal gefragt / nicht aktualisiert" werden; ist am Ziel schon eine Datei gleichen Namens, kann gefragt, nummeriert, überschrieben oder beides behalten werden. Bei „Move attachments with the note" wird ein Anhang, den andere Notizen noch verwenden, stattdessen kopiert.
- Vorschau: Bilder, Video, Audio und mehr lassen sich ansehen; zu große oder nicht unterstützte Dateien verweisen auf das Öffnen mit einem Systemprogramm.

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
Öffne es über die Schaltfläche links von „Plugin-Einstellungen" in der Werkzeugleiste der Dateiverwaltung. Das Fenster hat drei Reiter:

| Reiter | Inhalt |
| --- | --- |
| Einträge | Erstellen, Ändern, Verschieben, Umbenennen, Löschen und Sichern von Dateien. Durchsuchbar (Name, Pfad, Endung, Datum, Uhrzeit), sortierbar (neueste / älteste zuerst), exportierbar und leerbar; bei Textdateien zeigt **Compare** an einem „geändert"-Eintrag die Unterschiede. In den Einstellungen schaltest du die Protokollierung ein oder aus und legst die maximale Anzahl Einträge fest (500–50000) |
| Meldungen | Aktionen, die halbautomatische Regeln von dir bestätigt haben möchten; einzeln bestätigen oder ignorieren, oder alle bestätigen / alle ignorieren; unbeantwortete Rückfragen landen nach einer Zeitüberschreitung hier |
| Papierkorb | `.trash` durchsuchen: Vorschau, Wiederherstellen (in einen gewählten Ordner), endgültig löschen, leeren; Suchsyntax `file:` `path:` `ext:` `before:` `after:` `larger:` `smaller:` und `-ausschließen`; der Ordner lässt sich auch im Datei-Manager des Systems öffnen |

> Der Papierkorb hat nur Inhalt, wenn Obsidians Einstellung „Gelöschte Dateien" der Ordner `.trash` ist.

### Automatisierung
Einstellungen → „Automatisierung". Es gibt zwei Regeltypen: **Verschieben** und **Sicherung**.

```mermaid
flowchart TD
    A["Regelmäßige Prüfung<br/>(Intervall, Zeitfenster, Wochentage einstellbar)"] --> B{"Regel trifft zu?"}
    B -- nein --> A
    B -- ja --> C{"Modus"}
    C -- vollautomatisch --> E["Aktion ausführen"]
    C -- halbautomatisch --> D["Rückfrage anzeigen / in „Meldungen“"]
    D -- du bestätigst --> E
    D -- ignoriert oder Zeitüberschreitung --> F["Überspringen oder in „Meldungen“"]
    E --> G["Ins Aktivitätsprotokoll schreiben"]
    F --> G
```

- **Verschieben-Regel**: Jede Regel kann „verschieben", „kopieren" oder beides und hat **mehrere Ziele** (nur das erste „Verschieben" verschiebt wirklich, die übrigen zählen als Kopien).
  - Typ **Notes (YAML properties)**: verschiebt oder kopiert Notizen, wenn die YAML-Bedingungen passen. Bedingungen nutzen „enthält", „=", `> < ≥ ≤` (Zahlen, Daten `2026-12-05`, Uhrzeiten `09:30`; relative Daten wie `today`, `now+3d`, `today-1w`) und Bereiche (links ≤ Eigenschaft ≤ rechts); mehrere Bedingungen lassen sich mit UND / ODER verknüpfen. Jede Notiz bekommt nur die erste passende Regel.
  - Typ **Files (can use external paths)**: verschiebt oder kopiert Dateien nach Name, Endung (`jpg, png, *.pdf, report*`) oder Pfad, aus Vault-Ordnern oder externen Pfaden.
  - Ein Ziel kann „Put in a new folder" nutzen und eine Namensregel verwenden (`{name}` `{ext}` `{date}` `{time}` `{datetime}` `{date:YYYYMMDD}` `{seq}` `{prop:Eigenschaft}` `{folder}`); existiert die Datei am Ziel schon, kannst du fragen, nummerieren, überschreiben, überspringen oder beides behalten.
- **Sicherungsregel**: kopiert Dateien, die seit dem Erstellen der Regel (oder seit der letzten Sicherung) geändert wurden, in den Sicherungspfad; existiert die gesicherte Datei schon, kannst du überschreiben oder beide behalten (mit Zeitstempel).
- Jede Regel hat eigene Einstellungen: aktiviert, Modus (halbautomatisch / vollautomatisch), Suchpfade und ausgeschlossene Pfade, Prüfintervall (Einheiten von Monaten bis Millisekunden, mindestens 200 ms; **ein zu kurzes Intervall durchsucht den ganzen Vault immer wieder und kann Ruckeln verursachen**), eine Beschränkung auf bestimmte Zeiten (feste Wochentage, Uhrzeiten, ein Tag im Monat) und „nur die gerade bearbeitete Notiz prüfen".
- Der Befehl „Run automation check now" löst eine Prüfung von Hand aus.

### Externe Pfade
Einstellungen → „Externe Pfade": Orte außerhalb des Vaults erscheinen in der Dateiverwaltung (durchsuchbar und je nach Rechten bedienbar).

- Typen: lokaler Ordner, Laufwerk, Netzfreigabe (IP / UNC), NAS, Cloud-Laufwerk (WebDAV). Lokal / UNC / Netzlaufwerke brauchen die Desktop-App; WebDAV geht auch mobil.
- Jeder externe Pfad kann ein Konto und eine **Passwortspeicherung** haben: Klartext in den Plugin-Daten, **verschlüsselt** (der Schlüssel bleibt nur auf diesem Gerät, nicht im Vault und nicht synchronisiert) oder **Ask every time** (nur im Arbeitsspeicher, nach einem Neustart von Obsidian wird erneut gefragt).
- **Berechtigungen**: vier Symbole – Lesen, Ändern, Schreiben, Löschen. Leuchtend = vom System / Server erlaubt, dunkel = nicht erlaubt, gestrichelt = nicht feststellbar. Zusätzlich kannst du Ändern / Schreiben / Löschen innerhalb dieses Plugins abschalten (schreibgeschützt), um Unfälle zu vermeiden. Verschieben- und Sicherungsregeln beachten diese Rechte.
- „Verbindung testen" prüft, ob der Pfad gültig ist; eine externe Datei zu öffnen braucht die Desktop-App, oder du kannst sie **in den Vault importieren**.

### Export
Rechtsklick auf ausgewählte Notizen oder Ordner und „HTML exportieren…" oder „MD/EPUB exportieren…" wählen.

```mermaid
flowchart LR
    S["Notizen / Ordner auswählen"] --> M{"Exportart"}
    M -- getrennt --> A["Eine Datei pro Notiz<br/>Ordnerstruktur kann erhalten bleiben"]
    M -- zusammengeführt --> B["Alles in einer Datei<br/>Ordner werden zu Überschriften"]
    A --> F{"Format"}
    B --> F
    F -- HTML --> H["Theme-Stil + Navigationsleiste + Anhänge"]
    F -- MD --> MD["Markdown + Anhangsordner"]
    F -- EPUB --> E["Ein Kapitel pro Notiz + Titelbild"]
```

- **HTML exportieren**
  - Theme-Stile: einfach (ohne Seitenleiste, ohne Navigationsleiste), Basis, GitHub-artig, Steampunk; die letzten drei gibt es jeweils als „Seitenleiste + Inhalt" (alles fortlaufend) und „Seitenleiste + Inhalt (umschaltbar)" (eine Notiz nach der anderen). Ein Stil lässt sich kopieren und anpassen (eingebaute Stile nutzen CSS-Variablen wie `--bg`, `--fg`, `--accent`).
  - Seitenfunktionen (je nach Stil): Navigationsleiste, Volltextsuche (mit vorherigem / nächstem Treffer, Sprung per Nummer, Hervorhebung der Treffer), Umschalter für die Inhaltssprache (Notizen mit gleichem Namen und Sprachsuffix wie `name.zh-TW.md` und `name.en.md` werden zu einer Notiz), helles / dunkles / automatisches Theme mit Wechselanimation, Position der Seitenleisten-Schaltfläche (auch frei ziehbar), Schließen der Seitenleiste beim Tippen auf den Inhalt, Bild-Lightbox (Zoom per Mausrad oder Pinch), Umschalter für Baumlinien und Symbolstil im Inhaltsverzeichnis.
  - Exportierte Anhänge: Bilder, Video und Audio lassen sich **einbetten** (als base64, sodass die HTML-Datei allein funktioniert); nicht exportierte Anhänge bleiben anklickbare Links. Links auf Notizen außerhalb des Exports können „diese Datei ist nicht Teil des Exports" anzeigen oder auf die Originaldatei verweisen; verlinkte Notizen lassen sich auch mitexportieren.
  - Beim zusammengeführten Export: Ordner können zu Überschriften oder zu Übersichtsseiten werden (ein Klick auf einen Ordner in der Seitenleiste zeigt alle seine Notizen).
- **MD/EPUB exportieren**
  - Markdown: Der getrennte Export kann die Ordnerstruktur behalten; beim zusammengeführten Export kannst du die YAML-Eigenschaften jeder Notiz behalten (sonst werden sie entfernt). Verwendete Bilder, Videos, Audios und andere Dateien lassen sich in einen Anhangsordner kopieren, die Links werden umgeschrieben.
  - EPUB: Jede Notiz wird ein Kapitel (Bilder werden aufgenommen, Video und Audio nicht); getrennter Export = ein Buch pro Notiz, zusammengeführter Export = ein Buch für alles. Du kannst Autor und **Titelbild** festlegen (empfohlene Größe 1600 × 2560 px, Seitenverhältnis 5:8, mindestens 625 × 1000 px; nach der Auswahl lässt sich das Bild verschieben, zoomen und drehen).
- Einstellungen: Standard-Ausgabeordner, ob nach dem Export geöffnet wird, was bei bereits vorhandener Datei geschieht und ob neue Elemente nach dem Export hervorgehoben werden.

![SnowAir_Video_2026-12-11_13-15-48.mp4](attachments/SnowAir_Video_2026-12-11_13-15-48.mp4)

### Bildeditor
Rechtsklick „Bild bearbeiten" in der Anhangsverwaltung oder Dateiverwaltung. Mehrere Bilder können gleichzeitig geladen werden; die meisten Bearbeitungen gelten für alle angehakten Bilder.

| Kategorie | Werkzeuge |
| --- | --- |
| Transformieren | Zuschneiden (Rechteck, Ellipse, eigenes Vieleck, **umgekehrtes Zuschneiden**, gleiche Größe an anderen Positionen), drehen und spiegeln, Größe ändern, Leinwand erweitern |
| Anpassen | Helligkeit, Kontrast, Belichtung, Farbtemperatur, Farbton-Verschiebung, Farbton, Sättigung, Helligkeitswert, Farbkanäle, einfärben, Farbe ersetzen |
| Effekte | Weichzeichnen, Mosaik, Verpixeln, symmetrisches Spiegeln, Farbreduktion (Dithering) u. a. |
| Anmerkungen | Pinsel, Textmarker, Radierer, Text, Pfeile und Formen, **nummerierte Markierungen** (der Reihe nach neu nummerieren), Wasserzeichen, Rahmen |
| Hintergrund | **Hintergrund entfernen**: Farb- / Kantenerkennung, KI-Modelle (U²-Netp, Silueta, IS-Net oder ein eigenes `.onnx`) |
| Zusammenfügen und Teilen | Horizontal / vertikal zusammenfügen, Raster, **eigenes Layout** (Zellen in der Vorschau zeichnen, Rechtecke und viele andere Formen), in Kacheln teilen |
| Überlagern und Stapeln | Ebenen-Mischmodi, Ebenenposition und -reihenfolge, automatisch wachsende Leinwand |
| Ausgabe | aktuelles oder angehakte Bilder speichern, Original überschreiben oder neu speichern, Format und Qualität, **Zielgröße (KB)**, farbreduziertes PNG-8, **GIF erstellen**, in die Zwischenablage kopieren |

- Transformationen zeigen zuerst eine „noch nicht umgewandelte" Vorschau und wirken erst nach dem Anwenden; Rückgängig und Wiederholen sind möglich. Beim Zusammenfügen, Überlagern und Teilen **aktualisiert sich die Vorschau live**, während du Einstellungen änderst.
- Eine eigene Collage lässt sich als Vorlage speichern; lösche sie mit dem ✕ oben rechts am Vorschaubild (vorher wirst du um Bestätigung gebeten).
- **Die KI-Hintergrundentfernung braucht das Netz**: Beim ersten Mal werden das Modell und die ONNX-Laufzeit heruntergeladen, danach werden sie zwischengespeichert und funktionieren offline; nur Desktop.

### Tableiste und Tab manager
Einstellungen → „Tableiste".

- **Position**: oben, unten, links oder rechts; die seitlichen Positionen können nur Symbole ohne Titel zeigen, die Breite ist einstellbar.
- **Frames when the notes area is split**: eine Rahmenfarbe je Bereich (Bereich 1 nutzt Farbe 1, Bereich 2 Farbe 2; bei mehr Bereichen wiederholen sich die Farben). Die seitliche Tableiste lässt sich gleichmäßig pro Bereich aufteilen, und jeder Abschnitt nutzt dieselbe Rahmenfarbe wie sein Bereich.
- **Neue Tabs**: Ein neuer leerer Tab kann Obsidians Standard oder eine gewählte Notiz zeigen; wo neue und duplizierte Tabs eingefügt werden, ist einstellbar; es kann nur für Tabs gelten, die über das Menü dieses Plugins geöffnet werden, oder für alle neuen Tabs.
- **Tab schließen**: zurück zum zuletzt benutzten Tab, zum linken oder rechten Tab oder Obsidians Standard beibehalten.
- Den Pfad unter der Tableiste anzeigen (den Ordnerpfad vor dem Notiztitel): Klick lokalisiert, Doppelklick benennt um.
- **Einblenden beim Überfahren**: Tableiste und die Titelleiste darunter (zurück / vor, Titel und Pfad) können sich automatisch ausblenden und gleiten heraus, wenn der Zeiger den Rand erreicht; wähle „Float over the content" oder „Push the content down" und stelle die Verzögerung vor dem Ausblenden ein.
- Hintergrundfarbe der Tableiste (leer = Obsidians Standardfarbe der Seitenleiste), Schaltflächen zum Hoch- / Runterrollen und Rollen mit dem Mausrad sowie Schaltflächen zum Ein- und Ausblenden der linken und rechten Seitenleiste.
- Das Fenster **Tab manager**: Tab-Titel suchen; alle / keine auswählen; anheften, Lesezeichen setzen (mit Obsidians Kern-Plugin „Lesezeichen"), nach rechts / unten teilen, in ein neues Fenster verschieben, ausgewählte / andere / rechte Tabs schließen, in der Dateiverwaltung anzeigen; jeder Tab lässt sich nach ganz oben / ganz unten / an eine Nummer verschieben, und sein Status (geladen / nicht geladen) wird angezeigt.

### Sortierung
- Standard (Obsidian), manuell, Name A→Z / Z→A, Änderungszeit neueste / älteste, Erstellungszeit neueste / älteste. Die Namenssortierung versteht **chinesische Zahlen** (`第二章` steht vor `第十章`).
- **Ordnerposition**: ganz oben, ganz unten oder nach Name gemischt mit Dateien gleichen Präfixes.
- Manuelle Sortierung: nach oben, nach unten, auf die obere Ebene, auf die untere Ebene, anheften, per Ziehen sortieren und zurücksetzen (mit Bestätigung). „Diesen Ordner sortieren…" ordnet nach Name oder Zeit neu und kann alle Unterordner einschließen.

### Angezeigte Informationen
- Ordner: Anzahl der Dateien (zählende Endungen einstellbar, auch rekursiv) und Anzahl der Unterordner; Dateien: Endung, Erstellungszeit, Größe; dazu gewählte **YAML-Eigenschaften**.
- **Elementdarstellung**: Jedes Element (Dateiname, Ordnername, Dateiinfo, Statistik, YAML-Info) hat eine Position (hinter dem Namen, unter dem Namen, rechtes Zeilenende), eine Farbe und ein Verhalten bei Platzmangel (unverändert lassen, auf … verkürzen, in die nächste Zeile umbrechen). Der „Info-Stil" kann Reiner Text oder umrahmt sein.
- **Eigene Reihenfolge**: Elemente per Ziehen oder Rechtsklick anordnen; Zeile 1 steht in derselben Zeile wie der Dateiname, die übrigen darunter. In diesem Modus werden die „Position"-Einstellungen der einzelnen Elemente nicht benutzt.
- Namensanzeige: mit … kürzen, vollständig mit Umbruch oder vollständig ohne Umbruch (horizontal scrollen); die Schriftgröße folgt standardmäßig Obsidian.
- Das Größenformat kann automatische Einheiten oder eigene Einheiten / Nachkommastellen / Basis nutzen.
- Beim Überfahren erscheinen Änderungs- und Erstellungszeit; Rechtsklick „Eigenschaften…" zeigt Größe, Zeiten und Ordnersummen, mit einer Kopierschaltfläche pro Zeile.
- **Pfad fokussieren** („Focus the current note's path"): Nur der Pfad der aktuellen Notiz bleibt normal, alles andere wird abgedunkelt; auf Wunsch bleiben auch die Pfade der Notizen erhalten, die mit der aktuellen verlinkt sind. Er kann „der Position der Notiz automatisch folgen" (standardmäßig an, auch im Menü der Schaltfläche); die Schaltfläche sitzt links neben der Schaltfläche des Aktivitätsprotokolls.

### Dateien öffnen
- Ein einfacher Klick öffnet; das lässt sich ausschalten, dann nutzt du stattdessen das Öffnen-Symbol neben der Datei.
- Im aktuellen oder in einem neuen Tab öffnen; der Rechtsklick bietet Öffnen, in neuem Tab rechts öffnen, rechts öffnen (geteilt), in neuem Fenster öffnen, im Ordner anzeigen und **Open with another app…** (Desktop).
- Ein Klick auf einen Ordner kann ihn nur auswählen, aufgeklappt wird dann nur über den Pfeil (Einstellung). „Alles aufklappen / alles zuklappen" lassen sich zu einer Durchschalt-Schaltfläche zusammenfassen, mit Ausschlussliste.
- **Vom Tab aus lokalisieren**: Tab-Rechtsklick → „In Focus File Manager anzeigen"; oder auf den Dateinamen unter der Tableiste klicken (Doppelklick benennt um).
- Beim Öffnen der Dateiverwaltung und bei jedem Notizwechsel kann sie automatisch zur aktuellen Notiz scrollen und aufklappen (standardmäßig an).

### Markierungen und Hervorhebungen
- Öffnen-Markierungen: eine für die angezeigte Datei und eine für Dateien in Hintergrund-Tabs; Symbol, Icon oder Emoji und Farbe sind anpassbar; das Öffnen-Symbol kann „über der Datei schweben" oder „der Reihenfolge der Dateiinfo folgen".
- Anheft-Markierungen und **Abgleich mit Obsidian-Lesezeichen**.
- **Hervorhebung von Hintergründen und Rahmen** (Einstellungen → Allgemein):

| Eintrag                                                                                                     | Standard |
| ----------------------------------------------------------------------------------------------------------- | -------- |
| Hintergrundhervorhebung nach neuen Elementen (Erstellen per Rechtsklick, Stapel-Erstellen, nach dem Export) | An       |
| Rahmen für das ausgewählte Fenster (Dateiverwaltung, Kontextmenü, Dialoge)                                  | Aus      |
| Rahmen für ausgewählte Elemente                                                                             | Aus      |
| Hintergrund für ausgewählte Elemente                                                                        | An       |
  Jeder Eintrag hat eine Farbeinstellung; eine leere Farbe folgt der Akzentfarbe des Themes, und die Farbeinstellung ist ausgegraut, solange ihr Schalter aus ist.

### Dateien erstellen
- Rechtsklick „**Hier erstellen**": Notiz, Ordner, Base, Canvas, Tagesnotiz aus Vorlage, dazu „Hier stapelweise erstellen…" und „Custom structure…". Auf einem Ordner wird darin erstellt; bei manueller Sortierung kann auf einer Datei darüber oder darunter erstellt werden. Neue Elemente lassen sich automatisch lokalisieren.
- Tagesnotizen aus Vorlage: mehrere Vorlagenpfade (Dateien oder Ordner) und ein Dateinamenformat sind einstellbar.
- „Neu…"-Einträge anderer Plugins (zum Beispiel Excalidraw) erscheinen automatisch im Kontextmenü.

### Dateien ausblenden / ausschließen
- Rechtsklick „Hide / unhide (exclude)"; in den Einstellungen lässt sich die Liste direkt bearbeiten (Namen, Pfade und Platzhalter).
- Die Augen-Schaltfläche der Werkzeugleiste blendet ausgeschlossene Elemente ein oder aus: standardmäßig verborgen, eingeblendet abgedunkelt. Der Ausschluss betrifft nur die Dateiverwaltung, nicht die Fokuszonen.

### Verwaltung des Kontextmenüs
Einstellungen → „Kontextmenü".

```mermaid
flowchart LR
    A["Zu bearbeitendes Menü wählen<br/>Datei- / Tag- / Eigenschafts- / Anhangsverwaltung"] --> B["Liste (jeder Eintrag nummeriert)"]
    B --> C["Schalter"]
    B --> D["Symbol ändern"]
    B --> E["An eine Position verschieben…"]
    B --> F["In ein Untermenü verschieben / Untermenü hinzufügen"]
    B --> G["Trenner<br/>(eine einzelne Linie; verschieben, entfernen, hinzufügen)"]
    B --> H["JSON exportieren / importieren"]
```

- Die vier Verwaltungsbereiche haben **jeweils eigene** Menüeinstellungen.
- Jeder Eintrag kann ein- oder ausgeschaltet, nach oben oder unten verschoben, mit einem anderen Symbol versehen oder mit „**An eine Position verschieben…**" in einer Vorschauliste direkt platziert werden. Trenner werden als einzelne Linie gezeichnet und lassen sich verschieben, entfernen und hinzufügen.
- Die Liste zeigt Einträge, die **in Obsidian eingebaut** sind, und solche, die **von anderen Plugins hinzugefügt** wurden (die Herkunft ist vermerkt). Einträge anderer Plugins erscheinen, nachdem du einmal rechtsgeklickt hast, oder du drückst „Scan items of other plugins", um sie sofort zu finden; „Show items added by other plugins" lässt sich ausschalten.
- **Untermenüs**: eigener Name und eigenes Symbol, mehrfach verschachtelbar, einzeln aktivierbar; ist eines deaktiviert, kehren seine Einträge ins ursprüngliche Menü zurück; das Untermenü klappt auf, wenn der Zeiger darauf verweilt.
- **Menüeinstellungen exportieren / importieren**: Reihenfolge, Schalter, Symbole und Untermenüs als JSON sichern (alle vier Menüs zusammen) – zur Sicherung oder zum Teilen.

### Tastaturbedienung und Vim-ähnliche Tasten
Einstellungen → „Tastaturbedienung".

- **Fokus und Blockwechsel**: Ein Tastenkürzel setzt den Tastaturfokus auf die Dateiverwaltung (zum Beispiel `Alt+1`); innerhalb der Dateiverwaltung wechseln `Tab` / `Shift+Tab` zum nächsten / vorigen Block (Werkzeugleiste, Suchfeld, Liste …); `Shift+1`…`Shift+5` wechseln die Panels (Dateiverwaltung, Tags, Eigenschaften, Anhänge, Aktivitätsprotokoll); der Fokus lässt sich in ein per Rechtsklick-Menü geöffnetes Fenster verlegen, und `Alt+Q` schließt das oberste Fenster (Windows reserviert `Win+Q`, daher ist `Alt+Q` der Standard). Alle Kürzel sind anpassbar; leer lassen schaltet sie ab.
- **Vim-ähnliche Tasten**: Obsidians Vim-Einstellung folgen (Standard), immer an oder aus. Standardtasten:

| Taste | Aktion |
| --- | --- |
| `j` `k` `h` `l`, Pfeiltasten | Runter, hoch, zuklappen oder zum übergeordneten Element, aufklappen oder öffnen |
| `gg` `G`, `3G` | Erstes Element, letztes Element, drittes Element |
| `Strg+d` `Strg+u` | Eine halbe Seite runter, hoch |
| `Enter` `t` `s` | Öffnen, in neuem Tab öffnen, rechts öffnen |
| `zo` `zc` `zR` `zM` | Aufklappen, zuklappen, alles aufklappen, alles zuklappen |
| `v` `V` `Space` `Esc` | Visueller Modus, alles auswählen, aktuelles Element markieren / Markierung aufheben, abbrechen |
| `yy` `dd` `p` `P` | Kopieren, ausschneiden (in Tag- und Eigenschaftsverwaltung: löschen), einfügen, darüber einfügen |
| `D` `r` `a` `A` | Löschen, umbenennen, neue Notiz, neuer Ordner |
| `J` `K` | Bei manueller Sortierung nach unten / oben verschieben |
| `yp` `yn` | Pfad kopieren, Namen kopieren |
| `m` `L` `/` | Tags zusammenführen, sperren oder entsperren, suchen (Tag-Verwaltung) |
| `Strg+w w` | Zurück zum Notiz-Editor |
| `.` | Kontextmenü öffnen |
| `?` | Tastenhilfe anzeigen |

  Vor einem Befehl kann eine Zahl stehen (`5j`); Tasten wie `gg` und `dd` werden nacheinander getippt (die Wartezeit ist einstellbar). Eingaben in Eingabefeldern werden nie abgefangen. Die „Tastenzuordnung" erlaubt Hinzufügen, Entfernen und Zurücksetzen auf Standard, und „Aufnehmen" erfasst die gedrückte Taste; auch `.obsidian.vimrc` kann gelesen werden (`nmap` `nnoremap` `map` `noremap` `unmap` `let mapleader`, nur Taste-auf-Taste-Zuordnungen).
- **Tastenmodus im Stil von yazi** (optional): `h j k l` zum Bewegen, `Space` / `v` zum Auswählen, `y` kopieren, `x` ausschneiden, `p` einfügen, `d` löschen, `r` umbenennen, `a` erstellen, `m` Kontextmenü, `/` suchen, `Tab` Block wechseln, `~` Hilfe; funktioniert in Dateiverwaltung, Tag-, Eigenschafts- und Anhangspanel.
- **Key to open the right-click menu** (Standard `Alt+M`): öffnet das Kontextmenü für die ausgewählten Elemente.

### Darstellung und Themes
- Es werden Obsidians eigene Stilklassen und Baumstruktur verwendet, sodass Themes und CSS-Snippets direkt greifen; Einrückung und Position des Aufklapp-Symbols kommen vom Theme (Einstellung „Einrückungslinien": Design folgen / Plugin-Stil / keine).
- Aufklapp-Symbole, Ordner- und Dateisymbole (nach Dateityp, nach Endung) lassen sich durch einen Symbolnamen oder ein Emoji ersetzen; die eingebaute Symbolauswahl hat Kategorien, „Alle" und eine Suche.
- Jedes Element kann ein Symbol, eine Textfarbe, eine Hintergrundfarbe und eine Hintergrund-Deckkraft bekommen, und mehrere Darstellungsvorlagen lassen sich speichern.
- Einrückungslinien (Plugin-Stil): Schalter, Farbe, Deckkraft, Stärke, Einrückungsbreite, eingebaute Vorlagen (darunter „Tree lines"), eigenes CSS, Export / Import.
- Aufklapp-Animation von Ordnern: vertikales Gleiten, Kaskade, Einblenden, Zoom, Gleiten von links, Falten; jeder Stil hat eigene Parameter, und lange Listen animieren nur die ersten Zeilen, damit große Ordner flüssig bleiben.
- Farbauswahl: HEX- / RGB- / Farbnamen-Eingabe, „Common colors" und „Custom colors" und eine Bildschirm-Pipette.

### Sprachen
- Eingebaut: English, 繁體中文, 简体中文, 日本語, Deutsch, Русский. Standard ist die Systemsprache, mit Englisch als Rückfall.
- Traditionelles Chinesisch ist die hauptsächlich gepflegte Sprache; Vereinfachtes Chinesisch und Japanisch sind maschinelle Übersetzungen, Deutsch und Russisch übersetzen nur einen Teil der Texte (der Rest erscheint auf Englisch), und alle können ungenau sein.
- Du kannst die englische Vorlage als JSON exportieren, übersetzen und wieder importieren; importierte Sprachen erscheinen mit dem Dateinamen und lassen sich wieder entfernen.

## Anleitungen

### Layouts und Panels wechseln
1. Ein Klick auf die Layout-Schaltfläche (die Durchschalt-Schaltfläche) der Werkzeugleiste wechselt zum nächsten Layout; die Schaltflächen „Tag-Verwaltung", „Eigenschaftsverwaltung" und „Anhangsverwaltung" daneben wechseln den linken Bereich, und ein erneuter Klick führt zurück zur Dateiverwaltung.
2. Soll ein Verwaltungspanel in einem eigenen Tab liegen, klicke auf das **＋** rechts in der ersten Zeile des Panels oder nutze den Befehl „in einem Tab öffnen…".
3. Willst du selbst bestimmen, was der linke und der rechte Bereich zeigen, stelle „File manager area style" auf „Custom areas".

### Tags ordnen
1. **Umbenennen**: Doppelklick auf den Tag-Namen (oder auswählen und F2). Benennst du ein übergeordnetes Tag um, ändern sich seine verschachtelten Tags mit.
2. **Zusammenführen**: Tags auswählen → Rechtsklick „Merge tags…". Ein vorhandenes Tag einzugeben führt hinein; ein neuer Name benennt um und führt zusammen; danach wählst du, was mit dem zusammengeführten Tag in den Notizen geschieht: „Replace with the new tag name", „Delete everything" oder „nur das # löschen".
3. **Löschen**: Rechtsklick „Delete tags…" und „Delete everything" oder „nur das # löschen" wählen.
4. **Suchen**: Rechtsklick „Suche (einschließen) / Suche (ausschließen)" springt zu Obsidians eingebauter Suche; um mehrere Bedingungen zu kombinieren, sammle sie mit „Add search condition" und drücke dann „Run search".
5. **Doppelte Tags entfernen**: In der ersten Zeile „Doppelte Tags entfernen" drücken, die Ähnlichkeitsschwelle anpassen, je Gruppe ein Tag zum Behalten wählen und dann „Zusammenführen" oder „Löschen" drücken.
6. Gesperrte Tags werden von diesen Aktionen nie verändert.

### Eigenschaften ordnen
1. Eigenschaften auswählen (`Strg` / `Shift` für mehrere, oder Rechtsklick „Enter selection mode") → Rechtsklick, um Typ zu ändern, umzubenennen, zu löschen, zu kopieren oder Werte stapelweise hinzuzufügen.
2. Eine Eigenschaft vom Typ Liste aufklappen und einen einzelnen Wert per Rechtsklick umbenennen oder löschen (alle Notizen werden aktualisiert).
3. „Create property" legt vorab eine Eigenschaft mit Typ an; „Create folder" kategorisiert Eigenschaften, sodass „YAML stapelweise bearbeiten" nach Ordnern filtern kann.

### Stapel-Umbenennen
1. Dateien (oder Ordner) auswählen → Rechtsklick „Stapel-Umbenennen…".
2. Unter „Format bearbeiten" eine Operation wählen und ihre Einstellungen ausfüllen; die Vorschau darunter zeigt das Ergebnis live.
3. „Convert" fügt diese Einstellung den anzuwendenden Schritten hinzu; bei Bedarf kommt der nächste Schritt dazu (zum Beispiel erst „Namensformat entfernen", um die alte Nummer zu löschen, dann „Namensformat / Nummerierung", um eine neue hinzuzufügen).
4. Mit dem Kontrollkästchen vor jeder Zeile oder mit alle / keine / umkehren und dem Stichwortfeld oben bestimmst du, welche Dateien sich diesmal ändern.
5. Stimmt das Ergebnis, drücke „Anwenden". Eine oft genutzte Schrittfolge lässt sich mit „Als Vorlage speichern" sichern.

```mermaid
flowchart LR
    A["Format bearbeiten<br/>(eines von fünf)"] -- Convert --> B["Anzuwendende Schritte<br/>(↑↓, ✎, ✕)"]
    B -- weiteren Schritt hinzufügen --> A
    B --> C["Vorschau<br/>(zu ändernde Dateien anhaken)"]
    C -- Anwenden --> D["Wirklich umbenennen"]
    B -- Als Vorlage speichern --> T["Vorlage"]
```

### YAML stapelweise bearbeiten
1. Dateien (oder Ordner) auswählen → Rechtsklick „YAML stapelweise bearbeiten…".
2. Oben zwischen „Add property / Edit property / Delete property / Sort properties" wechseln und den Bereich wählen.
3. **Eigenschaft hinzufügen**: Eigenschaftsnamen können zeilenweise stehen oder als `Name=Wert` geschrieben werden; wähle den Werttyp und was passiert, wenn die Eigenschaft schon existiert (überspringen, überschreiben oder zu einer Liste zusammenführen).
4. **Wertebereich**: „Follow apply scope" braucht den Wert nur einmal; „Enter each value separately" gibt jeder Datei einen eigenen Wert.
5. „Convert" legt die Operation in die Warteschlange „Operationen zum Anwenden"; rechts prüfst du die Vorschau oder den Quelltextvergleich, und erst „Anwenden" schreibt wirklich.

### Dateien nach Tags / YAML verschieben
1. Dateien oder Ordner auswählen → Rechtsklick „Dateien nach Tags verschieben…" oder „Dateien nach YAML verschieben…".
2. Einschluss- / Ausschlussbedingungen festlegen (Datums- und Datum-Uhrzeit-Typen können Bereiche nutzen); die passenden Dateien werden unten aufgelistet und lassen sich abwählen.
3. Zielpfad eingeben oder wählen und „Verschieben" drücken; ein fehlender Zielpfad wird angelegt, und Dateien mit gleichem Namen werden übersprungen, nicht überschrieben.

### Automatische Sicherung einrichten
1. Einstellungen → „Automatisierung" → „Regel hinzufügen", Regeltyp „Sicherung".
2. Die Quelle unter „Folders / files to back up" hinzufügen (Vault oder externer Pfad), das Ziel unter „Save the backups in" wählen und „Check that this location is valid" drücken.
3. Modus (halbautomatisch / vollautomatisch), Prüfintervall und das Verhalten bei bereits vorhandener Sicherungsdatei festlegen.
4. Das Ergebnis im Reiter „Einträge" des Aktivitätsprotokolls prüfen; „Sicherung jetzt ausführen" startet sie von Hand.

### Als Webseite exportieren
1. In der Dateiverwaltung die Notizen oder Ordner auswählen → Rechtsklick „HTML exportieren…".
2. Getrennten oder zusammengeführten Export, den Theme-Stil (einfach / Basis / GitHub-artig / Steampunk) und die Behandlung der Anhänge (eingebettet oder als Link) wählen.
3. Mit „Erste Notiz in der Vorschau" prüfen, dann „Exportieren" drücken.

### Kontextmenü anpassen
1. Einstellungen → „Kontextmenü"; zuerst wählen, das Menü welches Verwaltungsbereichs bearbeitet wird.
2. In jeder Zeile: Schalter, Symbol ändern, in ein Untermenü verschieben, an eine Position verschieben, hoch / runter.
3. Mit „Untermenü hinzufügen" legst du ein Untermenü an; Einträge anderer Plugins und von Obsidian selbst stehen ebenfalls in der Liste.
4. „Restore default order and switches" entfernt auch eigene Symbole, Trenner und Untermenüs.

### Spalten anpassen
- Rechtsklick auf eine Kopfzeile oder Zelle in der Tag-, Eigenschafts- oder Anhangsverwaltung → „Column format…": linksbündig / zentriert / rechtsbündig, eigener Verschiebeabstand, Umbruch, automatische Anpassung (diese Spalte / alle Spalten), eigene Spaltenbreite, Format dieser Spalte zurücksetzen.
- Ziehe die Linie zwischen den Spalten, um die Breite zu ändern.

## Befehle

| Befehl | Beschreibung |
| --- | --- |
| Open Focus File Manager in sidebar | In der Seitenleiste öffnen |
| Open Focus File Manager in main area | Im Hauptbereich öffnen |
| Nur Dateiverwaltung / nur Fokuszone / beides / Ansicht durchschalten | Layout wechseln (kein Standard-Tastenkürzel, selbst festlegen) |
| Dateiverwaltung / Tag-Verwaltung / Eigenschaftsverwaltung im linken Bereich anzeigen | Wechselt den Inhalt des linken Bereichs |
| Tag-Verwaltung / Eigenschaftsverwaltung in einem Tab öffnen | Öffnet ein Verwaltungspanel in einem neuen Tab |
| Fokus auf die Dateiverwaltung / Fokus auf den Notiz-Editor | Setzt den Fokus auf die Dateiverwaltung oder zurück auf die zuletzt benutzte Notiz |
| Fokus zwischen Notiz und Dateiverwaltung wechseln | Mit einem Kürzel hin und her wechseln |
| Run automation check now | Löst eine Prüfung der Automatisierungsregeln von Hand aus |

## Installation

**Manuell:** Lade `main.js`, `manifest.json` und `styles.css` aus dem neuesten [Release](../../releases) herunter, lege sie in `<Vault>/.obsidian/plugins/focus-file-manager/` und aktiviere das Plugin in den Einstellungen.

**BRAT:** Füge die URL dieses Repositorys im BRAT-Plugin hinzu.

Öffne es über das Ribbon-Symbol am Rand oder die Befehlspalette („Open Focus File Manager in sidebar / main area").

## Hinweise

- **Keine Telemetrie, keine Kosten und keine eigenen Verbindungen.** Nur die folgenden Funktionen verbinden sich mit dem Netz, und nur wenn du sie benutzt:
  - **WebDAV-Pfade (externe Pfade)**: verbinden sich mit dem Server, den du eingetragen hast.
  - **KI-Hintergrundentfernung im Bildeditor**: Bei der ersten Nutzung wird das gewählte Modell von GitHub (rembg-Releases) heruntergeladen und die ONNX-Laufzeit von jsDelivr geladen; danach wird zwischengespeichert. Ohne diese Funktion gibt es keine Verbindung.
- Dateien außerhalb des Vaults werden nur angefasst, wenn du etwas tust: Kopieren / Ausschneiden / Einfügen zwischen Vaults (über die Zwischenablage des Systems und eine kleine Datei `obsidian-ffm-clipboard.json` im temporären Ordner des Betriebssystems), externe Pfade, Verschieben- und Sicherungsregeln der Automatisierung, Export / Import von Stilen oder Sprachdateien in absolute Pfade, „Im Ordner anzeigen" und „Open with another app".
- **Stapelaktionen für Tags, Eigenschaften und YAML, „Inhalt stapelweise hinzufügen", Zusammenführen / Teilen, das Verschieben von Dateien und Automatisierungsregeln ändern oder verschieben deine Dateien direkt.** Sichere zuerst deinen Vault und prüfe bei großen Änderungen die Vorschau.
  - Das Umbenennen, Zusammenführen und Löschen von Tags ändert `#tags` im Notiztext und `tags` im Frontmatter (Frontmatter-Tags werden als Liste neu geschrieben); `#Text` in Codeblöcken ist kein Tag und bleibt unberührt.
  - Stapel-YAML-Änderungen sowie das Umbenennen / Löschen / Hinzufügen von Eigenschaftswerten werden über Obsidians Frontmatter-Schnittstelle geschrieben; Kommentare und die ursprüngliche Formatierung im YAML können dabei bereinigt werden.
  - Tag-Notizen, Sperren, Ordner und „zuletzt verwendet" sowie Tags, Beschreibungen und Kategorien von Anhängen liegen nur in den Plugin-Einstellungen und werden nie in Notizen geschrieben.
  - Wählst du für das Passwort eines externen Pfads „Klartext", wird es unverändert in den Plugin-Daten (`data.json`) gespeichert; „verschlüsselt" oder „Ask every time" wird empfohlen.
- Die Verschieben-Regeln der Automatisierung können Dateien von ihrem Ort wegbewegen; nutze für wichtige Regeln eine Weile „halbautomatisch", um sie zu prüfen.
- Einige nicht öffentliche Interna von Obsidian werden verwendet (das Kern-Plugin „Lesezeichen", die Seite der Tastenkürzel-Einstellungen, das Kern-Plugin „Suche", die Einstellungen der Eigenschaftstypen, die Liste der Datei-Menü-Ereignisbehandler, das Schließen von Tabs und die Struktur der Tableiste); sie können sich mit Obsidian-Versionen ändern.
- Um Einträge aufzulisten, die andere Plugins dem Kontextmenü hinzufügen, ruft das Plugin beim Rechtsklick die Datei-Menü-Handler auf, die diese registriert haben, und liest nur die Einträge, die sie hinzufügen möchten; die eigentliche Funktion des jeweiligen Plugins läuft erst, wenn der Eintrag angeklickt wird.
- „Last modified" (standardmäßig aus) schreibt im aktivierten Zustand eine Eigenschaft in das Frontmatter der Notiz, die du bearbeitest.
- Die mobile Version ist noch experimentell: Funktionen über Vault-Grenzen hinweg, lokale externe Pfade und die KI-Hintergrundentfernung gibt es nur am Desktop, und Touchscreens unterstützen kein Ziehen.

## Probleme und Vorschläge

Bei Problemen oder Vorschlägen kannst du auf GitHub gern ein [Issue eröffnen](https://github.com/yuri55448/Focus-File-Manager/issues). Mit Obsidian-Version, Plugin-Version, verwendetem Theme und Schritten zur Reproduktion (oder einem Screenshot) lässt sich das deutlich leichter bearbeiten.
