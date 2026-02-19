# Import & Export

## Deutsch

AktienTracker bietet umfangreiche Moeglichkeiten, Daten zu importieren und exportieren. Ob Sie Broker-Abrechnungen einlesen, Ihr Portfolio als CSV speichern oder ein vollstaendiges Backup erstellen moechten — alles ist wenige Klicks entfernt.

---

### PDF-Import — Broker-Abrechnungen einlesen

Der PDF-Import ist die schnellste Methode, Ihre bestehenden Transaktionen in AktienTracker zu uebernehmen. Sie koennen Abrechnungs-PDFs von **8 unterstuetzten Brokern** per Drag-and-Drop importieren:

| Broker | Unterstuetzte Dokumente |
|--------|------------------------|
| **Trade Republic** | Kauf-/Verkaufsabrechnungen |
| **Scalable Capital** | Kauf-/Verkaufsabrechnungen |
| **Comdirect** | Wertpapierabrechnungen |
| **DKB** | Wertpapierabrechnungen |
| **ING** | Kauf-/Verkaufsabrechnungen |
| **Consorsbank** | Wertpapierabrechnungen |
| **Flatex** | Kauf-/Verkaufsabrechnungen |
| **Smartbroker** | Wertpapierabrechnungen |

**So funktioniert es:** Ziehen Sie eine oder mehrere PDF-Dateien in das Import-Fenster. AktienTracker erkennt automatisch den Broker und extrahiert alle relevanten Daten.

---

### Verarbeitungspipeline — 8 Schritte

Jede importierte PDF durchlaeuft eine automatische 8-Schritte-Pipeline:

| Schritt | Was passiert? | Details |
|---------|--------------|---------|
| 1. **Datei laden** | Die PDF-Datei wird geoeffnet und validiert | Prueft Dateiformat und Lesbarkeit |
| 2. **Text extrahieren** | Der Text wird aus dem PDF extrahiert | Unterstuetzt verschiedene PDF-Formate |
| 3. **Broker erkennen** | Der Broker wird automatisch identifiziert | Anhand typischer Schluesselwoerter und Layouts |
| 4. **Transaktionen parsen** | Kauf-/Verkaufsdaten werden ausgelesen | Datum, Wertpapier, Menge, Preis, Gebuehren |
| 5. **Symbole aufloesen** | Wertpapiernamen werden zu Boersensymbolen zugeordnet | ISIN/WKN → Ticker-Symbol (z.B. DE0007164600 → SAP) |
| 6. **Duplikate pruefen** | Bereits importierte Transaktionen werden erkannt | Vergleich ueber Datum, Symbol, Menge und Preis |
| 7. **Importieren** | Neue Transaktionen werden gespeichert | In Firestore unter Ihrem Benutzerkonto |
| 8. **Abschluss** | Zusammenfassung des Imports | Anzahl importierter und uebersprungener Transaktionen |

Jeder Schritt wird mit einem Fortschrittsbalken visualisiert, sodass Sie den Importvorgang jederzeit nachverfolgen koennen.

---

### Duplikaterkennung

AktienTracker erkennt automatisch, ob eine Transaktion bereits importiert wurde. Die Pruefung basiert auf einer Kombination aus:
- **Datum** der Transaktion
- **Symbol** des Wertpapiers
- **Menge** der gehandelten Anteile
- **Preis** pro Anteil

Bereits vorhandene Transaktionen werden uebersprungen und in der Zusammenfassung als "Duplikat" markiert. So koennen Sie dieselbe PDF-Datei gefahrlos mehrfach importieren, ohne doppelte Eintraege zu erzeugen.

---

### Bulk-Import — Mehrere PDFs gleichzeitig

Sie muessen nicht jede PDF einzeln importieren. Waehlen Sie einfach mehrere Dateien gleichzeitig aus oder ziehen Sie einen ganzen Ordner in das Import-Fenster. Jede Datei durchlaeuft die komplette Pipeline unabhaengig voneinander. Die Fortschrittsanzeige zeigt den Status aller Dateien.

**Beispiel:** Sie haben 25 Abrechnungs-PDFs von Trade Republic aus dem letzten Jahr. Markieren Sie alle 25 Dateien und ziehen Sie sie in AktienTracker. In wenigen Sekunden sind alle Transaktionen importiert.

---

### CSV-Import

Neben PDFs koennen Sie auch Transaktionsdaten im **CSV-Format** (Komma-separierte Werte) importieren. CSV-Dateien koennen Sie z.B. aus Excel oder Numbers exportieren.

Das erwartete Format:
- Spalten: Datum, Symbol, Typ (Kauf/Verkauf), Menge, Preis, Gebuehren
- Datumsformat: TT.MM.JJJJ oder JJJJ-MM-TT
- Dezimaltrennzeichen: Komma oder Punkt

---

### Trade Republic Import (pytr) — Admin

Der Trade Republic Import nutzt das Open-Source-Tool **pytr**, um Transaktionen direkt aus Ihrem Trade Republic Konto zu exportieren und in AktienTracker zu importieren. Alternativ koennen Sie eine bereits exportierte CSV-Datei manuell laden.

**Wizard-Ablauf:**
1. **pytr installieren** — Automatische Pruefung und Installation via pip
2. **Login** — Telefonnummer + PIN eingeben
3. **2FA** — Bestaetigungscode aus der Trade Republic App
4. **Aktion waehlen** — Transaktionen exportieren, Dokumente herunterladen oder Portfolio abfragen
5. **Vorschau & Import** — Transaktionen pruefen und importieren

**Vorschau-Tabelle:**
- Farbkodierte Zeilen: Gruen = Bereit, Gelb = Kein Symbol, Grau = Duplikat
- **Klickbare Filter-Badges** auf den Summary-Cards (Importierbar, Duplikate, Uebersprungen, Kein Symbol) — Klick filtert die Tabelle
- **Editierbare Zellen**: Symbol, Name, Stueck, Preis und Gebuehren koennen vor dem Import korrigiert werden
- Symbol-Korrektur aendert den Status automatisch (Kein Symbol → Bereit) und speichert das ISIN-Mapping fuer zukuenftige Importe
- **Symbol-Validierung**: Nur alphanumerische Zeichen, Punkte und Bindestriche erlaubt (max. 10 Zeichen) — ungueltige Eingaben werden abgelehnt
- **0-Shares-Schutz**: Kauf/Verkauf mit 0 Anteilen werden beim Import automatisch uebersprungen
- **Negativ-Schutz**: Negative Werte in editierbaren Zellen (Stueck, Preis, Gebuehren) werden auf 0 korrigiert
- **Zurueck-Button** zur Aktionsauswahl ohne erneuten Login

**CSV-Format (pytr):**
- Semikolon-getrennt, 8 Spalten: Datum;Typ;Betrag;Name;ISIN;Anteile;Steuern;Gebuehren
- Unterstuetzte Typen: BUY, SELL, Dividend, Saveback, RoundUp
- Uebersprungen: Interest, CashIn, CashOut, Deposit, Removal

---

### CSV-Export

Exportieren Sie Ihre Portfolio-Daten als CSV-Datei fuer die Weiterverarbeitung in **Excel**, **Numbers** oder anderen Tabellenkalkulationsprogrammen.

Der Export enthaelt:
- Alle Assets mit Symbol, Name, Sektor, Anteile, Durchschnittspreis
- Aktueller Kurs, Marktwert, Gewinn/Verlust
- Tagesaenderung, Dividendenrendite

---

### Text-Export

Der Text-Export erstellt einen lesbaren Portfolio-Bericht im Klartext. Dieser eignet sich zum Drucken, per E-Mail versenden oder zur Dokumentation.

---

### JSON-Backup

Das JSON-Backup sichert **alle** Ihre Daten in einem einzigen JSON-Dokument:
- Assets und Transaktionen
- Watchlist-Eintraege
- Einstellungen und Praeferenzen
- Notizen und benutzerdefinierte Daten

Das Backup kann spaeter wieder in AktienTracker importiert werden — ideal fuer die Datensicherung oder den Umzug auf einen neuen Mac.

---

### Verwandte Seiten

- [[Transaktionen]] — Transaktionen manuell verwalten, bearbeiten und loeschen

---

## English

AktienTracker offers extensive options for importing and exporting data. Whether you want to import broker statements, save your portfolio as CSV, or create a complete backup — everything is just a few clicks away.

---

### PDF Import — Import Broker Statements

The PDF import is the fastest way to bring your existing transactions into AktienTracker. You can import settlement PDFs from **8 supported brokers** via drag-and-drop:

| Broker | Supported Documents |
|--------|-------------------|
| **Trade Republic** | Buy/sell statements |
| **Scalable Capital** | Buy/sell statements |
| **Comdirect** | Securities statements |
| **DKB** | Securities statements |
| **ING** | Buy/sell statements |
| **Consorsbank** | Securities statements |
| **Flatex** | Buy/sell statements |
| **Smartbroker** | Securities statements |

**How it works:** Drag one or more PDF files into the import window. AktienTracker automatically recognizes the broker and extracts all relevant data.

---

### Processing Pipeline — 8 Steps

Each imported PDF goes through an automatic 8-step pipeline:

| Step | What happens? | Details |
|------|--------------|---------|
| 1. **Load file** | The PDF file is opened and validated | Checks file format and readability |
| 2. **Extract text** | Text is extracted from the PDF | Supports various PDF formats |
| 3. **Detect broker** | The broker is automatically identified | Based on typical keywords and layouts |
| 4. **Parse transactions** | Buy/sell data is extracted | Date, security, quantity, price, fees |
| 5. **Resolve symbols** | Security names are mapped to exchange symbols | ISIN/WKN to ticker symbol (e.g. DE0007164600 to SAP) |
| 6. **Check duplicates** | Already imported transactions are detected | Comparison via date, symbol, quantity, and price |
| 7. **Import** | New transactions are saved | In Firestore under your user account |
| 8. **Completion** | Import summary | Number of imported and skipped transactions |

Each step is visualized with a progress bar so you can track the import process at all times.

---

### Duplicate Detection

AktienTracker automatically detects whether a transaction has already been imported. The check is based on a combination of:
- **Date** of the transaction
- **Symbol** of the security
- **Quantity** of traded shares
- **Price** per share

Already existing transactions are skipped and marked as "duplicate" in the summary. This means you can safely import the same PDF file multiple times without creating duplicate entries.

---

### Bulk Import — Multiple PDFs at Once

You do not need to import each PDF individually. Simply select multiple files at once or drag an entire folder into the import window. Each file goes through the complete pipeline independently. The progress indicator shows the status of all files.

**Example:** You have 25 settlement PDFs from Trade Republic from the past year. Select all 25 files and drag them into AktienTracker. In just a few seconds, all transactions are imported.

---

### CSV Import

In addition to PDFs, you can also import transaction data in **CSV format** (comma-separated values). CSV files can be exported from Excel or Numbers, for example.

Expected format:
- Columns: Date, Symbol, Type (Buy/Sell), Quantity, Price, Fees
- Date format: DD.MM.YYYY or YYYY-MM-DD
- Decimal separator: comma or period

---

### Trade Republic Import (pytr) — Admin

The Trade Republic Import uses the open-source tool **pytr** to export transactions directly from your Trade Republic account and import them into AktienTracker. Alternatively, you can manually load a previously exported CSV file.

**Wizard flow:**
1. **Install pytr** — Automatic check and installation via pip
2. **Login** — Enter phone number + PIN
3. **2FA** — Enter confirmation code from the Trade Republic app
4. **Choose action** — Export transactions, download documents, or query portfolio
5. **Preview & Import** — Review and import transactions

**Preview table:**
- Color-coded rows: Green = Ready, Yellow = No Symbol, Gray = Duplicate
- **Clickable filter badges** on summary cards (Importable, Duplicates, Skipped, No Symbol) — click to filter the table
- **Editable cells**: Symbol, Name, Shares, Price, and Fees can be corrected before import
- Symbol correction automatically changes status (No Symbol → Ready) and saves the ISIN mapping for future imports
- **Symbol validation**: Only alphanumeric characters, dots, and hyphens allowed (max 10 characters) — invalid input is rejected
- **Zero-shares protection**: Buy/sell transactions with 0 shares are automatically skipped during import
- **Negative value protection**: Negative values in editable cells (shares, price, fees) are corrected to 0
- **Back button** to return to action selection without re-login

**CSV format (pytr):**
- Semicolon-separated, 8 columns: Date;Type;Amount;Name;ISIN;Shares;Taxes;Fees
- Supported types: BUY, SELL, Dividend, Saveback, RoundUp
- Skipped: Interest, CashIn, CashOut, Deposit, Removal

---

### CSV Export

Export your portfolio data as a CSV file for further processing in **Excel**, **Numbers**, or other spreadsheet programs.

The export includes:
- All assets with symbol, name, sector, shares, average price
- Current price, market value, profit/loss
- Daily change, dividend yield

---

### Text Export

The text export creates a readable portfolio report in plain text. This is suitable for printing, emailing, or documentation.

---

### JSON Backup

The JSON backup saves **all** your data in a single JSON document:
- Assets and transactions
- Watchlist entries
- Settings and preferences
- Notes and custom data

The backup can later be re-imported into AktienTracker — ideal for data backup or migrating to a new Mac.

---

### Related Pages

- [[Transaktionen|Transactions]] — Manually manage, edit, and delete transactions
