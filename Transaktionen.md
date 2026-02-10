# Transaktionen / Transactions

## 🇩🇪 Deutsch

### Übersicht

Das Transaktionsmanagement in AktienTracker ermöglicht die vollständige Verwaltung aller Käufe, Verkäufe, Dividenden und Boni. Jede Transaktion wird mit detaillierten Informationen erfasst und kann jederzeit bearbeitet oder gelöscht werden.

### Transaktionstypen

| Typ | Beschreibung | Farbe | Icon |
|-----|--------------|-------|------|
| **Kauf** | Kauf von Wertpapieren | Grün | Pfeil nach unten |
| **Verkauf** | Verkauf von Wertpapieren | Rot | Pfeil nach oben |
| **Dividende** | Erhaltene Dividendenzahlung | Blau | Banknote |
| **Bonus** | Bonusaktien oder Sonderzahlungen | Lila | Geschenk |

### Transaktionsfelder

Jede Transaktion enthält folgende Informationen:

| Feld | Beschreibung | Berechnung | Einheit |
|------|--------------|------------|---------|
| **Symbol** | Börsenticker des Wertpapiers | - | Text |
| **Name** | Unternehmens-/Wertpapiername | - | Text |
| **Menge** | Anzahl der Anteile | - | Dezimalzahl |
| **Preis pro Stück** | Kauf-/Verkaufspreis pro Anteil | - | EUR |
| **Gebühren** | Transaktionsgebühren (Broker, Börse) | - | EUR |
| **Gesamt** | Gesamtwert der Transaktion | Kauf: (Menge × Preis) + Gebühren<br>Verkauf: (Menge × Preis) - Gebühren | EUR (farbig: grün bei Kauf, rot bei Verkauf) |
| **Datum** | Transaktionsdatum | - | dd.MM.yyyy |
| **Uhrzeit** | Transaktionszeitpunkt | - | HH:mm |
| **Notizen** | Optionales Notizfeld | - | Text |

### Filter- und Suchfunktionen

| Funktion | Beschreibung | Optionen |
|----------|--------------|----------|
| **Typ-Filter** | Filterung nach Transaktionstyp | Kauf, Verkauf, Dividende, Bonus, Alle Typen |
| **Suche** | Volltextsuche | Durchsucht Symbol, Name und Notizen |
| **Anzahl-Badge** | Anzeige der Gesamtanzahl | Zeigt alle Transaktionen (ohne Watchlist-Einträge) |

### Transaktion bearbeiten

Beim Bearbeiten einer Transaktion können folgende Felder geändert werden:

| Feld | Beschreibung | Eingabetyp |
|------|--------------|------------|
| **Transaktionstyp** | Auswahl des Transaktionstyps | Dropdown-Auswahl |
| **Menge** | Anzahl der Anteile | Bearbeitbares Zahlenfeld |
| **Preis pro Stück** | Preis pro Anteil | Bearbeitbares Zahlenfeld (EUR) |
| **Gebühren** | Transaktionsgebühren | Bearbeitbares Zahlenfeld (EUR) |
| **Datum** | Transaktionsdatum | Datumsauswahl |
| **Notizen** | Freitext-Notizen | Bearbeitbares Textfeld |
| **Gesamtwert** | Automatisch berechneter Gesamtwert | (Menge × Preis) + Gebühren (EUR, schreibgeschützt) |

### Funktionen

- **Hinzufügen**: Neue Transaktion über Symbol-Suche oder manuelle Eingabe
- **Bearbeiten**: Alle Felder einer bestehenden Transaktion ändern
- **Löschen**: Transaktion dauerhaft entfernen
- **Export**: Transaktionsdaten exportieren
- **Sortierung**: Nach Datum (neueste zuerst/älteste zuerst)

---

## 🇬🇧 English

### Overview

Transaction management in AktienTracker enables complete management of all purchases, sales, dividends, and bonuses. Each transaction is recorded with detailed information and can be edited or deleted at any time.

### Transaction Types

| Type | Description | Color | Icon |
|------|-------------|-------|------|
| **Buy** | Purchase of shares | Green | Arrow down |
| **Sell** | Sale of shares | Red | Arrow up |
| **Dividend** | Dividend payment received | Blue | Banknote |
| **Bonus** | Bonus shares or special payments | Purple | Gift |

### Transaction Fields

Each transaction contains the following information:

| Field | Description | Calculation | Unit |
|-------|-------------|-------------|------|
| **Symbol** | Stock ticker | - | Text |
| **Name** | Company/asset name | - | Text |
| **Amount** | Number of shares | - | Decimal |
| **Price per Share** | Purchase/sell price per share | - | EUR |
| **Fees** | Transaction fees (broker, exchange) | - | EUR |
| **Total** | Total transaction value | Buy: (Amount × Price) + Fees<br>Sell: (Amount × Price) - Fees | EUR (colored: green for buy, red for sell) |
| **Date** | Transaction date | - | dd.MM.yyyy |
| **Time** | Transaction time | - | HH:mm |
| **Notes** | Optional notes field | - | Text |

### Filter and Search Functions

| Function | Description | Options |
|----------|-------------|---------|
| **Type Filter** | Filter by transaction type | Buy, Sell, Dividend, Bonus, All Types |
| **Search** | Full-text search | Searches symbol, name, and notes |
| **Count Badge** | Display of total count | Shows all transactions (excluding watchlist entries) |

### Edit Transaction

When editing a transaction, the following fields can be changed:

| Field | Description | Input Type |
|-------|-------------|------------|
| **Transaction Type** | Selection of transaction type | Dropdown picker |
| **Amount** | Number of shares | Editable number field |
| **Price per Share** | Price per share | Editable number field (EUR) |
| **Fees** | Transaction fees | Editable number field (EUR) |
| **Date** | Transaction date | Date picker |
| **Notes** | Free-text notes | Editable text field |
| **Total Value** | Automatically calculated total | (Amount × Price) + Fees (EUR, read-only) |

### Features

- **Add**: New transaction via symbol search or manual entry
- **Edit**: Change all fields of an existing transaction
- **Delete**: Permanently remove transaction
- **Export**: Export transaction data
- **Sorting**: By date (newest first/oldest first)
