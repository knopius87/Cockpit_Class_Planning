# Unterrichts-Cockpit NRW

**Version 12 · Unterrichtspfad + Materialspur · Pilotfassung**

Das Unterrichts-Cockpit NRW ist ein statischer Planungsbegleiter für Unterrichtsreihen.  
V12 stellt den **roten Faden und die dazu passende Materialdramaturgie** in den Mittelpunkt.

Die zentrale Frage der neuen Hauptansicht lautet:

> **Wo stehen wir im Gedankengang der Reihe – und welches Material brauche ich genau für den nächsten Schritt?**

Die App benötigt **keinen Server und keine Datenbank**. GitHub Pages liefert nur die statischen Dateien aus. Planungen werden standardmäßig im Browser des jeweiligen Geräts gespeichert.

## Was in V12 neu ist

### 1. Roter Faden als Gesamtübersicht

Der Reihen-Kompass hält Leitfrage, Erkenntnisbewegung, Warnungen, offene Aufträge und Stop-Liste sichtbar.

### 2. Unterrichtspfad in kleineren Schritten

Eine Unterrichtsreihe wird nicht nur in Stunden gedacht. Der Unterrichtspfad zeigt kleinere didaktische Schritte, z. B.:

- warum dieser Schritt jetzt nötig ist,
- welche Lernhandlung hier stattfindet,
- was dadurch anschließend möglich wird.

Ein Pfadschritt kann einen Teil einer Stunde, eine ganze Stunde oder einen größeren Doppelstundenbaustein bilden.

### 3. Materialspur direkt am Pfadschritt

Zu jedem Schritt kann sichtbar werden:

- **Kernmaterial**
- konkret benötigter Ausschnitt / Seite / Folie
- Funktion des Materials
- was vor der Stunde vorbereitet werden soll
- **Übung bei Bedarf**
- **Alternative**
- **Reserve**
- bewusst nicht benötigtes Material

### 4. Materiallücken mit Rechercheauftrag

Wenn für einen notwendigen Schritt tatsächlich Material fehlt, zeigt der Pfad nicht nur „Material fehlt“, sondern einen konkreten Auftrag:

- **Gesucht wird …**
- gewünschter Umfang / Zweck
- **Nicht gesucht …**

Dadurch soll gezielte Recherche möglich sein, ohne erneut große Materialsammlungen aufzubauen.

## Weitere Funktionen

- Stundenfahrplan mit 45-/90-Minuten-Logik und frei veränderbarer Reihenfolge
- Kurzplanung
- optionale Zeit- und Produktlogik
- Detailplanung einzelner Stunden
- Kernideen, Ziele, Produkte und Progressionsmatrix
- Materialpool
- Ergebnisse & Druck
- Live-Unterricht
- lokale Planungsbibliothek
- JSON-Import und JSON-Export
- Dark Mode / fachbezogene Akzentuierung
- PWA-Unterstützung: auf Smartphone/Tablet installierbar und nach dem ersten Laden offline nutzbar

## Reihen-Check → Unterrichts-Cockpit

Der **Reihen-Check** bleibt bewusst außerhalb der HTML-App. Er analysiert vorhandene Materialien, Zielprodukt/Prüfung und verfügbare Zeit und kann anschließend eine V12-JSON-Datei für das Cockpit erzeugen.

Für einen neuen Reihen-Check kann ein neuer Chat mit ungefähr folgendem Auftrag gestartet werden:

```text
REIHEN-CHECK

Fach:
Jahrgang/Kurs:
Thema:
Verfügbare Zeit:
Leistungsüberprüfung / Zielprodukt:
Was die SuS am Ende können sollen:
Mein Problem mit der bisherigen Reihe:

Ich lade anschließend alle vorhandenen Materialien unsortiert hoch.
Bitte beginne erst bei: „Das war alles – starte den Reihen-Check.“
```

Ein vollständiger Reihen-Check sollte u. a. liefern:

- Zielprofil
- Materiallandkarte
- Überversorgung und Redundanzen
- Progressionsprobleme
- echte Materiallücken
- Stop-Liste
- drei mögliche Leitfäden
- Empfehlung

Für den V12-Export besonders wichtig:

- roter Faden
- kleinere Pfadschritte
- konkrete Funktion jedes Schrittes
- passende Materialien und benötigte Ausschnitte
- Materialstatus
- Lücken + Rechercheaufträge

## Beispielreihen

Im Ordner `examples/` liegen drei optionale Beispielimporte:

```text
examples/
├── Deutsch10_Identitaet_VarianteB.json
├── Spanisch_EF_PrimerosContactos_VarianteB.json
└── Musik10_Blues_VarianteB.json
```

Sie zeigen, wie derselbe V12-Aufbau in unterschiedlichen Fächern funktioniert.  
Die dazu genannten Unterrichtsmaterialien selbst sind nicht Teil dieses Repositorys.

## Schnellstart ohne GitHub

1. Repository/Ordner herunterladen.
2. `index.html` im Browser öffnen.
3. Die Kernfunktionen funktionieren ohne Server.
4. Für wichtige Planungen regelmäßig **Datei exportieren**.

Der Service Worker für die installierbare Offline-PWA läuft nur über `https://` (z. B. GitHub Pages) oder `localhost`. Beim direkten Öffnen von `index.html` über `file://` wird er bewusst nicht aktiviert.

## Auf GitHub hochladen

1. Bei GitHub ein neues Repository erstellen, z. B. `unterrichts-cockpit-nrw`.
2. Den **Inhalt dieses Ordners** in das Repository hochladen.
3. In den Branch `main` committen.
4. **Settings → Pages** öffnen.
5. Unter *Build and deployment* **Deploy from a branch** auswählen.
6. Branch `main`, Ordner `/ (root)`.
7. Speichern.

Die Pfade sind relativ, sodass die PWA auch als GitHub Project Page funktioniert:

```text
https://BENUTZERNAME.github.io/unterrichts-cockpit-nrw/
```

## Auf dem Smartphone installieren

### Android / Chrome

1. GitHub-Pages-Adresse öffnen.
2. Browsermenü `⋮`.
3. **App installieren** oder **Zum Startbildschirm hinzufügen**.
4. Das Cockpit erscheint mit eigenem Icon.

### iPhone / iPad / Safari

1. GitHub-Pages-Adresse in Safari öffnen.
2. **Teilen**.
3. **Zum Home-Bildschirm**.
4. Namen bestätigen.

## Speicherung und Datenschutz

- Die App überträgt von sich aus keine Planungsdaten an einen Server.
- Planungen liegen lokal im Browser dieses Geräts/Browserprofils.
- Ein anderes Gerät bzw. ein anderer Browser besitzt daher nicht automatisch dieselben Planungen.
- JSON-Export ist die portable Sicherung und kann zwischen Geräten übertragen werden.
- Browserdaten können gelöscht werden; wichtige Reihen deshalb regelmäßig exportieren.
- Für schulischen Einsatz sollten keine personenbezogenen Schülerdaten in Planungen eingetragen werden.

## Updates

Die PWA lädt bei einer normalen Navigation online bevorzugt die aktuelle App und fällt offline auf die gespeicherte Version zurück.

Bei einer neuen App-Version sollte in `sw.js` der Wert `CACHE_NAME` geändert werden. Dadurch werden alte Caches beim nächsten Start bereinigt.

## Projektstruktur

```text
unterrichts-cockpit-nrw/
├── index.html
├── manifest.webmanifest
├── sw.js
├── README.md
├── VERSION.txt
├── .nojekyll
├── icons/
│   ├── icon-192.png
│   ├── icon-512.png
│   ├── icon-512-maskable.png
│   ├── apple-touch-icon.png
│   ├── favicon.svg
│   ├── favicon-32.png
│   └── favicon.ico
└── examples/
    ├── README.md
    ├── Deutsch10_Identitaet_VarianteB.json
    ├── Spanisch_EF_PrimerosContactos_VarianteB.json
    └── Musik10_Blues_VarianteB.json
```

## Technischer Stand

- Single-Page-App in HTML/CSS/Vanilla JavaScript
- keine externen JavaScript- oder CSS-Abhängigkeiten
- responsive für Smartphone, Tablet und Desktop
- PWA-Dateien mit relativen Pfaden
- lokale Speicherung + JSON-Import/-Export
- Rückwärtsimport älterer Cockpit-Planungen bleibt vorgesehen

## Status dieser Fassung

V12 ist die aktuelle **Pilotfassung mit Unterrichtspfad und Materialspur**.  
Sie ist für den Praxistest vorgesehen. Vor einer breiteren Veröffentlichung an Kolleg*innen sollte sie zunächst in realen Unterrichtsreihen getestet und anschließend ggf. als stabile V12.x-Fassung eingefroren werden.

## Lizenz

Für diese Projektfassung ist noch keine Open-Source-Lizenz festgelegt. Ein öffentlich sichtbares Repository erteilt daher nicht automatisch eine ausdrückliche Open-Source-Nutzungslizenz. Falls das Tool später gezielt weitergegeben oder gemeinsam weiterentwickelt werden soll, kann eine passende Lizenz ergänzt werden.
