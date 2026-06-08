# Einführung in die Automatisierung

- Warum brauchen wir Automatisierung?
- Was ist Automatisierung?
- Kernkonzepte der Automatisierung
- Was ist ein Workflow?
- Beste Praktiken der Automatisierung


# Warum brauchen wir Automatisierung?

zum Datengestützte Entscheidungen

# Datengestützte Entscheidungen

## Gefühl (Intuition)

- Unterliegt der Interpretation *(Subjektivität)*
- Schwierig, den Return on Investment (ROI) einzuschätzen und zu rechtfertigen
- Verschwendete Ressourcen *(Budget + Zeit)*

## Datengestützt

- Logikgesteuert und objektiv
- Verbesserte Berichterstattung + Sichtbarkeit des ROI
- Benötigt weniger Ressourcen *(Personal, Budget, Zeit)*

# Was ist Automatisierung?
## Automatisierung: Der Schlüssel zu datengestützten Entscheidungen

## Manuelle Aufgaben

- Verschwendete Zeit
- Menschliche Fehler (wiederholte Aufgaben mit geringem Wert)
- Hoher Bedarf an Personalressourcen
- Geringe Mitarbeiterzufriedenheit und Fluktuation

## Automatisierung

- Vorhersehbarkeit
- Bessere Datenverfügbarkeit
- Höhere Effizienz der Mitarbeiter
- Fokus auf Aufgaben mit höherem Wert
- Deutlich höherer ROI

# Kernkonzepte der Automatisierung
## Automatisierung: Definition

> „Eine vorhersehbare Reihe von vorbestimmten Aktionen, die Daten von einem Punkt zu einem anderen übertragen.“

## Beispiel: Automatisierungs-Workflow

![Beispiel eines Automatisierungs-Workflows](assets/images/beispiel-automatisierung.png)


# Trigger

Ein Trigger ist das, was eine Automatisierung startet.

## Arten von Triggern

- **Manuell**
- **Geplant**
  - Jede Minute
  - Jeden Tag um 8 Uhr
  - Einmal im Monat um 16 Uhr
- **Anwendungen**
  - Webhook
  - Property Update
  - Formularübermittlung

## Beispiele

- **Form submission** → Kein Eingabepfeil
- **n8n Form Trigger** → Standard-Trigger-Icon
# Filtering

Filtering wird verwendet, um bestimmte Arten von Daten basierend auf bestimmten Bedingungen zu erlauben oder zu blockieren, damit sie einem bestimmten Pfad folgen oder nicht folgen.

## Beispiel

Die Frage **„Welche Art von Unternehmen?“** kann zu verschiedenen Pfaden führen:

- Kein Unternehmen
- Geringer Wert
- Hoher Wert
- Idealer Kunde

## n8n Node

- **Filter**

# Aktionen (Apps)

Aktionen ermöglichen die Interaktion mit Anwendungen.

## Beispiele für Apps und mögliche Aktionen

### Google Sheets
- Zeilen aktualisieren
- Tabellenblatt erstellen
- Spreadsheet abrufen

### Dropbox
- Datei hochladen
- Datei abrufen
- Ordner erstellen

### Slack
- Nutzer abrufen
- Nachricht senden
- Nachricht abrufen

### Salesforce
- Kontakt abrufen
- Unternehmen abrufen
- Lead erstellen

# was ist ein Workflow
## Beispiel-Workflow

## Trigger
- Jeden Tag um 8 Uhr
- Wenn „dies“ passiert
- Wenn gestartet

## Verarbeitung / Bedingungen
- Sortieren
- Filtern
- Formatieren
- Transformieren
- Segmentieren
(basierend auf unterschiedlichen Kriterien)

### Bedingungen
- Wenn dies, dann …
- Nur wenn dies zutrifft
- Ändere x zu y

## Aktionen
- Google Sheet aktualisieren
- E-Mail senden
- Person benachrichtigen

# Mapping

**Mapping ist der erste Schritt für jede gute Automatisierung.**

Wenn du einen Prozess vor der Automatisierung korrekt abbildest, erhältst du Klarheit über:

- Verständnis der Aufgabe
- Tools, die verwendet werden
- Machbarkeit der Automatisierung
- Einschätzung des Arbeitsaufwands
- Möglicher Bedarf an menschlichem Eingreifen

# Mapping

Verwende ein Flussdiagramm, um jeden Teil eines Prozesses als Block darzustellen und Pfeile zu nutzen, um zu zeigen, wie die Teile interagieren.

## Beispiel-Workflow

- **Form submission** → Formularübermittlung
- **What kind of company?** → Welche Art von Unternehmen?

### Mögliche Pfade
- No company → Ignorieren
- Low-value → Zur E-Mail-Sequenz hinzufügen
- High-value → Zu Google Sheet hinzufügen
- Ideal Customer → An Account Manager weiterleiten ASAP



