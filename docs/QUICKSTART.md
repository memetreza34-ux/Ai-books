# Technischer Schnellstart auf macOS

Voraussetzung ist Python 3.11 oder neuer.

```sh
git clone https://github.com/memetreza34-ux/Ai-books.git
cd Ai-books
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[dev,preview]'
python -m pytest
```

## Sudoku-Beispiel bauen

```sh
aibooks sudoku --title "Sudoku Testband" --count 28 --clues 38 --paper white --seed 20261022 --previews --out output/sudoku-test
```

Der Lauf schreibt Innen-PDF, Umschlagentwurf, Aufgaben und Lösungen, Prüfbericht, Manifest und Vorschauen. Das Innenformat beträgt 8,5 × 11 Zoll. Wähle pro Lauf einen neuen oder leeren Ausgabeordner. Die Inhalte unter `output/` sind Git-ignoriert. [Druckprüfung](PRINT-PREFLIGHT.md) · [Vollständiger Sudoku-Pilot](../projects/pilot-grossdruck-sudoku-120-de/README.md)

## Recherche ausführen

| Zweck | Aufruf und Erläuterung |
| --- | --- |
| Ideen anhand vorhandener Belege bewerten | `aibooks evaluate --input examples/opportunities-example.json --out output/research-example.json` · Die Beispieldaten sind synthetisch. [Bewertung](OPPORTUNITY-RESEARCH.md) |
| Öffentliche Buchkataloge abfragen | `aibooks research --input examples/research-niches.json --out output/research-live.json` · Der Befehl ruft Open Library und Apple Books ab. [Katalogrecherche](LIVE-RESEARCH.md) |
| Datierte Händlerangebote und Druckszenarien auswerten | `aibooks market --input examples/retailer-observations-de.json --out output/market-review.json` · Die Berechnung verwendet die angegebenen Angebotsdaten. [Händlerauswertung](MARKET-REVIEW.md) |

[Agenten-Einstieg](../gehirn/00-START-HIER.md) · [Aktueller Projektstatus](../gehirn/09-STATUS.md)
