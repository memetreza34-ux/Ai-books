# Ai-books

KI-gestützte Buchproduktion mit nachvollziehbaren Quellen, reproduzierbaren Entwürfen und manueller Freigabe vor Veröffentlichung.

## Aktuelles Buchprojekt

**Ohmsches Gesetz für Azubis – 15 Aufgaben mit Rechenwegen.** Geplant ist ein kompaktes A4-PDF für Elektro-Azubis im ersten Lehrjahr. Das Briefing enthält Lernziel, Kapitelplan, Prüfungen und erste Anbieterbeobachtungen. [Buchbriefing](projects/ohmsches-gesetz-uebungsheft-de/README.md)

## Einstieg

| Wenn du … | Hier anfangen |
| --- | --- |
| den aktuellen Stand und die nächste Arbeit sehen willst | [Projektstatus](gehirn/09-STATUS.md) |
| vorhandene Buchprojekte und technische Piloten suchst | [Projektübersicht](projects/README.md) |
| verstehen willst, wie ein KI-Buch entsteht und digital verkauft wird | [Rechercheübersicht](research/README.md) |
| den vorhandenen Generator ausführen willst | [Technischer Schnellstart](docs/QUICKSTART.md) |
| als KI-Agent am Projekt arbeitest | [AGENTS.md](AGENTS.md) · [Agenten-Einstieg](gehirn/00-START-HIER.md) |

## Was technisch verfügbar ist

- Reproduzierbare Sudoku-Entwürfe mit eindeutigen Lösungen, Duplikatprüfung, Innen-PDF und Umschlag. Der [120-Sudoku-Pilot](projects/pilot-grossdruck-sudoku-120-de/README.md) dokumentiert einen vollständigen Entwurf mit 184 Innenseiten.
- Automatische Kontrolle von Seitengrößen, Schrift-Einbettung, Textabständen und Konsistenz zwischen Aufgaben und Lösungen. [PDF-Prüfung](docs/PRINT-PREFLIGHT.md) · [Designsystem](docs/DESIGN-SYSTEM-v1.md)
- Katalogrecherche über Open Library und Apple Books, Auswertung datierter Händlerangebote und ein Bewertungswerkzeug für belegte Buchideen. [Katalogrecherche](docs/LIVE-RESEARCH.md) · [Händlervergleich](docs/MARKET-REVIEW.md) · [Ideenbewertung](docs/OPPORTUNITY-RESEARCH.md)

Generierte Dateien landen lokal unter `output/`. Testläufe stehen unter [GitHub Actions](https://github.com/memetreza34-ux/Ai-books/actions).
