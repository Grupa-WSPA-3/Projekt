# ERD — model relacyjny SKW

**Wersja:** 0.1 · **Status:** propozycja logiczna do recenzji · **Źródła:** model dziedzinowy 0.3, wymagania 0.3 i CR-01.

## Diagram

```mermaid
erDiagram
  app_user ||--o{ consultation_slot : prowadzi
  app_user ||--o{ booking : dokonuje
  consultation_slot ||--o{ booking : obejmuje
  consultation_slot o|--o{ booking : "termin priorytetowy"
  booking ||--o{ notification : powoduje
  booking ||--o{ booking_status_history : ma
  app_user o|--o{ booking_status_history : zmienia
  app_user o|--o{ audit_log : wykonuje
  app_user { bigint id PK varchar email UK varchar password_hash varchar primary_role varchar account_status }
  consultation_slot { bigint id PK bigint lecturer_id FK timestamptz starts_at timestamptz ends_at int capacity varchar status text cancellation_reason }
  booking { bigint id PK bigint slot_id FK bigint student_id FK varchar status timestamptz priority_until bigint priority_slot_id FK }
  notification { bigint id PK bigint booking_id FK varchar notification_type varchar title text body varchar read_status timestamptz read_at }
  booking_status_history { bigint id PK bigint booking_id FK bigint changed_by_user_id FK varchar old_status varchar new_status timestamptz changed_at }
  audit_log { bigint id PK bigint actor_user_id FK varchar entity_type bigint entity_id varchar action timestamptz occurred_at }
```

## Mapowanie klas na tabele
| Element dziedzinowy | Reprezentacja | Uzasadnienie |
|---|---|---|
| KontoUzytkownika | `app_user` | trwałe konto, e-mail, hash hasła, status i rola |
| Rola | `app_user.primary_role` + CHECK | jedna podstawowa rola zgodnie z BR-09 |
| Student / Wykładowca / Administrator | wartości roli | role konta, nie osobne klasy |
| TerminKonsultacji | `consultation_slot` | właściciel, zakres czasu, limit, status i lokalizacja |
| Zapis | `booking` | klasa asocjacyjna Student–Termin z własnym statusem |
| Powiadomienie | `notification` | trwała wiadomość w skrzynce aplikacji |
| Historia statusu | `booking_status_history` | techniczny ślad przejść statusu |
| Dziennik audytowy | `audit_log` | techniczna rozliczalność zmian |

## Kardynalności i ograniczenia
- Konto wykładowcy 1:N terminów; każdy termin ma dokładnie jednego właściciela.
- Konto studenta 1:N zapisów; każdy zapis dotyczy dokładnie jednego studenta i jednego terminu.
- Termin 1:N zapisów; aktywne zapisy nie mogą przekroczyć `capacity`.
- Zapis 1:N powiadomień i wpisów historii statusu.
- `priority_slot_id` jest opcjonalny do rozstrzygnięcia Q-15.
- Unikatowy indeks częściowy chroni przed duplikatem aktywnego zapisu.
- Limit miejsc wymaga transakcji i blokady wiersza terminu; nie można egzekwować agregatu przez zwykły CHECK.

## Zakres poza v1
Nie dodajemy tabel SSO, SMTP/SMS, zewnętrznego kalendarza ani planu zajęć. Powiadomienia CR-01 są aplikacyjne.
