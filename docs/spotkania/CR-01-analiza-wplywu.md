# CR-01 — analiza wpływu zmiany wymagań

**Projekt:** SKW — System obsługi konsultacji wykładowców  
**Źródło:** „Karty zmiany wymagań — zajęcia 8”, Temat 4  
**Zgłaszający:** Kierownik dziekanatu  
**Data analizy:** 2026-12-05  
**Issue:** [#45 — CR-01](https://github.com/Grupa-WSPA-3/Projekt/issues/45)  
**Pytania do klienta:** [Q-15 / #46](https://github.com/Grupa-WSPA-3/Projekt/issues/46), [Q-16 / #47](https://github.com/Grupa-WSPA-3/Projekt/issues/47)

## 1. Treść zgłoszenia

> „Często wykładowca odwołuje konsultacje, a studenci dowiadują się na korytarzu. Chcemy, żeby przy odwołaniu terminu system sam zawiadamiał zapisanych, a oni mieli pierwszeństwo zapisu na najbliższy kolejny termin tego wykładowcy przez 24 godziny.”

Uzasadnienie biznesowe z karty: skargi studentów w ankietach oraz ręczne telefoniczne informowanie zapisanych przez dziekanat.

## 2. Analiza wpływu — przejście po macierzy

| Warstwa / artefakt | Stan przed zmianą | Wpływ CR-01 | Planowana aktualizacja |
|---|---|---|---|
| Potrzeby | N-01…N-10; brak jawnej potrzeby powiadomienia po odwołaniu i odtworzenia możliwości zapisu | nowa potrzeba N-11 | `docs/03-wymagania.md` |
| Wymagania funkcjonalne | FR-14 opisuje odwołanie terminu i aktualizację powiązanych zapisów; FR-16 pokazuje status | FR-14 doprecyzować o powiadomienie i status „Anulowany przez prowadzącego”; dodać FR-19 powiadomienie i FR-20 pierwszeństwo | `docs/03-wymagania.md` |
| Reguły biznesowe | BR-02 limit miejsc; BR-06 anulowany termin i status powiązanych zapisów; brak okna pierwszeństwa | dodać BR-11: pierwszeństwo przez 24 godziny, bez omijania limitu i bez odbierania istniejącego zapisu | `docs/03-wymagania.md` |
| Historyjki | US-05 zarządzanie terminami; US-03 zapis na konsultację | doprecyzować US-03 o pierwszeństwo; dodać US-08 dla odwołania przez wykładowcę | `docs/03-wymagania.md` |
| Procesy | P-02 obejmuje tworzenie/edycję/odwołanie i ogólną aktualizację statusu | osobny P-04: kontrola właściciela, odwołanie, statusy zapisów, wybór kolejnego terminu, powiadomienia i 24-godzinne okno | `docs/04-procesy/P-04-odwolanie-konsultacji.*`, indeks procesów |
| Przypadki użycia | UC-05 obejmuje anulowanie jako alternatywę; UC-03 nie zna priorytetu | dodać UC-08 „Odwołaj termin”; dopisać do UC-03 ścieżkę priorytetową | `docs/05-przypadki-uzycia/` |
| Model dziedzinowy | Termin i Zapis mają podstawowe statusy; brak trwałego powiadomienia | `Termin.powódOdwołania`, `Zapis.pierwszeństwoDo`, opcjonalne wskazanie terminu priorytetowego, `Powiadomienie` w skrzynce aplikacji | `docs/07-model-dziedzinowy/klasy.md`, `stany.md`, `sekwencje.md`, `operacje.md` |
| Architektura C4 | SPA, Backend API, baza relacyjna; brak zewnętrznych systemów w v1 | SPA pokazuje powiadomienia; Backend tworzy je i egzekwuje czas pierwszeństwa; DB zapisuje powiadomienia i datę graniczną | `docs/06-architektura/kontekst.md`, `kontenery.md` |
| ADR | ADR-002 modularny monolit, ADR-003 MAKE są propozycjami | decyzja o trwałym powiadomieniu w bazie i walidacji `pierwszeństwoDo` po stronie Backend API | nowy ADR-004 |
| Słownik | „Powiadomienie” opisane ogólnie jako komunikat ekranowy | doprecyzować jako trwałe powiadomienie wewnątrz aplikacji; nie utożsamiać z e-mail/SMS | `docs/02-slownik.md` |
| Karta projektu | odwołanie terminu jest w IN; automatyczne e-mail/SMS w OUT | dopisać powiadomienie wewnątrz aplikacji i pierwszeństwo; e-mail/SMS nadal OUT | `docs/01-karta-projektu.md` |
| Ryzyka | R-01…R-12 | nowe ryzyko nieprawidłowego wyznaczenia terminu priorytetowego lub błędu granicy 24 h | `docs/13-ryzyka.md` |
| Testy | katalog ogólny dla FR/BR istniejących | przypadki tuż przed, na granicy i po 24 h; uprawniony/nieuprawniony student; pełny termin i limit miejsc | `docs/11-plan-testow/README.md` |
| Śledzenie | macierz FR-01…FR-18, BR-01…BR-10 | FR-19/20, BR-11 i kolumna „Klasa / stan” | `docs/macierz-sledzenia.md` |
| Wersjonowanie | brak CHANGELOG.md; brak opublikowanego v0.5 w Releases | dodać CHANGELOG, sekcję [Nieopublikowane] i [0.5], link Compare; nie tworzyć fałszywego tagu | `/CHANGELOG.md` |

## 3. Pytania do klienta (maksymalnie dwa)

1. **Q-15:** Co zrobić, jeżeli najbliższy kolejny termin tego samego wykładowcy jest już pełny albo nie został jeszcze opublikowany? Czy pierwszeństwo dotyczy wyłącznie najbliższego terminu, czy pierwszego kolejnego z wolnym miejscem?
2. **Q-16:** Czy powód odwołania jest obowiązkowy? Czy wykładowca może odwołać termin na mniej niż 2 godziny przed jego rozpoczęciem?

Odpowiedzi pozostają otwarte. Nie wpisujemy ich w imieniu klienta.

## 4. Decyzja zespołu — propozycja do akceptacji

**Rekomendacja: przyjąć po negocjacji i doprecyzowaniu.**

- Powiadomienia realizować jako trwałe powiadomienia wewnątrz aplikacji, widoczne po zalogowaniu.
- Nie dodawać e-mail/SMS do v1 — pozostają poza zakresem projektu.
- Okno pierwszeństwa przyjąć jako 24 godziny zegarowe od skutecznego zarejestrowania odwołania i utworzenia powiadomień.
- W pierwszeństwie uczestniczą tylko studenci, których aktywne zapisy zostały anulowane przez prowadzącego.
- Pierwszeństwo nie omija limitu miejsc, nie tworzy zapisu automatycznie i nie odbiera miejsca osobie już zapisanej.
- Termin graniczny jest sprawdzany przez Backend API przy każdej próbie zapisu; po upływie 24 h pierwszeństwo nie jest honorowane.
- Powód odwołania pozostawić opcjonalny do czasu odpowiedzi na Q-16; nie wprowadzać reguły „minimum 2 godziny”.
- Jeżeli kolejny termin nie istnieje albo jest pełny, system nie powinien tworzyć fikcyjnej rezerwacji ani przekraczać limitu; szczegółową obsługę rozstrzygnąć po Q-15.

**Priorytet proponowanych wymagań:** Should — istotna wartość biznesowa, lecz zmiana nie może osłabić atomowej kontroli limitu (BR-02 / FR-08).

**Zakres:** mieści się w granicach systemu SKW jako funkcja aplikacji webowej; wymaga rozszerzenia v1 w zakresie trwałych powiadomień aplikacyjnych. Nie wymaga zewnętrznej poczty.

## 5. Koszt i ryzyko wdrożenia

Szacunek zespołu do planowania: około 12–15 artefaktów lub sekcji dokumentacyjnych. Największe ryzyko dotyczy nie samego komunikatu, ale jednoznacznego wskazania terminu objętego pierwszeństwem oraz spójnego egzekwowania granicy 24 h z zachowaniem limitu miejsc. Wpływ na implementację: dodatkowy zapis powiadomienia i pole daty granicznej; bez osobnego zewnętrznego serwera.

## 6. Właściciele prac — propozycja zgodna z podziałem ról w karcie projektu

| Obszar | Osoba proponowana |
|---|---|
| koordynacja, CR-01, wymagania i śledzenie | @mtwspa |
| model dziedzinowy, sekwencje, architektura | @Hryak123 |
| słownik, przypadki użycia, dokumentacja | @miumeowww |
| kryteria akceptacji i testy 24 h | @semenukalina89-maker |

Podział jest propozycją organizacyjną z karty projektu, nie potwierdzeniem wykonania zadań przez wskazane osoby.

## 7. Kontrola procesu zmiany

1. Issue CR-01 utworzone: [#45](https://github.com/Grupa-WSPA-3/Projekt/issues/45). Repozytorium nie miało etykiety `zmiana`; dostępna tymczasowa etykieta to `wymagania`. Utworzenie etykiety wymaga ręcznej czynności w GitHub.
2. Niniejsza analiza wpływu przechodzi macierz od potrzeb do testów i architektury.
3. Rekomendacja: przyjąć po negocjacji; pytania Q-15 i Q-16 otwarte.
4. Aktualizacje będą wprowadzone w osobnej gałęzi i PR z `Closes #45`.
5. CHANGELOG zostanie dodany w PR; ADR-004 opisze wybór rozwiązania.

## 8. Ograniczenia dowodowe

Karta zmiany z materiałów zajęć jest źródłem scenariusza klienta dla ćwiczenia. W repozytorium nie ma potwierdzonego protokołu rzeczywistego wywiadu ani odpowiedzi na Q-15/Q-16. Dlatego rekomendacja jest decyzją projektową do akceptacji zespołu, a nie potwierdzonym uzgodnieniem z kierownikiem dziekanatu.