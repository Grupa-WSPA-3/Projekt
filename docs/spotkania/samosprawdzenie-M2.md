# Samosprawdzenie M2 — wersja robocza przed recenzją

**Data:** 16.12.2026 · **Status:** autorecenzja dokumentacyjna; punkty nie są oceną prowadzącego. Autorzy dokumentów nie mogą zatwierdzić własnej pracy jako niezależnego review.

| Kryterium | Max | Wstępna ocena | Dowód | Co pozostało |
|---|---:|---:|---|---|
| Model dziedzinowy: klasy, stany, sekwencje, operacje | 24 | 24 | docs/07-model-dziedzinowy | niezależna recenzja |
| CR-01 i ADR-004 | 8 | 6 | analiza wpływu, ADR-004, statusy | review, akceptacja i Q-15/Q-16 |
| ERD, schemat, BR i ograniczenia | 12 | 10 | docs/08-baza-danych | review DDL, FK i kardynalności |
| DFD | 5 | 5 | docs/08-baza-danych/dfd.md | sprawdzić render i bilans |
| Polityka danych i RBAC | 8 | 6 | polityka-danych.md, bezpieczenstwo.md | Q-06/Q-11, backup i retencja |
| Mapa ekranów, przepływy i wireframe’y | 10 | 8 | docs/09-interfejs | rzeczywiste szkice i zatwierdzenie narzędzia |
| Prototyp klikalny | 8 | 8 | prototyp/index.html | test z osobą spoza autorów |
| Plan testu użyteczności | 3 | 3 | test-uzytecznosci-plan.md | moderator i obserwator |
| Raport testu użyteczności | 4 | — | do uzupełnienia | rzeczywista sesja i obserwacje |
| Spójność PU → klasa → tabela → ekran | 10 | 8 | macierz-sledzenia.md | losowa próba 3 wymagań przez recenzenta |
| Praca w repozytorium | 8 | 2 | PR i historia Git | niezależne review, konflikt i tag po akceptacji |

**Wstępna ocena dokumentów bez raportu z sesji: 80/96.** Jest to szacunek roboczy, nie ocena oficjalna. Wynik należy ponownie sprawdzić po niezależnym review.

## Co blokuje pełne zaliczenie
1. Niezależne recenzje nowych dokumentów i akceptacja ADR-004.
2. Rzeczywiste zdjęcia papierowych szkiców wykonane przez zespół.
3. Potwierdzenie narzędzia UI i wspólnego dostępu do plików źródłowych.
4. Rzeczywista sesja testu użyteczności i raport.
5. Rzeczywisty PR z review i udokumentowanym rozwiązaniem konfliktu.
6. Rozstrzygnięcie Q-02/Q-06/Q-11/Q-15/Q-16 albo zaakceptowane pozostawienie ich jako otwartych.
