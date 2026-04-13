# Feature: Initial MVP — Mini CRM

## Goal
Ein einfaches CRM zum Verwalten von Kontakten mit Tags, Notizen und Interaktions-Tracking. Zeigt automatisch Erinnerungen an, wenn ein Kontakt >30 Tage nicht kontaktiert wurde.

## App Type & Location
- Standalone App (Vanilla JS, alles in index.html)
- Folder: /Users/chris.pohl/Documents/GitHub/mini-crm

## Graph Ports
- Input: `data` — Kontaktdaten von externen Apps empfangen
- Output: `state` — Aktueller App-Zustand (Kontaktliste)

## Data Files
- `data/state.json` — Alle Kontakte mit Tags, Notizen, Interaktionen

## Data Schema
```json
{
  "contacts": [
    {
      "id": "uuid",
      "name": "Name",
      "email": "",
      "phone": "",
      "tags": ["freund", "arbeit"],
      "notes": "Freitext Notizen",
      "lastInteraction": "2026-04-01",
      "createdAt": "2026-03-15"
    }
  ]
}
```

## User Stories
1. Als User kann ich neue Kontakte anlegen (Name, Email, Telefon)
2. Als User kann ich Tags zu Kontakten zuweisen und filtern
3. Als User kann ich Notizen zu Kontakten schreiben
4. Als User kann ich die letzte Interaktion erfassen (Datum setzen)
5. Als User sehe ich eine Warnung bei Kontakten >30 Tage ohne Interaktion
6. Als User kann ich Kontakte suchen (Name, Tag)
7. Als User kann ich Kontakte bearbeiten und loeschen

## Acceptance Criteria
- [ ] Kontaktliste wird angezeigt mit Name, Tags, letzter Interaktion
- [ ] Neuer Kontakt kann ueber Formular erstellt werden
- [ ] Kontakt kann bearbeitet werden (inline oder Modal)
- [ ] Kontakt kann geloescht werden (mit Bestaetigung)
- [ ] Tags koennen zugewiesen und entfernt werden
- [ ] Notizen koennen pro Kontakt erfasst werden
- [ ] "Letzte Interaktion" Datum kann gesetzt werden (Button "Heute kontaktiert")
- [ ] Kontakte >30 Tage ohne Interaktion werden visuell hervorgehoben
- [ ] Erinnerungs-Badge/Counter zeigt Anzahl ueberfaelliger Kontakte
- [ ] Suchfeld filtert nach Name und Tags
- [ ] Tag-Filter: Klick auf Tag filtert die Liste
- [ ] Daten werden persistent in state.json gespeichert
- [ ] Responsive Design (mobile + desktop)
- [ ] CSS-Variablen statt hardcodierte Farben
- [ ] PulseOS SDK Integration (onInput, emit, onDataChanged)

## Edge Cases
- Leere Kontaktliste: Placeholder-Text anzeigen
- Doppelte Namen: Erlaubt (ID-basiert)
- Leere Tags: Nicht erlaubt (wird ignoriert)
- Sehr lange Notizen: Scrollbar im Notizfeld
- Kein Datum gesetzt: "Nie kontaktiert" anzeigen

## Out of Scope
- Import/Export von Kontakten
- Kontakt-Gruppen (ueber Tags abgedeckt)
- Kalender-Integration
- Multi-User / Sharing
