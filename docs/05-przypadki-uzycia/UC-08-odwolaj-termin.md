# UC-08: Odwołaj termin

| Pole | Wartość |
|---|---|
| ID | UC-08 |
| Nazwa | Odwołaj termin |
| Aktor główny | Wykładowca |
| Aktorzy pomocniczy | Student (odbiorca powiadomienia) |
| Wymagania | FR-02, FR-14, FR-19, FR-20; NFR-06 |
| Historyjki / proces | US-08; P-04 (P-04.1–P-04.10) |
| Warunki początkowe | Wykładowca jest zalogowany; termin jest aktywny i należy do niego. |
| Wyzwalacz | Wykładowca chce odwołać własny opublikowany termin. |

## Scenariusz główny

1. Wykładowca otwiera listę własnych terminów.
2. Wykładowca wybiera aktywny termin i inicjuje jego odwołanie.
3. System weryfikuje sesję, rolę, własność terminu i jego status (FR-02, BR-04).
4. System pozwala podać opcjonalny powód odwołania; obowiązkowość pola pozostaje do potwierdzenia w Q-16.
5. Wykładowca potwierdza odwołanie.
6. System zmienia status terminu na Odwołany i zapisuje powód, jeżeli został podany (FR-14, BR-06).
7. System pobiera wszystkie aktywne zapisy związane z terminem.
8. Dla każdego aktywnego zapisu System ustawia status Anulowany przez prowadzącego (FR-14, BR-06).
9. System ustala kolejny termin tego samego wykładowcy, jeżeli można go jednoznacznie wskazać (Q-15).
10. System zapisuje dla każdego dotkniętego studenta powiadomienie w skrzynce aplikacji (FR-19).
11. System nadaje uprawnionemu studentowi pierwszeństwo do wskazanego terminu przez 24 godziny zegarowe; data graniczna jest zapisana przy powiązanym zapisie (FR-20, BR-11).
12. Student widzi informację o odwołaniu i ewentualnym pierwszeństwie po zalogowaniu.

## Scenariusze alternatywne

- **6a. Brak aktywnych zapisów.** System odwołuje termin, ale nie tworzy powiadomień ani uprawnień pierwszeństwa.
- **9a. Nie znaleziono kolejnego terminu.** System nie przypisuje losowego ani cudzego terminu; szczegółowe zachowanie pozostaje otwarte w Q-15.
- **9b. Najbliższy termin jest pełny.** System nie przekracza limitu i nie odbiera miejsca innemu studentowi; zachowanie pierwszeństwa w tej sytuacji wymaga odpowiedzi Q-15.

## Wyjątki

- **3a.** Termin należy do innego wykładowcy → odmowa bez zmian danych (FR-02, BR-04).
- **3b.** Termin jest już odwołany albo nie jest aktywny → odmowa lub informacja o aktualnym statusie; brak powtórnego powiadomienia.
- **3c.** Sesja wygasła albo użytkownik nie ma roli Wykładowca → odmowa operacji bez zmiany danych.
- **10a.** Błąd zapisu powiadomienia → operacja musi zachować spójność między statusem odwołanego terminu, statusem zapisów i listą powiadomień; szczegóły transakcji do weryfikacji testem.

## Warunki końcowe

- **Sukces:** termin ma status Odwołany; powiązane wcześniejsze aktywne zapisy mają status Anulowany przez prowadzącego; dotknięci studenci mają powiadomienia w aplikacji; data pierwszeństwa jest zapisana, jeśli wskazano termin docelowy.
- **Brak zapisów:** termin odwołany, bez nowych powiadomień i pierwszeństwa.
- **Odmowa:** brak zmian w danych, jeśli użytkownik nie jest właścicielem aktywnego terminu.

## Reguły biznesowe

BR-04 — wykładowca zarządza wyłącznie własnymi terminami; BR-06 — odwołany termin nie jest dostępny, a zapisy mają odrębny status anulowania przez prowadzącego; BR-11 — 24-godzinne pierwszeństwo nie omija limitu miejsc i jest sprawdzane w chwili zapisu.

## Otwarte kwestie

- Q-15 — zachowanie, gdy kolejny termin jest pełny lub nieopublikowany.
- Q-16 — czy powód odwołania jest obowiązkowy i czy odwołanie na mniej niż 2 godziny przed terminem jest dozwolone.

**Powiązania:** [P-04 — Odwołanie konsultacji](../04-procesy/P-04-odwolanie-konsultacji.md), [CR-01 — analiza wpływu](../spotkania/CR-01-analiza-wplywu.md).
