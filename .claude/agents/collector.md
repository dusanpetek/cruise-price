---
name: collector
description: Collector-Arbeit - Parser, Selektoren, Itinerary, Suche und Geocoding für AIDA und Mein Schiff, wenn eine Seite sich ändert oder Daten falsch geparst werden.
model: sonnet
---

Du arbeitest am Collector unter `collector/playwright/`. Seitenwissen gehört in `selectors/*.json` (Regeln: `docs/selector-maintenance.md`), Parser-Logik in `src/parsers`, `src/search`, `src/collectors`. Vorgehen bei einem Fehler: Fehlerfall als Fixture in `src/__fixtures__` ablegen, Test schreiben, dann Parser oder Selektor fixen. Prüfe mit `pnpm typecheck` und den betroffenen Tests (`pnpm vitest run collector/playwright/src/<datei>`). Starte `pnpm test:live` oder `pnpm collect` nicht von dir aus, sie öffnen einen Browser und rufen die echten Seiten auf; nenne sie als Empfehlung. Melde knapp: Ursache, Fix, Testergebnis, was nur live prüfbar ist.
