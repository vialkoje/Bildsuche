# Architektur

Stand: Version 2026-12-25c

Wie die Bildsuche aufgebaut ist und warum sie sich so verhält. Parameter und Endpunkte stehen in der
[Spezifikation](SPEZIFIKATION.md), die Gründe hinter den Entscheidungen in [ENTSCHEIDUNGEN.md](ENTSCHEIDUNGEN.md).

**Inhalt:** [Überblick](#überblick) · [Bausteine](#bausteine-im-programm) · [Vom Foto zum Treffer](#vom-foto-zum-treffer) ·
[Arbeitsschleife](#arbeitsschleife) · [Arbeitsspeicher](#arbeitsspeicher) · [Daten](#daten-und-ablage) ·
[Themen](#themen-berechnung) · [Alben](#album-in-synology-photos)

## Überblick

Alles läuft in **einem** Container auf der NAS. Er liest das Fotoarchiv nur, rechnet lokal und stellt die Ergebnisse
als Webseite im Heimnetz bereit. Synology Photos spricht er nur an, wenn jemand ein Album anlegt oder löscht.

```mermaid
flowchart LR
  B["Browser im Heimnetz<br/>Mac · iPad · iPhone"]
  subgraph NAS["Synology-NAS"]
    A[("Fotoarchiv<br/>/volume1/photo<br/>nur lesend")]
    subgraph C["Container bildsuche"]
      W["Webserver<br/>Port 8091"]
      E["Suchmaschine<br/>Scan · Index · KI-Modelle"]
    end
    F[("Freigabe Bildsuche<br/>config · reports")]
    D[("docker/bildsuche/data<br/>Index · Modelle · Protokoll")]
    P["Synology Photos<br/>Alben, nur auf Knopfdruck"]
  end
  H["Hugging Face<br/>Modelle"]
  B <-->|"HTTP"| W
  W <--> E
  A -->|"Bilder"| E
  E <--> D
  E -->|"Reports"| F
  W <-->|"Konfiguration, Reports"| F
  W --> P
  H -.->|"nur beim ersten Start"| D
```

| Grundsatz | Umsetzung |
|---|---|
| Kein Bild verlässt die NAS | Modelle laufen lokal; nach dem ersten Download arbeitet der Container offline |
| Das Archiv bleibt unangetastet | Einbindung `:ro`; Album-Funktionen ändern nur Alben |
| Teure Arbeit nur einmal | Bildvektoren sind unabhängig von den Suchbegriffen; eine neue Suche vergleicht nur noch |
| Früh nützlich | Zwischen-Reports alle 20 Minuten, die wahrscheinlichsten Bilder zuerst |
| Rücksicht auf die NAS | niedrige CPU-Priorität; Speicher wird freigegeben, sobald nichts mehr zu tun ist |

## Bausteine im Programm

Das gesamte Programm steht in `app/bildsuche.py`. Die wichtigsten Teile und ihre Beziehungen:

```mermaid
flowchart TB
  main["main()<br/>Hauptschleife"]
  subgraph Rechnen
    Engine["Engine<br/>Reihenfolge, Scores, Reports"]
    Store["Store<br/>alle Vektoren im RAM"]
    Model["Model × 2<br/>Bildteil und Textteil"]
    Themen["themen_*<br/>Gruppen und Namen"]
  end
  subgraph Ablage
    DB[("DB<br/>SQLite je Bildpfad")]
    Teile[("modellteile/<br/>Textvektoren, Bildteile")]
    Rep[("reports/")]
  end
  subgraph Web["Webseite"]
    Server["start_web()"]
    Assist["assist_*<br/>Assistent"]
    Photos["PhotosClient<br/>album_job()"]
  end
  main --> Engine
  Engine --> Store
  Engine --> Model
  DB --> Store
  Engine --> DB
  Model <--> Teile
  Engine --> Rep
  Engine -.-> Themen
  Server --> Rep
  Server --> Assist
  Server --> Photos
  Assist -->|"engine_holen()"| main
  Server -->|"liest Baum"| Themen
```

Die Webseite läuft in eigenen Threads neben der Hauptschleife, Themen und Album-Aufträge ebenfalls.

## Vom Foto zum Treffer

Jedes Bild durchläuft bis zu drei Stufen. Die ersten beiden betreffen alle Bilder, die teure dritte nur Kandidaten.

```mermaid
flowchart TB
  Foto["Foto<br/>JPG · HEIC · RAW"]
  S1["Stufe 1 · Gesamtbild<br/>1 Vektor, schnelles Modell"]
  S2["Stufe 2 · Kacheln<br/>4 überlappende Viertel, schnelles Modell"]
  G["Grob-Score<br/>bester Wert aus Gesamtbild und Kacheln"]
  K{"unter den besten<br/>Kandidaten?"}
  S3["Stufe 3 · Prüfung<br/>5 Ausschnitte mit 384 px, starkes Modell"]
  T{"Prüf-Score ≥<br/>threshold?"}
  ok["Bestätigt"]
  nein["Verworfen"]
  vor["Vorläufig<br/>wenn Grob-Score ≥ coarse_threshold"]
  Suche["Suche<br/>terms und negatives"]
  Foto --> S1 --> G
  Foto --> S2 --> G
  Suche --> G
  G --> K
  K -->|"ja"| S3 --> T
  K -->|"noch nicht geprüft"| vor
  Suche --> T
  T -->|"ja"| ok
  T -->|"nein"| nein
```

**Score:** Der Suchbegriff (Mittel aller `terms`) tritt gegen die Gegenkategorien (`negatives`) an. Der Score ist die
Wahrscheinlichkeit, dass das Bild eher zum Suchbegriff passt: 0 heißt gar nicht, 1 heißt sicher.

**Die Kandidatenmenge wächst mit den Treffern.** Tauchen am Ende der Liste noch genug Treffer auf, geht die Prüfung weiter:

```mermaid
flowchart LR
  Start["beste candidates Bilder prüfen<br/>z. B. 2500"] --> Q{"von den letzten 500<br/>mindestens 2 % bestätigt?"}
  Q -->|"ja"| Mehr["um 1000 erweitern<br/>höchstens candidates_max"] --> Q
  Q -->|"nein"| Ende["fertig"]
```

## Arbeitsschleife

`Engine.next_task()` entscheidet, was als Nächstes drankommt. Die Prüfung hat Vorrang vor den Kacheln, damit Treffer
früh sichtbar werden.

```mermaid
stateDiagram-v2
  direction TB
  [*] --> Scan
  Scan --> Ruhe: keine Änderungen, Index war entladen
  Scan --> Laden: neue oder geänderte Bilder
  Laden --> Arbeiten: erste Reports
  state Arbeiten {
    direction LR
    state "Prüfung" as Pruefung
    Gesamtbild --> Pruefung: Stufe 1 fertig
    Pruefung --> Kacheln: keine Kandidaten offen
    Kacheln --> Pruefung: neue Kandidaten
  }
  Arbeiten --> Ruhe: alle Stufen fertig, letzte Reports
  Ruhe --> Laden: Assistent, Themen oder geänderte Konfiguration
  Ruhe --> Scan: alle 6 Stunden
  Arbeiten --> Scan: alle 6 Stunden
```

Nach einem Scan mit Änderungen werden zuerst alle Reports geschrieben, nach getaner Arbeit noch einmal; dazwischen kommt
alle `report_minutes` (20) ein Zwischenstand. In der **Ruhe** ist fast der gesamte Arbeitsspeicher frei.

## Arbeitsspeicher

Die Bildsuche teilt sich die NAS mit anderen Diensten. Deshalb gilt: **Nur laden, was gerade gebraucht wird, und es
danach sofort zurückgeben.** Gemessen auf einer DS425+ mit rund 200.000 Bildern:

| Zustand | Bis 2026-11-14b | Seit 2026-12-25c |
|---|---|---|
| Während der Arbeit | 5,9 GB | **2,9 GB** |
| In der Ruhe | 5,9 GB | **ca. 0,6 GB** |

**So setzt sich der Bedarf während der Prüfung zusammen** (gerundet, in GB):

```mermaid
pie showData
  title Arbeitsspeicher während der Prüfung (GB)
  "Index (Vektoren)" : 1.9
  "Programm und Bibliotheken" : 0.6
  "Bildteil des Modells" : 0.4
```

### Warum die Modelle geteilt sind

Ein Modell besteht aus einem Bildteil und einem Textteil. Der Textteil ist etwa dreimal so groß, wird aber nur gebraucht,
um einen Begriff **einmal** in einen Vektor zu übersetzen. Beides wird deshalb getrennt abgelegt:

```mermaid
flowchart LR
  V["Vollständiges Modell<br/>ca. 1,5 GB"]
  TV[("text_*.npz<br/>Textvektoren, wenige KB")]
  BV[("bild_*.pt<br/>Bildteil, ca. 0,35 GB")]
  Neu["neuer Begriff"] --> V
  V -->|"übersetzt"| TV
  V -->|"einmalig"| BV
  V -.->|"danach sofort entladen"| X["frei"]
  TV --> Reports["Scores und Reports"]
  BV --> Rechnen["Stufe 1 bis 3"]
```

- Höchstens **ein** vollständiges Modell ist gleichzeitig im Speicher (`VOLL_LOCK`).
- Neue Begriffe werden möglichst übersetzt, **bevor** der Index geladen wird (`texte_vorbereiten`).
- Kommen neue Begriffe dazu, während der Index geladen ist, steigt der Bedarf kurz auf bis zu etwa 5,5 GB. Deshalb bleibt
  `mem_limit` bei 7 GB.

### Aufwecken aus der Ruhe

Reports, Themen-Seiten, Konfiguration und Protokoll funktionieren ohne geladenen Index. Nur Probesuche und
Themen-Neuberechnung brauchen ihn:

```mermaid
sequenceDiagram
  actor N as Nutzer
  participant W as Webseite
  participant H as Hauptschleife
  participant S as Speicher
  Note over S: Ruhe, ca. 0,6 GB
  N->>W: Probesuche im Assistenten
  W->>S: neue Begriffe übersetzen, Textteil entladen
  W->>H: engine_holen(), Index wird gewünscht
  H->>S: Index aus SQLite laden
  H-->>W: bereit
  W-->>N: 16 Probebilder
  Note over H,S: 180 s ohne weitere Anfrage
  H->>S: Index und Modelle entladen
```

Auf einer Synology dauert das Aufwecken ein bis drei Minuten, länger bei neuen Begriffen.

## Daten und Ablage

| Ort auf der NAS | Im Container | Inhalt | Verzichtbar? |
|---|---|---|---|
| `/volume1/photo` | `/volume1/photo` (nur lesend) | Fotoarchiv | nein |
| `Bildsuche/config` | `/config` | `searches.yaml`, `sicherungen/` (letzte 10) | nein, eigene Suchen |
| `Bildsuche/reports` | `/reports` | Übersicht, Reports, CSV, Vorschaubilder | ja, entsteht neu |
| `docker/bildsuche/app` | `/app` (nur lesend) | `bildsuche.py` | nein |
| `docker/bildsuche/data/indexes` | `/data/indexes` | ein SQLite-Index je Bildpfad | nein, Tage bis Wochen Rechenzeit |
| `docker/bildsuche/data/models` | `/data/models` | heruntergeladene Modelle, ca. 2,8 GB | ja, mit Internetzugang |
| `docker/bildsuche/data/modellteile` | `/data/modellteile` | Textvektoren und Bildteile, ca. 0,7 GB | ja, entsteht neu |
| `docker/bildsuche/data/themen` | `/data/themen` | Themenbaum, übersetzte Begriffsliste | ja, entsteht neu |
| `docker/bildsuche/data/thumbs` | `/data/thumbs` | Vorschaubilder | ja, entsteht neu |
| `docker/bildsuche/data/logs` | `/data/logs` | Protokoll, 6 × 2 MB | ja |
| `docker/bildsuche/data/photos.env` | `/data/photos.env` | Zugangsdaten für Alben | selbst angelegt |

**Der Index** enthält nur Vektoren, keine Bilder und keine Suchbegriffe. Pfade sind relativ zum Bildpfad gespeichert:

```mermaid
erDiagram
  images ||--o| tiles : "gleicher Pfad"
  images ||--o| rerank : "gleicher Pfad"
  images {
    TEXT path PK
    REAL mtime
    INTEGER size
    BLOB emb "1 x 512, float16"
    TEXT error
  }
  tiles {
    TEXT path PK
    BLOB emb "4 x 512, float16"
    TEXT error
  }
  rerank {
    TEXT path PK
    TEXT model
    BLOB emb "5 x 768, float16"
    TEXT error
  }
  meta {
    TEXT key PK
    TEXT value
  }
```

Die Kacheln und Prüfungen eines Bildes entstehen erst später, deshalb kann zu einem Eintrag in `images` der Gegenpart
noch fehlen.

## Themen-Berechnung

„Bilder nach Themen erkunden“ kommt ohne Suchbegriff und ohne Sprachmodell aus. Aus den vorhandenen Vektoren entstehen
Gruppen, eine feste Begriffsliste liefert die Namen.

```mermaid
flowchart TB
  V[("Vektoren<br/>Gesamtbild und Kacheln")]
  L["Begriffsliste<br/>drei Ebenen"]
  R[("geprüfte Bilder und<br/>Treffer der Suchen")]
  M["2 · Bildmerkmale zusammenführen"]
  T["1 · Begriffe vorbereiten"]
  G["3 · Gruppen bilden<br/>hierarchisches k-Means"]
  N["4 · Gruppen benennen"]
  Q["5 · Querverweise suchen"]
  B["6 · Vorschaubilder vorbereiten"]
  Z[("data/themen/*.json.gz")]
  V --> M --> G --> N --> Q --> B
  L --> T --> N
  R --> N
  Q --> Z
```

Während der Berechnung bleibt der Index geladen; ein fälliger Neu-Scan wartet so lange. Die bisherige Einteilung ist
weiter nutzbar.

## Album in Synology Photos

Der Container meldet sich mit einem eigenen DSM-Benutzer an und ordnet die Treffer den Einträgen in Photos zu.

```mermaid
sequenceDiagram
  actor N as Nutzer
  participant W as Bildsuche
  participant P as Synology Photos
  N->>W: „Alle bestätigten hinzufügen“
  W-->>N: Auftrag läuft, Fortschritt auf der Seite
  W->>P: anmelden (session=webui)
  W->>P: Ordner und Bilder auflisten
  Note over W: Pfade aus results.csv zuordnen
  alt Album gibt es schon
    W->>P: Bilder ergänzen, nichts entfernen
  else neues Album
    W->>P: Album anlegen
  end
  W->>P: teilen mit photos_share_with
  W-->>N: Anzahl und nicht gefundene Dateien
```

Einrichtung: [INSTALLATION.md](INSTALLATION.md#5-album-funktion-optional) · Rollen und Rechte:
[SPEZIFIKATION.md](SPEZIFIKATION.md#synology-photos-alben)
