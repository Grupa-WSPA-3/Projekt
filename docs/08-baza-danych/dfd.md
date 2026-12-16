# DFD — przepływ danych SKW

**Status:** model logiczny do recenzji. Diagramy przedstawiają granice i przepływy, nie fizyczne wdrożenie.

## Poziom 0 — diagram kontekstowy
```mermaid
flowchart LR
  S[Student] -->|logowanie, wyszukiwanie, zapis, anulowanie| SKW((System SKW))
  SKW -->|terminy, status zapisu, powiadomienia| S
  W[Wykładowca] -->|zarządzanie terminami, lista zapisów, odwołanie| SKW
  SKW -->|dostępność, lista zapisów, potwierdzenia| W
  A[Administrator] -->|zarządzanie kontami i rolami| SKW
  SKW -->|wynik operacji administracyjnych| A
```
Na poziomie kontekstu nie pokazujemy magazynów danych. System zewnętrzny poczty, SSO ani kalendarz nie są częścią v1.

## Poziom 1 — procesy i magazyny
```mermaid
flowchart LR
  S[Student] --> P1((P1 Przeglądaj i zapisuj))
  S --> P2((P2 Zarządzaj własnym zapisem))
  W[Wykładowca] --> P3((P3 Zarządzaj terminami))
  W --> P4((P4 Odwołaj termin))
  A[Administrator] --> P5((P5 Zarządzaj kontami))
  P1 <--> D1[(D1 Konta)]
  P1 <--> D2[(D2 Terminy)]
  P1 <--> D3[(D3 Zapisy)]
  P2 <--> D3
  P3 <--> D1
  P3 <--> D2
  P3 <--> D3
  P4 <--> D2
  P4 <--> D3
  P4 --> D4[(D4 Powiadomienia)]
  P4 --> D5[(D5 Historia i audyt)]
  P5 <--> D1
  P2 --> D5
  P3 --> D5
```

## Mapowanie magazynów na tabele
| Magazyn | Tabele | Dane |
|---|---|---|
| D1 Konta | app_user | dane konta, hash, status i rola |
| D2 Terminy | consultation_slot | właściciel, czas, limit, status, lokalizacja |
| D3 Zapisy | booking | student, termin, status, pierwszeństwo |
| D4 Powiadomienia | notification | treść, typ, status odczytu |
| D5 Historia i audyt | booking_status_history, audit_log | zmiany statusów i operacje istotne |

## Kontrola bilansu
- Wejścia i wyjścia poziomu 1 odpowiadają aktorom i procesom poziomu 0.
- Procesy odczytują i zapisują wyłącznie dane potrzebne do danej operacji.
- P4 zapisuje powiadomienia aplikacyjne; nie wysyła e-mail ani SMS.
- Dostęp do list zapisów i danych administracyjnych podlega RBAC oraz otwartym Q-06/Q-11.
