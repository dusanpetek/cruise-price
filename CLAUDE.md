# Cruise Price Tracker

pnpm-Monorepo (Node 22, TypeScript, Vitest, Playwright). Überblick: `README.md`, Architektur: `docs/architecture.md`.

## Struktur

- `collector/playwright/` – Collector (Parser, Selektoren, Suche, Geocoding, Reports, Scheduler). Seitenwissen nur in `collector/playwright/selectors/*.json` (siehe `docs/selector-maintenance.md`).
- `apps/api`, `apps/frontend` – API und Web-UI.
- `packages/` – `domain`, `analytics`, `shared`, `i18n`, `notifications`.
- `data/` – Laufzeitdaten, nicht committen.

## Kommandos

- `pnpm typecheck` · `pnpm test` (alle Unit-Tests) · `pnpm test:coverage` · `pnpm ci` (typecheck + coverage + build)
- Einzelne Datei: `pnpm vitest run <pfad>`
- `pnpm test:live` und `pnpm collect` rufen die echten Reedereien auf (Browser, langsam): nur auf ausdrücklichen Wunsch.
- `pnpm dev:mock` startet alles ohne echte Seiten.

## Konventionen

- UI-Texte nur über `packages/i18n` (DE und EN), nie hartcodiert.
- Parser-Fehler: erst Fixture in `collector/playwright/src/__fixtures__` und Test, dann Fix.
- Preise immer als Gesamtpreis der Reise (Kreuzfahrt + Flug + Gebühren) auswerten.

## Agenten und Tokenkosten

Agenten liegen in `.claude/agents/`. Die Wahl des Modells steckt im Agenten selbst, nicht in Hooks.

| Agent | Modell | Wofür |
|---|---|---|
| `quick` | haiku | Lookups, Umbenennen, kleine Text-/i18n-Edits |
| `dev` | sonnet | Features, Bugfixes, Refactoring eines begrenzten Problems |
| `collector` | sonnet | Parser, Selektoren, Provider-Änderungen (AIDA, Mein Schiff) |
| `architect` | opus | Entscheidungen mit großer Reichweite, nur lesend |

Regeln, damit es nicht teuer wird:

- Breite Suchen (viele Dateien) an einen Agenten geben, damit nur das Ergebnis im Hauptkontext landet. Gezielte Lookups selbst machen.
- Zuerst `grep`/Glob, dann nur die relevanten Zeilen lesen (`offset`/`limit`), keine ganzen Dateien oder Logs.
- Testausgaben filtern (`| tail -40`, einzelne Testdatei statt `pnpm test`).
- Billigstes passendes Modell wählen; Opus nur für `architect`.
- Agenten-Prompts kurz halten: gemeinsame Regeln stehen hier, nicht in jedem Agenten.
