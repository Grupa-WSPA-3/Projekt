# Diagramy sekwencji — SKW

Uczestnicy odpowiadają kontenerom C4 L2 i aktorom C4 L1: Student / Wykładowca, SPA, Backend API, Baza danych. Komunikaty UI → API opisują operacje systemu, a nie kliknięcia, zapytania SQL ani ścieżki HTTP.

## 1. Student zapisuje się na termin — z uwzględnieniem pierwszeństwa

**PU:** UC-03 „Zapisz się na konsultację”  
**Aktor:** Student  
**Reguły:** FR-07…FR-09, FR-18, proponowane FR-20 / BR-11, istniejące BR-02 / BR-03 / BR-10.

```mermaid
sequenceDiagram
    actor Student
    participant SPA
    participant API as Backend API
    participant DB as Baza danych

    Student->>SPA: Wybiera termin i zatwierdza zapis
    SPA->>API: utworzZapis(termin, konto)
    API->>DB: Odczytaj termin, zapis i uprawnienie pierwszeństwa
    DB-->>API: Dane terminu, istniejący zapis, pierwszeństwoDo
    API->>API: Sprawdź rolę, status, datę, duplikat i dostępność

    alt Student ma ważne pierwszeństwo do tego terminu
        API->>API: Zweryfikuj pierwszeństwoDo > teraz
        API->>DB: Atomowo sprawdź limit i utwórz zapis
        alt Miejsce nadal dostępne
            DB-->>API: Zapis utworzony
            API-->>SPA: Wynik pozytywny — zapis z pierwszeństwem
            SPA-->>Student: Potwierdzenie i informacja o pierwszeństwie
        else Brak miejsca
            API-->>SPA: Odmowa — limit osiągnięty
            SPA-->>Student: Komunikat o braku miejsca
        end
    else Brak pierwszeństwa lub okno 24 h minęło
        API->>DB: Sprawdź zwykłą dostępność i limit atomowo
        alt Jest wolne miejsce i brak duplikatu
            API->>DB: Zapisz aktywny zapis
            DB-->>API: Zapis utworzony
            API-->>SPA: Wynik pozytywny — zwykły zapis
            SPA-->>Student: Potwierdzenie zapisu
        else Brak miejsca lub aktywny duplikat
            API-->>SPA: Odmowa — termin pełny lub zapis już istnieje
            SPA-->>Student: Komunikat o przyczynie odmowy
        end
    end
```

**Uwaga do implementacji:** ważne pierwszeństwo nie jest osobną kolejką i nie zwalnia z kontroli limitu. Operacja ma zachować atomowość wymaganą przez FR-08 / NFR-05. Reguła wyboru terminu, jeśli najbliższy jest pełny albo nieopublikowany, pozostaje otwarta w Q-15.

## 2. Wykładowca odwołuje termin — powiadomienia i pierwszeństwo

**PU:** UC-08 „Odwołaj termin” (propozycja CR-01)  
**Aktor:** Wykładowca  
**Reguły:** FR-02, FR-14, proponowane FR-19 / FR-20 / BR-11.

```mermaid
sequenceDiagram
    actor Lecturer as Wykładowca
    participant SPA
    participant API as Backend API
    participant DB as Baza danych
    actor Student

    Lecturer->>SPA: Wybiera własny termin do odwołania
    SPA->>API: odwolajTermin(termin, powod)
    API->>DB: Odczytaj termin, właściciela i aktywne zapisy
    DB-->>API: Dane terminu i lista aktywnych zapisów

    alt Termin należy do wykładowcy i jest aktywny
        API->>DB: Zmień status terminu na Odwołany
        loop Dla każdego aktywnego zapisu na terminie
            API->>DB: Zmień status na AnulowanyPrzezProwadzacego
            API->>DB: Zapisz powiadomienie dla studenta
            API->>DB: Zapisz pierwszeństwoDo = teraz + 24 h
        end
        API->>DB: Wskaż kolejny termin tego samego wykładowcy, jeśli istnieje
        DB-->>API: Termin docelowy lub brak wyniku
        API-->>SPA: Potwierdzenie odwołania i liczba powiadomień
        SPA-->>Lecturer: Potwierdzenie operacji
        API-->>SPA: Powiadomienie dostępne w skrzynce aplikacji
        SPA-->>Student: Informacja o nowym powiadomieniu po zalogowaniu
        Student->>SPA: Otwiera listę powiadomień
        SPA->>API: pobierzMojePowiadomienia()
        API->>DB: Odczytaj powiadomienia odbiorcy
        DB-->>API: Lista powiadomień i dane pierwszeństwa
        API-->>SPA: Powiadomienia
        SPA-->>Student: Informacja o odwołaniu i oknie 24 h
    else Termin nie należy do wykładowcy lub jest już odwołany
        API-->>SPA: Odmowa bez zmiany danych
        SPA-->>Lecturer: Komunikat o braku uprawnień lub nieaktualnym statusie
    end
```

Powiadomienia są zapisywane wewnątrz aplikacji w tej samej operacji biznesowej. Sekwencja nie zawiera e-mail, SMS ani zewnętrznego systemu powiadomień. Okno 24 h jest egzekwowane przez porównanie czasu w Backend API; nie wymaga osobnego procesu usuwającego uprawnienie.

## 3. Powiązania z C4 i wymaganiami

- C4 L1: [kontekst SKW](../06-architektura/kontekst.md)
- C4 L2: [kontenery SKW](../06-architektura/kontenery.md)
- Wymagania: [FR / BR](../03-wymagania.md)
- Zmiana: [CR-01 — analiza wpływu](https://github.com/Grupa-WSPA-3/Projekt/issues/45)
