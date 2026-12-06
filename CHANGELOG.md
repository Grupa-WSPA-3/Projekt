# Changelog

Wszystkie istotne zmiany w dokumentacji i artefaktach projektu SKW są zapisywane w tym pliku. Zmiany oczekujące na przegląd trafiają do sekcji `[Nieopublikowane]`; numer wydania jest przypisywany dopiero po utworzeniu odpowiedniego tagu i Release.
 
## [Nieopublikowane]

### Dodane
- CR-01 — analiza wpływu zmiany wymagania dotyczącej odwołania konsultacji, powiadomień aplikacyjnych i 24-godzinnego pierwszeństwa (Issue #45).
- N-11, FR-19, FR-20 i BR-11 jako propozycja zmiany zakresu po CR-01.
- US-08 / UC-08 „Odwołaj termin”.
- Proces P-04 wraz z opisem, źródłem BPMN 2.0 i eksportem SVG; proces obejmuje rozróżnienie anulowania przez prowadzącego, powiadomienia i 24-godzinne okno.
- Model dziedzinowy: kandydaci klas, diagram klas, diagramy stanów, dwie sekwencje i katalog operacji systemowych (PR #49 — osobna gałąź / niezależny review).
- ADR-004 — proponowane rozwiązanie powiadomień aplikacyjnych i kontroli pierwszeństwa.
- Testy planowane TC-16…TC-23 dla odwołania, powiadomień, granicy 24 h i limitu miejsc.

### Zmienione
- FR-14 i BR-06 rozróżniają anulowanie zapisu przez studenta od anulowania przez prowadzącego.
- UC-03 obejmuje scenariusz pierwszeństwa; UC-05 deleguje odwołanie terminu do UC-08.
- Słownik, karta projektu, macierz śledzenia, C4 L1/L2 i rejestr ryzyk odzwierciedlają proponowaną zmianę CR-01.
- Indeksy dokumentacji i główny README prowadzą do nowych artefaktów.

### Oczekuje na zatwierdzenie
- PR #49 (model dziedzinowy) — oczekuje na niezależny review.
- PR CR-01 — oczekuje na review i rozwiązanie nakładania zmian w macierzy śledzenia.
- ADR-004 i decyzja „przyjąć po negocjacji” — propozycja, niezatwierdzona zespołowo.
- Q-15 i Q-16 — nie uzyskano odpowiedzi klienta; nie przedstawiać założeń jako potwierdzonych.

## [0.5] — pakiet bazowy M1

Pakiet bazowy M1 obejmuje kartę projektu, słownik, wymagania, procesy P-00…P-03, przypadki użycia UC-01…UC-07, C4 L1/L2, make-or-buy, ADR-001…ADR-003, backlog, ryzyka i checklistę M1. Wersja 0.5 jest oznaczeniem pakietu przeglądowego w dokumentacji; oficjalny Git tag i GitHub Release wymagają osobnego utworzenia i weryfikacji.

[Nieopublikowane]: https://github.com/Grupa-WSPA-3/Projekt/compare/v0.5...main
[0.5]: https://github.com/Grupa-WSPA-3/Projekt/releases/tag/v0.5
