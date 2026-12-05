# Przypadki użycia — aktorzy, historyjki i katalog PU

**Wersja pakietu:** M1 / 0.5 + CR-01 (zmiana w trakcie przeglądu)  
**Status:** katalog bazowy M1 rozszerzony o UC-08; CR-01 wymaga niezależnego review i odpowiedzi na Q-15/Q-16.

## Aktorzy

Aktorzy diagramu PU są zgodni z aktorami na diagramie kontekstu C4 L1 (docs/06-architektura/kontekst.md). W v1 nie pokazujemy aktorów-systemów zewnętrznych, ponieważ integracje SSO, poczty i planu zajęć pozostają poza zakresem.

| Aktor | Odpowiedzialność | Historyjki |
|---|---|---|
| Student | przegląda konsultacje, wyszukuje terminy, zapisuje się i anuluje własny zapis | US-01, US-02, US-03, US-04 |
| Wykładowca | zarządza własnymi terminami, przegląda listy zapisów i odwołuje własny termin | US-01, US-05, US-06, US-08 |
| Administrator | zarządza aktywnością kont i przypisaniem ról | US-01, US-07 |

## Diagram przypadków użycia

![Diagram przypadków użycia SKW](diagram-pu.svg)

- Źródło edytowalne PlantUML: [diagram-pu.puml](diagram-pu.puml)
- Eksport SVG: [diagram-pu.svg](diagram-pu.svg)

UC-01 „Zaloguj się” jest osobnym celem użytkownika. Pozostałe chronione przypadki użycia zakładają aktywną sesję; logowania nie modelujemy jako relacji <<include>> do każdego PU. Diagram nie zawiera relacji <<include>> ani <<extend>>, ponieważ obecny zakres nie wymaga potwierdzonego wspólnego lub warunkowego zachowania, które należałoby w ten sposób wydzielić.

## Mapowanie aktor → historyjka → PU

| Aktor | Historyjka | Cel użytkownika | Przypadek użycia | Powiązane FR |
|---|---|---|---|---|
| Student | US-01 | zalogować się i uzyskać dostęp zgodny z rolą | UC-01 — Zaloguj się | FR-01, FR-02 |
| Student | US-02 | znaleźć przyszłą konsultację i sprawdzić szczegóły | UC-02 — Przeglądaj i wyszukaj konsultacje | FR-03, FR-04, FR-05, FR-06 |
| Student | US-03 | zarezerwować dostępne miejsce i wykorzystać przysługujące pierwszeństwo, jeśli jest ważne | UC-03 — Zapisz się na konsultację | FR-07, FR-08, FR-09, FR-17, FR-18, FR-20 |
| Student | US-04 | anulować własny zapis | UC-04 — Anuluj własny zapis | FR-10, FR-16 |
| Wykładowca | US-01 | zalogować się i uzyskać dostęp zgodny z rolą | UC-01 — Zaloguj się | FR-01, FR-02 |
| Wykładowca | US-05 | utrzymywać aktualną ofertę własnych konsultacji | UC-05 — Zarządzaj własnymi terminami | FR-11, FR-12 |
| Wykładowca | US-06 | przygotować się do konsultacji, przeglądając listę zapisów | UC-06 — Wyświetl listę zapisów | FR-13 |
| Wykładowca | US-08 | odwołać własny termin, powiadomić zapisanych i uruchomić pierwszeństwo | UC-08 — Odwołaj termin | FR-14, FR-19, FR-20 |
| Administrator | US-01 | zalogować się i uzyskać dostęp zgodny z rolą | UC-01 — Zaloguj się | FR-01, FR-02 |
| Administrator | US-07 | zarządzać kontami i rolami | UC-07 — Zarządzaj kontami i rolami | FR-15 |

## Katalog przypadków użycia

| ID | Przypadek użycia | Aktor główny | Powiązane FR | Proces |
|---|---|---|---|---|
| UC-01 | Zaloguj się | Student / Wykładowca / Administrator | FR-01, FR-02 | warunek wejściowy dla operacji chronionych |
| UC-02 | Przeglądaj i wyszukaj konsultacje | Student | FR-03, FR-04, FR-05, FR-06 | P-01.1–P-01.4 |
| UC-03 | Zapisz się na konsultację | Student | FR-07, FR-08, FR-09, FR-17, FR-18 | P-01.4–P-01.13 |
| UC-04 | Anuluj własny zapis | Student | FR-10, FR-16 | P-03.1–P-03.6 |
| UC-05 | Zarządzaj własnymi terminami | Wykładowca | FR-11, FR-12 | P-02.1–P-02.7 |
| UC-06 | Wyświetl listę zapisów | Wykładowca | FR-13 | P-02.1–P-02.3, P-02.8 |
| UC-07 | Zarządzaj kontami i rolami | Administrator | FR-15 | poza P-01…P-03; osobny proces administracyjny nie jest jeszcze modelowany |
| UC-08 | Odwołaj termin | Wykładowca | FR-14, FR-19, FR-20 | P-04.1–P-04.10 |

## Scenariusze szczegółowe

Materiały na zajęcia 8 wymagają 3–5 scenariuszy według wzoru z części F. Przygotowano pięć:

1. [UC-02 — Przeglądaj i wyszukaj konsultacje](UC-02-przegladaj-i-wyszukaj-konsultacje.md)
2. [UC-03 — Zapisz się na konsultację](UC-03-zapisz-sie-na-konsultacje.md)
3. [UC-04 — Anuluj własny zapis](UC-04-anuluj-wlasny-zapis.md)
4. [UC-05 — Zarządzaj własnymi terminami](UC-05-zarzadzaj-wlasnymi-terminami.md)
5. [UC-06 — Wyświetl listę zapisów](UC-06-wyswietl-liste-zapisow.md)
6. [UC-08 — Odwołaj termin](UC-08-odwolaj-termin.md) — dodatkowy scenariusz wprowadzony przez CR-01; pięć pierwotnych scenariuszy M1 pozostaje częścią pakietu bazowego.

Scenariusze opisują cele aktorów, a nie ekrany ani kliknięcia. Każdy obejmuje przepływ główny, alternatywy, wyjątki, warunki końcowe, powiązane BR i otwarte kwestie. Otwarte pytania (np. Q-03 dotyczące terminu anulowania zapisu) pozostają nierozstrzygnięte; dokumentacja nie zakłada odpowiedzi klienta.

## Pokrycie historyjek i wymagań Must

| Historyjka | Must FR | PU |
|---|---|---|
| US-01 | FR-01, FR-02 | UC-01 |
| US-02 | FR-03 | UC-02; FR-04…FR-06 są Should i zawarte w tym samym celu wyszukania konsultacji |
| US-03 | FR-07, FR-08, FR-09, FR-17, FR-18, FR-20 | UC-03 |
| US-04 | FR-10 | UC-04 |
| US-05 | FR-11, FR-12 | UC-05 |
| US-06 | brak Must (Should) | UC-06 |
| US-07 | brak Must (Should) | UC-07 |
| US-08 | brak Must (Should); FR-14, FR-19 i FR-20 mają proponowany priorytet Should | UC-08 |

Wszystkie wymagania Must mają co najmniej jeden cel PU. Nie każde FR wymaga osobnego PU: filtrowanie, szczegóły terminu, alternatywy edycji i anulowania są częścią większych celów aktorów.

## Zakres poza v1

Nie modelujemy integracji SSO, powiadomień e-mail/SMS, wideokonferencji, płatności, synchronizacji z planem zajęć ani rezerwacji cyklicznych. CR-01 dodaje trwałe powiadomienia wewnątrz aplikacji, nie zewnętrzną pocztę.
