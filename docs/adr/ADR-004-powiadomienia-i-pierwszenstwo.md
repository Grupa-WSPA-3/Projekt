# ADR-004: Powiadomienia aplikacyjne i 24-godzinne pierwszeństwo po odwołaniu konsultacji

**Status:** propozycja do przeglądu i zatwierdzenia przez zespół  
**Data:** 2026-12-05  
**Źródło:** CR-01, karta zmiany wymagań — zajęcia 8, Temat 4  
**Issue:** [#45 — CR-01](https://github.com/Grupa-WSPA-3/Projekt/issues/45)

## Kontekst

Wykładowca może odwołać własny termin konsultacji, na który zapisali się studenci. Karta zmiany CR-01 wskazuje, że studenci powinni być informowani o odwołaniu przez system i mieć pierwszeństwo zapisu na kolejny termin tego samego wykładowcy przez 24 godziny.

Aktualny projekt SKW jest aplikacją webową składającą się z SPA, Backend API i relacyjnej bazy danych. Integracje z SMTP, e-mail, SMS, SSO i planem zajęć pozostają poza v1. Jednocześnie limit miejsc musi być egzekwowany atomowo przy zapisie (FR-08, NFR-05, BR-02).

Szczegóły zmiany: [analiza wpływu CR-01](../spotkania/CR-01-analiza-wplywu.md).

## Rozważane opcje

1. **E-mail/SMS z zewnętrzną usługą powiadomień.** Daje wiadomość poza aplikacją, ale wymaga integracji, danych kontaktowych, dostawcy i dodatkowej infrastruktury. Jest sprzeczne z obecnym OUT dla v1.
2. **Powiadomienie tylko jako komunikat chwilowy w interfejsie.** Jest łatwe do pokazania, ale student może go nie zobaczyć, a informacja nie pozostaje dostępna po zamknięciu widoku.
3. **Trwałe powiadomienie w skrzynce aplikacji.** Backend zapisuje powiadomienie w relacyjnej bazie, a SPA pokazuje je po zalogowaniu. Nie wymaga zewnętrznego dostawcy.
4. **Automatyczny zapis studenta na następny termin.** Zdejmuje dodatkowy krok, ale może zająć miejsce bez świadomej decyzji studenta i wymagałby rozstrzygnięcia wyboru terminu, zgód oraz konfliktów. Karta mówi o pierwszeństwie, nie o automatycznym zapisie.

## Decyzja proponowana

Rekomendujemy **opcję 3 — trwałe powiadomienie w aplikacji**, oraz jawne, czasowe uprawnienie do pierwszeństwa w operacji zapisu. Status tego ADR pozostaje „propozycja”, dopóki zespół go nie zatwierdzi.

- Przy odwołaniu aktywnego terminu Backend API ustawia status terminu na **Odwołany**.
- Każdy wcześniejszy aktywny zapis otrzymuje odrębny status **Anulowany przez prowadzącego** (nie jest tożsamy z anulowaniem przez studenta).
- Dla każdego dotkniętego studenta system zapisuje trwałe powiadomienie aplikacyjne.
- Dla uprawnionego zapisu zapisywany jest termin końca okna 24 h: `Zapis.pierwszeństwoDo`.
- Jeżeli można wskazać termin priorytetowy tego samego wykładowcy, powiązanie zapisu z tym terminem zostaje zachowane. Zasada, gdy najbliższy termin jest pełny albo nieopublikowany, pozostaje otwarta w Q-15.
- Przy każdej próbie zapisu Backend API sprawdza aktualny czas, wskazany termin, rolę, brak duplikatu i dostępność. Kontrola limitu miejsc pozostaje atomowa. Pierwszeństwo **nie** przekracza limitu i nie odbiera miejsca osobie już zapisanej.
- Po upływie 24 godzin uprawnienie nie jest honorowane. Nie jest wymagane cykliczne zadanie wygaszające — wystarcza porównanie czasu w chwili zapisu.
- Powód odwołania przechowujemy jako opcjonalny atrybut `Termin.powódOdwołania` do czasu odpowiedzi na Q-16. Nie wprowadzamy bez dowodu obowiązku podania przyczyny ani zakazu odwołania na mniej niż dwie godziny przed terminem.
- E-mail i SMS nie są dodawane do v1.

## Konsekwencje

### Korzyści

- Powiadomienie pozostaje dostępne po zalogowaniu, a nie tylko jako chwilowy toast.
- Nie powstaje zależność od dostawcy SMTP/SMS.
- Wymagania, proces i model mogą rozróżnić przyczynę anulowania.
- Reguła 24 h jest jawna i sprawdzana w momencie zapisu.
- Wspólny backend może zachować atomowość operacji zapisu i kontrolę limitu.

### Koszty i ryzyka

- Wymagane są trwała klasa Powiadomienie, relacja do odbiorcy i zdarzenia, skrzynka UI oraz przechowywanie statusu odczytu.
- Operacja odwołania musi spójnie zmienić status terminu, statusy zapisów i utworzyć powiadomienia.
- Niejasny wybór terminu priorytetowego może prowadzić do różnych interpretacji; wymaga odpowiedzi Q-15.
- Granica 24 h, strefa czasowa i współbieżność muszą być objęte testami.
- Nie rozstrzygnięto jeszcze obowiązkowości powodu i ograniczenia 2 h (Q-16).

## Powiązane wymagania i artefakty

- N-11, FR-14, FR-19, FR-20, BR-06, BR-11
- US-03, US-08; UC-03, UC-08
- P-04: odwołanie, statusy, powiadomienia i timer PT24H
- Model: `KontoUzytkownika`, `TerminKonsultacji`, `Zapis`, `Powiadomienie`; stany Terminu i Zapisu
- C4 L1 / L2: SPA prezentuje skrzynkę, Backend API tworzy powiadomienia i sprawdza pierwszeństwo, baza przechowuje powiadomienia i datę graniczną
- Testy TC-16…TC-23
- Pytania: [Q-15 #46](https://github.com/Grupa-WSPA-3/Projekt/issues/46), [Q-16 #47](https://github.com/Grupa-WSPA-3/Projekt/issues/47)

## Zatwierdzenie

- **Decyzja zespołu:** oczekuje na review.
- **Decydujący:** zespół SKW.
- **Data zatwierdzenia:** nie ustalono.
- **Implementacja:** nie jest zatwierdzana przez sam fakt dodania niniejszego ADR do gałęzi.
