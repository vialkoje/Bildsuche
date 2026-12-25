# Bedienung

Stand: Version 2026-12-25c

Alles läuft im Browser unter **`http://<NAS>:8091/`**, am Rechner wie auf dem Handy. Eine Anmeldung gibt es nicht,
deshalb gehört die Seite nur ins Heimnetz.

> Die Aufnahmen zeigen das echte Programm mit einem kleinen Demo-Archiv aus 750 gemeinfreien Fotos
> ([Bildnachweis](bilder/QUELLEN.md)).

**Inhalt:** [Übersicht](#übersicht) · [Report](#report-einer-suche) · [Bildansicht](#bildansicht) · [Alben](#treffer-in-ein-album-übernehmen) ·
[Neue Suche](#neue-suche-mit-dem-assistenten) · [Themen](#bilder-nach-themen-erkunden) · [Konfiguration](#konfiguration-bearbeiten) ·
[Protokoll](#protokoll) · [Gute Suchbegriffe](#gute-suchbegriffe-finden)

## Übersicht

![Übersichtsseite mit Kacheln, Suchen und Fortschritt](bilder/uebersicht.jpg)

- **Statuszeile:** ob gerade gerechnet wird oder die Bildsuche auf neue Bilder wartet
- **Oben rechts:** Konfiguration und Protokoll
- **Große Kacheln:** „Neue Suche anlegen“ und „Bilder nach Themen erkunden“
- **Suchen:** je Suche die Zahl bestätigter und vorläufiger Treffer; ein Tipp öffnet den Report
- **Fortschritt:** Stand der drei Stufen
- **Aufklappbar:** vorhandene Indizes und, falls es sie gibt, Reports früherer Suchen (mit Löschknopf)

Die Seite aktualisiert sich alle fünf Minuten selbst und passt sich an helle oder dunkle Systemeinstellung und an kleine
Bildschirme an:

<p>
  <img src="bilder/uebersicht-dunkel.jpg" alt="Übersicht im dunklen Modus" width="62%">
  <img src="bilder/uebersicht-handy.jpg" alt="Übersicht auf dem Handy" width="22%">
</p>

Auf iPhone und iPad lässt sich die Seite über „Teilen → Zum Home-Bildschirm“ wie eine App ablegen.

## Report einer Suche

![Report mit bestätigten Treffern](bilder/report.jpg)

| Abschnitt | Bedeutung |
|---|---|
| **Bestätigt** | vom starken Modell geprüft und für passend befunden |
| **Vorläufig** | sieht passend aus, ist aber noch nicht geprüft |
| Verworfen | geprüft und nicht passend, steht nur in der CSV-Datei |

Unter jedem Bild stehen Rang, Score von 0 bis 1, der Bildausschnitt mit dem besten Ergebnis und der Pfad. „+n ähnliche“ bedeutet: Serienbilder oder Kopien sind zu einem
Motiv zusammengefasst. Die **CSV-Datei** enthält alle Treffer und lässt sich in Excel oder Numbers öffnen.

Solange noch gerechnet wird, erscheint alle 20 Minuten ein neuer Zwischenstand.

## Bildansicht

„Bild öffnen“ zeigt ein Foto groß über dem Report. HEIC und RAW werden dafür umgewandelt, die Originale bleiben unverändert.

![Große Bildansicht über dem Report](bilder/bildansicht.jpg)

| Aktion | Rechner | Handy und Tablet |
|---|---|---|
| Blättern | Pfeiltasten oder Pfeile am Rand | wischen |
| Fürs Album auswählen | „Auswählen“ | „Auswählen“ |
| Schließen | Esc oder ✕ | ✕ oder Zurück-Geste |

## Treffer in ein Album übernehmen

Voraussetzung ist die einmalige Einrichtung von Benutzer und Rechten: [INSTALLATION.md, Abschnitt 5](INSTALLATION.md#5-album-funktion-optional).

![Album-Kasten auf der Report-Seite](bilder/album.jpg)

1. Beim ersten Mal **Probelauf (5 Bilder)** wählen. Er legt ein eigenes Testalbum an.
2. **Alle bestätigten hinzufügen** übernimmt sämtliche bestätigten Treffer. Oder Bilder antippen und **Auswahl hinzufügen**;
   mit Umschalt-Klick lassen sich ganze Bereiche wählen.
3. „ähnliche Bilder mitnehmen“ schließt die zusammengefassten Serienbilder ein.

Vorhandene Alben werden **ergänzt, nie geleert**. „Album löschen“ entfernt nur das Album, die Fotos bleiben.

> **Vorsicht in Synology Photos:** Das Papierkorb-Symbol löscht dort die **Datei**, nicht nur den Eintrag im Album.
> Aktiviere deshalb den Papierkorb für die Freigabe `photo`.

## Neue Suche mit dem Assistenten

„Neue Suche anlegen“ führt in acht Schritten zu einer fertigen Suche und erklärt jede Frage.

![Assistent, erster Schritt](bilder/assistent-frage.jpg)

| Schritt | Frage | Tipp |
|---|---|---|
| 1 | Was möchtest du finden? | wie eine Bildunterschrift schreiben, nicht nur ein Stichwort |
| 2 | Situation oder Gegenstand? | kleine Gegenstände findest du besser über die Situation |
| 3 | Wer ist zu sehen, und wo? | im Zweifel „egal“ |
| 4 | Passen die Formulierungen? | zwei bis vier Zeilen, keine Verneinungen |
| 5 | Was soll nicht gefunden werden? | Motive nennen, die deiner Suche ähnlich sehen |
| 6 | Wie streng? | legt nur den Startwert fest |
| 7 | Name | Kleinbuchstaben, Ziffern, Unterstriche |
| 8 | Probebilder bewerten | mindestens 8, am besten alle |

Im letzten Schritt zeigt die Bildsuche bis zu 16 Bilder aus deinem Archiv. Aus deinen Antworten stellt sie die Schwellen ein:

![Assistent, Probebilder bewerten](bilder/assistent-probebilder.jpg)

**Gespeichert wird nur**, wenn von den acht wahrscheinlichsten bewerteten Bildern mindestens 60 % passen. Danach
erscheint die Suche nach etwa 30 Sekunden auf der Übersicht, und die gründliche Prüfung läuft im Hintergrund weiter.

> **Die Probesuche braucht manchmal Geduld.** Ist die Bildsuche im Ruhezustand, muss sie erst Begriffe übersetzen und den
> Index laden. Auf einer Synology dauert das einige Minuten. Bricht der Browser vorher ab, einfach noch einmal versuchen.

## Bilder nach Themen erkunden

Ohne Suchbegriff durch das ganze Archiv stöbern: Die Bildsuche bildet selbst Gruppen und benennt sie.

![Themen-Seite mit den obersten Gruppen](bilder/themen.jpg)

Ein Tipp auf eine Gruppe führt zu Untergruppen und schließlich zu den Einzelbildern:

![Eine Themen-Gruppe mit Untergruppen und Querverweisen](bilder/themen-gruppe.jpg)

- **„Passt auch hierher“** zeigt Bilder aus Nachbargruppen, die fast genauso gut passen.
- **„Als Suche verwenden“** macht aus der Gruppe einen Suchvorschlag, auf Wunsch gleich im Assistenten.
- **„neu berechnen“** stößt die Einteilung von Hand an. Sonst geschieht das automatisch, sobald sich genug geändert hat.

Die Namen stammen aus einer festen Begriffsliste und treffen nicht immer genau.

## Konfiguration bearbeiten

Alle Suchen und Einstellungen stehen in einer Datei, `searches.yaml`. Der Editor prüft sie vor jedem Speichern und legt eine
Sicherung an (die letzten zehn bleiben).

![Konfigurationseditor](bilder/konfiguration.jpg)

Änderungen wirken nach etwa 30 Sekunden ohne Neustart. Alle Parameter: [SPEZIFIKATION.md](SPEZIFIKATION.md#konfiguration-searchesyaml).

## Protokoll

![Protokoll-Seite](bilder/protokoll.jpg)

Neueste Einträge stehen oben. Diese Zeilen sind die wichtigsten:

| Zeile | Bedeutung |
|---|---|
| `Bildsuche Version …` | das Programm wurde gestartet; hier siehst du die laufende Version |
| `Fortschritt \| …` | Stand der drei Stufen, etwa alle zwei Minuten (über „Fortschritt ausblenden“ sichtbar machen) |
| `Report '…': … bestätigt` | ein Report wurde geschrieben, mit Dauer |
| `Alle Stufen abgeschlossen` | es gibt nichts mehr zu tun |
| `Arbeitsspeicher freigegeben: … MB -> … MB` | Ruhezustand, die NAS hat ihren Speicher zurück |
| `Index wird wieder geladen (…)` | jemand nutzt den Assistenten oder hat die Konfiguration geändert |

## Gute Suchbegriffe finden

- **Ganze Sätze statt Stichwörter:** „ein fertig gebautes LEGO-Modell auf einem Tisch“ schlägt „LEGO“.
- **Mehrere Formulierungen:** Zwei bis vier Zeilen gleichen Schwächen einzelner Sätze aus.
- **Keine Verneinungen:** „ohne Menschen“ versteht das Modell nicht. Dafür gibt es Gegenkategorien.
- **Gegenkategorien gezielt wählen:** Nenne, was fälschlich gefunden wird, also bei Leuchttürmen zum Beispiel „ein Kirchturm“.
- **Zu viele falsche Treffer?** `threshold` erhöhen. **Zu wenige?** Senken.
