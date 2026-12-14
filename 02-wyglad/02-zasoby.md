---
id: "2.2"
title: "Zasoby: obrazy, fonty i ikony"
difficulty: "beginner"
section: "02-wyglad"
prerequisites:
  - "Motyw: kolory, style tekstu, jasny i ciemny"
---

# 2.2 Zasoby: obrazy, fonty i ikony

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Motyw: kolory, style tekstu, jasny i ciemny](01-motyw.md)
- **Cele nauki:**
  1. Dołączać pliki do aplikacji jako zasoby (assets) w `pubspec.yaml` i wczytywać obrazy przez `Image.asset`
  2. Przygotować warianty obrazu dla różnych gęstości ekranu (`2.0x`, `3.0x`) i wiedzieć, jak Flutter wybiera wariant
  3. Dodać własny font z legalnego źródła, sprawdzić jego licencję i spełnić jej warunki
  4. Używać ikon Material i rozumieć, co robi tree-shaking ikon
  5. Wiedzieć, jak zasoby trafiają do aplikacji desktopowej, a jak są pobierane w przeglądarce

---

Do tej pory wszystko, co widziałeś na ekranie, Flutter rysował sam: teksty fontem domyślnym, kolory z motywu, ikony z wbudowanego fontu ikon. Prawdziwa aplikacja ma jednak własne pliki: logo, ilustracje, font marki, dane startowe. Trzeba je dołączyć do aplikacji, a potem wczytać z kodu, i to tak, żeby obraz był ostry na zwykłym monitorze, na ekranie Retina i w przeglądarce.

W tym module zbudujesz jeden ekran: nagłówek pisany własnym fontem, obrazek w trzech wariantach rozdzielczości (każdy wariant ma wypisane, którym jest, więc od razu zobaczysz, który Flutter wybrał), kilka ikon Material i przycisk otwierający stronę licencji, na której pojawi się licencja fontu.

## 1. Pliki zasobów i `pubspec.yaml`

Zasób (asset) to dowolny plik dołączony do aplikacji przy budowaniu: obraz, font, plik JSON, tekst. Flutter nie dołącza wszystkiego z katalogu projektu. Bierze tylko to, co wymienisz w sekcji `flutter:` pliku `pubspec.yaml`. Zasoby trzyma się zwykle w katalogu `assets/` w korzeniu projektu (obok `lib/`). Przykłady tego modułu mają swój podkatalog, żeby nie mieszać się z innymi:

```text
assets/
└── m2_2/
    ├── fonty/
    │   ├── Lobster-Regular.ttf
    │   └── OFL.txt
    └── obrazy/
        ├── odznaka.png
        ├── 2.0x/
        │   └── odznaka.png
        └── 3.0x/
            └── odznaka.png
```

Skąd wziąć te pliki, opisują sekcje 2 i 3. Najpierw zobacz, jak je zadeklarować. Zmiana w `pubspec.yaml` dopisuje do sekcji `flutter:` listę zasobów i jedną rodzinę fontów:

```diff
 flutter:
   uses-material-design: true
   generate: true
+  assets:
+    - assets/m2_2/obrazy/
+    - assets/m2_2/fonty/OFL.txt
+  fonts:
+    - family: Lobster
+      fonts:
+        - asset: assets/m2_2/fonty/Lobster-Regular.ttf
```

### Jak to działa

- **Wpis kończący się `/` to katalog.** Dołącza wszystkie pliki leżące **bezpośrednio** w tym katalogu, ale nie w jego podkatalogach. Wyjątkiem są podkatalogi wariantów rozdzielczości (`2.0x/`, `3.0x/`): trafiają do aplikacji jako warianty plików z katalogu nadrzędnego. Sprawdzone na buildzie: plik w podkatalogu `obrazy/inne/` nie trafił do paczki, a oba warianty `odznaka.png` trafiły.
- **Wpis bez `/` to pojedynczy plik**, jak `OFL.txt` (nie chcemy dołączać przez katalog `fonty/` drugiej kopii pliku `.ttf`).
- **`fonts:`** deklaruje rodzinę fontów. `family` to nazwa, której użyjesz w kodzie (`fontFamily: 'Lobster'`), `asset` to plik. Rodzina może mieć kilka plików z parametrami `weight:` (np. `700` dla pogrubienia) i `style: italic`; Flutter wybierze właściwy plik według `fontWeight` i `fontStyle` stylu tekstu.
- **`uses-material-design: true`** było w projekcie od początku. To ono dołącza font z ikonami Material (`MaterialIcons-Regular.otf`), z którego korzysta `Icon(Icons.…)`.

> **Pułapka:** YAML jest wrażliwy na wcięcia. `assets:` i `fonts:` muszą być wcięte tak jak `uses-material-design:` (dwie spacje pod `flutter:`), a elementy list o kolejne dwie. Zasób z literówką w ścieżce albo pominięty w `pubspec.yaml` nie zatrzyma kompilacji. Dowiesz się o nim dopiero przy próbie wczytania: `Unable to load asset: "assets/m2_2/obrazy/brak.png".`

Po zmianie `pubspec.yaml` zrób `flutter pub get`, a jeśli aplikacja działa, przerwij `flutter run` i uruchom ją od nowa. Lista zasobów i fontów jest częścią budowania, więc nie licz na hot reload.

## 2. Obrazy i warianty rozdzielczości

### Gęstość pikseli

Flutter liczy rozmiary w **pikselach logicznych**. Obrazek o szerokości 120 ma 120 pikseli logicznych zarówno na zwykłym monitorze, jak i na ekranie Retina. Różni się tylko liczba fizycznych pikseli przypadających na jeden logiczny: to **gęstość pikseli** (`devicePixelRatio`). Monitor bez skalowania ma 1.0, ekran Retina w Macu 2.0. W przeglądarce gęstość zależy też od powiększenia strony.

Obraz 120×120 pikseli wyświetlony w polu 120×120 logicznych na ekranie o gęstości 2.0 zostanie rozciągnięty na 240×240 fizycznych i będzie rozmyty. Dlatego przygotowuje się kilka wariantów tego samego obrazu:

| Plik | Rozmiar w pikselach | Dla gęstości |
|---|---|---|
| `obrazy/odznaka.png` | 120×120 | 1.0 (wariant bazowy) |
| `obrazy/2.0x/odznaka.png` | 240×240 | 2.0 |
| `obrazy/3.0x/odznaka.png` | 360×360 | 3.0 |

W kodzie podajesz **zawsze ścieżkę wariantu bazowego**. Wybór wariantu należy do Fluttera.

### Skąd wziąć obrazek

Do przykładu obrazki wygenerujesz sam programem ImageMagick, żeby nie zależeć od żadnej grafiki z sieci. Każdy wariant to kółko z napisem „1x”, „2x” albo „3x”, więc na ekranie zobaczysz, który wariant Flutter wczytał. Kolor kółka to kolor źródłowy projektu: to treść obrazka, a nie kolor interfejsu, więc zasada „kolory z motywu” go nie dotyczy. Napis używa fontu Lobster, który pobierzesz w sekcji 3, więc wykonaj to polecenie po tamtej sekcji (albo zamień ścieżkę fontu na dowolny inny plik `.ttf`):

```console
$ mkdir -p assets/m2_2/obrazy/2.0x assets/m2_2/obrazy/3.0x
$ nix-shell -p imagemagick --run '
for s in 1 2 3; do
  r=$((120*s)); d=""; [ $s -gt 1 ] && d="$s.0x/"
  magick -size ${r}x${r} xc:none -fill "#3F6FB5" -draw "circle $((r/2)),$((r/2)) $((r/2)),$((r/40))" \
    -fill "#FFFFFF" -font assets/m2_2/fonty/Lobster-Regular.ttf -pointsize $((56*s)) -gravity center -annotate +0+0 "${s}x" \
    -strip assets/m2_2/obrazy/${d}odznaka.png
done'
```

(Jeśli masz ImageMagick zainstalowany inaczej, wystarczy sama pętla.) Pętla dla `s` = 1, 2, 3 tworzy obraz o boku `120·s` z kołem i napisem o rozmiarze `56·s` punktów i zapisuje go do katalogu wariantu.

### `Image.asset`

Wczytanie obrazu to jeden widget. Ścieżka jest taka, jak w `pubspec.yaml` (od korzenia projektu), `width` i `height` to rozmiar w pikselach logicznych, a `semanticLabel` to opis dla czytnika ekranu, który jak każdy tekst dla użytkownika idzie przez `l10n`:

```dart nocheck
            // Flutter sam wybierze odznaka.png, 2.0x/ albo 3.0x/.
            Image.asset(
              'assets/m2_2/obrazy/odznaka.png',
              width: 120,
              height: 120,
              semanticLabel: l10n.zasobyOdznakaOpis,
            ),
```

Pod obrazkiem ekran wypisuje aktualną gęstość z `MediaQuery.devicePixelRatioOf(context)`, żeby było widać, do czego Flutter dopasował wariant.

### Jak Flutter wybiera wariant

Reguła jest w kodzie frameworka (`painting/image_resolution.dart`): wariant o dokładnie tej gęstości, a jeśli go nie ma, to dla gęstości poniżej 2.0 najbliższy **większy** wariant (bo na ekranach o dużych fizycznych pikselach rozmycie po powiększeniu bardziej rzuca się w oczy), a od 2.0 w górę **najbliższy**. Dla naszych trzech wariantów:

| Gęstość ekranu | Wybrany plik |
|---|---|
| 1.0 | `odznaka.png` |
| 1.5 | `2.0x/odznaka.png` |
| 2.0 i 2.5 | `2.0x/odznaka.png` |
| 3.0 i więcej | `3.0x/odznaka.png` |

Niezależnie od wariantu obraz zajmuje 120×120 pikseli logicznych: Flutter zna skalę wariantu i dzieli przez nią rozmiar pliku.

## 3. Własny font

### Skąd wziąć font i co mówi licencja

Fontu nie można po prostu skopiować z systemu: większość fontów systemowych ma licencje, które nie pozwalają dołączać ich do własnych programów. Bezpiecznym źródłem są fonty na **SIL Open Font License 1.1 (OFL)**, na przykład z repozytorium Google Fonts na GitHubie (`github.com/google/fonts`, katalog `ofl/`). OFL pozwala używać fontu w aplikacjach, także komercyjnych, i rozpowszechniać go razem z nimi. Warunki, które dotyczą nas:

- kopia fontu musi być rozpowszechniana razem z informacją o prawach autorskich i tekstem licencji,
- fontu nie wolno sprzedawać samodzielnie,
- zmodyfikowana wersja nie może używać zastrzeżonej nazwy fontu (Reserved Font Name).

W przykładzie użyjemy fontu **Lobster** (projekt Impallari Type, prawa autorskie: The Lobster Project Authors): wyraźnie odróżnia się od domyślnego, więc od razu widać, że działa. Pobierz font, licencję i metadane z oficjalnego repozytorium Google Fonts:

```console
$ mkdir -p assets/m2_2/fonty
$ cd assets/m2_2/fonty
$ nix-shell -p curl --run '
curl -sSL -o Lobster-Regular.ttf https://raw.githubusercontent.com/google/fonts/main/ofl/lobster/Lobster-Regular.ttf
curl -sSL -o OFL.txt https://raw.githubusercontent.com/google/fonts/main/ofl/lobster/OFL.txt
curl -sSL -o /tmp/METADATA.pb https://raw.githubusercontent.com/google/fonts/main/ofl/lobster/METADATA.pb'
$ head -3 OFL.txt
Copyright 2010 The Lobster Project Authors (https://github.com/impallari/The-Lobster-Font), with Reserved Font Name "Lobster".

This Font Software is licensed under the SIL Open Font License, Version 1.1.
$ grep -E 'license|subsets' /tmp/METADATA.pb
license: "OFL"
subsets: "cyrillic"
subsets: "cyrillic-ext"
subsets: "latin"
subsets: "latin-ext"
subsets: "menu"
subsets: "vietnamese"
$ cd ../../..
```

Dwie rzeczy warto sprawdzić przed użyciem fontu. Pierwsza to licencja: pierwsza linia `OFL.txt` mówi, kto ma prawa i jaka nazwa jest zastrzeżona, a `METADATA.pb` potwierdza `license: "OFL"`. Druga to **polskie znaki**: zestaw `latin-ext` zawiera litery takie jak ą, ę, ł, ź. Font bez nich wyświetliłby „Zaż_łć” z dziurami albo z literami z innego fontu. Można to też sprawdzić bezpośrednio w pliku, np. biblioteką `fontTools` w Pythonie: wszystkie znaki `ąćęłńóśźżĄĆĘŁŃÓŚŹŻ` są w tablicy znaków fontu Lobster.

> **Pułapka:** sama obecność fontu w aplikacji nie spełnia licencji OFL: tekst licencji musi jechać razem z nim. W aplikacji Fluttera robi się to przez `LicenseRegistry`, opisane niżej. Bez tego font jest w paczce aplikacji, a licencji w niej nie ma.

### Użycie fontu w stylu tekstu

Font deklarowany w `pubspec.yaml` jest dostępny pod nazwą rodziny. Zgodnie z zasadą „style z motywu” bierzesz styl z `textTheme` i zmieniasz w nim tylko rodzinę. Rozmiar, grubość i kolor dalej pochodzą z motywu:

```dart nocheck
            // Własny font: tylko rodzina, rozmiar nadal z textTheme.
            Text(
              l10n.zasobyNaglowek,
              style: style.headlineLarge?.copyWith(fontFamily: 'Lobster'),
            ),
```

Gdyby cała aplikacja miała używać tego fontu, nie wpisywałbyś go w każdym widgecie, tylko w motywie: `ThemeData(fontFamily: 'Lobster', colorScheme: …)` albo `textTheme.apply(fontFamily: …)` w pliku motywu, tak jak motywy komponentów z [modułu 2.1](01-motyw.md).

> **Pułapka:** literówka w nazwie rodziny (`'lobster'`, `'Lobster Regular'`) nie daje żadnego błędu. Flutter po prostu użyje fontu domyślnego. Jeśli tekst wygląda „zwyczajnie”, porównaj `fontFamily` z polem `family` w `pubspec.yaml` znak po znaku.

### Licencja w aplikacji: `LicenseRegistry`

Flutter ma wbudowaną stronę licencji (`showLicensePage`), na której automatycznie są licencje wszystkich pakietów Darta użytych w aplikacji. Font nie jest pakietem, więc jego licencję dopisujesz sam. `LicenseRegistry.addLicense` przyjmuje funkcję zwracającą strumień wpisów; tu jest to generator `async*` (znasz go z [tutorialu Darta o generatorach](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/03-functions/04-generators.md)), który wczytuje tekst `OFL.txt` z zasobów przez `rootBundle.loadString` i oddaje jeden wpis:

```dart nocheck
/// Licencja OFL wymaga dołączenia jej tekstu do aplikacji z fontem.
void zarejestrujLicencjeFontu() {
  LicenseRegistry.addLicense(() async* {
    final tekst = await rootBundle.loadString('assets/m2_2/fonty/OFL.txt');
    yield LicenseEntryWithLineBreaks(['Lobster'], tekst);
  });
}
```

Funkcja jest wywoływana leniwie: plik `OFL.txt` jest wczytywany dopiero wtedy, gdy ktoś otworzy stronę licencji, a nie przy starcie aplikacji. `main` tylko rejestruje funkcję przed `runApp`.

## 4. Ikony Material i tree-shaking

`Icon(Icons.palette)` to w rzeczywistości jeden znak z fontu `MaterialIcons-Regular.otf`, który `uses-material-design: true` dołącza do aplikacji. Font ma ponad 1,6 MB, bo zawiera kilka tysięcy ikon. Aplikacja używa zwykle kilkunastu.

Dlatego przy budowaniu wersji release (`flutter build web`, `flutter build macos`, `flutter build linux`) narzędzie Fluttera przegląda skompilowany kod, zbiera wszystkie **stałe** `IconData` (każde `Icons.coś` jest stałą) i wycina z fontu pozostałe znaki. To tree-shaking ikon. Budowanie tego przykładu na web wypisuje:

```text
Font asset "MaterialIcons-Regular.otf" was tree-shaken, reducing it from 1645184 to 1524 bytes (99.9% reduction). Tree-shaking can be disabled by providing the --no-tree-shake-icons flag when building your app.
```

Z 1,6 MB zostało 1,5 KB. W trybie debug (`flutter run`) tree-shaking nie działa, więc tam font jest pełny.

> **Pułapka:** narzędzie widzi tylko ikony zapisane w kodzie jako stałe. Jeśli zbudujesz ikonę w czasie działania, np. `IconData(int.parse(kodZBazy, radix: 16), fontFamily: 'MaterialIcons')`, jej znaku może nie być w przyciętym foncie i w wersji release zobaczysz pusty prostokąt zamiast ikony, choć w debugu wszystko działało. W naszej próbie `flutter build web` z takim kodem zakończył się sukcesem bez ostrzeżenia, a font został przycięty do 1004 bajtów, czyli bez tej ikony. Trzymaj się `Icons.…` (np. mapuj nazwy z bazy na stałe przez `switch`); jeśli naprawdę potrzebujesz dowolnych ikon w czasie działania, buduj z `--no-tree-shake-icons`.

## 5. Cały przykład

<details><summary>Pełny plik: <code>lib/m2_2/zasoby.dart</code> (74 linie)</summary>

```dart
// plik: lib/m2_2/zasoby.dart
import 'package:flutter/foundation.dart';
import 'package:flutter/services.dart';
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() {
  zarejestrujLicencjeFontu();
  runApp(const AplikacjaPrzykladu(ekran: EkranZasobow()));
}

/// Licencja OFL wymaga dołączenia jej tekstu do aplikacji z fontem.
void zarejestrujLicencjeFontu() {
  LicenseRegistry.addLicense(() async* {
    final tekst = await rootBundle.loadString('assets/m2_2/fonty/OFL.txt');
    yield LicenseEntryWithLineBreaks(['Lobster'], tekst);
  });
}

class EkranZasobow extends StatelessWidget {
  const EkranZasobow({super.key});

  @override
  Widget build(BuildContext context) {
    final l10n = context.l10n;
    final schemat = Theme.of(context).colorScheme;
    final style = Theme.of(context).textTheme;
    final gestosc = MediaQuery.devicePixelRatioOf(context);
    return Scaffold(
      appBar: AppBar(title: Text(l10n.zasobyTytul)),
      body: Center(
        child: Column(
          mainAxisSize: MainAxisSize.min,
          spacing: 16,
          children: [
            // Własny font: tylko rodzina, rozmiar nadal z textTheme.
            Text(
              l10n.zasobyNaglowek,
              style: style.headlineLarge?.copyWith(fontFamily: 'Lobster'),
            ),
            // Flutter sam wybierze odznaka.png, 2.0x/ albo 3.0x/.
            Image.asset(
              'assets/m2_2/obrazy/odznaka.png',
              width: 120,
              height: 120,
              semanticLabel: l10n.zasobyOdznakaOpis,
            ),
            Text(
              l10n.zasobyGestosc(gestosc.toStringAsFixed(1)),
              style: style.bodyLarge,
            ),
            Row(
              mainAxisSize: MainAxisSize.min,
              spacing: 16,
              children: [
                Icon(Icons.image, color: schemat.primary),
                Icon(Icons.font_download, color: schemat.primary),
                Icon(Icons.palette, color: schemat.primary),
              ],
            ),
            TextButton(
              onPressed: () => showLicensePage(
                context: context,
                applicationName: l10n.tytulAplikacji,
              ),
              child: Text(l10n.zasobyLicencje),
            ),
          ],
        ),
      ),
    );
  }
}
```

</details>

Ikony mają kolor `primary` z motywu, a przycisk „Licencje” otwiera stronę licencji Fluttera. `showLicensePage` dostaje nazwę aplikacji z `l10n`, bo strona wyświetla ją w nagłówku.

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "zasobyTytul": "Zasoby: obraz, font, ikony",
  "@zasobyTytul": {"description": "Tytuł ekranu o zasobach (moduł 2.2)"},
  "zasobyNaglowek": "Zażółć gęślą jaźń",
  "@zasobyNaglowek": {"description": "Nagłówek pisany własnym fontem; w polskiej wersji pangram ze wszystkimi polskimi literami (moduł 2.2)"},
  "zasobyOdznakaOpis": "Odznaka z napisem pokazującym wybrany wariant obrazu",
  "@zasobyOdznakaOpis": {"description": "Opis obrazka dla czytnika ekranu (moduł 2.2)"},
  "zasobyGestosc": "Gęstość pikseli ekranu: {gestosc}",
  "@zasobyGestosc": {
    "description": "Współczynnik devicePixelRatio ekranu (moduł 2.2)",
    "placeholders": {"gestosc": {"type": "String"}}
  },
  "zasobyLicencje": "Licencje",
  "@zasobyLicencje": {"description": "Przycisk otwierający stronę licencji (moduł 2.2)"},
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "zasobyTytul": "Assets: image, font, icons",
  "zasobyNaglowek": "The quick brown fox",
  "zasobyOdznakaOpis": "Badge labelled with the chosen image variant",
  "zasobyGestosc": "Screen pixel density: {gestosc}",
  "zasobyLicencje": "Licenses",
```

Gęstość przekazujemy jako gotowy napis z jedną cyfrą po kropce (`toStringAsFixed(1)`). Formatowanie liczb zgodnie z językiem (przecinek po polsku) pokazuje [moduł 2.4](04-jezyki.md).

Uruchom przykład w przeglądarce:

```console
$ flutter run -d chrome -t lib/m2_2/zasoby.dart
```

Ekran przy gęstości 1.0 (zwykły monitor, powiększenie strony 100%):

![Nagłówek fontem Lobster, odznaka z napisem 1x, gęstość 1.0](img/m2_2_zasoby_1x.png)

Nagłówek „Zażółć gęślą jaźń” jest pisany fontem Lobster, ze wszystkimi polskimi znakami. Odznaka pokazuje „1x”, czyli Flutter wczytał wariant bazowy. Ten sam build otwarty w oknie o gęstości 2.0 (tak wygląda na ekranie Retina; zrzut ma dwa razy więcej pikseli w każdym wymiarze):

![Ten sam ekran przy gęstości 2.0: odznaka z napisem 2x](img/m2_2_zasoby_2x.png)

Układ jest identyczny, bo rozmiary są w pikselach logicznych, ale odznaka mówi „2x”: Flutter wczytał wariant z `2.0x/`. Zwróć uwagę, że napis „2x” jest ostry, a nie rozmyty. Kliknij jeszcze „Licencje” i znajdź na liście „Lobster”: to wpis z `LicenseRegistry`.

## 6. Zasoby na desktopie i na webie

**Na desktopie** zasoby są częścią paczki aplikacji. W buildzie macOS leżą wewnątrz pakietu `.app`, w katalogu `Contents/Frameworks/App.framework/Versions/A/Resources/flutter_assets/` (z zachowaniem ścieżek: `flutter_assets/assets/m2_2/obrazy/2.0x/odznaka.png`). Wczytanie zasobu to odczyt pliku z dysku, więc trwa ułamek milisekundy.

**Na webie** zasoby leżą na serwerze obok aplikacji, w katalogu `build/web/assets/`, i przeglądarka **pobiera je przez sieć** dopiero wtedy, gdy są potrzebne. Ścieżka ma podwójne `assets`: pierwszy człon to katalog zasobów Fluttera, drugi to początek ścieżki z `pubspec.yaml`. Rejestr żądań przeglądarki dla tego przykładu wygląda tak (gęstość 1.0, potem 2.0):

```text
200 /assets/fonts/MaterialIcons-Regular.otf
200 /assets/assets/m2_2/fonty/Lobster-Regular.ttf
200 /assets/assets/m2_2/obrazy/odznaka.png
```

```text
200 /assets/fonts/MaterialIcons-Regular.otf
200 /assets/assets/m2_2/fonty/Lobster-Regular.ttf
200 /assets/assets/m2_2/obrazy/2.0x/odznaka.png
```

Z tego wynikają trzy rzeczy:

1. Przeglądarka pobiera **tylko jeden** wariant obrazu, ten pasujący do gęstości. Pozostałe leżą na serwerze i nie kosztują transferu.
2. `OFL.txt` nie został pobrany wcale: `LicenseRegistry` wczyta go dopiero po otwarciu strony licencji.
3. Obraz pojawia się z opóźnieniem sieciowym. Na lokalnym serwerze go nie widać, ale na wolnym łączu przez chwilę w miejscu odznaki jest puste pole o rozmiarze 120×120 (dlatego warto podawać `width` i `height`: układ nie „skacze”, gdy obraz dojdzie).

> **Na webie:** do paczki trafiają zasoby **całego projektu**, a nie tylko tego punktu wejścia. Każdy build `podstawy` zawiera katalog `assets/m2_2/`, nawet gdy uruchamiasz przykład z modułu 1.1. Na webie to nie szkodzi (nieużywany plik nie jest pobierany), ale w aplikacji desktopowej zwiększa rozmiar paczki. W prawdziwym projekcie deklaruj tylko zasoby, których aplikacja używa.

## Ćwiczenia

1. Masz plik `ikona_menu.png` w rozmiarze 48×48 i wyświetlasz go jako `Image.asset(..., width: 48, height: 48)`. Na MacBooku wygląda na rozmyty. Co przygotujesz i gdzie to położysz?

   <details><summary>Odpowiedź</summary>

   Wariant 96×96 w podkatalogu `2.0x/` obok pliku bazowego (i najlepiej 144×144 w `3.0x/`), o tej samej nazwie pliku. Kod się nie zmienia: nadal podajesz ścieżkę wariantu bazowego. Jeśli w `pubspec.yaml` jest wpis katalogu, warianty zostaną dołączone same. Ekran Retina ma gęstość 2.0, więc Flutter wybierze wariant `2.0x` i obraz będzie miał tyle pikseli, ile fizycznych pikseli ma pole 48×48.

   </details>

2. Chcesz, żeby wszystkie nagłówki (`headline…` i `display…`) w aplikacji były pisane fontem Lobster, a reszta tekstu fontem domyślnym. Gdzie i jak to zrobisz?

   <details><summary>Odpowiedź</summary>

   W pliku motywu, nie w ekranach. Na przykład w funkcji podobnej do `motywAplikacji` z modułu 2.1: `baza.copyWith(textTheme: baza.textTheme.copyWith(headlineLarge: baza.textTheme.headlineLarge?.copyWith(fontFamily: 'Lobster'), …))` dla każdego stylu `headline…` i `display…`. Ekrany dalej piszą `style: Theme.of(context).textTheme.headlineLarge` i nie wiedzą nic o foncie. `ThemeData(fontFamily: …)` nie pasuje, bo zmieniłoby font całego tekstu.

   </details>

3. Kolega pobrał „ładny font” ze strony z darmowymi fontami i plik nie ma żadnej licencji. Może go dołączyć do aplikacji?

   <details><summary>Odpowiedź</summary>

   Nie wiadomo, więc bezpieczniej nie. „Darmowy do pobrania” nie znaczy „wolno rozpowszechniać w aplikacji”. Font dołączony do aplikacji jest kopiowany do każdego użytkownika, więc potrzebna jest licencja, która na to pozwala, i trzeba spełnić jej warunki. Fonty z katalogu `ofl/` repozytorium Google Fonts mają w każdym katalogu plik `OFL.txt` i `METADATA.pb`, więc licencję da się sprawdzić i dołączyć tak jak w tym module.

   </details>

## Ściągawka

| Pojęcie / API | Co to jest | Zapamiętaj |
|---|---|---|
| `flutter: assets:` | lista zasobów w `pubspec.yaml` | `katalog/` = pliki bezpośrednio w nim (plus warianty `N.0x/`), bez `/` = jeden plik |
| `flutter: fonts:` | rodziny fontów | `family` to nazwa w `fontFamily`; `weight`, `style` dla wariantów |
| `uses-material-design: true` | font ikon Material | potrzebne dla `Icon(Icons.…)` |
| `Image.asset(ścieżka, width:, height:)` | obraz z zasobów | ścieżka wariantu bazowego; `semanticLabel` z `l10n` |
| `2.0x/`, `3.0x/` | warianty rozdzielczości | ta sama nazwa pliku; < 2.0 bierze większy, ≥ 2.0 najbliższy |
| `devicePixelRatio` | fizyczne piksele na logiczny | `MediaQuery.devicePixelRatioOf(context)` |
| `copyWith(fontFamily: …)` | własny font w stylu z motywu | literówka w nazwie = cichy font domyślny |
| OFL 1.1 | licencja fontów otwartych | dołącz tekst licencji; nie sprzedawaj fontu osobno |
| `LicenseRegistry.addLicense` | dopisanie licencji do `showLicensePage` | leniwy generator `async*` z `rootBundle.loadString` |
| `rootBundle.loadString` | odczyt zasobu tekstowego | brak pliku: `Unable to load asset: "…".` |
| tree-shaking ikon | przycięcie fontu ikon w release | tylko stałe `Icons.…`; inaczej `--no-tree-shake-icons` |
| zasoby na webie | `build/web/assets/assets/…` | pobierane przez sieć, gdy potrzebne; tylko pasujący wariant |

## Podsumowanie

1. Zasoby to pliki wymienione w sekcji `flutter:` pliku `pubspec.yaml`. Wpis katalogu obejmuje pliki bezpośrednio w nim i warianty rozdzielczości, ale nie zwykłe podkatalogi.
2. `Image.asset` dostaje ścieżkę wariantu bazowego, a Flutter wybiera plik z `2.0x/` lub `3.0x/` według gęstości ekranu. Rozmiar w pikselach logicznych się nie zmienia.
3. Fonty bierz z legalnego źródła, np. katalogu `ofl/` Google Fonts. Sprawdź licencję i polskie znaki, a tekst licencji OFL dołącz przez `LicenseRegistry`.
4. Własny font ustawiasz w stylu z motywu (`copyWith(fontFamily:)`) albo w samym motywie, nigdy jako nowy `TextStyle` z rozmiarem.
5. W wersji release font ikon Material jest przycinany do ikon użytych jako stałe. Ikony budowane w czasie działania mogą zniknąć.
6. Na desktopie zasoby są w paczce aplikacji. Na webie przeglądarka pobiera je przez sieć na żądanie, tylko w potrzebnym wariancie.
