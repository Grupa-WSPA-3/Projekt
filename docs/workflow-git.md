# Workflow Git i wersjonowanie projektu SKW

Ten dokument opisuje sposób wprowadzania zmian do repozytorium. Celem jest zachowanie historii, możliwość przeglądu zmian przez inną osobę oraz odtworzenie dokładnej wersji dokumentacji ocenianej na danym etapie.

## 1. Jedna samodzielna zmiana — osobna gałąź

Każde nowe zadanie lub spójny zestaw zmian zaczynamy na **nowej gałęzi utworzonej z aktualnego `main`**. Nie edytujemy i nie wypychamy zmian bezpośrednio do `main`.

Przykładowe nazwy gałęzi:

- `wymagania/fr-08` — doprecyzowanie wymagania;
- `procesy/p-01` — zmiana procesu;
- `docs/przypadki-uzycia` — diagram i scenariusze PU;
- `architektura/adr-004` — nowa decyzja architektoniczna.

Wzór nazwy: `<obszar>/<krotki-opis>`.

Jedna gałąź może zawierać kilka commitów, jeżeli dotyczą tego samego zadania. Nie tworzymy nowej gałęzi dla każdego zapisu pliku lub każdego commita. Nową gałąź tworzymy dla kolejnej, niezależnej zmiany / Issue.

## 2. Obowiązkowa ścieżka zmiany

1. Otwórz lub utwórz GitHub Issue opisujące rezultat i kryterium ukończenia.
2. Przełącz się na aktualny `main` i pobierz najnowsze zmiany.
3. Utwórz gałąź dla zadania.
4. Wprowadź zmianę i zapisz ją w jednym lub kilku commitach.
5. Wypchnij gałąź na GitHub i otwórz Pull Request z tej gałęzi do `main`.
6. Wypełnij szablon [.github/pull_request_template.md](../.github/pull_request_template.md).
7. Poproś o review osobę inną niż autor. Uwzględnij komentarze recenzenta.
8. Po akceptacji scal PR do `main`.
9. Jeżeli PR rzeczywiście kończy zadanie, użyj w opisie `Closes #<numer>`. Dla samego powiązania użyj `Relates to #<numer>`.

**Przepływ:** `Issue → branch → commits → Pull Request → review → merge do main`.

Po scaleniu można usunąć gałąź roboczą. Historia commitów i Pull Request pozostaje w repozytorium. Gałęzie nie muszą istnieć bez końca, aby zachować historię wykonanych prac.

## 3. Przykładowe komendy Git

Zamień `docs/przypadki-uzycia` na nazwę gałęzi odpowiednią do swojego zadania.

```bash
git switch main
git pull origin main
git switch -c docs/przypadki-uzycia

# tutaj wprowadź zmiany w plikach

git add .
git commit -m "Dodaj diagram i scenariusze przypadków użycia"
git push -u origin docs/przypadki-uzycia
```

Następnie na GitHub otwórz Pull Request: **base = main**, **compare = docs/przypadki-uzycia**. Po merge wróć do głównej gałęzi:

```bash
git switch main
git pull origin main
```

## 4. Ochrona gałęzi main

Gałąź `main` jest główną, wspólną wersją projektu. Dla repozytorium należy skonfigurować GitHub Ruleset obejmujący `main`, który:

- wymaga Pull Request przed scaleniem;
- wymaga co najmniej jednej akceptacji od osoby innej niż autor;
- wymaga rozwiązania komentarzy / wątków recenzji przed scaleniem;
- blokuje force-push i usunięcie `main`.

Nie należy włączać wymaganych status checks, jeżeli projekt nie ma skonfigurowanych odpowiednich automatycznych testów. Konfigurację ruleset trzeba potwierdzić w **Settings → Rules → Rulesets**. Sam zapis tej zasady w dokumentacji nie włącza ochrony automatycznie.

## 5. Tagi i Releases — zapis wersji do oceny

Gałąź i tag rozwiązują różne zadania:

- **branch** to miejsce pracy nad zmianą; przesuwa się, gdy dodajemy kolejne commity;
- **tag** wskazuje konkretny commit i pozwala wrócić do dokładnego stanu projektu;
- **Release** to opublikowany opis wersji powiązany z tagiem.

Dla przeglądu M1 materiały zajęć 7 wskazują tag **`v0.5`** oraz Release **„M1 — specyfikacja wymagań”**.

Zasady:

1. Utwórz tag `v0.5` na sprawdzonym commicie z `main`, zgodnie z terminem podanym przez prowadzącego.
2. Opublikuj Release z tym tagiem; w opisie wymień zawartość wersji, znane braki i Issues z poprawkami M1.
3. **Nie przesuwaj i nie nadpisuj tagu `v0.5`.** To stały punkt odniesienia do przeglądu.
4. Poprawki po oznaczeniu wersji wprowadzaj zwykłą ścieżką branch → PR → review → merge do `main`. Nie zmieniaj zawartości starego tagu; następną zatwierdzoną wersję oznacz nowym tagiem.

Aby obejrzeć wersję w interfejsie GitHub, otwórz listę gałęzi / tagów i wybierz **Tags → v0.5**. Lokalnie można przełączyć się na tag w trybie odczytu:

```bash
git switch --detach v0.5
```

Aby ponownie pracować nad aktualnym projektem, wróć do `main`:

```bash
git switch main
git pull origin main
```

Nie wykonuj nowych zmian bezpośrednio w stanie `detached HEAD`. Jeżeli trzeba przygotować poprawkę na podstawie starej wersji, utwórz nową gałąź od tagu, a następnie przeprowadź ją przez PR.

## 6. Co jest ważne przy ocenie

- Prowadzący ocenia wersję oznaczoną tagiem, a nie przypadkowy bieżący stan `main`.
- Poprawki z przeglądu zapisuj jako osobne Issues z etykietą `M1-poprawka`, właścicielem i kryterium zamknięcia.
- Poprawkę kończ PR-em z `Closes #<numer>`, po jej rzeczywistym sprawdzeniu.
- Współautorzy wykonują wzajemne review — autor zmiany nie zatwierdza własnego PR.

## Źródło zasad

Zasady wersjonowania, tagu `v0.5` i Release pochodzą z materiałów do zajęć 7, w szczególności części **M. Drabina Git — od dziś: tag v0.5 i Release**. Praktyka gałąź → Pull Request → review innej osoby → merge oraz wzór nazewnictwa gałęzi odpowiada przykładowemu repozytorium RoomBook do tych samych zajęć.
