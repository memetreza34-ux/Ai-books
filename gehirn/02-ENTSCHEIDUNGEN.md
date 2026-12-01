# Entscheidungen (ADR light)

Jede neue Entscheidung erhält Datum, Kontext, Entscheidung, Grund, Alternativen, Folgen.

| ID | Datum | Entscheidung | Grund |
| --- | --- | --- | --- |
| D001 | 2026-10-22 | Ein Repository: Ai-books | Doppelarbeit vermeiden |
| D002 | 2026-10-22 | Zentrale Gehirn-Dateien + AGENTS.md | Wiederanlauf mit Kontext |
| D003 | 2026-10-22 | Modularer Python-Kern und deterministische Generatoren | Niedrige Kosten, prüfbare Ergebnisse |
| D004 | 2026-10-22 | Als Erstes ein funktionierender Sudoku-Referenzgenerator | Geringer fachlicher Risiko-/Prüfaufwand, klare Tests |
| D005 | 2026-10-22 | Erst Deutsch und ein Paperback-Profil als MVP; andere Sprachen/Plattformen offen | Qualität vor zu frühem Ausbau |
| D006 | 2026-10-22 | Antigravity zuerst, Claude Code/Codex optional | vorhandene Werkzeuge verwenden |
| D007 | 2026-10-22 | Keine autonomen Verkäufe, Publikationen oder Ausgaben | menschliche Kontrolle |
| D008 | 2026-10-22 | Eine Buchproduktion nach der anderen | Qualitätskontrolle und Debugging |
| D009 | 2026-10-22 | Versionskontrollierte Quellen, generierte Artefakte ignorieren | Datenschutz und saubere Historie |
| D010 | 2026-10-22 | Statische KDP-Regeln nur als Momentaufnahme, vor Veröffentlichung live prüfen | Regeln können sich ändern |

### Delegierte Entscheidungen
Die KI darf Vorschläge für Genres, Märkte, Sprachen, Altersgruppen, Formate, Cover, Varianten und die Reihenfolge der Buchtypen anhand einer dokumentierten Bewertung treffen. Die Bewertung ist eine **Hypothese**, falls kein verifizierter Live-Marktnachweis vorliegt. Menschliche Zustimmung ist für Freigaben nötig.

### Offene Entscheidungen
- Produktionsbudget über kostenlose lokale Werkzeuge hinaus (Freigabe pro Ausnahme)
- Öffentlicher Verlagsname und Pseudonyme (später)
- Zusätzliche Plattformen und Schnittstellen (später)
- Werbung und Marketingbudget (später)
- Verfügbarkeit verifizierbarer Verkaufs-/Keyword-Daten


### Ergänzende Entscheidungen

| ID | Datum | Entscheidung | Grund |
| --- | --- | --- | --- |
| D011 | 2026-10-22 | Print-Referenz 8.5×11 Zoll, B&W, weiß/creme; dynamisches Full-Wrap-Cover als DRAFT | Aktuelle KDP-Maße, kein Scheinkonformitätsanspruch |
| D012 | 2026-10-22 | Maschinelle Font-/Seiten-/Textabstands-Prüfung als Gate | Druckfehler frühzeitig verhindern |
| D013 | 2026-10-22 | Buchideen nur evidenzbasiert bewerten, niemals aus fehlenden Daten Verkäufe schätzen | Wirtschaftlichkeit und Qualität vor Massenproduktion |
| D014 | 2026-10-22 | Automatischer Score kann nur menschliche Prüfung empfehlen | Mensch entscheidet Veröffentlichung und Ausgaben |


### ADR D015 – 22.10.2026: Nur offizielle katalogbasierte Live-Recherche als erste autonome Quelle
- **Kontext:** Die bisherigen manuell gepflegten Evidenzen im Scorer konnten als aktuell erscheinen, ohne dass URLs gelesen wurden.
- **Entscheidung:** Eigener `research`-Befehl mit zwei offiziell dokumentierten Katalog-APIs, drei Ideen pro Lauf, Quellnachweisen, Cache, Fehlersperren und strikt unverändertem `HOLD`.
- **Nicht-Ziel:** Automatische Umsatz- oder Suchvolumenprognosen, Scraping von Shops, unbeaufsichtigte kostenpflichtige Recherchen.
- **Folge:** Recherche-Lauf und Scorer bleiben getrennt, bis Nachfragebelege qualitätsgesichert sind.

### ADR D016 – 23.10.2026: Keine Händler-Scraper; verifizierbare Snapshot-Importe
- **Kontext:** Katalogtreffer zeigen keine realen Händlerpreise oder Verkäufe; offene Händlerseiten können wechselnde Regeln/Sperren besitzen.
- **Entscheidung:** Echte öffentlich gelesene Händlerangebote mit Datum/Produktseiten-URL als explizit manuell erfasste Snapshot-Daten speichern; Python prüft Format und Plausibilität, nicht den Shop live.
- **Kostenszenarien:** ausschließlich offizielle DE-KDP-Schwarz-Weiß-Großformat-Tarife zum dokumentierten Zeitpunkt, Netto-Listenpreis als separates Eingabefeld; keine Umsatzbehauptung.
- **Folge:** Sudoku bleibt *technischer* Pilot, jedoch keine kommerzielle Siegerkategorie und keine Freigabe.

### ADR D017 – 23.10.2026: Erster vollständig simulierter Buchlauf statt endlosem Infrastrukturaufbau
- **Entscheidung:** Ein reproduzierbarer, echter 120-Rätsel/184-Seiten-Großdruck-Sudoku-**Entwurf** wird aus `BookSpec` komplett mit Cover/PDF/QA/Metadaten/Provenienz erstellt.
- **Begründung:** Anwender priorisiert fertige hochwertige Dateien und minimalen eigenen Aufwand; Sudoku ist technisch verifizierbar.
- **Nicht behauptet:** Bestseller, höchste Nachfrage, rechtliche Sicherheit, KDP-Freigabe oder bewiesene Altersgerechtigkeit.
- **Risiken:** Großdruck-Markt zeigt preiswerte Titel mit 200 bis 420 Aufgaben; nur 120 Rätsel bedürfen einer echten Differenzierung und Qualitätsprüfung.
- **Gate:** `market_status: HOLD` und `rights_status: review_required` sind Pflicht im BookSpec und werden in den Ausgabedateien manifestiert.

### ADR D018 – 23.10.2026: Großdruck auch für Lösungsseiten und konkret testbare Layoutabstände
- **Entscheidung:** Zwei anstelle von vier Lösungen je Seite für den Großdruck-Pilot; Text-/Raster-Abstände als konkrete testbare Bedingungen.
- **Grund:** Druckbilder wurden tatsächlich angesehen; dicht stehende Lösungen widersprachen dem Großdruckversprechen.
- **Folge:** 184 Seiten und damit höhere Druckkosten (KDP-Profil 3,694 € bei 184 Seiten); Szenariorechner berücksichtigt die reale Seitenzahl.

### ADR D019 – 23.10.2026: Designsysteme statt zufälliger generativer Covers
- Drei stilistisch eigenständige, deterministische Umschlagentwürfe mit gemeinsamer Buchtitel-/Rätselquelle.
- Warum: billige, generische Bild- und Schriftgestaltung soll durch nachvollziehbare visuelle Entscheidungen ersetzt werden.
- Innenlayout wurde typografisch vereinheitlicht; Layoutlogik ist nicht Teil des Sudoku-Solvers.
- Alle Alternativen müssen in der gleichen Druckgröße getestet werden und `HOLD` / ENTWURF tragen; Entscheidung über Autor-/Imprintnamen und Veröffentlichung bleibt beim Eigentümer.

## 01.12.2026 – Informationssammlung zur Produktwahl

Die aktuelle Phase erfasst vorhandene Abläufe für PDF-Downloads, EPUB-E-Books und Druckbücher. [Der Recherchebericht](../research/2026-12-01-ki-buecher-workflows.md) hält auswertbare Tutorial-Stellen, Werkzeugvergleiche und offizielle Plattformregeln fest. Produkt, Plattform und Werkzeugauswahl bleiben offen, bis Nutzerbedarf und vorhandene Angebote für konkrete Buchideen verglichen sind.

Für die vertiefte Recherche zählen nachvollziehbare Zwischenstände und ein tatsächlich erreichbares Buchergebnis. [Praxisbeispiele](../research/2026-12-01-buchbeispiele-und-ki-praxis.md) dokumentiert u. a. den Weg vom Romanbriefing zum EPUB und vom Bilderbuch-Storyboard zum Druckfoto oder fertigen PDF.

## 01.12.2026 – Erstes aktives Buchprojekt

**Entscheidung:** [Ohmsches Gesetz für Azubis](../projects/ohmsches-gesetz-uebungsheft-de/README.md) als deutschsprachiges A4-Übungsheft mit 15 Aufgaben im Briefing ausarbeiten. Das Lernziel ist eng begrenzt und jeder Rechenweg überprüfbar. Die Alternative aus der Recherche war entweder ein Rätselheft oder ein illustriertes Kinderbuch. Der [Sudoku-Pilot](../projects/pilot-grossdruck-sudoku-120-de/README.md) dokumentiert den vorhandenen technischen Referenzlauf. Für das Übungsheft sind Nachfrage, Preis und Plattform offen. Kommerzieller Status: `HOLD`.
