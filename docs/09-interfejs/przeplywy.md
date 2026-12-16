# Przepływy UI SKW

## S1 — student zapisuje się na konsultację
1. Student otwiera UI-02 i filtruje terminy.
2. Wybiera termin i przechodzi do UI-03.
3. UI pokazuje prowadzącego, czas, lokalizację/formę i liczbę wolnych miejsc.
4. Student potwierdza zapis; backend ponownie sprawdza status, limit i duplikat.
5. Sukces: zapis pojawia się w UI-04. Błąd: jeśli ostatnie miejsce zajęto równolegle, UI pokazuje odmowę i odświeża dostępność.

## S2 — student anuluje własny zapis
1. Student otwiera UI-04.
2. Wybiera aktywny zapis i uruchamia anulowanie.
3. UI pokazuje podsumowanie i prosi o potwierdzenie.
4. Backend sprawdza właściciela i aktualny status.
5. Sukces: status zmienia się na anulowany; błąd: komunikat bez fałszywego potwierdzenia.

## S3 — wykładowca odwołuje termin
1. Wykładowca otwiera UI-05 i wybiera własny aktywny termin.
2. UI-07 pokazuje ostrzeżenie o wpływie na zapisy i pole opcjonalnego powodu.
3. Po potwierdzeniu backend atomowo odwołuje termin, zmienia statusy zapisów, zapisuje historię i tworzy powiadomienia.
4. Student widzi zmianę na UI-04 i powiadomienie w UI-08.
5. Reguła 24 h i wybór terminu priorytetowego pozostają zależne od odpowiedzi Q-15/Q-16.

## Zasady błędów i dostępności
Komunikaty opisują przyczynę i następny krok. Nie używać samego koloru do przekazania statusu. Zachować fokus klawiatury, etykiety formularzy i czytelność przy szerokościach 360/768/1366 px.
