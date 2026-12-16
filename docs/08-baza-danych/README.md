# Model danych SKW — ERD, schemat logiczny i polityka danych

**Status:** propozycja logiczna do niezależnego review; nie jest migracją produkcyjną ani potwierdzeniem wdrożenia. Przykładowy DDL używa PostgreSQL jako kandydata, niezatwierdzonego wyboru technologicznego.

## Artefakty
- [erd.md](erd.md) — ERD, relacje, kardynalności i mapowanie klas na tabele.
- [schemat.md](schemat.md) — kolumny, typy, PK/FK, NULL, CHECK, indeksy i przykładowy DDL.
- [dfd.md](dfd.md) — DFD poziomu 0 i 1 oraz magazyny danych.
- [polityka-danych.md](polityka-danych.md) — kategorie danych, cele, retencja, dostęp, backup, audyt i anonimizacja.

## Główne decyzje modelu
1. Role Student / Wykładowca / Administrator są wartościami `app_user.primary_role`; w v1 każde konto ma jedną podstawową rolę (BR-09).
2. `booking` jest klasą asocjacyjną Konto–Termin.
3. Wolne miejsca są wyliczane z `capacity` minus liczba aktywnych zapisów; nie są osobnym źródłem prawdy.
4. CR-01 odwzorowano przez status odwołania, powiadomienia aplikacyjne, `booking.priority_until` i opcjonalne `booking.priority_slot_id`.
5. Q-15 i Q-16 pozostają otwarte; model nie rozstrzyga samodzielnie wyboru terminu priorytetowego ani obowiązkowości powodu.
6. Retencja anulowanych zapisów pozostaje otwartą kwestią Q-11.

## Źródła
[Wymagania](../03-wymagania.md) · [Model dziedzinowy](../07-model-dziedzinowy/klasy.md) · [Operacje](../07-model-dziedzinowy/operacje.md) · [Macierz śledzenia](../macierz-sledzenia.md) · [Otwarte kwestie](../12-otwarte-kwestie.md)
