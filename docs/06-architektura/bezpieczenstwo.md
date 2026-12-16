# Bezpieczeństwo i macierz rola–operacja SKW

**Status:** propozycja zgodna z katalogiem operacji; zakres administratora wymaga potwierdzenia Q-06.

## Zasady
- Role: Student, Wykładowca, Administrator; konto ma jedną podstawową rolę (BR-09).
- Backend sprawdza rolę i właściciela zasobu przy każdej operacji. UI nie jest mechanizmem autoryzacji.
- „Własne” oznacza zasób należący do zalogowanego użytkownika.
- Administrator zarządza kontami/rolami; nie otrzymuje automatycznie dostępu do list studentów.

## Macierz
Legenda: ✓ dozwolone; W tylko własne zasoby; — brak uprawnienia.
| ID | Operacja | Student | Wykładowca | Administrator | Kontrola |
|---|---|---:|---:|---:|---|
| OP-01 | zalogujUżytkownika | ✓ | ✓ | ✓ | aktywne konto |
| OP-02 | pobierzDostępneTerminy | ✓ | — | — | tylko terminy dostępne |
| OP-03 | pobierzSzczegółyTerminu | ✓ | — | — | zakres widoczny studentowi |
| OP-04 | utwórzZapis | ✓ | — | — | własne konto; limit i duplikat atomowo |
| OP-05 | anulujWłasnyZapis | W | — | — | zapis zalogowanego studenta |
| OP-06 | utwórzTermin | — | ✓ | — | właściciel = zalogowany wykładowca |
| OP-07 | edytujWłasnyTermin | — | W | — | tylko własny termin |
| OP-08 | pobierzListęZapisów | — | W | —* | wykładowca tylko dla własnego terminu |
| OP-09 | zarządzajKontemIRolą | — | — | ✓ | administrator |
| OP-10 | odwołajTermin | — | W | — | tylko własny aktywny termin |
| OP-11 | pobierzMojePowiadomienia | W | — | — | własna skrzynka studenta |
| OP-12 | oznaczPowiadomienieJakoOdczytane | W | — | — | własne powiadomienie |

* Dostęp administratora do list zapisów nierozstrzygnięty w Q-06.

## Kontrole
1. Lokalny login; hash Argon2id, nigdy hasło jawne.
2. Odmowa domyślna przy nieaktywnej roli, obcym zasobie lub nieaktywnym koncie.
3. BR-02 / FR-08 w transakcji z blokadą wiersza terminu.
4. BR-03 przez częściowy indeks unikatowy.
5. Historia zmian statusu i dziennik audytowy bez haseł/tokenów.
6. Wylogowanie i unieważnienie sesji po dezaktywacji konta.
