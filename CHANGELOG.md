# Changelog

Versionen sind nach Datum benannt (`JJJJ-MM-TT` + Buchstabe). Die laufende Version steht im Protokoll beim Start
und auf jeder Report-Seite.

| Version | Änderungen |
|---|---|
| 2026-12-25c | **Speicherspitze fast halbiert** (gemessen ca. 3,0–3,4 statt 5,9 GB bei 200.000 Bildern): Von beiden Modellen bleibt nur der Bildteil geladen. Der große Textteil wird nur für neue Begriffe kurz geladen, möglichst vor dem Index; Textvektoren und Bildteile liegen in `data/modellteile/` (ca. 0,7 GB). Vektoren unverändert, der Index bleibt gültig |
| 2026-12-25b | Reports deutlich schneller: Beim Bündeln ähnlicher Bilder werden die Vektoren der Gruppen nicht mehr für jeden Treffer neu kopiert (Ergebnis unverändert) |
| 2026-12-25a | **Arbeitsspeicher wird sofort freigegeben:** Sind alle Stufen fertig, werden Index und beide Modelle entladen und der Speicher ans System zurückgegeben (vorher dauerhaft mehrere GB). Während der Arbeit bleibt nur das Modell der laufenden Stufe geladen. Assistent, Themen und Konfigurationsänderungen laden den Index bei Bedarf selbst wieder; nach einem Zugriff der Webseite bleibt er 3 Minuten geladen. Scans ohne Änderungen laden nichts mehr; im Leerlauf wird nicht mehr alle 30 Sekunden neu bewertet |
| 2026-11-14b | Übersicht neu gestaltet und fürs Handy optimiert: große Kacheln für Assistent und Themen, Suchen als Karten mit Zählern, Fortschritt als Karte, Indizes und ältere Reports aufklappbar, heller/dunkler Modus, kein seitliches Scrollen, iPhone-Web-App-tauglich |
| 2026-11-14a | Fix aus 2026-10-30c wieder eingebaut: Übersicht wird nach dem Löschen eines älteren Reports sofort neu geschrieben |
| 2026-11-13c | **Themen „Bilder nach Themen erkunden“** (`/themen`, Knopf auf der Übersicht): automatische Gruppen und Untergruppen aller Bilder mit deutschen Namen aus einer dreistufigen Begriffsliste, Querverweise („passt auch hierher“), Suchvorschlag je Gruppe mit `searches.yaml`-Block und Übergabe an den Assistenten (11-13b), Berechnung im Hintergrund mit Fortschritt, automatisch nach Stufe 1 und bei ≥ 2 % Änderungen. Speicher: Prüf-Vektoren als float16 im RAM, Prüf-Scores stückweise, alter Index wird vor dem Neu-Scan freigegeben (OOM behoben). Bildansicht mit hellen, besser lesbaren Bedienelementen. Themen-Berechnung ohne gesenkte Priorität (11-12a). Zwischenstände ab 2026-10-31 wurden nicht einzeln protokolliert. Der Fix aus 2026-10-30c fehlte in dieser Version (siehe 2026-11-14a) |
| 2026-10-30c | Übersicht wird nach dem Löschen eines älteren Reports sofort neu geschrieben |
| 2026-10-30b | Assistent: „ohne“ wird bei Gegenbeschreibungen nicht mehr als Verneinung abgelehnt (bei Formulierungen nur noch Hinweis); Vorschläge, die dem Gesuchten selbst entsprechen, werden ausgeblendet |
| 2026-10-30a | **Assistent „Neue Suche anlegen“** (Übersicht → Knopf): 8 Fragen mit Erklärungen, Vorschläge für Formulierungen und Gegenbeschreibungen, Prüfung auf Verneinungen, Probesuche mit 16 Bildern zum Bewerten, Kalibrierung der Schwellen, Speichern nur bei überwiegend passenden Probebildern; Eintrag in die Konfiguration mit Sicherung und Prüfung |
| 2026-10-21e | Bildansicht über dem Report statt neuem Tab (Blättern, Auswählen, Zurück-Geste; funktioniert in der iPad-Web-App) |
| 2026-10-21d | Fix: Absturz der Protokollierung bei kaputten Anfragen (z. B. HTTPS auf dem HTTP-Port); 400/404 werden nicht mehr gemeldet |
| 2026-10-21c | Webserver-Fehler und Fehler in Hintergrund-Threads landen im Protokoll |
| 2026-10-21b | Protokoll-Seite `/protokoll` mit Filtern und Download, Protokolldatei in `data/logs/` |
| 2026-10-21a | „Ältere Reports“ auf der Übersicht mit Link und Löschknopf |
| 2026-10-20c | Namen verschwundener und geänderter Bilder im Protokoll |
| 2026-10-20b | Knopf „Album löschen“ |
| 2026-10-20a | einstellbare Rolle beim Teilen (`photos_share_role`) mit Rückfall auf schwächere Rollen; bestehende Alben werden neu geteilt |
| 2026-10-17d | „ähnliche Bilder mitnehmen“ optional; robuster Abgleich mit Photos (Groß-/Kleinschreibung, RAW+JPG, Live-Fotos); nicht gefundene Dateien werden benannt; Obergrenze `candidates_max` exakt |
| 2026-10-17c | ein Index pro Bildpfad, Konfigurationseditor im Browser, Schutz vor Massenlöschung im Index |
| 2026-10-17 | Album-Funktion für Synology Photos (alle/Auswahl, Teilen, Probelauf), Anmeldung mit `session=webui` |
| frühere Versionen | Webseite auf Port 8091 mit Bildansicht (HEIC/RAW-Umwandlung); dreistufiges Verfahren mit SigLIP-2-Prüfung, adaptive Kandidatenmenge, Bündelung ähnlicher Bilder; erste Version mit CLIP-Index, Reports als HTML/CSV und Drosselung für die Synology |
