# Plan: Initial MVP — Mini CRM

## Steps

### Step 1: Data Layer
- State-Management: load/save von state.json via Fetch API
- CRUD-Funktionen fuer Kontakte (add, update, delete, getAll)
- UUID-Generierung (crypto.randomUUID)

### Step 2: UI — Kontaktliste
- Header mit App-Titel und Erinnerungs-Badge
- Suchfeld (Name + Tags)
- Tag-Filter-Leiste (alle verwendeten Tags)
- Kontakt-Karten: Name, Tags, letzte Interaktion, Warn-Indikator
- Empty State wenn keine Kontakte

### Step 3: UI — Kontakt erstellen/bearbeiten
- Modal/Overlay fuer neuen Kontakt
- Felder: Name, Email, Telefon, Tags, Notizen
- Gleiche UI zum Bearbeiten (vorausgefuellt)

### Step 4: Kontakt-Detail & Aktionen
- "Heute kontaktiert" Button (setzt lastInteraction auf heute)
- Kontakt loeschen mit Confirm-Dialog
- Inline-Tag-Management

### Step 5: Erinnerungssystem
- Berechnung: Tage seit letzter Interaktion
- Visuelles Highlighting (orange/rot) bei >30 Tagen
- Badge im Header mit Anzahl ueberfaelliger Kontakte
- Sortierung: Ueberfaellige zuerst

### Step 6: PulseOS Integration
- SDK einbinden
- onInput: Kontakte von aussen empfangen
- emit: State nach Aenderungen senden
- onDataChanged: Reload bei externen Aenderungen

### Step 7: Styling & Responsive
- CSS-Variablen durchgehend verwenden
- Mobile Layout (Stack)
- Desktop Layout (Grid wenn sinnvoll)

## Stack Check
- [x] Vanilla JS only
- [x] Alles in index.html
- [x] CSS-Variablen
- [x] PulseOS SDK
- [x] Kein npm/Framework
