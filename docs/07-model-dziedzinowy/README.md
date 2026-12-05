# Model dziedzinowy SKW

**Status:** model pojęciowy w wersji roboczej do przeglądu zespołu; nie jest schematem bazy danych ani zatwierdzonym modelem implementacyjnym.

## Artefakty modelu

| Plik | Zakres |
|---|---|
| [klasy.md](klasy.md) | tabela ponad 15 kandydatów na klasy, decyzje i uzasadnienia, diagram klas |
| [stany.md](stany.md) | diagramy stanów Terminu konsultacji i Zapisu, tabela zdarzeń, strażników i mapowanie FR/BR |
| [sekwencje.md](sekwencje.md) | dwa diagramy sekwencji dla różnych ról: zapis studenta i odwołanie terminu przez wykładowcę |
| [operacje.md](operacje.md) | katalog operacji systemowych i kontrola pokrycia wszystkich PU |

## Główne pojęcia

| Pojęcie | Rola w modelu |
|---|---|
| Konto użytkownika | byt posiadający jedną podstawową rolę |
| Termin konsultacji | termin prowadzony przez wykładowcę, z limitem i statusem |
| Zapis | klasa asocjacyjna łącząca studenta z terminem |
| Powiadomienie | trwała wiadomość w skrzynce aplikacji |
| Rola i statusy | enumeracje / wartości atrybutów |

## Założenia i kwestie otwarte

- Student, Wykładowca i Administrator są rolami konta, a nie odrębnymi klasami.
- Dostępność i liczba wolnych miejsc są wyliczane z limitu i aktywnych zapisów.
- Powiadomienia z CR-01 są aplikacyjne; e-mail/SMS pozostają poza v1.
- Atrybut pierwszeństwa 24 h i termin priorytetowy wymagają odpowiedzi Q-15 w sprawie terminu pełnego / nieopublikowanego.
- Obowiązkowość powodu odwołania i możliwość odwołania na mniej niż 2 h przed terminem wymagają odpowiedzi Q-16.
- Szczegóły zmiany: [CR-01 — analiza wpływu](https://github.com/Grupa-WSPA-3/Projekt/issues/45).

**Powiązane dokumenty:** [słownik](../02-slownik.md), [wymagania](../03-wymagania.md), [macierz śledzenia](../macierz-sledzenia.md), [C4 L1](../06-architektura/kontekst.md), [C4 L2](../06-architektura/kontenery.md).
