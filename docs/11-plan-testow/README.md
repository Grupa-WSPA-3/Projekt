# Plan testów SKW — wstępny zakres i kryteria

**Status:** plan testów na poziomie wymagań; przypadki testowe i automatyzacja do opracowania w dalszej części projektu. Testy nie zostały jeszcze wykonane; poniższy katalog zawiera scenariusze do wykonania, w tym dodatkowe przypadki CR-01.

## Poziomy testów

- **Testy jednostkowe:** reguły walidacji dat, statusów, limitu i uprawnień.
- **Testy integracyjne:** współpraca API z bazą danych podczas zapisu, anulowania i zarządzania terminem.
- **Testy systemowe:** przepływy studenta i wykładowcy od początku do końca.
- **Testy akceptacyjne:** kryteria GWT w historyjkach US-01…US-08.
- **Testy użyteczności i kompatybilności:** kryteria NFR-03, NFR-04 i NFR-08.

## Minimalny katalog scenariuszy

| ID | Scenariusz | Powiązanie |
|---|---|---|
| TC-01 | poprawne i niepoprawne logowanie | FR-01, US-01 |
| TC-02 | dostęp zgodnie z rolą; odmowa dla obcej roli | FR-02, NFR-06 |
| TC-03 | lista nie pokazuje terminów przeszłych, anulowanych ani pełnych | FR-03, P-01 |
| TC-04 | filtrowanie po wykładowcy i zakresie dat | FR-04, FR-05 |
| TC-05 | poprawny zapis na wolny termin | FR-07, US-03 |
| TC-06 | dwie równoczesne próby ostatniego miejsca — najwyżej jedna udana | FR-08, NFR-05, BR-02 |
| TC-07 | brak duplikatu aktywnego zapisu | FR-09, BR-03 |
| TC-08 | anulowanie własnego zapisu i zwolnienie miejsca | FR-10, P-03 |
| TC-09 | odmowa anulowania zapisu innej osoby | FR-02, FR-10, BR-04 |
| TC-10 | utworzenie terminu i odrzucenie błędnej daty | FR-11, BR-01 |
| TC-11 | blokada edycji terminu z aktywnymi zapisami | FR-12, BR-05, Q-04 |
| TC-12 | wykładowca widzi listę własnego terminu | FR-13, BR-08 |
| TC-13 | odwołanie terminu i aktualizacja statusów zapisów | FR-14, FR-16, BR-06 |
| TC-14 | administrator aktywuje konto i przypisuje rolę | FR-15 |
| TC-15 | komunikaty sukcesu i odmowy są jednoznaczne | FR-17, FR-18 |\n| TC-16 | wykładowca może odwołać wyłącznie własny aktywny termin | FR-02, FR-14, BR-04, BR-06 |\n| TC-17 | wszystkie osoby z aktywnym zapisem otrzymują powiadomienie aplikacyjne; osoba bez zapisu nie otrzymuje | FR-19 |\n| TC-18 | zapis otrzymuje status Anulowany przez prowadzącego, odrębny od anulowania przez studenta | FR-14, BR-06 |\n| TC-19 | pierwszeństwo działa przed upływem 24 h, a po upływie nie jest honorowane; sprawdzić chwilę przed, dokładnie na granicy i chwilę po | FR-20, BR-11 |\n| TC-20 | pierwszeństwo nie przekracza limitu miejsc i nie odbiera miejsca istniejącemu studentowi | FR-08, FR-20, BR-02, BR-11, NFR-05 |\n| TC-21 | odwołanie terminu bez aktywnych zapisów nie tworzy powiadomień ani uprawnień pierwszeństwa | FR-14, FR-19 |\n| TC-22 | kolejny termin pełny lub nieopublikowany — zachowanie oczekuje na odpowiedź Q-15; nie wolno przekroczyć limitu | FR-20, BR-11, Q-15 |\n| TC-23 | powód odwołania pusty/wypełniony i odwołanie na mniej niż 2 h — test po rozstrzygnięciu Q-16 | FR-14, Q-16 |

## Warunki odbioru

- Każde FR ma przynajmniej jeden scenariusz testowy.
- Każda reguła BR ma co najmniej jeden test; BR-11 ma scenariusze TC-19, TC-20 i TC-22.
- Wszystkie scenariusze Must przechodzą przed uznaniem wersji za gotową.
- Wyniki testów zapisujemy z datą, środowiskiem, wersją i dowodem wykonania.
- Wartości NFR-02 i NFR-04 muszą zostać zmierzone, a nie tylko zadeklarowane.
\n## Testy dodane dla CR-01\n\nTC-16…TC-23 są scenariuszami planowanymi. Nie oznaczają wykonania testów ani potwierdzenia wymagań z klientem. Przypadki Q-15 i Q-16 należy doprecyzować przed uznaniem odpowiednich testów za wiążące kryteria odbioru.\n