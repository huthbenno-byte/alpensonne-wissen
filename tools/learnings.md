# Learnings

- 
- Der Preis-Check bildet die Realität nicht ab, weil viele OTA-Aktionen (Genius, Mobile, Black Friday, Länder-Raten) direkt im Extranet laufen und nie in DIRS21/ibelsa ankommen. Lösung: jede Kampagne zentral eintragen, nicht technisch auslesen.
- Mehrere kombinierbare Rabatte werden nacheinander abgezogen: 10 % + 10 % = 19 %, nicht 20 %.
- OTA-Raten sind Direktrate × 1,11 (aus Ratenmatrix 2027 abgeleitet).
- Late Escape (20 %) und Genius (10 %) ergeben 28 %, nicht 30 %: Rabatte werden nacheinander abgezogen.
- Paket muss nach Rabatt immer teurer sein als Standard. Deshalb höhere Rabatte aufs Paket (19 % / 25 %) nur zusammen mit dem höheren Paketpreis. Das Cockpit warnt, wenn das kippt.
- Budget 2027 (Alpensonne_Budget_2027_einfach_v2.xlsx) ist reiner Logis-Netto-Umsatz. Gegen den Gesamtumsatz des Dashboards (inkl. Nebenleistungen) verglichen, sähe die Erfüllung um ca. 25–30 % zu gut aus.
- ibelsa liefert keine feste Zuordnung Zimmernummer → Kategorie. Die belegte Kategorie wird aus der häufigsten Buchungskategorie je Zimmer abgeleitet. Daraus ergeben sich die Kategoriewechsel (gebucht ≠ belegt).
- Reservierungs-API für lange Zeiträume immer monatsweise abfragen und über die Reservierungs-ID deduplizieren (der Auslastungsbericht fragte vorher in einem Stück ab).
- Preis-Check (Repo alpensonne-preischeck) findet ibelsa-Raten über den exakten Namen. Neue oder umbenannte Raten (z. B. Pakete) erscheinen erst, wenn sie in `PLAENE` (preise.py) eingetragen sind.
- Raten, die nur in den OTAs angelegt sind (nicht in ibelsa), müssen im Preis-Check abgeleitet werden – siehe Apartment OTA NonRef.
