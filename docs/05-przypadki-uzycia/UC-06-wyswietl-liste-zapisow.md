# UC-06: Wyświetl listę zapisów

| Pole | Wartość |
|---|---|
| ID | UC-06 |
| Nazwa | Wyświetl listę zapisów |
| Aktor główny | Wykładowca |
| Aktorzy pomocniczy | Brak w v1 |
| Wymagania | FR-13; NFR-06 |
| Historyjki / proces | US-06; P-02 (P-02.1–P-02.3, P-02.8) |
| Warunki początkowe | Wykładowca jest zalogowany (UC-01) i posiada co najmniej jeden własny termin. |
| Wyzwalacz | Wykładowca przygotowuje się do konsultacji i chce sprawdzić listę zapisanych studentów. |

## Scenariusz główny (ścieżka sukcesu)

1. Wykładowca otwiera listę własnych terminów.
2. System prezentuje terminy należące do zalogowanego Wykładowcy.
3. Wykładowca wybiera termin i żąda wyświetlenia listy zapisów.
4. System sprawdza rolę Wykładowca oraz własność wybranego terminu (BR-04, BR-08).
5. System pobiera zapisy powiązane z wybranym terminem.
6. System prezentuje listę zapisów i ich statusy wyłącznie w zakresie uprawnień Wykładowcy.

## Scenariusze alternatywne

- **3a.** Wybrany termin nie ma zapisanych studentów → System informuje, że lista jest pusta → koniec PU.
- **6a.** Wykładowca wraca do listy terminów → System prezentuje własne terminy → koniec PU.

## Wyjątki

- **4a.** Termin należy do innego Wykładowcy albo użytkownik nie ma roli Wykładowca → System odmawia dostępu i nie ujawnia danych studentów (BR-04, BR-08).
- **5a.** Nie można pobrać zapisów → System informuje o błędzie; dane nie są modyfikowane.

## Warunki końcowe

- **Sukces:** uprawniony Wykładowca widzi listę zapisów dla własnego terminu.
- **Niepowodzenie:** dane studentów nie zostają ujawnione osobie nieuprawnionej; nie zmieniono terminów ani zapisów.

## Reguły biznesowe

BR-04 — Wykładowca widzi i obsługuje dane własnych terminów; BR-08 — lista danych studentów jest widoczna wyłącznie dla uprawnionych osób zgodnie z uzgodnionym zakresem administratora.

## Otwarte kwestie

- Q-06 — czy Administrator potrzebuje wglądu do list studentów zapisanych na konsultację.
- Q-11 — jak długo przechowywać anulowane zapisy.
- Zakres danych wyświetlanych na liście wymaga doprecyzowania z uwzględnieniem minimalizacji danych.
