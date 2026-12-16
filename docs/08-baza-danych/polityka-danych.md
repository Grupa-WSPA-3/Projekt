# Polityka danych SKW

**Status:** propozycja do zatwierdzenia przez właściciela danych / IOD. Nie stanowi potwierdzenia zgodności wdrożonego systemu.

## Kategorie, cele i dostęp
| Kategoria | Dane | Cel | Dostęp |
|---|---|---|---|
| Konto | imię, nazwisko, e-mail, hash hasła, rola, status | logowanie i autoryzacja | właściciel konta; uprawniony administrator w zakresie zarządzania |
| Termin | prowadzący, czas, limit, status, lokalizacja | publikacja i zarządzanie konsultacjami | student — terminy dostępne; wykładowca — własne |
| Zapis | student, termin, status, daty, pierwszeństwo | rezerwacja i obsługa anulowania | student — własne; wykładowca — własny termin |
| Powiadomienie | tytuł, treść, typ, odczyt | skrzynka aplikacyjna CR-01 | odbiorca powiązanego zapisu |
| Historia / audyt | aktor, stary i nowy status, czas, działanie | rozliczalność i diagnostyka | upoważnione osoby |

## Minimalizacja
SKW nie zbiera w v1 PESEL, adresu zamieszkania, prywatnego telefonu, ocen, wyników egzaminów, treści konsultacji, danych płatniczych, nagrań ani danych do integracji SSO/kalendarza. Hasła jawne i tokeny sesyjne nie mogą trafiać do logów.

## Uwierzytelnianie i autoryzacja
- W v1 proponowane jest lokalne logowanie; hasła przechowuje się wyłącznie jako hash Argon2id.
- Backend API sprawdza rolę i właściciela przy każdej operacji; ukrycie przycisku w UI nie jest zabezpieczeniem.
- Student widzi wyłącznie własne zapisy i powiadomienia.
- Wykładowca widzi listy wyłącznie dla własnych terminów.
- Dostęp Administratora do list studentów pozostaje otwarty w Q-06.

## Retencja, kopie i anonimizacja
- Okres przechowywania anulowanych zapisów, historii i logów wymaga decyzji Q-11; nie wpisujemy arbitralnego terminu.
- Proponuje się szyfrowane kopie bazy co najmniej raz dziennie, kilka odseparowanych kopii i okresowe testy odtworzenia. Częstotliwość i retencja wymagają zatwierdzenia.
- Po odejściu użytkownika konto należy dezaktywować i unieważnić sesje. Anonimizacja może nastąpić dopiero po ustaleniu podstawy i okresu retencji.
- Logi nie powinny zawierać haseł, tokenów ani pełnej prywatnej komunikacji.

## Otwarte decyzje
Q-05 — tworzenie kont/reset hasła; Q-06 — zakres dostępu administratora; Q-07/Q-13 — forma konsultacji i lokalizacja; Q-10 — strefa czasowa; Q-11 — retencja; Q-15/Q-16 — reguły CR-01. Przed wdrożeniem wymagane jest zatwierdzenie przez właściwego właściciela danych.
