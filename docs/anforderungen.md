# Anforderungen – Baustellen‑Unterstützungsapp (MVP)

## Ziel
Eine Web‑App, die Monteure, Montageleitung und Projektverantwortliche auf dem gleichen
Informationsstand hält, die Dokumentation vereinfacht und Änderungen transparent macht.

## Rollen & Rechte
- **Montageleitung (Admin)**: darf alles, inklusive Nutzerverwaltung, Projekte löschen,
  Rechte vergeben, Daten exportieren.
- **Monteur**: darf Eingaben machen und Änderungen am Projektinhalt vornehmen,
  Fotos hochladen, Kommentare und Fortschritt dokumentieren.
- **Verkäufer/Projektverantwortlicher**: darf Projekte anlegen, Inhalte hinzufügen,
  Änderungen durchführen und Zusatzaufträge erfassen.

## MVP‑Umfang
### 1) Projektanlage
- Einfache Erstellung eines Projekts per Formular.
- Upload einer **Navision‑Auftragsbestätigung (PDF)** als alternative Anlageform.
- Automatisches Auslesen (Extraktion) der wichtigsten Felder:
  - Name, Adresse, Telefonnummer
  - Verkäufer = Projektverantwortlicher
  - Pooltyp
  - verkaufte Leistungen/Positionen
  - Auftragsnummer

### 2) Projektdokumentation
- **Fotodokumentation** mit Zeitstempel und Zuordnung zu Arbeitsschritt/Thema.
- **Notizen/Kommentare** pro Projekt.
- **Änderungen & Zusatzaufträge** als eigene Einträge (Chronik/Timeline).
- **Pläne & Zusatzinformationen** als Dateiablage (z. B. PDFs, Skizzen, Herstellerinfos).

### 3) Kommunikation & Transparenz
- Alle beteiligten Rollen sehen stets die aktuellste Projektlage.
- Änderungen werden nachvollziehbar protokolliert.

## PDF‑Import (Navision)
### Ziel
Schnelles Einfügen einer Auftragsbestätigung, um Projekte ohne doppelte Dateneingabe
anlegen zu können.

### Grundidee
1. PDF hochladen
2. Text/OCR auslesen
3. Felder per Parser/Mapping erkennen
4. Vorschau der extrahierten Werte
5. Nutzer bestätigt oder korrigiert

### Offene Punkte für den Start
- Muster‑PDFs sammeln (2–3 typische Beispiele)
- Feldmapping definieren (Positionen, Kunde, Ansprechpartner)
- Fallback: manuelle Felder, falls Parser unsicher ist

## Optionaler Ausbau (später)
- Offline‑Modus (Android App)
- Fahrzeugservice & Schadensmeldungen
- Arbeitskleidung‑Bestellung
- Material-/Werkzeugverwaltung
