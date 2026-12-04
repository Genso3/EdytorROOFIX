# Edytor ROOFIX — wersja webowa (GitHub Pages)

Wariant „Edytora kresek” pod punkty kotwiczące ROOFIX. Cały program jest w jednym pliku `index.html`, razem z logo CWL i skryptami pomocniczymi.

## Co wrzucić do repo
- `index.html`: cały program.
- `README.md`: opcjonalnie.

Proponowane nowe repo: `genso3/EdytorROOFIX`. Nie nadpisuj `EdytorAdam`, to osobne narzędzie.

## Jak wgrać przez stronę GitHuba
1. Na GitHubie: **New repository**, nazwa `EdytorROOFIX`, ustaw **Public** (darmowe GitHub Pages działa tylko dla repo publicznych).
2. **Add file → Upload files**, przeciągnij `index.html` (i ewentualnie `README.md`), na dole **Commit changes**.
3. **Settings → Pages → Build and deployment**: Source **Deploy from a branch**, branch `main`, folder `/ (root)` → **Save**.
4. Po ~1–2 minutach edytor działa pod adresem `https://genso3.github.io/EdytorROOFIX/`.
5. Każda kolejna wersja: wgraj nowy `index.html` tak samo (GitHub podmieni plik). Jeśli widzisz starą wersję, odśwież z pominięciem cache: **Ctrl+Shift+R**.

## Czym różni się od Edytora kresek
- Nie ma wyposażenia: pomostu, drabiny dachowej ani drabiny fasadowej (narzędzia, skróty B/D/F i przyciski w legendzie zostały usunięte).
- Od startu są dwa typy punktów: **Punkt wzmocniony Ø48,3** (koło pełne) i **Punkt smukły Ø16** (pierścień). Kolejne typy dodasz przyciskiem „+ Punkt”.
- Przy narzędziu Punkt lub Szyk punktów na górnym pasku jest pole **Kształt**: koło pełne, pierścień, pierścień z kropką, kwadrat, trójkąt, romb. Ten sam symbol jest na rysunku, w legendzie tabelki i w PDF.
- System linowy rysujesz Linią po punktach. Linia przyciąga się do punktów.
- Autozapis jest w osobnej bazie przeglądarki, więc nie miesza się z sesją Edytora kresek, choć obie strony są na `genso3.github.io`.

## Wymaga internetu
Eksport PDF i czcionka z polskimi znakami ładują się z CDN, więc strona musi mieć dostęp do sieci.
