# synology-bildsuche

**Ein Fotoarchiv auf der Synology mit deutschen Suchbegriffen durchsuchen, komplett lokal.**

Die Bildsuche läuft als Docker-Container auf einer Synology-NAS. Sie schaut sich jedes Foto einmal mit
KI-Bildmodellen an und speichert das Ergebnis als Vektor. Danach findet sie zu frei formulierten
Suchbegriffen wie *„ein fertig gebautes LEGO-Modell auf einem Tisch“* oder *„Kinder spielen mit LEGO auf dem Boden“*
die passenden Bilder. Für eine neue Suche muss das Archiv nicht noch einmal berechnet werden.

Die Treffer erscheinen als Webseite im Heimnetz. Von dort lassen sie sich per Knopfdruck in ein geteiltes
Album in **Synology Photos** übernehmen. Keine Cloud, keine Bilder verlassen die NAS, das Archiv ist nur lesend eingebunden.

![Übersicht der Bildsuche](docs/bilder/uebersicht.jpg)

<sub>Alle Aufnahmen zeigen das echte Programm mit einem Demo-Archiv aus gemeinfreien Fotos ([Bildnachweis](docs/bilder/QUELLEN.md)).</sub>

## Was sie kann

| | |
|---|---|
| **Frei formulierte Suchen** auf Deutsch, mit Gegenkategorien und Schwellen je Suche. Treffer als Webseite und CSV. | ![Report einer Suche](docs/bilder/report.jpg) |
| **Archiv nach Themen erkunden:** automatisch gebildete und benannte Gruppen und Untergruppen, mit Querverweisen und Suchvorschlägen. | ![Themen](docs/bilder/themen.jpg) |
| **Assistent für neue Suchen:** acht Fragen, Probebilder aus dem eigenen Archiv, Schwellen stellen sich von selbst ein. | ![Assistent](docs/bilder/assistent-probebilder.jpg) |

Außerdem:

- **Drei Stufen für gute Treffer:** schnelles mehrsprachiges Modell für alle Bilder, Kacheln für Motive am Bildrand,
  starkes Modell (SigLIP 2, 384 px) zur Prüfung der Kandidaten
- **Alben in Synology Photos:** alle bestätigten Treffer oder eine Auswahl per Klick übernehmen und teilen
- **Sparsam:** niedrige Priorität; nach getaner Arbeit gibt sie den Arbeitsspeicher wieder frei
- **Selbstständig:** erkennt neue, geänderte und gelöschte Bilder, bündelt Serienbilder
- **Formate:** JPG, PNG, WebP, TIFF, BMP, GIF, **HEIC** und **RAW** (über die eingebettete Vorschau)
- **Für alle Geräte:** Rechner, iPad und iPhone, hell und dunkel

## So funktioniert es

```mermaid
flowchart LR
  A[("Fotoarchiv<br/>nur lesend")] --> S1["1 · Gesamtbild<br/>alle Bilder"]
  S1 --> S2["2 · Kacheln<br/>alle Bilder"]
  S1 --> K["Kandidaten<br/>je Suche"]
  S2 --> K
  Q["Suchbegriffe"] --> K
  K --> S3["3 · Prüfung<br/>starkes Modell"]
  S3 --> R["Report im Browser"]
  R --> P["Album in<br/>Synology Photos"]
```

Jedes Bild wird **einmal** angeschaut und als Vektor gespeichert. Weil die Vektoren nicht von den Suchbegriffen abhängen,
erscheinen erste Ergebnisse einer neuen Suche schon nach Minuten; nur neue Kandidaten müssen noch geprüft werden.
Mehr dazu: **[docs/ARCHITEKTUR.md](docs/ARCHITEKTUR.md)**

## Schnellstart

```
docker/bildsuche/          <- compose.yaml, Dockerfile, app/, data/
Bildsuche/                 <- eigene Freigabe: config/searches.yaml, reports/
```

1. Freigabe `Bildsuche` anlegen und die Ordner wie oben auf die NAS kopieren
   (`config/searches.example.yaml` → `Bildsuche/config/searches.yaml`).
2. In `searches.yaml` den Bildpfad (`photo_root`) und die Suchen eintragen.
3. Container Manager → Projekt → Erstellen → Pfad `/docker/bildsuche`, „Vorhandene compose.yaml verwenden“.
4. Webseite öffnen: `http://<NAS>:8091/`

Ausführlich, inklusive Album-Funktion und Berechtigungen: **[docs/INSTALLATION.md](docs/INSTALLATION.md)**

## Dokumentation

| Dokument | Inhalt |
|---|---|
| [docs/INSTALLATION.md](docs/INSTALLATION.md) | Schritt für Schritt auf einer neuen Synology, Sicherung, Updates, Umzug |
| [docs/BEDIENUNG.md](docs/BEDIENUNG.md) | bebilderte Anleitung für alle Seiten, Tipps für gute Suchbegriffe |
| [docs/ARCHITEKTUR.md](docs/ARCHITEKTUR.md) | Aufbau, Abläufe, Arbeitsspeicher und Daten in Diagrammen |
| [docs/SPEZIFIKATION.md](docs/SPEZIFIKATION.md) | Nachschlagewerk: Suchverfahren, Index, alle Parameter und Endpunkte, Alben, Sicherheit, Betrieb |
| [docs/FEHLERSUCHE.md](docs/FEHLERSUCHE.md) | Bekannte Stolpersteine mit Lösung (Container Manager, Photos-Rechte, iPad) |
| [CHANGELOG.md](CHANGELOG.md) | Versionsgeschichte |
| [docs/ENTSCHEIDUNGEN.md](docs/ENTSCHEIDUNGEN.md) | getroffene Architektur- und Produktentscheidungen |
| [docs/OFFENE-PUNKTE.md](docs/OFFENE-PUNKTE.md) | offene Punkte und Ideen |
| [CLAUDE.md](CLAUDE.md) | Projektwissen für die Weiterentwicklung mit Claude Code |

## Voraussetzungen

- Synology mit **Container Manager** (getestet: DS425+, Intel J4125 ohne AVX, 18 GB RAM, DSM 7.3 und 7.4)
- freier Arbeitsspeicher: bei 200.000 Bildern üblicherweise 3–3,5 GB während der Arbeit, kurzzeitig bis 5,5 GB, in der Ruhe
  ca. 0,6 GB (`mem_limit: 7g`)
- Plattenplatz: ca. 6 GB für Modelle und Index bei 200.000 Bildern, dazu das Container-Image
- für Alben: **Synology Photos** mit aktiviertem Freigegebenen Bereich
- Internet nur beim Erstellen und beim ersten Start (Modelle: ca. 2,8 GB)

## Rechenzeit (Richtwerte DS425+)

| Stufe | Tempo | 200.000 Bilder |
|---|---|---|
| 1 Gesamtbild | ca. 2–3 Bilder/s | ca. 1 Tag |
| 2 Kacheln | ca. 0,3 Bilder/s | ca. 1 Woche |
| 3 Prüfung | ca. 20 s pro Kandidat | wenige Tage, je nach Kandidaten |

Zwischenergebnisse sind sofort nutzbar; solange gerechnet wird, werden die Reports alle
20 Minuten aktualisiert.

## Datenschutz und Sicherheit

- Alles läuft lokal; nach dem ersten Modell-Download arbeitet der Container offline.
- Das Fotoarchiv ist nur lesend eingebunden.
- Die Webseite hat **kein Passwort**. Sie gehört nur ins Heimnetz, nicht ins Internet.
- Für die Album-Funktion wird ein eigener DSM-Benutzer mit Leserechten empfohlen; dessen Zugangsdaten
  stehen nur in `data/photos.env` (nicht im Repository).

## Entwicklung

Vor jedem Commit: `python3 tools/check.py` (Syntax, Konfig-Vorlage, generiertes JavaScript,
Übereinstimmung von Doku und Code, keine persönlichen Werte).
Ausrollen: `app/bildsuche.py` auf die NAS kopieren und den Container neu starten (Details in [CLAUDE.md](CLAUDE.md)).

## Lizenz

[MIT](LICENSE). Verwendete Modelle: [OpenCLIP](https://github.com/mlfoundations/open_clip) `xlm-roberta-base-ViT-B-32`
(LAION-5B) und `ViT-B-16-SigLIP2-384` (WebLI). Es gelten deren eigene Lizenzen.
