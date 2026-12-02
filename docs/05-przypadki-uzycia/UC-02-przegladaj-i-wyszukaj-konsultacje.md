# UC-02: Przeglądaj i wyszukaj konsultacje

| Pole | Wartość |
|---|---|
| ID | UC-02 |
| Nazwa | Przeglądaj i wyszukaj konsultacje |
| Aktor główny | Student |
| Aktorzy pomocniczy | Brak w v1; niepotwierdzone integracje zewnętrzne pozostają poza zakresem |
| Wymagania | FR-03, FR-04, FR-05, FR-06; NFR-04 |
| Historyjki / proces | US-02; P-01 (P-01.1–P-01.4) |
| Warunki początkowe | Student ma aktywne konto i jest zalogowany (UC-01). Lista terminów może być pusta. |
| Wyzwalacz | Student potrzebuje konsultacji i chce znaleźć odpowiedni termin. |

## Scenariusz główny (ścieżka sukcesu)

1. Student otwiera listę konsultacji.
2. System sprawdza sesję użytkownika i rolę Student.
3. Student określa kryteria wyszukiwania: wykładowcę, datę lub zakres dat; może pozostawić filtry puste.
4. System wyszukuje przyszłe, aktywne terminy, które mają wolne miejsca.
5. System prezentuje listę wyników zgodną z podanymi kryteriami.
6. Student wybiera termin, aby sprawdzić jego szczegóły.
7. System pokazuje wykładowcę, datę, godzinę, status i liczbę wolnych miejsc oraz inne uzgodnione informacje o terminie.

## Scenariusze alternatywne

- **3a.** Student nie podaje filtrów → System wyszukuje wszystkie przyszłe, aktywne terminy z wolnymi miejscami → powrót do kroku 5.
- **5a.** Brak wyników dla podanych filtrów → System pokazuje pustą listę i informuje o braku pasujących terminów → Student może zmienić filtry (powrót do kroku 3) albo zakończyć PU.

## Wyjątki

- **4a.** Termin został anulowany między wyszukiwaniem a wyświetleniem szczegółów → System nie przedstawia go jako dostępnego i odświeża wyniki (BR-06).
- **4b.** Ostatnie wolne miejsce zostało zajęte między wyszukiwaniem a wyświetleniem szczegółów → System pokazuje aktualny brak dostępności i nie przedstawia terminu jako możliwego do zapisu (BR-02).
- **2a.** Sesja wygasła albo użytkownik nie ma roli Student → System odmawia dostępu do chronionego działania i nie ujawnia danych.

## Warunki końcowe

- **Sukces:** Student widzi listę zgodną z filtrami i szczegóły wybranego terminu.
- **Niepowodzenie:** nie zmieniono terminów ani zapisów; użytkownik otrzymał informację o braku dostępu lub braku wyników.

## Reguły biznesowe

BR-02 — liczba aktywnych zapisów nie może przekraczać limitu miejsc; BR-06 — anulowany termin nie jest dostępny dla nowych zapisów. Sprawdzenie miejsca podczas właściwego zapisu następuje w UC-03 zgodnie z BR-10.

## Otwarte kwestie

- Q-02 — czy limit miejsc może być większy niż 1 (konsultacje grupowe).
- Q-07 — czy konsultacje są stacjonarne, zdalne czy oba typy.
- Q-10 — czy strefa Europe/Warsaw jest właściwa dla wszystkich użytkowników.
- Q-13 — jakie dane lokalizacyjne lub kontaktowe są obowiązkowe przy terminie.
