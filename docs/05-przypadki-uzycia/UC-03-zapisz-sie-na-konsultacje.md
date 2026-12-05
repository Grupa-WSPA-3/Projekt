# UC-03: Zapisz się na konsultację

| Pole | Wartość |
|---|---|
| ID | UC-03 |
| Nazwa | Zapisz się na konsultację |
| Aktor główny | Student |
| Aktorzy pomocniczy | Brak w v1 |
| Wymagania | FR-07, FR-08, FR-09, FR-17, FR-18, FR-20; NFR-01, NFR-05 |
| Historyjki / proces | US-03; P-01 (P-01.4–P-01.13) |
| Warunki początkowe | Student jest zalogowany (UC-01) i wybrał termin z listy konsultacji. Termin może przestać być dostępny przed zatwierdzeniem zapisu. |
| Wyzwalacz | Student chce zarezerwować miejsce na wybranym terminie. |

## Scenariusz główny (ścieżka sukcesu)

1. Student wybiera termin konsultacji i inicjuje zapis.
2. System pokazuje podsumowanie terminu i aktualną informację o dostępności.
3. Student zatwierdza zamiar zapisu.
4. System sprawdza sesję i uprawnienie roli Student.
5. System sprawdza, czy termin istnieje, jest aktywny i rozpoczyna się w przyszłości (BR-10).
6. System sprawdza, czy Student nie ma już aktywnego zapisu na ten sam termin (BR-03).
7. System sprawdza, czy Student ma ważne pierwszeństwo CR-01 dla wskazanego terminu (FR-20, BR-11).
8. System atomowo sprawdza, czy w chwili zatwierdzania pozostaje wolne miejsce (BR-02, BR-10); pierwszeństwo nie omija limitu.
9. System tworzy jeden aktywny zapis i aktualizuje dostępność terminu (BR-07).
10. System pokazuje Studentowi potwierdzenie oraz informację, czy wykorzystano pierwszeństwo.

## Scenariusze alternatywne

- **3a.** Student rezygnuje przed zatwierdzeniem → System nie tworzy zapisu → koniec PU bez zmian.
- **2a.** Student wraca do listy, aby wybrać inny termin → powrót do UC-02; żaden zapis nie powstaje.
- **7a. Pierwszeństwo CR-01.** Jeżeli zapis studenta został anulowany przez prowadzącego i termin pierwszeństwa jeszcze nie upłynął, System rozpoznaje uprawnienie do wskazanego kolejnego terminu tego samego wykładowcy. System nadal sprawdza dostępność, limit i brak duplikatu; pierwszeństwo nie rezerwuje miejsca automatycznie.

## Wyjątki

- **5a.** Termin nie istnieje, jest anulowany albo jego początek nie jest w przyszłości → System odmawia zapisu i pokazuje przyczynę; zapis nie powstaje (BR-10).
- **6a.** Student ma już aktywny zapis na ten sam termin → System odmawia utworzenia duplikatu (BR-03).
- **7a.** Ostatnie miejsce zostało zajęte wcześniej przez innego Studenta → System odmawia zapisu z powodu braku miejsca (BR-02).
- **7b.** Dwie osoby próbują zająć ostatnie miejsce równocześnie → System atomowo zapisuje najwyżej jedną osobę; druga otrzymuje odmowę z powodu braku miejsca (BR-02).
- **8a.** System nie może zakończyć zapisu → System nie pozostawia aktywnego zapisu bez zajętego miejsca ani zajętego miejsca bez odpowiadającego mu aktywnego zapisu; pokazuje informację o niepowodzeniu (BR-07, FR-17).
- **4a.** Sesja wygasła albo użytkownik nie ma uprawnień Studenta → System odmawia operacji bez zmiany danych (BR-04).

## Warunki końcowe

- **Sukces:** istnieje dokładnie jeden aktywny zapis Studenta na wybrany termin, a liczba aktywnych zapisów nie przekracza limitu.
- **Niepowodzenie:** zapis nie powstaje; stan terminu i istniejących zapisów pozostaje spójny.

## Reguły biznesowe

BR-02 — limit aktywnych zapisów; BR-03 — brak drugiego aktywnego zapisu tego samego Studenta na ten sam termin; BR-04 — operacja zgodna z rolą; BR-07 — aktywny zapis zajmuje miejsce; BR-10 — termin musi być aktywny, przyszły i dostępny w chwili zatwierdzenia; BR-11 — 24-godzinne pierwszeństwo nie omija limitu miejsc.

## Otwarte kwestie

- Q-02 — czy konsultacje mogą mieć limit miejsc większy niż 1.
- Q-09 — czy Student może mieć dwa aktywne zapisy na nakładające się godziny u różnych wykładowców.
- Q-10 — właściwa strefa czasowa dla wszystkich użytkowników.
- Q-15 — co zrobić, jeżeli kolejny termin jest pełny albo nie został jeszcze opublikowany.
- Q-16 — obowiązkowość powodu odwołania i możliwość odwołania na mniej niż 2 godziny przed terminem.
