# SKW — System obsługi konsultacji wykładowców

**Przedmiot:** Projekt zespołowy systemu informatycznego cz. 1  
**Stan dokumentacji:** pakiet M1 / 0.5 oraz CR-01 i model dziedzinowy scalone do `main` przez PR #50 i #49  
**Wersje szczegółowe artefaktów:** karta 0.3, słownik 0.3, wymagania 0.3; pakiet M1 grupuje bazowy zakres pod wspólną wersją przeglądową 0.5.

## Cel projektu

SKW ma uporządkować zapisy na konsultacje wykładowców w jednym miejscu. Student przegląda dostępne terminy, sprawdza szczegóły i zapisuje się na wybrane miejsce. Wykładowca zarządza własnymi terminami i listą zapisanych osób. System ma ograniczać ręczną wymianę wiadomości i zapobiegać przekroczeniu limitu miejsc.

## Zespół

| Osoba | Główna odpowiedzialność | Login GitHub |
|---|---|---|
| Maksym Tymoshenko | koordynacja, analiza wymagań i spójność dokumentacji | @mtwspa |
| Kostiantyn Kyrylenko | model danych i architektura | @Hryak123 |
| Sofiia Vetvytska | UI/UX, słownik i dokumentacja | @miumeowww |
| Alina Semeniuk | testowanie, kryteria akceptacji i kontrola reguł | @semenukalina89-maker |

## Najważniejsze dokumenty

| Artefakt | Plik |
|---|---|
| Karta projektu | [docs/01-karta-projektu.md](docs/01-karta-projektu.md) |
| Słownik dziedzinowy 0.3 | [docs/02-slownik.md](docs/02-slownik.md) |
| Wymagania 0.3: N, FR, NFR, BR, ograniczenia, historyjki GWT i MoSCoW | [docs/03-wymagania.md](docs/03-wymagania.md) |
| Procesy AS-IS / TO-BE | [docs/04-procesy/README.md](docs/04-procesy/README.md) |
| Macierz śledzenia | [docs/macierz-sledzenia.md](docs/macierz-sledzenia.md) |
| Aktorzy, diagram PU i 5 scenariuszy szczegółowych | [docs/05-przypadki-uzycia/README.md](docs/05-przypadki-uzycia/README.md) |
| C4 L1 — kontekst | [docs/06-architektura/kontekst.md](docs/06-architektura/kontekst.md) |
| C4 L2 — kontenery i wpływ NFR | [docs/06-architektura/kontenery.md](docs/06-architektura/kontenery.md) |
| Make-or-buy | [docs/06-architektura/make-or-buy.md](docs/06-architektura/make-or-buy.md) |
| ADR-001 — narzędzia | [docs/adr/ADR-001-narzedzia.md](docs/adr/ADR-001-narzedzia.md) |
| ADR-002 — modularny monolit | [docs/adr/ADR-002-styl-architektury.md](docs/adr/ADR-002-styl-architektury.md) |
| ADR-003 — rdzeń SKW MAKE | [docs/adr/ADR-003-rdzen-skw-make.md](docs/adr/ADR-003-rdzen-skw-make.md) |
| ADR-004 — powiadomienia i pierwszeństwo (propozycja) | [docs/adr/ADR-004-powiadomienia-i-pierwszenstwo.md](docs/adr/ADR-004-powiadomienia-i-pierwszenstwo.md) |
| Model dziedzinowy | [docs/07-model-dziedzinowy/README.md](docs/07-model-dziedzinowy/README.md) |
| Analiza wpływu CR-01 | [docs/spotkania/CR-01-analiza-wplywu.md](docs/spotkania/CR-01-analiza-wplywu.md) |
| Nowy proces P-04 | [docs/04-procesy/P-04-odwolanie-konsultacji.md](docs/04-procesy/P-04-odwolanie-konsultacji.md) |
| Nowy przypadek UC-08 | [docs/05-przypadki-uzycia/UC-08-odwolaj-termin.md](docs/05-przypadki-uzycia/UC-08-odwolaj-termin.md) |
| CHANGELOG | [CHANGELOG.md](CHANGELOG.md) |
| Checklista zajęć 5 (archiwalna) | [docs/checklista-zajecia-5.md](docs/checklista-zajecia-5.md) |
| Checklista zajęć 8–9 | [docs/checklista-zajecia-8-9.md](docs/checklista-zajecia-8-9.md) |
| Backlog M1–M3 | [docs/backlog-m1-m3.md](docs/backlog-m1-m3.md) |
| Checklista M1 / v0.5 | [docs/checklista-m1-v0.5.md](docs/checklista-m1-v0.5.md) |
| Otwarte kwestie Q-01…Q-16 | [docs/12-otwarte-kwestie.md](docs/12-otwarte-kwestie.md) |
| Rejestr ryzyk R-01…R-12 | [docs/13-ryzyka.md](docs/13-ryzyka.md) |

## Stan pakietu M1 i CR-01

- bazowy zakres M1: 10 potrzeb, 18 FR (10 Must / 8 Should), 8 mierzalnych NFR i 10 BR;
- po CR-01: N-11, FR-19/FR-20 i BR-11; aktualna specyfikacja obejmuje łącznie 20 FR (10 Must / 10 Should) oraz 11 BR;
- historyjki: US-01…US-08; kryteria GWT obejmują historyjki Must, a US-08 dokumentuje zmianę CR-01;
- procesy: P-00 AS-IS oraz P-01, P-02, P-03 TO-BE; CR-01 dodaje P-04 w oddzielnej zmianie;
- macierz śledzenia: potrzeba → wymaganie → historyjka → priorytet → proces;
- architektura: C4 L1 i L2, wpływ NFR, make-or-buy, ADR-002 i ADR-003;
- ryzyka: 12 pozycji z przyczyną, właścicielem, P×S, reakcją, statusem i powiązanymi Issues;
- przypadki użycia: aktor → US → kandydaci UC; CR-01 dodaje UC-08 i scenariusz pierwszeństwa w UC-03;
- szablony Issue i PR znajdują się w .github/.

## Ważne granice v1

W pierwszej wersji nie zakładamy integracji z SSO, serwerem poczty, systemem planu zajęć, wideokonferencjami, płatnościami ani natywną aplikacją mobilną. Dodanie takiej integracji wymaga osobnej decyzji o zakresie, wymaganiach, ryzykach i architekturze.

## Status akceptacji

Pakiet 0.5 jest przygotowany do przeglądu zespołu. Propozycje ADR-002 i ADR-003 wymagają zatwierdzenia zespołu. Tag v0.5 i Release „M1 — specyfikacja wymagań” należy utworzyć zgodnie z materiałami do zajęć 7; tag wskazuje konkretny commit z main i po utworzeniu nie może być przesuwany. Konfiguracja faktycznych widoków GitHub Projects, użycie szablonów w nowym PR oraz publikacja tagu i Release muszą być potwierdzone bezpośrednio w GitHub.

## Zasady pracy zespołu

1. Każde samodzielne zadanie ma GitHub Issue, jednego głównego właściciela i sprawdzalne kryteria akceptacji.
2. Dla każdej niezależnej zmiany tworzymy nową gałąź od aktualnego `main`; jedna gałąź może zawierać kilka commitów dotyczących tego samego Issue.
3. Nazwy gałęzi mają format `<obszar>/<krotki-opis>`, np. `procesy/p-01`, `wymagania/fr-08`, `docs/przypadki-uzycia`.
4. Nie wypychamy zmian bezpośrednio do `main`. Każda zmiana przechodzi drogę: gałąź → Pull Request do `main` → review innej osoby → merge.
5. Każdy PR korzysta z szablonu [.github/pull_request_template.md](.github/pull_request_template.md). `Closes #numer` stosujemy tylko wtedy, gdy PR rzeczywiście kończy zadanie; w pozostałych przypadkach `Relates to #numer`.
6. Po merge gałąź roboczą można usunąć; commity i Pull Request zachowują historię. Stałą wersję projektu zapisujemy tagiem, którego po utworzeniu nie przesuwamy.
7. Powiązane zadania łączymy relacją Parent / Sub-issue lub Blocked by / Blocking tylko wtedy, gdy istnieje rzeczywista zależność.
8. Backlog prowadzimy w jednym GitHub Project; widoki M1, M2 i M3 filtrują te same Issues.
9. Statusy Issues, PR, recenzji i commitów muszą odpowiadać rzeczywistym działaniom zespołu.

Szczegółowy opis procesu i komend: [docs/workflow-git.md](docs/workflow-git.md).

## Indeks dokumentacji

Pełny indeks: [docs/README.md](docs/README.md)

## Status CR-01 — stan roboczy

Karta zmiany Temat 4 została przeanalizowana i scalona do `main` w PR #50. Model dziedzinowy trafił do `main` w PR #49. Decyzja CR-01 i ADR-004 nadal wymagają zatwierdzenia zespołu; Q-15 #46 i Q-16 #47 pozostają otwarte. Powiadomienia są aplikacyjne, bez integracji e-mail/SMS. Etykieta `zmiana` i milestone M2 nadal wymagają utworzenia w GitHub.
