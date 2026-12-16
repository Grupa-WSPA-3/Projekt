# Przygotowanie SKW — kontrola zgodności z materiałami prowadzącego

**Data materiałów:** 16.12.2026. **Podstawa:** lista kontrolna repozytoriów, materiały dydaktyczne i przykład RoomBook.

## Dokumentacja przygotowana do przeglądu
- ERD z mapowaniem klas na tabele i kardynalności.
- Schemat logiczny z kolumnami, PK/FK, NULL, CHECK, indeksami, DDL i ochroną przed równoczesnym przekroczeniem limitu.
- DFD poziomu 0 i 1 z aktorami, procesami i magazynami.
- Polityka danych, retencja, backup, audyt, anonimizacja i minimalizacja.
- Macierz RBAC dla OP-01…OP-12.
- Mapa ekranów, przepływy, plan testu użyteczności i prototyp demonstracyjny.
- Macierz śledzenia rozszerzona o tabele/ograniczenia i ekrany.

## Dowody wymagające pracy zespołu
- Zdjęcia papierowych szkiców Crazy 8s muszą pochodzić od członków zespołu.
- Zespół musi potwierdzić narzędzie UI i wspólny dostęp do źródłowych makiet.
- Niezależna osoba musi zrecenzować dokumenty i diagramy.
- Test użyteczności należy przeprowadzić z uczestnikiem i opisać rzeczywiste wyniki.
- Konflikt merge musi zostać rozwiązany w rzeczywistym PR i opisany przez recenzenta.
- Tag wersji należy utworzyć dopiero na zaakceptowanym commicie; nie przesuwać go po utworzeniu.

## Pytania kontrolne
1. Gdzie zapisywany jest status odwołania przez prowadzącego? — `booking.status`; status terminu jest w `consultation_slot.status`.
2. Gdzie przechowywany jest koniec okna pierwszeństwa? — `booking.priority_until`; cel może być wskazany przez `booking.priority_slot_id`, jeśli Q-15 to rozstrzygnie.
3. Gdzie przechowywane jest powiadomienie i jego odczyt? — tabela `notification`, pola `read_status` i `read_at`.
4. Gdzie zapisywana jest historia zmiany statusu? — `booking_status_history`.
5. Jak zabezpieczamy limit miejsc? — transakcja z blokadą wiersza terminu i ponownym policzeniem aktywnych zapisów.
6. Kto może zobaczyć listę studentów? — wykładowca będący właścicielem terminu; dostęp administratora wymaga odpowiedzi Q-06.
