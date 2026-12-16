# Dodatek do ADR-001 — narzędzie źródłowe dla makiet UI

**Status:** propozycja do zatwierdzenia przez zespół; nie potwierdza wspólnej decyzji ani dostępu wszystkich członków.

## Propozycja
Dla makiet niskiej szczegółowości proponuje się diagrams.net (draw.io) jako narzędzie źródłowe.

## Uzasadnienie
1. Źródła `.drawio` są tekstowe/XML i mogą być wersjonowane w Git.
2. Diagramy można eksportować do SVG/PNG i przeglądać w Pull Request.
3. Narzędzie jest już wymienione w ADR-001 dla diagramów BPMN/UML.
4. Makiety mogą być poprawiane bez konieczności utrzymywania osobnego binarnego projektu.

## Warunki
- Zespół potwierdza dostęp do edycji źródeł.
- Jeżeli wybór pozostaje przy Penpot, makiety należy odtworzyć lub zaimportować do wspólnego projektu i dołączyć źródłowy plik/projekt.
- Po decyzji należy zaktualizować ADR-001 i odnotować akceptację w Issue/PR.
