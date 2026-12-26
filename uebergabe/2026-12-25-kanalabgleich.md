# Übergabe an Alpensonne Wissen · Stand 25.12.2026

Benno hat mit Claude im Browser die Vertriebskanäle vereinheitlicht und die Wissensbasis zusammengeführt. Diese Datei fasst zusammen, was sich geändert hat und wo es steht.

## Was gemacht wurde
- **Kanäle:** Expedia, Webseite, Check24 und Booking.com auf denselben Stand gebracht. Vorlage ist DIRS21.
- **Wissensbasis:** Die Ergebnisse aus 11 Arbeitszweigen (Oktober bis Dezember) sind im Hauptstand. Dazu gehören Zimmerliste, Ratenmatrix 2027, IT-Verträge, HolidayCheck und der Tours.
- **Ordner:** Alles liegt jetzt direkt im Hauptverzeichnis, nicht mehr im Unterordner `alpensonne-wissen/`.
- **Partner:** Es gibt ein Stammdatenblatt für neue Partner.

## Was jetzt gilt

| Kategorie | Portalgröße | Maximale Belegung |
|---|---|---|
| 01 Einzelzimmer Balkon | 13 m² | 1 Person |
| 02 Doppelzimmer Mini | 13 m² | 2 Personen |
| 03 Doppelzimmer | 17 m² | 2 Personen + 1 Baby |
| 04 Doppelzimmer Balkon | 20 m² | 2 Erwachsene + 1 Kind bis 15 Jahre |
| 05 Junior Apartment | 50 m² | 4 Personen, davon max. 3 Erwachsene, + 1 Baby |
| 06 Apartment | 60 m² | 4 Personen, davon max. 3 Erwachsene, + 1 Baby |
| 07 1-Zimmer Apartment | 65 m² | 2 Personen + 1 Baby |
| 08 1-Zimmer Maisonette | 75 m² | 4 Personen, auch 4 Erwachsene |
| 09 2-Zimmer Apartment | 90 m² | 4 Erwachsene + 2 Kinder (0–5 Jahre), 2 Bäder |

- Aufpreis ab der 3. Person pro Nacht: 0–2 Jahre 5 €, 3–5 Jahre 20 €, 6–15 Jahre 35 €, ab 16 Jahre 50 €.
- Baby- und Zustellbetten kosten nichts extra. Keine doppelten Kosten in Portalen.
- Quadratmeter in Portalen: bei Spannen immer der kleinste Wert.
- Hunde auf Anfrage, 20 € pro Nacht, auch in den Apartments 07–09.
- Alpenspa für Apartmentgäste auf Anfrage gegen Aufpreis oder im Paket. Keinen Preis nennen.
- Massagen auf Anfrage, keine einzelnen Arten nennen.
- Kein Tagungsraum, kein Fahrradverleih, kein Café, kein Solarium. Barrierearm, nicht barrierefrei.

## Überholt
- Junior Apartment „max. 3 Personen“ (27.10.)
- Maisonette 73 m²
- „Keine Hunde in den Apartments“ (Zimmerliste 01.11.)

## Wo es steht
| Thema | Datei |
|---|---|
| Belegung, Größen, Ausstattung | `stammdaten/kategorien.yaml`, `stammdaten/ausstattung.yaml` |
| Einzelne Zimmer | `stammdaten/zimmer.yaml` |
| Kinderpreise, Hunde, Storno, Parken | `stammdaten/policies.yaml` |
| Stand je Portal | `kanaele/booking.md`, `expedia.md`, `check24.md`, `holidaycheck.md` |
| Preise 2027 | `stammdaten/raten/` |
| Partnerblatt | `partner/stammdatenblatt.md` |

## Fragen an Benno
1. 2-Zimmer Apartment: Kinder bis 5 Jahre (DIRS21) oder bis 17 (Zimmerliste)? Laut Liste in 301/401 nur 5 Personen.
2. Hunde im Junior Apartment und Apartment (05/06): Zimmerliste sagt nein. Bleibt das so?
3. Doppelzimmer: Schläft das Baby im Elternbett? Babybetten gibt es nur in 04–06.

## Als Nächstes prüfen
- Booking.com: Antwort der Redaktion zur Hotelbeschreibung, Belegungen nachkontrollieren
- Expedia: Freigabe des Wohnzimmerfotos beim Junior Apartment
- Airbnb gegen die Stammdaten prüfen
- COM25 und MARA auf diesen Stand bringen

Vollständige Liste: `offen.md` im jeweiligen Ordner.
