# Kandydaci na ekrany SKW

Ekrany wynikają z aktorów, przypadków użycia UC-01…UC-08 i kroków systemowych. Zestaw pozostaje propozycją do przeglądu.

| ID | Ekran | Aktor | Źródło / cel |
|---|---|---|---|
| UI-01 | Logowanie | Student, Wykładowca, Administrator | UC-01; dostęp do systemu |
| UI-02 | Dostępne konsultacje | Student | UC-02; lista i filtry |
| UI-03 | Szczegóły i zapis | Student | UC-03; szczegóły, dostępność, zapis |
| UI-04 | Moje zapisy | Student | UC-04; własne zapisy i anulowanie |
| UI-05 | Moje terminy | Wykładowca | UC-05; zarządzanie własnymi terminami |
| UI-06 | Lista zapisanych | Wykładowca | UC-06; lista dla własnego terminu |
| UI-07 | Odwołanie terminu | Wykładowca | UC-08; potwierdzenie i powód |
| UI-08 | Powiadomienia | Student | UC-08; powiadomienia aplikacyjne |
| UI-09 | Konta i role | Administrator | UC-07; zarządzanie kontami |

## Kryteria
Każdy ekran ma określoną rolę, cel, źródło danych i stany: domyślny, ładowanie, brak danych, błąd, sukces i brak uprawnień. Lista zapisów jest widoczna wyłącznie wykładowcy będącemu właścicielem terminu. Szczegóły lokalizacji/formy konsultacji pozostają zależne od Q-07/Q-13.
