# Mapa ekranów SKW

**Status:** propozycja UI do review. Identyfikatory ekranów są używane w macierzy śledzenia.

| ID | Ekran | Rola | Cel / dane |
|---|---|---|---|
| UI-01 | Logowanie | wszystkie | uwierzytelnienie i komunikaty błędów |
| UI-02 | Dostępne konsultacje | Student | wyszukiwanie, filtr daty/prowadzącego, dostępność |
| UI-03 | Szczegóły i zapis | Student | szczegóły terminu, wolne miejsca, wynik zapisu |
| UI-04 | Moje zapisy | Student | lista własnych zapisów i anulowanie |
| UI-05 | Moje terminy | Wykładowca | własne terminy i statusy |
| UI-06 | Lista zapisanych | Wykładowca | studenci zapisani na własny termin |
| UI-07 | Odwołanie terminu | Wykładowca | potwierdzenie odwołania i opcjonalny powód |
| UI-08 | Powiadomienia | Student | skrzynka aplikacyjna i status odczytu |
| UI-09 | Konta i role | Administrator | aktywacja/dezaktywacja i rola konta |

## Nawigacja
- Student: UI-01 → UI-02 → UI-03 → UI-04; z UI-04 może przejść do UI-08.
- Wykładowca: UI-01 → UI-05 → UI-06 / UI-07.
- Administrator: UI-01 → UI-09.
- Każda lista i szczegół musi egzekwować dostęp po stronie serwera, niezależnie od widoczności nawigacji.

## Stany ekranów
Dla widoków danych przewidzieć: ładowanie, brak wyników, błąd pobierania, sukces i brak uprawnień. Zapis nie może być pokazany jako potwierdzony przed odpowiedzią backendu.
