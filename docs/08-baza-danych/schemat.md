# Schemat logiczny bazy danych SKW

**Status:** projekt logiczny do review; nie jest migracją ani dowodem wdrożenia. SQL jest przykładem dla PostgreSQL. Silnik pozostaje kandydatem do zatwierdzenia.

## Konwencje
- Klucze główne: `bigint GENERATED ALWAYS AS IDENTITY`.
- Czas: `timestamptz`; prezentacja według strefy uczelni. `Europe/Warsaw` jest założeniem roboczym Q-10.
- Hasła: wyłącznie hash Argon2id, nigdy tekst jawny.
- Statusy i role: kontrolowane wartości z CHECK.

## Tabele i kolumny
| Tabela | Kolumny i typy | Ograniczenia |
|---|---|---|
| app_user | id PK, email varchar(254), password_hash varchar(255), first_name/last_name varchar(100), primary_role varchar(20), account_status varchar(16), created_at/updated_at timestamptz, anonymized_at timestamptz NULL | email UNIQUE; role STUDENT/LECTURER/ADMINISTRATOR; status ACTIVE/INACTIVE |
| consultation_slot | id PK, lecturer_id FK, starts_at/ends_at timestamptz, capacity integer, status varchar(16), cancellation_reason text NULL, cancelled_at timestamptz NULL, location_info text NULL | starts_at < ends_at; capacity >= 1; status ACTIVE/CANCELLED |
| booking | id PK, slot_id FK, student_id FK, created_at timestamptz, status varchar(32), priority_until timestamptz NULL, priority_slot_id FK NULL | status ACTIVE/CANCELLED_BY_STUDENT/CANCELLED_BY_LECTURER |
| notification | id PK, booking_id FK, notification_type varchar(32), title varchar(200), body text, read_status varchar(16), created_at/read_at timestamptz | read_status UNREAD/READ; read_at NULL dopóki nieodczytane |
| booking_status_history | id PK, booking_id FK, changed_by_user_id FK NULL, old_status/new_status varchar(32), changed_at timestamptz, description text NULL | NULL actor oznacza zmianę systemową |
| audit_log | id PK, actor_user_id FK NULL, entity_type varchar(64), entity_id bigint, action varchar(64), occurred_at timestamptz, details jsonb | bez haseł, tokenów i nadmiarowych danych |

## Przykładowy DDL
```sql
CREATE TABLE app_user (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email varchar(254) NOT NULL UNIQUE,
  password_hash varchar(255) NOT NULL,
  first_name varchar(100) NOT NULL,
  last_name varchar(100) NOT NULL,
  primary_role varchar(20) NOT NULL CHECK (primary_role IN ('STUDENT','LECTURER','ADMINISTRATOR')),
  account_status varchar(16) NOT NULL CHECK (account_status IN ('ACTIVE','INACTIVE')),
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now(),
  anonymized_at timestamptz NULL
);
CREATE TABLE consultation_slot (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  lecturer_id bigint NOT NULL REFERENCES app_user(id),
  starts_at timestamptz NOT NULL,
  ends_at timestamptz NOT NULL,
  capacity integer NOT NULL DEFAULT 1 CHECK (capacity >= 1),
  status varchar(16) NOT NULL CHECK (status IN ('ACTIVE','CANCELLED')),
  cancellation_reason text NULL,
  cancelled_at timestamptz NULL,
  location_info text NULL,
  CHECK (starts_at < ends_at)
);
CREATE TABLE booking (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  slot_id bigint NOT NULL REFERENCES consultation_slot(id),
  student_id bigint NOT NULL REFERENCES app_user(id),
  created_at timestamptz NOT NULL DEFAULT now(),
  status varchar(32) NOT NULL CHECK (status IN ('ACTIVE','CANCELLED_BY_STUDENT','CANCELLED_BY_LECTURER')),
  priority_until timestamptz NULL,
  priority_slot_id bigint NULL REFERENCES consultation_slot(id)
);
CREATE UNIQUE INDEX uq_booking_active_student_slot
  ON booking(student_id, slot_id) WHERE status = 'ACTIVE';
```

## Egzekwowanie reguł
- BR-02 / FR-08: w transakcji zablokować `consultation_slot` przez `SELECT … FOR UPDATE`, ponownie policzyć aktywne zapisy i dopiero wtedy wstawić booking.
- BR-03 / FR-09: częściowy indeks unikatowy blokuje drugi aktywny zapis studenta na ten sam termin.
- BR-01: zakres czasu sprawdzany przez CHECK; przyszłość walidowana w aplikacji.
- BR-04: właściciel i rola weryfikowane w Backend API.
- BR-06/BR-07: zmiana statusu terminu i powiązanych zapisów wykonywana atomowo; zapis historii w tej samej transakcji.
- Q-11: retencja historii i logów wymaga decyzji; nie usuwamy automatycznie.
- Q-15/Q-16: cel pierwszeństwa i powód odwołania pozostają opcjonalne do czasu odpowiedzi.
