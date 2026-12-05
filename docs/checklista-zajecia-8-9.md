# Checklista przygotowania SKW do zajęć 8–9 i przeglądu

**Stan na:** 2026-12-05  
**Cel:** sprawdzenie wymagań z materiałów do zajęć 8 i przygotowania modelu na zajęcia 9.  
**Zasada:** [x] oznacza artefakt przygotowany w PR/gałęzi, nie automatycznie zatwierdzony lub scalony.

## 1. Cykl CR-01 — karta zmiany, Temat 4 (SKW)

- [x] Utworzono Issue CR-01: [#45](https://github.com/Grupa-WSPA-3/Projekt/issues/45).
- [x] Przed aktualizacją specyfikacji przygotowano analizę wpływu: [CR-01-analiza-wplywu.md](spotkania/CR-01-analiza-wplywu.md).
- [x] Przeprowadzono analizę od potrzeb przez FR/BR, procesy, PU, model, C4, ryzyka i testy.
- [x] Zapisano rekomendację „przyjąć po negocjacji”, priorytet Should i ograniczenia zakresu.
- [x] Dwa pytania otwarte do klienta: [Q-15 #46](https://github.com/Grupa-WSPA-3/Projekt/issues/46) i [Q-16 #47](https://github.com/Grupa-WSPA-3/Projekt/issues/47).
- [x] Utworzono osobny PR aktualizujący dokumentację: [PR #50](https://github.com/Grupa-WSPA-3/Projekt/pull/50).
- [ ] Niezależny review CR-01 przez członka zespołu — poproszono @miumeowww; review nie zostało jeszcze złożone.
- [ ] Zespół potwierdza decyzję CR-01 i ADR-004.
- [ ] Po review: zaktualizować gałąź CR-01 po scaleniu PR #49 i rozwiązać konflikt macierzy z zachowaniem obu zestawów zmian.
- [ ] Po zatwierdzeniu i scaleniu PR #50: potwierdzić zamknięcie Issue #45; Q-15 i Q-16 pozostają osobnymi kwestiami, dopóki nie uzyskają odpowiedzi.

## 2. Artefakty zmiany CR-01 przygotowane w PR #50

- [x] N-11, FR-19, FR-20, BR-11, US-08.
- [x] FR-14 i BR-06 rozróżniają anulowanie przez studenta i przez prowadzącego.
- [x] Słownik i karta projektu uwzględniają powiadomienia aplikacyjne oraz pierwszeństwo.
- [x] P-04: opis procesu, BPMN 2.0 i eksport SVG; timer 24 h dotyczy tylko ścieżki z przyznanym terminem priorytetowym.
- [x] UC-08 „Odwołaj termin”; UC-03 ma scenariusz pierwszeństwa; UC-05 przekazuje odwołanie do UC-08.
- [x] Diagram PU ma UC-08 w źródle PlantUML i SVG.
- [x] C4 L1/L2 pokazują skrzynkę powiadomień w aplikacji oraz sprawdzanie terminu pierwszeństwa przez Backend API.
- [x] Rejestr ryzyk zawiera R-13; plan testów zawiera TC-16…TC-23.
- [x] Macierz śledzenia rozszerzona o N-11/FR-19/FR-20/BR-11 i kolumnę „Klasa / stan”.
- [x] Dodano proponowany ADR-004 i root CHANGELOG.
- [ ] Testy TC-16…TC-23 są scenariuszami planowanymi; nie wpisywać ich jako wykonanych bez wyników.

## 3. Model dziedzinowy — wymagania do zajęć 9

Artefakty przygotowane w [PR #49](https://github.com/Grupa-WSPA-3/Projekt/pull/49), zadanie [Issue #48](https://github.com/Grupa-WSPA-3/Projekt/issues/48):

- [x] klasy.md: ponad 15 kandydatów, decyzje i uzasadnienia; diagram klas bez ID/FK i klas UI.
- [x] stany.md: stany Terminu i Zapisu, zdarzenia, strażniki, aktorzy i FR/BR.
- [x] sekwencje.md: dwa diagramy dla różnych ról, z uczestnikami odpowiadającymi SPA / Backend API / bazie danych.
- [x] operacje.md: OP-01…OP-12, dane wejściowe/wyjściowe, odmowy i powiązania z PU.
- [x] README katalogu modelu zawiera indeks artefaktów.
- [x] Modelowa gałąź dodała kolumnę „Klasa / stan” do macierzy śledzenia.
- [ ] Niezależny review modelu przez @Hryak123 — poproszono o review; brak złożonej recenzji.
- [ ] Po scaleniu PR #49 ponownie sprawdzić linki i macierz z gałęzi CR-01.

## 4. Ręczne czynności GitHub / uzgodnienia — poza dostępnymi operacjami

- [ ] Utworzyć etykietę zmiana i przypisać ją do Issue #45. W repozytorium jej nie było; obecnie Issue #45 ma tymczasową etykietę wymagania.
- [ ] Utworzyć milestone M2 i przypisać do niego CR-01 / odpowiednie Issues. Milestone M2 nie został znaleziony.
- [ ] Sprawdzić i skonfigurować GitHub Projects Board: kolumny Todo / In progress / Review / Done, wymagane pola i widoki. Samo Issue Board / tabela w Markdown nie zastępuje GitHub Projects.
- [ ] Utworzyć lub potwierdzić niezmienny tag v0.5 oraz GitHub Release M1. W repozytorium nie znaleziono takiego tagu ani Release; CHANGELOG opisuje stan, ale ich nie tworzy.
- [ ] Potwierdzić decyzję klienta dla Q-15/Q-16 i zapisać ją z datą, osobą oraz źródłem. Odpowiedzi nie mogą być dopisane bez rzeczywistego uzgodnienia.
- [ ] Uzyskać niezależne recenzje i scalić PR zgodnie z zasadą branch → PR → review → merge.

## 5. Zasady, których nie wolno oznaczać jako wykonane bez dowodu

- Nie oznaczać TC-16…TC-23 jako wykonanych bez wyników testów.
- Nie oznaczać CR-01 ani ADR-004 jako zaakceptowanych przez klienta/zespół bez decyzji.
- Nie zamykać Q-15/Q-16 bez odpowiedzi.
- Nie przesuwać ani nie odtwarzać tagu v0.5; ma wskazywać dokładny, niezmienny pakiet M1.
- Nie deklarować, że GitHub Projects Board lub milestone zostały utworzone, dopóki nie są widoczne w repozytorium.

## Linki robocze

- [PR #49 — model dziedzinowy](https://github.com/Grupa-WSPA-3/Projekt/pull/49)
- [PR #50 — CR-01](https://github.com/Grupa-WSPA-3/Projekt/pull/50)
- [Issue #45 — CR-01](https://github.com/Grupa-WSPA-3/Projekt/issues/45)
- [Q-15 #46](https://github.com/Grupa-WSPA-3/Projekt/issues/46)
- [Q-16 #47](https://github.com/Grupa-WSPA-3/Projekt/issues/47)
