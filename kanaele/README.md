# Kanäle · OTAs & Partner

**Zweck:** Eine Übersicht aller Vertriebskanäle; je Kanal eine eigene Datei (`booking.md`, `expedia.md`, `check24.md`, `holidaycheck.md`) mit Listing, Konditionen, Besonderheiten.

**Ist-Stand:**
| Kanal | Hotel | Apartments | Hinweis |
|---|---|---|---|
| Website (DIRS21-IBE) | ja | ja | Bestpreis |
| Booking.com | ja | ja | Genius meist 10 % |
| Expedia | ja (h4022061) | ja (h136020885, seit 09.10.2026) | Inhalte abgeglichen 25.12.2026 |
| Check24 | ja | ja | |
| Travel Circus | ja | nein | |
| Airbnb | nein | nur 07 und 08 | Inserate dort max. 2 Gäste |
| Google Hotels | ja | offen | |
| HolidayCheck | ja | eigenes Objekt angelegt | Name Hotel: "Hotel Alpensonne Tegernsee"; siehe `holidaycheck.md` |
| Getaway Group, DERTOUR, ASI | Partner/Arrangements | | manuelle Pflege |

- OTA-Preise = OTA-Rate in ibelsa (Soll-Preis vor Genius-/Mitgliederrabatt, 10–15 %, meist 10 %)
- Kurtaxe wird auf OTAs nicht ausgewiesen

**Vorlage:** DIRS21 (Belegung und Altersgrenzen je Zimmer) ist die Vorlage. Alle Kanäle sollen gleich sein; Sollwerte in `stammdaten/kategorien.yaml` (`belegung_portal`, `groesse_portal_m2`).

## Regel für Kampagnen
Keine Kampagne geht live, ohne dass sie im Raten-Cockpit eingetragen ist: Kanal, Buchungszeitraum, Aufenthaltszeitraum, Rabatt, kombinierbar ja/nein, Bedingungen und **woran die Rezeption sie in ibelsa erkennt**.

**Ansprechpartner:** Benno

**Abhängigkeiten:**
- nutzt: DIRS21, `stammdaten/` (Texte, Ausstattung, Policies), `stammdaten/raten/mapping.yaml`
