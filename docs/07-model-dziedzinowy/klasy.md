# Model dziedzinowy SKW — kandydaci i diagram klas

**Wersja robocza:** 0.3 — ujednolicona z wymaganiami i CR-01  
**Źródła:** słownik dziedzinowy 0.3, wymagania 0.3, przypadki użycia UC-01…UC-08 oraz karta zmiany CR-01 (Temat 4).  
**Uwaga:** elementy pierwszeństwa i powiadomień są modelowane jako proponowane rozszerzenie CR-01; wymagają potwierdzenia zespołu i odpowiedzi na Q-15/Q-16.

## 1. Tabela kandydatów na klasy

| Kandydat ze słownika / wymagań | Decyzja | Uzasadnienie |
|---|---|---|
| Konto użytkownika | **Klasa** | Trwały byt rozpoznawany przez system; posiada dane konta i jedną podstawową rolę. |
| Student | **Odrzucony jako osobna klasa** | To rola konta, a nie odrębny byt z własnym cyklem życia w aktualnym zakresie. |
| Wykładowca | **Odrzucony jako osobna klasa** | To rola konta; własność terminów wynika z relacji konta z terminem. |
| Administrator | **Odrzucony jako osobna klasa** | To rola konta. |
| Rola | **Enumeracja / atrybut** | Zbiór wartości Student, Wykładowca, Administrator; nie wymaga osobnego obiektu w tym modelu. |
| Termin konsultacji | **Klasa** | Główny byt domenowy z czasem, limitem, statusem i właścicielem. |
| Zapis | **Klasa asocjacyjna** | Łączy konto studenta z terminem; ma własny status, datę utworzenia i atrybut pierwszeństwa. |
| Status terminu | **Enumeracja / atrybut** | W obecnym zakresie wartości: Aktywny, Odwołany. |
| Status zapisu | **Enumeracja / atrybut** | Rozróżnia zapis aktywny, anulowany przez studenta i anulowany przez prowadzącego. |
| Limit miejsc | **Atrybut** | Liczba określająca pojemność terminu; nie ma samodzielnej tożsamości. |
| Wolne miejsca / dostępność terminu | **Atrybut wyliczany / pojęcie** | Wynik limitu minus liczba aktywnych zapisów; nie przechowujemy jako niezależnej klasy. |
| Powód odwołania | **Atrybut opcjonalny** | Opisuje konkretne odwołanie terminu; jego obowiązkowość pozostaje otwarta w Q-16. |
| Pierwszeństwo do | **Atrybut opcjonalny** | Data i czas końca 24-godzinnego okna dla studenta, którego zapis odwołał prowadzący. |
| Termin priorytetowy | **Asocjacja opcjonalna** | Wskazuje termin, którego dotyczy pierwszeństwo; sposób wyboru przy pełnym/brakującym terminie pozostaje do rozstrzygnięcia w Q-15. |
| Powiadomienie | **Klasa** | Trwały obiekt w skrzynce aplikacji, z odbiorcą, treścią, datą i statusem odczytu. Nie oznacza e-mail/SMS. |
| Status powiadomienia | **Enumeracja / atrybut** | Wartości Nieodczytane i Odczytane wystarczają do widoku skrzynki. |
| Lista zapisów | **Odrzucony jako klasa** | Jest widokiem/rezultatem zapytania o obiekty Zapis, a nie niezależnym bytem domenowym. |
| Wyszukiwarka konsultacji | **Odrzucona jako klasa** | To funkcja / operacja systemu; kryteria wyszukiwania są parametrami zapytania. |
| Konflikt terminów | **Odrzucony jako klasa** | To wynik walidacji lub sytuacja biznesowa, a nie trwały obiekt w obecnym zakresie. |
| Uwierzytelnienie / sesja | **Odrzucone jako klasy domenowe** | Są mechanizmem technicznym i elementem kontroli dostępu, nie pojęciem domenowym tego modelu. |
| Powiadomienie e-mail/SMS | **Odrzucone z v1** | Karta projektu wyłącza automatyczną pocztę i SMS; CR-01 jest realizowane w aplikacji. |
| Plan zajęć / kalendarz zewnętrzny | **Odrzucony z v1** | Integracje pozostają poza zakresem. |

W tabeli znajduje się ponad 15 kandydatów, a każdy ma decyzję i uzasadnienie.

## 2. Diagram klas

Diagram jest modelem pojęciowym, nie schematem bazy danych. Nie zawiera identyfikatorów, kluczy obcych, klas interfejsu ani metod technicznych.

```mermaid
classDiagram
    direction LR

    class KontoUzytkownika {
        +String imie
        +String nazwisko
        +String email
        +Boolean aktywne
        +Rola rola
    }

    class TerminKonsultacji {
        +DateTime poczatek
        +DateTime koniec
        +Integer limitMiejsc
        +StatusTerminu status
        +String powodOdwolania
    }

    class Zapis {
        +DateTime utworzono
        +StatusZapisu status
        +DateTime pierwszenstwoDo
    }

    class Powiadomienie {
        +DateTime utworzono
        +String tresc
        +StatusPowiadomienia status
    }

    class Rola {
        <<enumeration>>
        Student
        Wykladowca
        Administrator
    }

    class StatusTerminu {
        <<enumeration>>
        Aktywny
        Odwolany
    }

    class StatusZapisu {
        <<enumeration>>
        Aktywny
        AnulowanyPrzezStudenta
        AnulowanyPrzezProwadzacego
    }

    class StatusPowiadomienia {
        <<enumeration>>
        Nieodczytane
        Odczytane
    }

    KontoUzytkownika "1" --> "0..*" TerminKonsultacji : prowadzi
    KontoUzytkownika "1" --> "0..*" Zapis : dokonuje
    TerminKonsultacji "1" --> "0..*" Zapis : obejmuje
    Zapis "0..*" --> "0..1" TerminKonsultacji : wskazujeTerminPriorytetowy
    KontoUzytkownika "1" --> "0..*" Powiadomienie : otrzymuje
    TerminKonsultacji "1" --> "0..*" Powiadomienie : powoduje
    Zapis "0..1" --> "0..*" Powiadomienie : jestPowodem
```

## 3. Ograniczenia i decyzje modelu

1. **Zapis jest klasą asocjacyjną** między KontemUżytkownika w roli Student a TerminKonsultacji. Ma własny status, datę utworzenia i może przechowywać koniec pierwszeństwa.
2. **Powiadomienie jest trwałe, ale wyłącznie aplikacyjne.** Jest przypisane odbiorcy i zdarzeniu odwołania; nie modelujemy dostawcy SMTP ani SMS.
3. **Pierwszeństwo nie omija limitu miejsc.** Backend nadal sprawdza BR-02 i FR-08 w momencie zapisu.
4. **Termin priorytetowy jest relacją opcjonalną.** Wyznaczenie terminu, jeśli najbliższy jest pełny albo nieopublikowany, wymaga odpowiedzi Q-15.
5. **Powód odwołania jest opcjonalny** w modelu do czasu odpowiedzi Q-16. Nie zakładamy obowiązku podania powodu ani zakazu odwołania na mniej niż 2 godziny.
6. Rola Student/Wykładowca/Administrator jest atrybutem konta, nie trzema oddzielnymi klasami.
7. Dostępność i liczba wolnych miejsc są wyliczane z limitu oraz aktywnych zapisów, aby nie utrzymywać dwóch sprzecznych źródeł prawdy.

## 4. Powiązania

- [Słownik dziedzinowy](../02-slownik.md)
- [Wymagania](../03-wymagania.md)
- [Przypadki użycia](../05-przypadki-uzycia/README.md)
- [Analiza wpływu CR-01](https://github.com/Grupa-WSPA-3/Projekt/issues/45)
- [Macierz śledzenia](../macierz-sledzenia.md)

**Do potwierdzenia:** Q-15 — wybór terminu priorytetowego; Q-16 — obowiązkowość powodu i ograniczenie czasowe odwołania.
