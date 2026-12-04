# Edytor ROOFIX — notatka projektu (wariant „Edytor kresek” pod produkty ROOFIX; baza skopiowana 4.12.2026)

**Główny plik:** `Edytor ROOFIX.dc.html` — to jest cały program (otwiera się w przeglądarce).
**Logo:** `uploads/logo-cwl.png` (CWL Roof Safety).

## Co to robi
Lekki edytor: nanoszenie grubych kresek na rysunek PDF (eksport z CAD), złożenie tego na **arkuszu A3 z ramką i tabelką (kartuszem)** i zapis do nowego PDF-a.

- Tło rysunku renderowane jest z **wektorów PDF** przez własne odtwarzanie operatorów pdf.js (pomija „soft-mask", który zawiesza standardowy renderer na plikach z CAD-a). Rysuje się w ~60 ms zamiast wieszać na minuty.
- Eksport robi **pdf-lib**: tworzy nowy arkusz A3, `embedPdf` osadza stronę źródłową (wektor, bez renderowania), `drawPage` skaluje ją w pole rysunku, dorysowuje ramkę, kreski, tabelkę, logo.
- Polskie znaki: font Roboto (latin-ext, 400 + 700) wbudowany przez `@pdf-lib/fontkit`; fallback do Helvetica z transliteracją.

## Format arkusza (A0–A4) — powiązany z plikiem
- **Format wykrywany automatycznie z wgranego PDF-a** (`autoFormat` porównuje dłuższą krawędź strony źródłowej z A4/A3/A2/A1/A0) → duże rysunki (A0/A1) dostają duży arkusz roboczy i taki sam PDF na wyjściu, zamiast być ściskane do A3. Orientacja też z pliku (poziom/pion).
- Ręczna zmiana w panelu „Format arkusza” (select A0–A4 + Poziomo/Pionowo). `changeSheet` przelicza kreski proporcjonalnie (stary → nowy prostokąt rysunku, ta sama proporcja) i skaluje kalibrację; czyści Cofnij/Ponów (współrzędne są w punktach arkusza, więc zmiana formatu unieważnia historię).
- **Skala tabelki i tekstów:** `this.tk = (długa krawędź/420)^0.75` (A3 = 1, A4 ≈ 0,77, A0 ≈ 2,2). Tabelka = 165×48 mm × tk; `L.k` i wszystkie `L.fs`, paddingi itp. mnożone przez k. Pola tbW/tbH w `FORMATS` nieużywane.
- `FORMATS` = wymiary mm + margines + rozmiar tabelki na format. `applyFormat(fmt,orient)` ustawia `this.W/H/m/tbWmm/tbHmm/bgScale`. `bgScale` = `min(BG_BASE, 5000/długaKrawędź)` — stała gęstość jak na A3, ale canvas ograniczony do ~5000 px na większych formatach. Format zapamiętany per dokument (w snapshot).

## Tabelka (WYSIWYG)
- Ramka rysunkowa, rysunek wpasowany w pole nad tabelką, **tabelka w prawym dolnym rogu**: logo CWL, legenda typów kresek + pola Nazwa rysunku / Opracował / Projekt / Data.
- Legenda w tabelce pokazuje tylko typy użyte na danej stronie (`usedLegend` + `eqUsed`) — nowy rysunek ma pustą legendę; panel po prawej nadal zawiera wszystkie typy do rysowania.
- Wszystkie pola tabelki edytowalne w panelu po prawej. Checkbox „Pokaż ramkę i tabelkę" chowa/pokazuje całość (też w PDF).
- `computeLayout(srcW,srcH)` to JEDNO źródło prawdy o układzie (pt, y-down) — używane i przez podgląd (DOM × `bgScale`) i przez eksport (flip y). Czyta `this.W/H/m/tbWmm/tbHmm` (zależne od formatu).
- Multistrona: jeden arkusz (bieżącego formatu) na każdą stronę źródłową.

## Funkcje
- Narzędzia: Linia (Shift = poziom/pion), Odręcznie, Szyk punktów, Przesuń (panorama), Gumka.
- **Szyk punktów** (`type:'array'`, pola `pts:[a,b]`, `count`, `aid`): przeciągasz linię roboczą, zostają same punkty — pierwszy i ostatni na końcach, rozstaw równy. Wymaga kalibracji (bez niej `startArrayTool` blokuje i pokazuje komunikat). Klik na szyk zaznacza go; na pasku: liczba punktów (−/+ lub wpisanie) oraz rozstaw w jednostce kalibracji (wpisanie rozstawu przelicza liczbę punktów i wyrównuje go tak, żeby zmieścił się równo). Przycisk „Rozbij na punkty" zamienia szyk na osobne punkty. Etykieta `n × rozstaw` tylko na zaznaczonym/rysowanym szyku. Punkty szyku liczą się do legendy, zestawienia i eksportu PDF (rysowane jak zwykłe punkty).
- **Punkt asekuracyjny** = pełny kwadrat (`ptShapes`), rozmiar z suwaka „Rozmiar” (`sizeMm`, mm na arkuszu, niezależnie od kalibracji; `ptSizePt`). PDF: `pdfPtShapes`.
- **Ława (B) / Drabina (D)** (`type:'bench'|'ladder'`, `pts:[a,b]`, `mpp` = mm/pt z chwili rysowania jako zapas): przeciągasz jak linię, blok rysuje się w skali rzeczywistej z kalibracji (`eqQuads`). Ława 350 mm, pełna z białymi poprzeczkami co 75 mm. Drabina 400 mm: 2 pełne podłużnice + szczeble co 300 mm, pierwszy/ostatni 150 mm od końca (przy długości nie będącej wielokrotnością 300 zapas dzielony równo na oba końce). Wymaga kalibracji (`startEqTool`). Liczą się w podsumowaniu (szt. + długości), eksport PDF przez `drawSvgPath`. Typy pomostu/drabiny są wpisami w `legend` (`kind:'bench'|'ladder'`, wiele typów, „+ Pomost”/„+ Drabina”, `activeEq[kind]`), kreska ma `styleId`; stare kreski bez styleId → `eqStyle`/`sidOf` biorą pierwszy typ danego rodzaju. Kolor z paska u góry; w tabelce pojawiają się z uproszczonym symbolem (`eqSample`), gdy są użyte na stronie.
- **Typy kresek (legenda):** nazwa, kolor, grubość (mm), styl ciągły/kreskowany. Rysujesz aktywnym typem; zmiana koloru/grubości na pasku zmienia wszystkie kreski tego typu.
- **Suma długości (na dole):** per typ kresek; `groupRuns` łączy kreski tego samego typu stykające się końcami (lub końcem z bokiem innej — trójnik) w jeden odcinek (tolerancja = max(4 pt, 2× grubość)). Format: `Typ: 27,0+5,0=32,0 m (narożniki: 1, odcinki: 2)`. Narożnik = styk 2 końców pod kątem (współliniowe = 0), trójnik = 1.
- **Lista odcinków** (prawa część pola obok tabelki, `detailLayout`/`drawDetails`): `1. 27,0 m (20,0 + 7,0), narożniki: 1, punkty: 4` (punkty = punkty/szyki leżące na odcinku), numeracja wspólna dla strony, kolumny gdy brak miejsca. Na rysunku kółko z numerem (25% długości najdłuższego boku odcinka), widoczne gdy „Pokaż długości" + kalibracja; też w PDF. Osobny przełącznik „Pokaż listę odcinków” (`showRuns`) chowa listę i kółka.
- Kreski przechowywane w punktach **arkusza A3** (nie strony źródłowej) → eksport 1:1 z podglądem.
- **Edytuj (E):** przeciąganie końców kresek/szyków/wymiarów; końce stykające się w tym punkcie idą razem. Klik na kresce zaznacza jej odcinek (żółte podświetlenie + wiersz w liście); klik w wiersz listy też zaznacza. Delete usuwa zaznaczoną kreskę/szyk, Esc odznacza.
- **Przyciąganie (snap):** `snapTo` — końce kresek/punkty, potem rzut na kreskę (trójnik); tolerancja 10 px ekranu. Różowe kółko = punkt przyciągania.
- **Od narożnika (R)** (`refPick`/`refPt`/`refPreview`, `refXmm`/`refYmm`, `REF_TOOLS`): pasek przy narzędziach Punkt/Linia/Szyk/Wymiar/Ława/Drabina. R → klik narożnika (snap) → klik w stronę dachu: powstaje **punkt pomocniczy** (`refMarks` {x,y,page,doc}, `addRefMark`, `curMarks`) w odległości X,Y (ćwiartka wg kursora, `refTarget`); tryb trwa (kolejne narożniki) do Esc/R. Punkty pomocnicze przyciągają (`findEnd`), nie idą do PDF/legendy, gumka je usuwa, przycisk „Usuń pomocnicze”. Poniższe „Dwa narożniki”/„Wymiaruj” wyłączone (kod został, nieużywany). Wartości w jednostce kalibracji, szybkie 2,0/2,5 m. Wymaga kalibracji. Enter w polu przy Punkcie stawia punkt. **Dwa narożniki** (narzędzia 2-punktowe): R → narożnik 1 → R → narożnik 2 (`refPt2`) → klik w stronę dachu: `refPair` daje start/koniec X od każdego narożnika wzdłuż krawędzi i Y prostopadle; podgląd jako `draft`, zapis `commitPair`. Przełącznik „Wymiaruj” (`refDimsOn`, domyślnie wł.) dodaje kreski typu `dim` dla odsunięć X i Y (`refDimsSingle` / `pr.dims` z `refPair`, `_refDims` dokładane przy zapisie).
- **Skróty:** L linia, P punkt, S szyk, W wymiar, E edytuj, G gumka, H / przytrzymana Spacja = przesuń; podpowiedzi w `title` przycisków.
- **Autozapis:** IndexedDB `kreski-edytor`/`auto`/`last` (`buildProjectData(true)` z surowymi bajtami PDF), co ~1,2 s po zmianie. Na ekranie startowym przycisk „Przywróć ostatnią sesję”. `beforeunload` ostrzega, gdy `_dirty` (zerowane po Zapisz roboczy / eksporcie PDF).
- Zoom (kółko / przyciski / Dopasuj — auto-fit po wczytaniu), Cofnij/Ponów (Ctrl+Z / Ctrl+Shift+Z), Wyczyść.
- „Otwórz PDF" — wczytuje dowolny inny plik PDF. „Zapisz PDF A3" — pobiera `<nazwa>_A3.pdf`.

## Stan / pomysły na przyszłość (do zrobienia)
- Strzałki i wymiarowanie.
- (zrobione) Wybór formatu arkusza A0–A4 + orientacja, z autodetekcją z pliku.

## Uwagi techniczne
- Grubość w mm → punkty PDF: `mm * 2.834645669`.
- **Tekst z PDF (cyfry wymiarowe itp.):** `replay` rysuje w układzie strony (y w górę, przez `vp.transform`), a generator glifów pdf.js robi wewnętrznie `scale(size,-size)` — dlatego glify wychodziły „w lustrzanym odbiciu". W `drawText` przed `gen()` dajemy `ctx.scale(1,-1)`, żeby skasować nadmiarowy flip (tekst prosto). Dotyczy podglądu i eksportu JPEG/large-mode; wektorowy eksport PDF (`embedPdf`) był i jest OK.
- `componentDidUpdate` ponownie nakłada transform (React kasuje imperatywny `style.transform` przy re-renderze) oraz wymusza jednorazowy auto-fit po wczytaniu (`_fitted`).

## Zmiany w wariancie ROOFIX
- Usunięte wyposażenie: pomost, drabina, drabina fasadowa (grupa narzędzi, skróty B/D/F, przyciski „+ Pomost/+ Drabina”; `eqDefaults()` zwraca []). Kod rysowania wyposażenia został, nieużywany.
- Punkty: typ w legendzie ma `shape` (`circle|ring|target|square|triangle|diamond`, `PT_SHAPES()`), wybór kształtu na górnym pasku („Kształt”) przy narzędziu Punkt/Szyk. `ptShapes()` zwraca ścieżki SVG ({d,fill,stroke,sw}) — wspólne dla podglądu, legendy i PDF (`pdfPtShapes` → `drawSvgPath`). Stare typy bez `shape` = kwadrat.
- Domyślne typy punktów: „Punkt wzmocniony Ø48,3” (koło pełne, 6 mm, `dia:48.3`) i „Punkt smukły Ø16” (pierścień, 4,5 mm, `dia:16`), oba widoczne w panelu od startu.
- Autozapis w osobnej bazie IndexedDB `kreski-edytor-roofix`.
