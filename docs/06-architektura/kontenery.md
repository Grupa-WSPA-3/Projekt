# C4 — poziom 2: kontenery SKW

**Pakiet:** M1 / 0.5 · **Status:** szkic architektury ogólnej. Konkretne frameworki i środowisko wdrożenia pozostają do wyboru w etapie implementacji.

Kontener C4 oznacza osobno uruchamianą / wdrażaną część systemu, np. aplikację webową, backend lub bazę danych. Nie oznacza kontenera Docker. Moduły wewnątrz backendu są komponentami, nie osobnymi kontenerami.

```mermaid
flowchart TB
    S(["Student [osoba]"])
    W(["Wykładowca [osoba]"])
    A(["Administrator [osoba]"])
    subgraph SKW["System obsługi konsultacji wykładowców — SKW"]
        SPA["Aplikacja webowa SPA<br/>[HTML5, CSS3, JavaScript; framework do decyzji]<br/>interfejs responsywny, skrzynka powiadomień i oznaczenie terminu priorytetowego"]
        API["Backend API<br/>[REST/JSON; modularny monolit]<br/>reguły, uprawnienia, procesy, powiadomienia i kontrola pierwszeństwa 24 h"]
        DB[("Relacyjna baza danych<br/>[SQL; PostgreSQL — kandydat]<br/>terminy, zapisy, powiadomienia i daty graniczne pierwszeństwa")]
    end
    S -->|"korzysta z interfejsu [HTTPS]"| SPA
    W -->|"korzysta z interfejsu [HTTPS]"| SPA
    A -->|"korzysta z interfejsu [HTTPS]"| SPA
    SPA -->|"wysyła żądania i odbiera odpowiedzi [HTTPS, REST/JSON]"| API
    API -->|"odczytuje i zapisuje [SQL]"| DB
```

## Tabela kontenerów

| Kontener | Technologia / protokół | Odpowiedzialność | Wymagania |
|---|---|---|---|
| Aplikacja webowa (SPA) | HTML5, CSS3, JavaScript; framework do decyzji w sem. 2; HTTPS | widoki trzech ról, lista terminów, filtry, formularze, statusy, skrzynka powiadomień i oznaczenie pierwszeństwa, responsywność | FR-03…FR-07, FR-10…FR-20; NFR-03, NFR-04, NFR-08 |
| Backend API | REST/JSON po HTTPS; modularny monolit; język/framework do decyzji | role i własność zasobów, reguły BR, dostępność, atomowy zapis/anulowanie, zarządzanie terminami, tworzenie powiadomień i sprawdzanie daty pierwszeństwa | FR-01…FR-20; BR-01…BR-11; NFR-01, NFR-02, NFR-05…NFR-07 |
| Relacyjna baza danych | SQL; PostgreSQL — kandydat; środowisko do potwierdzenia | konta/role, terminy, limity, zapisy i ich daty pierwszeństwa, powiadomienia aplikacyjne, statusy, transakcje i integralność | FR-07…FR-20; BR-02…BR-11; NFR-02, NFR-05…NFR-07 |

## Relacje

| Nadawca | Odbiorca | Czynność i protokół | Uwagi |
|---|---|---|---|
| Przeglądarka | SPA | pobiera i wyświetla aplikację [HTTPS] | funkcje zależne od roli |
| SPA | Backend API | wysyła żądania / odbiera odpowiedzi [HTTPS, REST/JSON] | filtry, dane terminu, zapis i anulowanie, odwołanie terminu oraz odczyt powiadomień |
| Backend API | Baza danych | odczytuje i zapisuje rekordy [SQL] | transakcje i ograniczenia integralności |

Brak potwierdzonych relacji do systemów zewnętrznych w v1. Gdy protokół nie jest znany, wpisujemy „do ustalenia” i dodajemy ryzyko — nie zakładamy integracji.

## Moduły wewnątrz Backend API

To moduły jednego kontenera, nie oddzielne usługi:
1. **Konta i role** — sesja, rola, właściciel zasobu.
2. **Terminy konsultacji** — tworzenie, edycja, anulowanie i walidacja.
3. **Dostępność i zapisy** — limit miejsc, duplikaty, współbieżność.
4. **Administracja** — aktywacja/dezaktywacja kont, przypisanie ról.
5. **Statusy** — wynik zapisu, anulowania i odwołania terminu.
6. **Powiadomienia i pierwszeństwo** — trwałe powiadomienia w aplikacji, wskazanie terminu priorytetowego i sprawdzenie daty „pierwszeństwoDo” przy operacji zapisu.
6. **Powiadomienia i pierwszeństwo** — trwałe powiadomienia w aplikacji, wskazanie terminu priorytetowego i sprawdzenie daty „pierwszeństwoDo” przy operacji zapisu.

Moduł komunikuje się z innymi przez jawne operacje; nie modyfikuje bezpośrednio tabel innego modułu. Cały backend wdrażany jest razem.

## Wpływ NFR na architekturę

| NFR | Wymaganie | Odpowiedź architektoniczna | Weryfikacja |
|---|---|---|---|
| NFR-01 — przydatność funkcjonalna | 100% historyjek Must przechodzi GWT | każda funkcja Must ma ścieżkę API, regułę BR i test akceptacyjny | lista GWT → UC/FR → test |
| NFR-02 — wydajność | 95% wyszukiwań < 2 s dla 5 000 terminów i 50 użytkowników | filtrowanie w API, indeksy po dacie/statusie/wykładowcy, paginacja | test obciążeniowy |
| NFR-03 — kompatybilność | kluczowe przepływy w dwóch najnowszych stabilnych wersjach Chrome, Firefox i Edge | standardowy frontend webowy, bez API specyficznych dla jednej przeglądarki | macierz testów przeglądarek |
| NFR-04 — interakcja | 4 z 5 testerów kończy zapis w < 3 min bez pomocy | krótki przepływ lista → szczegóły → zatwierdzenie, widoczna dostępność i komunikaty | test użyteczności z pomiarem czasu |
| NFR-05 — niezawodność | 100 prób współbieżnego zapisu nie przekracza limitu | transakcja backendu, ponowne sprawdzenie limitu i ograniczenia integralności bazy | test współbieżności |
| NFR-06 — bezpieczeństwo | 100% testów ról zgodnie z macierzą; odmowa nie zmienia danych | autoryzacja w backendzie przy każdej operacji, kontrola roli i właściciela, domyślna odmowa | testy negatywne trzech ról |
| NFR-07 — utrzymywalność | każda BR ma co najmniej jeden test | moduły odpowiedzialności, wspólne ID BR, testy jednostkowe i integracyjne | macierz BR → moduł → test |
| NFR-08 — elastyczność | czytelny układ bez poziomego przewijania przy 360, 768 i 1366 px | responsywna SPA; aplikacja natywna nie jest wymagana w v1 | kontrola UI w trzech szerokościach |

## Decyzje pozostawione na później

- Framework SPA, język backendu i środowisko wdrożenia nie są ustalone.
- PostgreSQL jest kandydatem na silnik relacyjny — ADR-003.
- SSO, SMTP, plan zajęć, kalendarz zewnętrzny i wideokonferencje są poza v1.
- Ograniczeń UI nie traktujemy jako zabezpieczenia; reguły i uprawnienia egzekwuje backend.

## Rozszerzenie architektury dla CR-01

- SPA wyświetla powiadomienia w skrzynce aplikacji i oznacza termin objęty pierwszeństwem.
- Backend API po odwołaniu aktualizuje status terminu i aktywnych zapisów, tworzy powiadomienia dla dotkniętych studentów oraz zapisuje termin końca pierwszeństwa. Przy zapisie porównuje aktualny czas z datą graniczną.
- Relacyjna baza danych przechowuje powiadomienia i atrybut pierwszeństwa; operacja odwołania musi zachować spójność między statusem terminu, zapisami i powiadomieniami.
- Nie wprowadzamy osobnego kontenera, SMTP, SMS ani zewnętrznej usługi powiadomień. Wygaśnięcie pierwszeństwa wynika z porównania czasu; nie wymaga cyklicznego procesu.
- Zachowanie przy pełnym lub nieopublikowanym kolejnym terminie pozostaje otwarte (Q-15).

