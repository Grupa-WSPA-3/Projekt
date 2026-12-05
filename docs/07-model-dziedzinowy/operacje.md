# Operacje systemowe — SKW

Każda operacja opisuje żądanie aktora / SPA do Backend API. Nazwy są czasownikowe. Nie opisują kliknięć, metod klas, endpointów HTTP ani instrukcji SQL.

| ID | Operacja systemowa | Kto wywołuje | Wejście (dane biznesowe) | Wynik | Błędy / odmowy | PU |
|---|---|---|---|---|---|---|
| OP-01 | zalogujUżytkownika | Student / Wykładowca / Administrator | dane logowania | aktywna sesja i rola albo odmowa | niepoprawne dane, konto nieaktywne | UC-01 |
| OP-02 | pobierzDostępneTerminy | Student | zakres dat, wykładowca (opcjonalnie), kryteria filtrowania | przyszłe aktywne terminy z wolnymi miejscami | brak wyników, niepoprawny filtr | UC-02 |
| OP-03 | pobierzSzczegółyTerminu | Student | wybrany termin | szczegóły terminu, limit i dostępność | termin nie istnieje, termin niedostępny | UC-02 |
| OP-04 | utwórzZapis | Student | termin, konto studenta, potwierdzenie zamiaru zapisu | aktywny zapis albo odmowa; wynik informuje, czy wykorzystano pierwszeństwo | brak sesji/roli, termin przeszły lub anulowany, brak miejsca, duplikat, pierwszeństwo wygasło | UC-03 |
| OP-05 | anulujWłasnyZapis | Student | zapis należący do zalogowanego studenta | status Anulowany przez studenta; miejsce zwolnione | zapis cudzy, zapis nieaktywny, brak sesji | UC-04 |
| OP-06 | utwórzTermin | Wykładowca | początek, koniec, limit, forma/miejsce jeśli wymagane | nowy aktywny termin | nieprawidłowy zakres dat, brak roli | UC-05 |
| OP-07 | edytujWłasnyTermin | Wykładowca | termin i dozwolone zmiany | zmieniony termin | termin cudzy, termin ma aktywne zapisy, błędny zakres czasu | UC-05 |
| OP-08 | pobierzListęZapisów | Wykładowca | własny termin | lista zapisów zgodnie z uprawnieniami | termin cudzy, brak dostępu | UC-06 |
| OP-09 | zarządzajKontemIRolą | Administrator | konto, aktywność, rola docelowa | zmienione konto / rola | brak roli Administrator, konto nie istnieje | UC-07 |
| OP-10 | odwołajTermin | Wykładowca | własny aktywny termin, opcjonalny powód odwołania | status terminu Odwołany; zapisy otrzymują status Anulowany przez prowadzącego; utworzone powiadomienia i okno pierwszeństwa | termin cudzy, termin już odwołany, brak roli, błędne dane | UC-08 |
| OP-11 | pobierzMojePowiadomienia | Student | zalogowane konto, opcjonalny filtr odczytu | lista powiadomień aplikacyjnych i aktywnych terminów priorytetowych | brak sesji, brak dostępu do cudzej skrzynki | UC-08 |
| OP-12 | oznaczPowiadomienieJakoOdczytane | Student | powiadomienie należące do zalogowanego konta | status Odczytane | powiadomienie cudze lub nieistniejące | UC-08 |

## Kontrola pokrycia PU

| PU | Operacje |
|---|---|
| UC-01 — Zaloguj się | OP-01 |
| UC-02 — Przeglądaj i wyszukaj konsultacje | OP-02, OP-03, OP-11, OP-12 |
| UC-03 — Zapisz się na konsultację | OP-04, OP-11 |
| UC-04 — Anuluj własny zapis | OP-05 |
| UC-05 — Zarządzaj własnymi terminami | OP-06, OP-07 |
| UC-06 — Wyświetl listę zapisów | OP-08 |
| UC-07 — Zarządzaj kontami i rolami | OP-09 |
| UC-08 — Odwołaj termin (CR-01), w tym skrzynka studenta | OP-10, OP-11, OP-12 |

Każdy PU ma co najmniej jedną operację systemową. Każda operacja jest przypisana do PU. UC-08 / OP-10 są rozszerzeniem CR-01 i wymagają zatwierdzenia tej zmiany.

## Uwagi dla macierzy rola–operacja na zajęcia 9

- Student: OP-01…OP-05, OP-11, OP-12 (z ograniczeniem własności zasobów).
- Wykładowca: OP-01, OP-06…OP-08, OP-10 (wyłącznie własne terminy).
- Administrator: OP-01, OP-09. Dostęp do list zapisów nie jest automatycznie przyznany — pozostaje kwestią Q-06.
