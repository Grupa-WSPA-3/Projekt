# UC-04: Anuluj własny zapis

| Pole | Wartość |
|---|---|
| ID | UC-04 |
| Nazwa | Anuluj własny zapis |
| Aktor główny | Student |
| Aktorzy pomocniczy | Brak w v1 |
| Wymagania | FR-10, FR-16, FR-17; NFR-06 |
| Historyjki / proces | US-04; P-03 (P-03.1–P-03.6) |
| Warunki początkowe | Student jest zalogowany (UC-01) i ma co najmniej jeden własny aktywny zapis. |
| Wyzwalacz | Student nie może lub nie chce uczestniczyć w konsultacji, na którą jest zapisany. |

## Scenariusz główny (ścieżka sukcesu)

1. Student otwiera listę własnych zapisów.
2. System pokazuje zapisy Studenta wraz z ich statusami.
3. Student wybiera własny aktywny zapis do anulowania.
4. System pokazuje dane wybranego zapisu i prosi o potwierdzenie.
5. Student potwierdza zamiar anulowania.
6. System sprawdza sesję, rolę Studenta i własność zapisu (BR-04).
7. System sprawdza, czy zapis nadal ma status Aktywny (BR-07).
8. System zmienia status zapisu na Anulowany i zwalnia zajęte miejsce (BR-07).
9. System pokazuje potwierdzenie oraz zaktualizowany status (FR-16, FR-17).

## Scenariusze alternatywne

- **5a.** Student rezygnuje z anulowania → System nie zmienia statusu zapisu ani dostępności terminu → koniec PU.
- **2a.** Student nie ma aktywnych zapisów → System pokazuje pustą listę → koniec PU.

## Wyjątki

- **6a.** Zapis należy do innej osoby albo użytkownik nie ma roli Student → System odmawia dostępu bez zmiany danych (BR-04).
- **7a.** Zapis został już anulowany lub ma inny nieaktywny status → System informuje o aktualnym statusie i nie wykonuje ponownej zmiany (BR-07).
- **7b.** Upłynął dopuszczalny czas anulowania → obecnie reguła czasu nie ustalona; System nie powinien stosować wymyślonego limitu. Po rozstrzygnięciu Q-03 należy внести uzgodnioną walidację, jeżeli będzie wymagana.

## Warunki końcowe

- **Sukces:** zapis ma status Anulowany, miejsce zostaje zwolnione, a Student widzi wynik.
- **Niepowodzenie:** status i dostępność pozostają bez zmian.

## Reguły biznesowe

BR-04 — Student anuluje wyłącznie własny zapis; BR-07 — anulowany zapis nie zajmuje miejsca.

## Otwarte kwestie

- Q-03 — do kiedy Student może anulować własny zapis; nie ustalono liczby godzin ani dni.
- Q-11 — jak długo przechowywać anulowane zapisy.
