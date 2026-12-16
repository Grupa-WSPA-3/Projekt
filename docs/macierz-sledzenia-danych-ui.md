# Uzupełnienie macierzy śledzenia — tabele i ekrany

Ten dokument uzupełnia bazową [macierz śledzenia](macierz-sledzenia.md). Powiązania poniżej są projektem logicznym i muszą być sprawdzone niezależnie.

| Wymaganie | Historyjka / PU | Proces | Klasa / stan | Tabela / ograniczenie | Ekran |
|---|---|---|---|---|---|
| FR-07 — zapis studenta | US-03 / UC-03 | P-01.5–P-01.9 | Zapis: brak → Aktywny | booking; FK student/slot; indeks aktywnego duplikatu | UI-02, UI-03, UI-04 |
| FR-08 — kontrola limitu | US-03 / UC-03 | P-01.8 | TerminKonsultacji.limitMiejsc | consultation_slot.capacity; blokada wiersza i transakcja | UI-03 |
| FR-10 — anulowanie własnego zapisu | US-04 / UC-04 | P-03.1–P-03.6 | Zapis: Aktywny → AnulowanyPrzezStudenta | booking.status; booking_status_history | UI-04 |
| FR-13 — lista zapisów | US-06 / UC-06 | P-02.8 | Zapis, KontoUzytkownika | booking; dostęp tylko właścicielowi terminu | UI-06 |
| FR-14 — odwołanie terminu | US-08 / UC-08 | P-04.2–P-04.6 | Termin: Aktywny → Odwołany; Zapis → AnulowanyPrzezProwadzacego | consultation_slot.status; booking.status; history | UI-05, UI-07 |
| FR-19 — powiadomienie | US-08 / UC-08 | P-04.8–P-04.9 | Powiadomienie | notification; read_status/read_at | UI-08 |
| FR-20 — pierwszeństwo | US-03/US-08 / UC-03/UC-08 | P-04.7–P-04.10; P-01 | Zapis.pierwszenstwoDo | booking.priority_until; priority_slot_id nullable | UI-03, UI-08 |

## Uwagi
- Dostępność miejsc jest wyliczana, nie przechowywana jako niezależne pole.
- Q-15 pozostaje otwarte: `priority_slot_id` może być NULL.
- Q-16 pozostaje otwarte: powód odwołania jest opcjonalny.
- Każda zmiana FR, procesu lub statusu wymaga aktualizacji tej macierzy i schematu.
