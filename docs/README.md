# Indeks dokumentacji SKW

Dokumentacja obejmuje wymagania, procesy, przypadki użycia, architekturę, model dziedzinowy, model danych, bezpieczeństwo, interfejs i backlog.

## Dokumenty główne
| Dokument | Zawartość |
|---|---|
| [01-karta-projektu.md](01-karta-projektu.md) | problem, cel, role, interesariusze i zakres |
| [02-slownik.md](02-slownik.md) | słownik dziedzinowy |
| [03-wymagania.md](03-wymagania.md) | N, FR, NFR, BR, GWT i MoSCoW |
| [macierz-sledzenia.md](macierz-sledzenia.md) | N → FR → US → proces → PU → klasa → tabela → ekran |
| [backlog-m1-m3.md](backlog-m1-m3.md) | backlog i widoki M1–M3 |
| [12-otwarte-kwestie.md](12-otwarte-kwestie.md) | pytania Q-01…Q-16 |
| [13-ryzyka.md](13-ryzyka.md) | rejestr ryzyk |

## Procesy i przypadki użycia
- [04-procesy/README.md](04-procesy/README.md) — indeks P-00…P-04.
- [05-przypadki-uzycia/README.md](05-przypadki-uzycia/README.md) — aktorzy, diagram PU i scenariusze UC-01…UC-08.
- [spotkania/CR-01-analiza-wplywu.md](spotkania/CR-01-analiza-wplywu.md) — analiza wpływu zmiany CR-01.

## Architektura i model dziedzinowy
- [06-architektura/kontekst.md](06-architektura/kontekst.md) — C4 L1.
- [06-architektura/kontenery.md](06-architektura/kontenery.md) — C4 L2 i NFR.
- [06-architektura/bezpieczenstwo.md](06-architektura/bezpieczenstwo.md) — RBAC OP-01…OP-12.
- [07-model-dziedzinowy/README.md](07-model-dziedzinowy/README.md) — klasy, stany, sekwencje i operacje.

## Model danych
- [08-baza-danych/README.md](08-baza-danych/README.md) — indeks modelu danych.
- [08-baza-danych/erd.md](08-baza-danych/erd.md) — ERD i mapowanie klas na tabele.
- [08-baza-danych/schemat.md](08-baza-danych/schemat.md) — kolumny, PK/FK, NULL, CHECK, indeksy i DDL.
- [08-baza-danych/dfd.md](08-baza-danych/dfd.md) — DFD poziomu 0 i 1.
- [08-baza-danych/polityka-danych.md](08-baza-danych/polityka-danych.md) — minimalizacja, dostęp, retencja, backup i audyt.

## Interfejs i testowanie
- [09-interfejs/README.md](09-interfejs/README.md) — indeks UI i prototypu.
- [09-interfejs/ekrany-kandydaci.md](09-interfejs/ekrany-kandydaci.md) — ekrany wynikające z PU.
- [09-interfejs/mapa-ekranow.md](09-interfejs/mapa-ekranow.md) — mapa i role.
- [09-interfejs/przeplywy.md](09-interfejs/przeplywy.md) — przepływy S1–S3.
- [09-interfejs/test-uzytecznosci-plan.md](09-interfejs/test-uzytecznosci-plan.md) — plan sesji i zadania.
- [09-interfejs/prototyp/index.html](09-interfejs/prototyp/index.html) — demonstracyjny prototyp HTML.
- [spotkania/samosprawdzenie-M2.md](spotkania/samosprawdzenie-M2.md) — autorecenzja i otwarte braki.
- [spotkania/przygotowanie-modelu-i-ui.md](spotkania/przygotowanie-modelu-i-ui.md) — lista kontroli i pytań do potwierdzenia.

## Decyzje
- [adr/ADR-001-narzedzia.md](adr/ADR-001-narzedzia.md) — narzędzia.
- [adr/ADR-001-ui-addendum.md](adr/ADR-001-ui-addendum.md) — propozycja narzędzia źródłowego dla makiet UI.
- [adr/ADR-002-styl-architektury.md](adr/ADR-002-styl-architektury.md), [ADR-003](adr/ADR-003-rdzen-skw-make.md), [ADR-004](adr/ADR-004-powiadomienia-i-pierwszenstwo.md).

## Workflow i szablony
- [workflow-git.md](workflow-git.md) — gałęzie, PR, review i tagi.
- Szablony Issue i PR znajdują się w [../.github/](../.github/).

## Konwencje
1. Hipotezy zespołu są odróżniane od ustaleń potwierdzonych.
2. Diagramy źródłowe i eksporty muszą przedstawiać tę samą wersję.
3. Zmiana wymagania lub procesu wymaga aktualizacji macierzy śledzenia.
4. Dokument przygotowany do recenzji nie jest automatycznie zatwierdzony.
