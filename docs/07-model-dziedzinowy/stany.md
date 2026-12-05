# Diagramy stanów — Termin konsultacji i Zapis

**Zakres:** stany wynikające z FR-10, FR-14, BR-06 i karty zmiany CR-01.  
**Uwaga:** CR-01 jest równolegle opracowywana na osobnej gałęzi; wartości pochodzące z niej są propozycją do zatwierdzenia.

## 1. Stany terminu konsultacji

```mermaid
stateDiagram-v2
    [*] --> Aktywny : utworzTermin [FR-11, BR-01]
    Aktywny --> Odwolany : odwolajTermin [właściciel = prowadzący; FR-14, BR-04, BR-06]
```

| Przejście | Zdarzenie | Warunek / strażnik | Aktor / inicjator | Podstawa |
|---|---|---|---|---|
| brak → Aktywny | utworzenie terminu | termin ma poprawny zakres czasu i początek w przyszłości | Wykładowca | FR-11, BR-01 |
| Aktywny → Odwołany | odwołanie terminu | zalogowany użytkownik jest właścicielem terminu; termin jest aktywny | Wykładowca | FR-14, FR-02, BR-04, BR-06 |

Stan „Odwołany” jest końcowy dla danego terminu. W aktualnym zakresie nie ma przejścia przywracającego odwołany termin do stanu Aktywny; w razie potrzeby wykładowca tworzy nowy termin.

## 2. Stany zapisu

```mermaid
stateDiagram-v2
    [*] --> Aktywny : utworzZapis [termin aktywny, przyszły, wolne miejsce, brak duplikatu; FR-07, FR-08, FR-09, BR-02, BR-03, BR-10]
    Aktywny --> AnulowanyPrzezStudenta : anulujWlasnyZapis [właściciel = student; FR-10, BR-04, BR-07]
    Aktywny --> AnulowanyPrzezProwadzacego : odwolajTermin [właściciel terminu = prowadzący; FR-14, BR-04, BR-06]
```

| Przejście | Zdarzenie | Warunek / strażnik | Aktor / inicjator | Podstawa |
|---|---|---|---|---|
| brak → Aktywny | utworzenie zapisu | termin aktywny i przyszły; dostępne miejsce; brak aktywnego duplikatu | Student | FR-07…FR-09, BR-02, BR-03, BR-10 |
| Aktywny → Anulowany przez studenta | anulowanie własnego zapisu | zapis należy do zalogowanego studenta | Student | FR-10, BR-04, BR-07 |
| Aktywny → Anulowany przez prowadzącego | odwołanie terminu | zapis dotyczy odwołanego terminu, a odwołanie wykonał właściciel terminu | Wykładowca / System SKW | FR-14, BR-04, BR-06 |

Anulowanie przez studenta i przez prowadzącego są odrębnymi stanami, ponieważ mają różne przyczyny i różne konsekwencje. W CR-01 anulowanie przez prowadzącego dodatkowo uruchamia powiadomienie i może nadać zapisowi atrybut pierwszeństwa.

## 3. Decyzja projektowa

Nie modelujemy jednego ogólnego stanu „Anulowany” dla zapisu. Rozdzielamy **AnulowanyPrzezStudenta** i **AnulowanyPrzezProwadzacego**, aby zachować przyczynę zmiany, poprawnie zwalniać miejsce oraz rozpoznać, kto może otrzymać pierwszeństwo 24 h. Nie dodajemy stanów „Oczekujący”, „Wygasły” ani „Potwierdzony”, ponieważ aktualne FR/BR ich nie wymagają. Powiadomienie ma osobny prosty status odczytu opisany w pliku klasy.

## 4. Ograniczenia CR-01

- Pierwszeństwo jest ważne do wartości **pierwszeństwoDo**; backend sprawdza tę datę i czas przy operacji zapisu.
- Po upływie 24 godzin uprawnienie nie jest honorowane.
- Pierwszeństwo nie przekracza limitu miejsc i nie zmienia statusu istniejącego zapisu.
- Jeżeli termin docelowy jest pełny albo jeszcze nie istnieje, postępowanie oczekuje na odpowiedź Q-15.
- Obowiązkowość **powódOdwołania** oraz dopuszczalność odwołania na mniej niż 2 godziny przed terminem pozostają otwarte (Q-16).

## 5. Powiązania

- [Wymagania](../03-wymagania.md)
- [Procesy](../04-procesy/README.md)
- [Analiza CR-01](https://github.com/Grupa-WSPA-3/Projekt/issues/45)
