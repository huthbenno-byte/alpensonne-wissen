# Raten

- `matrix-2027.yaml`: alle Preise 2027, erzeugt aus "Alpensonne Ratenmatrix 2027" (Excel) mit `tools/raten-cockpit/build.py`. Nicht von Hand ändern.
- `mapping.yaml`: je Rate ibelsa-Code → DIRS21 → Name/ID je Kanal. Bekannt: HHS, HNS und das OTA-Paket Frühstück & Wellness auf Booking.com.

## Ratenfamilien 2027
| Rate | Gilt für | Logik |
|---|---|---|
| BAR Hotel HS (HHS) | 01–06 | Wochentag und Fr/Sa getrennt |
| BAR Hotel NS (HNS) | 01–06 | alle Tage gleich |
| NonRef | alle | BAR − 5 %, nicht stornierbar, ab 60 Tage vor Anreise |
| Apartments ganzjährig | 07–09 | nur Aufenthaltsdauer: 2 N. = Basis +30 €, 3–6 N. = Basis, ab 7 N. = Basis −15 € |
| OTA-Raten | alle | Direktrate × 1,11 (Website bleibt günstigster Kanal) |
| Paket Frühstück & Wellness | 07–09 | direkt +40 € auf Standardrate, OTA = Direktpaket × 1,12, nur NS |
| ASI, Feuer & Eis | 01–03 | feste Sonderraten (Zielgruppe offen) |
| Getaway Group, Winterzauber | Hotel | Paketpreise pro Person, NS/HS getrennt |

## Widersprüche (status: konflikt)
- Saisongrenzen: AGB/Hotel-Blatt HS bis 31.10., NS ab 04.01.; Blatt "Saison & Setup" HS bis 30.10., NS ab 03.01. Cockpit rechnet nach AGB.
- Fr/Sa-Aufschlag: Steuerung +16 € (Junior Apartment) / +10 € (Apartment 06), Preistabelle +15 € (254 € / 295 €).
- Belegung: Matrix hat Preise für mehr Personen als `kategorien.yaml` erlaubt (04: 4, 05: bis 5, 06: bis 6, 07: bis 4).

## Aktionsrabatte (Stand 02.11.2026, gepflegt im Raten-Cockpit)
| Kanal | Rate | Rabatt | Hinweis |
|---|---|---|---|
| Website (DIRS21 IBE) | Apartment Standard inkl. NonRef | 14,9 % | Direktbuchung, immer günstigster Preis (bestätigt 03.11.2026) |
| Website (DIRS21 IBE) | Paket Frühstück & Wellness | 19 % | Direktbuchung Paket |
| Booking.com, Expedia, Check24 | OTA Standard (MLS 2 N.) + NonRef | 20 % | Late Escape, Aufenthalt 01.10.2026–07.01.2027; Expedia/Check24 ab 03.11.2026 |
| Booking / OTAs | OTA-Paket Frühstück & Wellness | 25 % | Late Escape Deal, Aufenthalt 01.10.2026–07.01.2027 |

Rabatte sind untereinander nicht kombinierbar, nur mit Genius (10–15 %, nur Apartments, nicht Hotelzimmer). Regel: Das Paket muss nach Rabatt immer teurer sein als die Standardrate (Preischeck in der Matrix, z. B. 07 / 2 Pers. / 3–6 N.: direkt 224 € vs. 243 €, OTA 231 € vs. 252 €). Achtung: Der Matrix-Preischeck rechnet direkt noch mit 14 %; mit 14,9 % sind es 221,26 € statt 224 €.

## Bekannt (Stand 11.11.2026, Quelle: Benno)
- Apartment-Pakete in ibelsa: „Apartment-Paket Frühstück und Wellness 2 Nächte / ab 3 Nächte / ab 7 Nächte“
- Apartment-OTA-Pakete in ibelsa: „Apartment-OTA-Paket Frühstück und Wellness 2 Nächte / ab 3 Nächte / ab 7 Nächte“
- Apartment OTA NonRef: keine ibelsa-Rate, direkt in den OTAs als OTA-Rate −5 % angelegt
- Preise 2027 in ibelsa bis März 2028 verlängert (gleiche Preise); Verlängerung 2028 im Jan./Feb. 2028
- Schreibweise der Paketnamen diktiert – nach Deploy im Preis-Check gegen ibelsa prüfen
- `apartments-2027.yaml`: Apartmentpreise 2027 direkt und OTA (07, 08, 09) aus der Ratenmatrix
- `mapping.yaml`: je Ratenplan ibelsa-Name/ID → Kanäle, Saison-/Staffellogik, NonRef-Vorlauf (aus Preis-Check-Leitfaden 09.10.2026)

Referenzpreise 2027 (aus Preis-Check-Tests, zur Kontrolle der Matrix):
| Anfrage | Erwartung |
|---|---|
| Hotel 03, 2 Erw., 10.–13.05.2027 (HS) | Website 213 € · NonRef 202 · OTA 236 · OTA NonRef 225 |
| Hotel 03, 2 Erw., 08.–10.02.2027 (NS) | BAR 189 · NonRef 180 · OTA 210 · OTA NonRef 199 |
| Hotel 04, 2 Erw. + Kind 5 J., 10.–13.05.2027 | 238 € (218 + 20) |
| Apartment 07, 2 Erw., 2 / 7 Nächte, Mai 2027 | BAR 290 / 245 · NonRef 276 / 233 · OTA 322 / 274 |
| Apartment 09, 2 Erw., 16.–19.02.2027 | Standard 320 € (Website mit Promo −14 %: 275,20 €) |

DIRS21-NonRef Hotel Nebensaison (Zimmerpreis): EZB 103 · DZM 170 · DZ 180 · DZB 185 · JAP 209 · APP 247. Hauptsaison DZB 207 (So–Do) / 221 (Fr/Sa).
