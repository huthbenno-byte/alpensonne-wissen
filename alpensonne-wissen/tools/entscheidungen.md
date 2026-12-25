# Entscheidungen

| Datum | Entscheidung | Begründung |
|---|---|---|
| 02.11.2026 | Raten-Cockpit als Artifact für die Rezeption gebaut: Aktionen, Preis prüfen, Spickzettel, Preis-Rätsel | Neue Systeme (ibelsa, DIRS21, COM25), mehr Raten und OTA-Kampagnen; der alte Preis-Check zeigt OTA-seitige Rabatte nicht |
| 02.11.2026 | Aktionen in der Cockpit-Datenbank statt im Repo | Kampagnen ändern sich wöchentlich und werden von Revenue ohne Git gepflegt; Preise bleiben im Repo (eine Wahrheit) |
| 02.11.2026 | Cockpit rechnet Saison nach AGB (HS Karfreitag–31.10., 25.12.–03.01.) und Fr/Sa-Preise nach Preistabelle | Bei Widerspruch gilt die bestätigte Quelle; Konflikte sind im Cockpit sichtbar |
| 02.11.2026 | Cockpit-Logik: nicht kombinierbare Aktionen → nur die höchste zählt; kombinierbare (Genius) kommen obendrauf; Rabatte können auf Standard oder Paket zielen | So steht es in der Ratenmatrix (Aktionsrabatte NS); Ergebnis deckt sich mit dem Preischeck der Matrix |
| 02.11.2026 | Genius als zuschaltbare Aktion („nur für manche Gäste“) statt automatisch | Nur Genius-Mitglieder bekommen den Rabatt; die Rezeption schaltet ihn im Preis-Check zu |
| 02.11.2026 | Cockpit-Design an die Website angeglichen (Sonnengelb #F8AA2F, Gold, Sand, Braun, Seeblau, DM Sans) | Wiedererkennbar für das Team; Werte aus dem Elementor-Kit von alpensonnetegernsee.de |
| 03.11.2026 | Rechte im Cockpit: Aktionen nur Owner/Editor ändern, Preis-Rätsel ab „kann nutzen“; Rezeption bekommt reinen Lesezugang | Rezeption soll nur sehen, nichts ändern (Benno) |
| 2026-11-04 | Reporting-Dashboard: Umsatz-Kacheln (Gesamt/Hotel/Apartment) zeigen zusätzlich „Budget … · x %“. Budget liegt in `alpensonne-reporting/budget.json` (Monatswerte, tagesanteilig auf den Zeitraum gerechnet). | Plan/Ist auf einen Blick. Verglichen wird vorerst mit dem bestehenden Netto-Umsatz (inkl. Nebenleistungen), damit die mühsam abgestimmte Umsatzberechnung unangetastet bleibt. Logis-genauer Vergleich später. |
| 09.11.2026 | Auslastungsbericht bekommt einen Tab auf Kategorieebene, Hotel und Apartments getrennt | Grundlage für die Renovierungsplanung (Benno) |
