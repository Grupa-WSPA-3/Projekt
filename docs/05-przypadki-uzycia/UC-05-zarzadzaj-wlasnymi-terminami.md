# UC-05: Zarządzaj własnymi terminami

| Pole | Wartość |
|---|---|
| ID | UC-05 |
| Nazwa | Zarządzaj własnymi terminami |
| Aktor główny | Wykładowca |
| Aktorzy pomocniczy | Brak w v1 |
| Wymagania | FR-11, FR-12; NFR-06 |
| Historyjki / proces | US-05; P-02 (P-02.1–P-02.7) |
| Warunki początkowe | Wykładowca jest zalogowany (UC-01). Terminy mogą istnieć lub nie. |
| Wyzwalacz | Wykładowca chce opublikować nowy termin albo zmienić lub odwołać własny termin. |

## Scenariusz główny (ścieżka sukcesu)

Poniższa ścieżka przedstawia wariant utworzenia terminu. Edycja i anulowanie własnego terminu są opisane jako scenariusze alternatywne.

1. Wykładowca otwiera zarządzanie własnymi terminami.
2. System sprawdza rolę Wykładowca.
3. System prezentuje własne terminy i dostępne operacje.
4. Wykładowca wybiera utworzenie nowego terminu.
5. Wykładowca podaje datę, czas początku i końca oraz uzgodnione dane terminu.
6. System sprawdza, czy początek jest w przyszłości, a koniec następuje po początku (BR-01).
7. System tworzy aktywny termin i udostępnia go studentom zgodnie z regułami dostępności.
8. System pokazuje Wykładowcy wynik operacji.

## Scenariusze alternatywne

- **4a. Edycja własnego terminu.** Wykładowca wybiera istniejący własny termin → System sprawdza własność oraz brak aktywnych zapisów dla zmiany daty/godziny (BR-04, BR-05) → Wykładowca podaje zmiany → System waliduje zakres dat (BR-01) i zapisuje zmianę → powrót do kroku 8.
- **4b. Anulowanie własnego terminu.** Wykładowca wybiera operację odwołania → System przekazuje obsługę do osobnego przypadku [UC-08 — Odwołaj termin](UC-08-odwolaj-termin.md) i procesu [P-04](../04-procesy/P-04-odwolanie-konsultacji.md). Status zapisów, powiadomienia i pierwszeństwo nie są powtarzane w UC-05.

## Wyjątki

Szczegółowe reguły odwołania terminu i skutki dla zapisów opisuje UC-08 / P-04 (CR-01). UC-05 skupia się na tworzeniu i edycji własnych terminów.

- **2a.** Użytkownik nie ma roli Wykładowca → System odmawia operacji i nie zmienia danych (BR-04).
- **6a.** Początek terminu jest w przeszłości albo koniec nie następuje po początku → System pokazuje błąd walidacji i nie tworzy terminu (BR-01).
- **4a-1.** Wybrany termin należy do innego wykładowcy → System odmawia edycji i nie zmienia danych (BR-04).
- **4a-2.** Wykładowca próbuje zmienić datę lub godzinę terminu z aktywnymi zapisami → System blokuje edycję zgodnie z BR-05; Wykładowca może anulować termin i utworzyć nowy.
- **4b-1.** Termin został anulowany, ale nadal znajduje się na wcześniej pobranej liście → System nie przedstawia go jako dostępnego do zapisu i odświeża status (BR-06).

## Warunki końcowe

- **Sukces:** termin utworzono, zmieniono zgodnie z BR-05 albo anulowano z aktualizacją powiązanych statusów.
- **Niepowodzenie:** termin i zapisy nie zmieniają się, jeżeli walidacja lub kontrola uprawnień nie powiedzie się.

## Reguły biznesowe

BR-01 — poprawny zakres dat i przyszły termin; BR-04 — Wykładowca zarządza wyłącznie własnymi terminami; BR-05 — ograniczenie edycji terminu z aktywnymi zapisami; BR-06 — anulowany termin nie jest dostępny, a powiązane zapisy otrzymują jednoznaczny status.

## Otwarte kwestie

- Q-04 — czy termin z aktywnymi zapisami można edytować.
- Q-07 — czy konsultacje są stacjonarne, zdalne czy oba typy.
- Q-11 — retencja anulowanych terminów i zapisów.
- Q-13 — obowiązkowe dane terminu, np. lokalizacja lub dane kontaktowe.
