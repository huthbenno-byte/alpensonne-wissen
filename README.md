# Alpensonne Wissen

Zentrale Wissensbasis für die Alpensonne Tegernsee (Hotel und Apartments).
Systemlandkarte: https://claude.ai/artifact/GaJae1y5Z6heYMGfeyDuKh
Raten-Cockpit (Rezeption): https://claude.ai/artifact/HAAE1FAsPnKerC9w5nJDbJ

## Name und Funktion
**Alpensonne Wissen** – digitaler Wissensmanager der Alpensonne. Zwei Teile: die Wissensbasis (gehört Benno) und Claude, eine KI von Anthropic, die damit arbeitet und sie pflegt.

> „Ich habe für unser Hotel ein zentrales Gedächtnis aufgebaut, und eine KI hält es aktuell und arbeitet damit.“

Claude überwacht die Systeme nicht von selbst, sondern arbeitet, wenn eine Aufgabe kommt. Fehlt etwas, fragt sie nach, statt zu raten.

## Prinzip
Stammdaten sind die eine Wahrheit. ibelsa, DIRS21, Kanäle, COM25, MARA und die Website werden dagegen gepflegt und geprüft.

## Module
| Ordner | Inhalt |
|---|---|
| stammdaten/ | Basisdaten, Kategorien, Zimmerliste (zimmer.yaml), Ausstattung, Policies, Raten |
| pms-ibelsa/ | ibelsa: Ratenpläne, Importe, API |
| channel-manager-dirs21/ | DIRS21: Mapping, Konditionen, IBE |
| partner/ | Stammdatenblatt für neue Partner (zum Weitergeben) |
| kanaele/ | Eine Datei pro OTA/Partner |
| gaeste/ | COM25, MARA, Tone of Voice, Straiv, Audavo, Brevo |
| tools/ | Raten-Cockpit (Rezeption) und Verweise auf die App-Repos (Reporting, Ankünfte, Preis-Check, Mahnwesen) |
| web/ | Websites, Landingpages, KI-Sichtbarkeit |
| finanzen/ | Budget, Steuerbüro, Archiv |
| betrieb/ | SALTO, IT, Housekeeping, Bauprojekte, Personal-/Organisationskonzepte |
| it-dienstleister/ | IT-Verträge (aobis), Ausschreibung, Wechselfahrplan |
| uebergabe/ | Zusammenfassungen aus anderen Claude-Sitzungen |
| logbuch/ | Monatliches Änderungsprotokoll |
| _vorlage/ | Bauplan für neue Module |

## Neues Modul
`_vorlage/` kopieren, umbenennen, hier in die Tabelle eintragen.

## Regeln
- Keine Passwörter, API-Keys oder Zugangsdaten im Repo.
- Status je Fakt: bestaetigt, website, offen, konflikt.
