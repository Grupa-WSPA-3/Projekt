# Checklista zajęć 8–9 — CR-01 i model dziedzinowy

**Projekt:** SKW — System obsługi konsultacji wykładowców  
**Stan:** artefakty przygotowane do przeglądu zespołu; decyzje CR-01 i ADR-004 nie są jeszcze zatwierdzone.  
**Źródła:** karta zmiany wymagań Temat 4, PR #49 i PR #50.

## 1. Analiza zmiany CR-01

| Kryterium | Rezultat | Stan |
|---|---|---|
| Zapisanie źródła zmiany i problemu klienta | [Issue #45 — CR-01](https://github.com/Grupa-WSPA-3/Projekt/issues/45) | [x] |
| Analiza wpływu na potrzeby, wymagania, procesy, model, architekturę i testy | [Analiza wpływu CR-01](spotkania/CR-01-analiza-wplywu.md) | [x] |
| Nowa potrzeba N-11 i wymagania FR-19 / FR-20 | [Wymagania](03-wymagania.md) | [x] propozycja |
| Reguła BR-11 — 24-godzinne pierwszeństwo | [Wymagania](03-wymagania.md) | [x] propozycja |
| Nowa historyjka US-08 i przypadek UC-08 | [UC-08](05-przypadki-uzycia/UC-08-odwolaj-termin.md) | [x] |
| Proces P-04: opis, BPMN 2.0 i eksport SVG | [P-04](04-procesy/P-04-odwolanie-konsultacji.md) | [x] |
| Kontrola pierwszeństwa w głównym procesie zapisu | P-01.8, źródło BPMN, SVG i macierz śledzenia | [x] PR #52 |
| Aktualizacja słownika, macierzy, ryzyk i C4 | odpowiednie dokumenty w katalogu docs | [x] do przeglądu |
| ADR-004 — powiadomienia aplikacyjne i pierwszeństwo | [ADR-004](adr/ADR-004-powiadomienia-i-pierwszenstwo.md) | [x] propozycja |

## 2. Model dziedzinowy

| Artefakt | Zakres | Stan |
|---|---|---|
| [Klasy](07-model-dziedzinowy/klasy.md) | kandydaci klas, atrybuty, relacje i diagram | [x] model pojęciowy |
| [Stany](07-model-dziedzinowy/stany.md) | cykl życia terminu i zapisu | [x] model pojęciowy |
| [Sekwencje](07-model-dziedzinowy/sekwencje.md) | zapis studenta i odwołanie terminu przez wykładowcę | [x] scenariusze |
| [Operacje](07-model-dziedzinowy/operacje.md) | operacje systemowe i pokrycie przypadków użycia | [x] katalog |

Model jest koncepcyjny. Nie stanowi jeszcze fizycznego schematu bazy danych ani implementacji.

## 3. Pytania i decyzje, które pozostają otwarte

| Kwestia | Dlaczego pozostaje otwarta | Stan |
|---|---|---|
| [Q-15 / Issue #46](https://github.com/Grupa-WSPA-3/Projekt/issues/46) | reguła wyboru terminu priorytetowego, gdy najbliższy jest pełny lub nieopublikowany | [ ] odpowiedź klienta |
| [Q-16 / Issue #47](https://github.com/Grupa-WSPA-3/Projekt/issues/47) | obowiązkowość powodu odwołania i możliwość odwołania na mniej niż 2 godziny przed | [ ] odpowiedź klienta |
| Zatwierdzenie CR-01 | propozycja analityczna wymaga walidacji z klientem i akceptacji zespołu | [ ] |
| Zatwierdzenie ADR-004 | decyzja pozostaje propozycją do review | [ ] |
| Review architektury i modelu | wymagany przegląd przez członka zespołu innego niż autor | [ ] |
| Wykonanie testów | TC-16…TC-23 są scenariuszami planowanymi, nie dowodem uruchomienia testów | [ ] |

## 4. Ważne granice zakresu

- Powiadomienia CR-01 są trwałe i dostępne wewnątrz aplikacji.
- E-mail, SMS, SSO i synchronizacja z planem zajęć pozostają poza v1.
- Pierwszeństwo trwa 24 godziny, ale nie omija limitu miejsc i nie odbiera miejsca osobie już zapisanej.
- System nie zapisuje automatycznie studenta na kolejny termin.
- Nie wpisujemy odpowiedzi klienta, których zespół faktycznie nie uzyskał.

## 5. Powiązane artefakty i zadania

- [PR #49 — model dziedzinowy](https://github.com/Grupa-WSPA-3/Projekt/pull/49)
- [PR #50 — wdrożenie analizy CR-01 do dokumentacji](https://github.com/Grupa-WSPA-3/Projekt/pull/50)
- [Issue #31 — C4 L1/L2, wpływ NFR i ADR](https://github.com/Grupa-WSPA-3/Projekt/issues/31)
- [Issue #45 — CR-01](https://github.com/Grupa-WSPA-3/Projekt/issues/45)

Ta checklista pokazuje stan dokumentacji i otwarte decyzje. Nie oznacza akceptacji prowadzącego ani zakończenia implementacji.