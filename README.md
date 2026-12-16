# SKW — System obsługi konsultacji wykładowców

**Przedmiot:** Projekt zespołowy systemu informatycznego cz. 1  
**Stan dokumentacji:** wymagania 0.3, CR-01 oraz rozszerzony model danych i interfejsu; nowe materiały oczekują na niezależny przegląd zespołu.

## Cel projektu
SKW porządkuje zapisy na konsultacje wykładowców. Student przegląda dostępne terminy i zapisuje się na miejsce; wykładowca zarządza własnymi terminami i listą zapisanych osób. System ma ograniczać ręczną wymianę wiadomości i zapobiegać przekroczeniu limitu miejsc.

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
| Karta projektu / słownik / wymagania | [docs/01-karta-projektu.md](docs/01-karta-projektu.md), [docs/02-slownik.md](docs/02-slownik.md), [docs/03-wymagania.md](docs/03-wymagania.md) |
| Procesy i przypadki użycia | [docs/04-procesy/README.md](docs/04-procesy/README.md), [docs/05-przypadki-uzycia/README.md](docs/05-przypadki-uzycia/README.md) |
| Architektura i bezpieczeństwo | [docs/06-architektura/](docs/06-architektura/) |
| Model dziedzinowy | [docs/07-model-dziedzinowy/README.md](docs/07-model-dziedzinowy/README.md) |
| ERD, schemat, DFD i polityka danych | [docs/08-baza-danych/README.md](docs/08-baza-danych/README.md) |
| Mapa ekranów, przepływy i prototyp | [docs/09-interfejs/README.md](docs/09-interfejs/README.md) |
| Macierz śledzenia | [docs/macierz-sledzenia.md](docs/macierz-sledzenia.md) |
| Analiza CR-01 | [docs/spotkania/CR-01-analiza-wplywu.md](docs/spotkania/CR-01-analiza-wplywu.md) |
| Samosprawdzenie M2 | [docs/spotkania/samosprawdzenie-M2.md](docs/spotkania/samosprawdzenie-M2.md) |
| CHANGELOG | [CHANGELOG.md](CHANGELOG.md) |

## Stan wymagań i zakresu
- 11 potrzeb, 20 wymagań funkcjonalnych (FR-01…FR-20), 8 wymagań niefunkcjonalnych i 11 reguł biznesowych.
- Historyjki US-01…US-08; CR-01 dodaje US-08 / UC-08, P-04, powiadomienia aplikacyjne i 24-godzinne pierwszeństwo jako propozycję wymagającą zatwierdzenia.
- Model danych obejmuje konta, role, terminy, zapisy, powiadomienia i historię statusów. ERD, DDL i ograniczenia są propozycją logiczną, nie wdrożeniem.
- Interfejs obejmuje mapę ekranów, przepływy S1–S3, karty ekranów i prototyp demonstracyjny.
- TC-01…TC-23 to scenariusze planowane, a nie dowód wykonania testów.

## Granice v1
Poza zakresem pozostają SSO, e-mail/SMS, integracja z planem zajęć, wideokonferencje, płatności i natywna aplikacja mobilna.

## Status akceptacji
Dokumenty są materiałem do przeglądu, nie formalną akceptacją. ADR-004, Q-15 i Q-16 wymagają rozstrzygnięcia. Niezależne recenzje ERD/DFD/DDL/RBAC/UI, rzeczywiste zdjęcia szkiców, wspólny plik źródłowy UI i raport z testu użyteczności muszą zostać dostarczone przez zespół. Prototyp używa fikcyjnych danych i nie jest implementacją backendu.

## Zasady pracy
1. Każde zadanie ma Issue, właściciela i kryteria akceptacji.
2. Zmiany wykonujemy na osobnych gałęziach od aktualnego `main`.
3. Nie wypychamy bezpośrednio do `main`: gałąź → PR → review innej osoby → merge.
4. Statusy Issues, PR, recenzji i commitów muszą odpowiadać rzeczywistym działaniom.

Pełny indeks: [docs/README.md](docs/README.md). Workflow: [docs/workflow-git.md](docs/workflow-git.md).
