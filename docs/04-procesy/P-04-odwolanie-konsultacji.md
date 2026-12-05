# P-04 — Odwołanie konsultacji i powiadomienie zapisanych studentów (TO-BE)

**Wersja:** 0.1 — nowy proces wynikający z CR-01  
**Właściciel procesu:** Wykładowca  
**Aktorzy / tory:** Wykładowca, System SKW, Student  
**Źródło:** karta zmiany wymagań — zajęcia 8, Temat 4; [CR-01 #45](https://github.com/Grupa-WSPA-3/Projekt/issues/45)

## Cel procesu

Odwołać własny termin konsultacji, jednoznacznie oznaczyć zapisy, powiadomić studentów przez skrzynkę aplikacji oraz — zgodnie z proponowaną regułą CR-01 — przyznać uprawnionym studentom 24-godzinne pierwszeństwo zapisu na kolejny termin tego samego wykładowcy.

## Wyzwalacz i warunki

**Zdarzenie początkowe:** Wykładowca musi odwołać wcześniej opublikowany termin konsultacji.

**Warunki wstępne:**
- Wykładowca jest zalogowany.
- Termin istnieje, ma status Aktywny i należy do tego wykładowcy.
- System może odczytać aktywne zapisy powiązane z terminem.

**Reguły:** FR-02, FR-14, FR-19, FR-20; BR-04, BR-06, BR-11.

## Kroki procesu

| Krok | Tor | Typ zadania | Czynność | Wymagania / reguły |
|---|---|---|---|---|
| P-04.1 | Wykładowca | użytkownika | wybiera własny aktywny termin do odwołania | FR-14 |
| P-04.2 | System SKW | usługi | sprawdza sesję, rolę Wykładowca, własność i status terminu | FR-02, BR-04, BR-06 |
| P-04.3 | Wykładowca | użytkownika | podaje opcjonalny powód i potwierdza odwołanie | Q-16; powód opcjonalny w propozycji |
| P-04.4 | System SKW | usługi | zmienia status terminu na Odwołany i zapisuje podany powód, jeśli został podany | FR-14, BR-06 |
| P-04.5 | System SKW | usługi | pobiera aktywne zapisy powiązane z odwołanym terminem | FR-14, BR-06 |
| P-04.6 | System SKW | usługi | dla każdego aktywnego zapisu ustawia status Anulowany przez prowadzącego | FR-14, BR-06 |
| P-04.7 | System SKW | usługi | wyszukuje najbliższy kolejny termin tego samego wykładowcy i zapisuje go jako cel pierwszeństwa, jeśli reguła Q-15 na to pozwala | FR-20, BR-11, Q-15 |
| P-04.8 | System SKW | usługi | tworzy trwałe powiadomienie w aplikacji dla każdego studenta dotkniętego odwołaniem | FR-19 |
| P-04.9 | Student | użytkownika | wyświetla powiadomienie i informację o pierwszeństwie oraz jego terminie ważności | FR-16, FR-19, FR-20 |
| P-04.10 | System SKW | zdarzenie czasowe | po 24 godzinach przestaje honorować pierwszeństwo; data graniczna jest weryfikowana przy każdej próbie zapisu | FR-20, BR-11 |

## Bramki i ścieżki alternatywne

| Bramka | Pytanie | TAK | NIE |
|---|---|---|---|
| G-01 | Czy użytkownik jest właścicielem aktywnego terminu i ma rolę Wykładowca? | kontynuuj odwołanie | odmów bez zmiany danych |
| G-02 | Czy istnieją aktywne zapisy na terminie? | oznacz każdy zapis jako Anulowany przez prowadzącego i kontynuuj powiadomienia | zakończ po odwołaniu terminu; nie twórz powiadomień ani pierwszeństwa |
| G-03 | Czy można wskazać kolejny termin tego samego wykładowcy? | przypisz cel pierwszeństwa i datę graniczną | nie wskazuj innego terminu automatycznie; zachowaj pytanie Q-15 do rozstrzygnięcia |
| G-04 | Czy od chwili odwołania minęły 24 godziny? | zakończ honorowanie pierwszeństwa | honoruj je wyłącznie dla uprawnionego studenta i wskazanego terminu, z zachowaniem limitu miejsc |

## Wyniki procesu

- termin ma status Odwołany i nie jest dostępny dla nowych zapisów;
- każdy wcześniejszy aktywny zapis ma odrębny status Anulowany przez prowadzącego;
- każdy dotknięty student otrzymuje trwałe powiadomienie w skrzynce aplikacji;
- pierwszeństwo jest ograniczone czasowo do 24 godzin i weryfikowane przez Backend API;
- po upływie okna pierwszeństwo nie jest honorowane;
- operacja odwołania przez osobę nieuprawnioną zostaje odrzucona bez zmiany danych.

## Wyjątki i ograniczenia

1. **Termin cudzy lub już odwołany:** odmowa operacji (FR-02, BR-04, BR-06).
2. **Brak aktywnych zapisów:** termin zostaje odwołany, ale nie powstają powiadomienia ani uprawnienia pierwszeństwa.
3. **Brak kolejnego terminu albo termin pełny:** nie wolno przekroczyć limitu ani odebrać miejsca osobie zapisanej. Dokładna reguła postępowania pozostaje otwarta w Q-15.
4. **Powód odwołania i ograniczenie 2 h:** nie wprowadzamy obowiązkowości powodu ani zakazu odwołania na mniej niż dwie godziny przed terminem bez odpowiedzi klienta (Q-16).
5. **Powiadomienia:** tylko w aplikacji; e-mail i SMS są poza v1.
6. **Wygaśnięcie:** system porównuje aktualny czas z datą pierwszeństwoDo przy próbie zapisu. Nie jest wymagane cykliczne zadanie usuwające uprawnienie.

## Powiązania

- [P-02 — Zarządzanie terminami](P-02-zarzadzanie-terminami.md)
- [UC-08 — Odwołaj termin](../05-przypadki-uzycia/UC-08-odwolaj-termin.md)
- [UC-03 — Zapisz się na konsultację](../05-przypadki-uzycia/UC-03-zapisz-sie-na-konsultacje.md)
- [Wymagania](../03-wymagania.md)
- [Analiza wpływu CR-01](../spotkania/CR-01-analiza-wplywu.md)
