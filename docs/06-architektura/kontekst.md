# C4 — poziom 1: kontekst SKW

**Pakiet:** M1 / 0.5 · **Zakres:** pierwsza wersja systemu (v1).

Diagram pokazuje granicę SKW, role i przepływy informacji.

```mermaid
flowchart LR
    S(["Student<br/>[osoba]"])
    W(["Wykładowca<br/>[osoba]"])
    A(["Administrator<br/>[osoba]"])
    SKW["SKW — System obsługi konsultacji wykładowców<br/>[system]<br/>publikowanie terminów, obsługa zapisów i powiadomienia aplikacyjne"]
    S -->|"przegląda i wyszukuje terminy [HTTPS]"| SKW
    S -->|"zapisuje się, anuluje własny zapis i odczytuje powiadomienia [HTTPS]"| SKW
    SKW -->|"pokazuje dostępność, status zapisu i powiadomienie o odwołaniu z informacją o pierwszeństwie [HTTPS]"| S
    W -->|"tworzy, edytuje i odwołuje własne terminy [HTTPS]"| SKW
    SKW -->|"pokazuje terminy i listy zapisów [HTTPS]"| W
    A -->|"zarządza kontami i rolami [HTTPS]"| SKW
    SKW -->|"pokazuje wynik operacji administracyjnych [HTTPS]"| A
```

## Tabela elementów

| Element | Typ | Opis / odpowiedzialność | Właściciel |
|---|---|---|---|
| Student | osoba | przegląda terminy, zapisuje się, anuluje własny zapis i odczytuje powiadomienia aplikacyjne | użytkownik końcowy; organizacyjny właściciel roli — uczelnia |
| Wykładowca | osoba | zarządza własnymi terminami, listami zapisów i odwołaniem terminu | użytkownik końcowy; organizacyjny właściciel roli — uczelnia |
| Administrator | osoba | aktywuje/dezaktywuje konta i przypisuje role | uczelnia; zakres dostępu do list zapisów wymaga potwierdzenia |
| SKW | system | publikuje terminy, obsługuje dostępność, zapisy, odwołanie, statusy, powiadomienia aplikacyjne i 24-godzinne pierwszeństwo | właściciel biznesowy po stronie uczelni — do potwierdzenia |

## Przepływy informacji

| Nadawca | Odbiorca | Informacja / czynność |
|---|---|---|
| Student | SKW | kryteria wyszukiwania, wybrany termin, żądanie zapisu/anulowania |
| SKW | Student | dostępne terminy, szczegóły, wynik operacji, status zapisu, powiadomienie o odwołaniu i data końca pierwszeństwa |
| Wykładowca | SKW | dane terminu, żądanie utworzenia/edycji/anulowania |
| SKW | Wykładowca | własne terminy, wolne miejsca, lista zapisów |
| Administrator | SKW | aktywacja/dezaktywacja konta, przypisanie roli |
| SKW | Administrator | wynik operacji administracyjnej |

| SKW | Student | trwałe powiadomienie w skrzynce aplikacji po odwołaniu terminu; informacja o pierwszeństwie do wskazanego terminu przez 24 h |\n\n## Systemy zewnętrzne i granica v1

W procesach TO-BE P-01, P-02 i P-03 nie ma potwierdzonej integracji z osobnym systemem zewnętrznym. Dlatego v1 nie pokazuje jako aktywnych integracji SSO, serwera pocztowego, kalendarza ani systemu planu zajęć.

E-mail, komunikator i informacja ustna występują wyłącznie jako możliwe kanały obecnego sposobu uzgadniania konsultacji w P-00. Nie oznacza to, że SKW integruje się z tymi usługami.

Poza zakresem v1 pozostają SSO, automatyczne e-mail/SMS, synchronizacja planu zajęć, wideokonferencje, płatności i natywna aplikacja mobilna. Włączenie integracji wymaga zmiany zakresu IN/OUT, wymagań, ryzyk i ADR.

## Rozszerzenie CR-01\n\nCR-01 dodaje wyłącznie powiadomienia wewnątrz SKW. SPA prezentuje wiadomość po zalogowaniu; Backend API tworzy powiadomienie i weryfikuje termin ważności pierwszeństwa; baza danych przechowuje powiadomienie oraz datę graniczną. Nie dodajemy zewnętrznego serwera e-mail/SMS. Szczegóły: [analiza wpływu CR-01](../spotkania/CR-01-analiza-wplywu.md).\n\n## Kontrola spójności

- [x] SKW jest jedynym projektowanym systemem.
- [x] Pokazano Student, Wykładowcę i Administratora.
- [x] Relacje opisują czynności i kierunek przepływu.
- [x] Usługi poza v1 nie są przedstawione jako działające integracje.
- [ ] Właściciel biznesowy i organizacyjne zasady ról wymagają potwierdzenia.
