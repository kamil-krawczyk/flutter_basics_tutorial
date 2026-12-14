---
id: "7.1"
title: "Projekt: przeglądarka notatek"
difficulty: "intermediate"
section: "07-projekt"
prerequisites:
  - "Motyw: kolory, style tekstu, jasny i ciemny"
  - "Responsywność: jeden kod na wąskie i szerokie okna"
  - "Języki od pierwszego dnia"
  - "Fokus i klawiatura"
  - "Nawigacja z adresami: go_router"
  - "Dane asynchroniczne: FutureBuilder i StreamBuilder"
  - "Testy widgetów"
---

# 7.1 Projekt: przeglądarka notatek

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Motyw](../02-wyglad/01-motyw.md), [Responsywność](../02-wyglad/03-responsywnosc.md), [Języki od pierwszego dnia](../02-wyglad/04-jezyki.md), [Fokus i klawiatura](../03-formularze/02-fokus-klawiatura.md), [Nawigacja z adresami: go_router](../04-nawigacja/02-go-router.md), [Dane asynchroniczne](../05-async/01-dane-asynchroniczne.md), [Testy widgetów](../06-testy/01-testy-widgetow.md)
- **Cele nauki:**
  1. Złożyć z poznanych elementów jedną aplikację: zasoby, układ responsywny, router z adresami, wyszukiwanie, języki, motyw, skrót klawiszowy
  2. Podzielić kod na pliki tak, żeby każdy miał jedno zadanie i dał się przetestować
  3. Dobrać utrzymywany pakiet z pub.dev i sprawdzić, czy współpracuje z `material_ui`
  4. Naprawić pakiet, który gubi motyw, mostem `MaterialUiCompatibilityBridge`
  5. Przetestować całość testami widgetów i zbudować wersję webową i desktopową

---

Do tej pory każdy moduł uczył jednej rzeczy na małym przykładzie. Prawdziwa aplikacja wymaga ich naraz: lista musi wiedzieć, którą notatkę wskazuje adres, wyszukiwanie musi przetrwać zmianę notatki, a motyw musi dotrzeć także do widgetów z cudzego pakietu. Tu sprawdzisz, czy elementy z poprzednich modułów do siebie pasują.

Zbudujesz **przeglądarkę notatek Markdown**: listę notatek z wyszukiwaniem, a obok wyrenderowaną treść. Na szerokim oknie oba panele stoją obok siebie, na wąskim są osobnymi ekranami. Każda notatka ma własny adres (`/notatka/tatry`), a zły adres prowadzi na przetłumaczoną stronę 404. Interfejs jest po polsku i po angielsku, ma jasny i ciemny motyw z przełącznikiem w pasku, a Cmd+F (na macOS) albo Ctrl+F (gdzie indziej) przenosi kursor do wyszukiwania. Tak wygląda gotowa aplikacja w Chrome:

![Notatnik na szerokim oknie: po lewej pole wyszukiwania i lista sześciu notatek z datami, po prawej otwarta notatka „Skróty Fluttera w terminalu” z tabelą, listą i cytatem](img/m7_1_szeroki_pl_jasny.png)

Po lewej jest pole wyszukiwania, licznik („6 notatek” — polska liczba mnoga z ARB) i lista z krótkimi datami. Zaznaczona pozycja odpowiada adresowi `#/notatka/skroty-fluttera`. Po prawej widać tytuł, pełną datę z dniem tygodnia i treść notatki wyrenderowaną z Markdownu: tabelę, kod w tekście, nagłówek, listę i cytat.

## 1. Co budujemy i z czego

Prawie każda funkcja aplikacji pochodzi z modułu, który już znasz. Nowe są dwie rzeczy: pakiet do renderowania Markdownu (i kłopot, który przynosi) oraz wczytanie danych przed `runApp`.

- **Notatki jako zasoby** ([2.2](../02-wyglad/02-zasoby.md), [5.1](../05-async/01-dane-asynchroniczne.md)) — pliki `.md` i spis `spis.json` w `assets/notatki/`, wczytywane przez `rootBundle.loadString`.
- **Lista + szczegóły** ([2.3](../02-wyglad/03-responsywnosc.md)) — przy szerokości co najmniej 840 obok siebie, poniżej osobne ekrany ze strzałką powrotu.
- **Adresy** ([4.2](../04-nawigacja/02-go-router.md)) — `go_router`, trasa `/notatka/:id`, wspólna rama w `ShellRoute`, strona 404 w `errorBuilder`.
- **Wyszukiwanie** ([1.4](../01-widgety/04-stan-widgetu.md), [3.1](../03-formularze/01-formularze.md)) — `TextField` z kontrolerem, filtrowanie listy w `setState`.
- **Języki** ([2.4](../02-wyglad/04-jezyki.md)) — wszystkie teksty i daty przez ARB, liczba mnoga w liczniku.
- **Motyw** ([2.1](../02-wyglad/01-motyw.md)) — `ColorScheme.fromSeed`, przełącznik jasny/ciemny w pasku, stan w korzeniu.
- **Skrót** ([3.2](../03-formularze/02-fokus-klawiatura.md)) — `CallbackShortcuts` z Cmd+F albo Ctrl+F.
- **Testy** ([6.1](../06-testy/01-testy-widgetow.md)) — szerokość okna, polski język, skróty na dwóch platformach, ciemny motyw.

Kod dzielimy na pliki według odpowiedzialności. Każdy plik ma w tym module własną sekcję:

```
notatnik/
├── assets/notatki/        spis.json + sześć plików .md
├── lib/
│   ├── main.dart          wczytanie notatek i runApp
│   ├── aplikacja.dart     korzeń: motyw, języki, router
│   ├── dane/notatka.dart  model i wczytywanie zasobów
│   ├── ekrany/
│   │   ├── uklad_notatnika.dart    rama: pasek, układ, wyszukiwanie, skrót
│   │   ├── lista_notatek.dart      pole wyszukiwania, licznik, lista
│   │   ├── szczegoly_notatki.dart  tytuł, data, Markdown
│   │   └── nie_znaleziono.dart     strona 404 i pusty panel
│   ├── l10n/              app_pl.arb (szablon), app_en.arb
│   └── wspolne/           motyw.dart, tlumaczenia.dart
└── test/notatnik_test.dart
```

O tym, co trafi na ekran, decyduje router. Każdy poprawny adres przechodzi przez wspólną ramę (`UkladNotatnika`), a ta wstawia w swój prawy panel ekran trasy podrzędnej. Adres spoza tras omija ramę i trafia do `errorBuilder`:

```mermaid
flowchart TD
    A["Adres, np. /notatka/tatry"] --> R[GoRouter]
    R -->|"/ albo /notatka/:id"| S["ShellRoute → UkladNotatnika<br/>pasek, lista, wyszukiwanie, Cmd/Ctrl+F"]
    S -->|"/"| B[BrakWyboru]
    S -->|"/notatka/:id"| C{"Jest notatka<br/>o tym id?"}
    C -->|tak| D[SzczegolyNotatki]
    C -->|nie| E[NieZnaleziono w panelu]
    R -->|"każdy inny adres"| F["errorBuilder → NieZnaleziono<br/>na całym ekranie"]
```

## 2. Nowy projekt i zależności

Projekt końcowy to osobny projekt, a nie kolejny katalog w `podstawy`: ma własne zasoby, własne teksty i własny `main.dart`. Tworzysz go tak samo jak szkielet w [module 0.2](../00-start/02-narzedzia-i-projekt.md):

```console
$ flutter create --empty --platforms macos,linux,web --org pl.tutorial notatnik
$ cd notatnik
$ flutter pub add material_ui intl go_router flutter_markdown_plus
```

`material_ui`, `intl` i `go_router` znasz. `go_router` musi być w wersji co najmniej 18 (tu 18.2.0) — dopiero ona używa `material_ui` (moduł 4.2). Czwarty pakiet wymaga wyjaśnienia.

### Wybór pakietu do Markdownu

Większość poradników w internecie poleca `flutter_markdown`. To był pakiet zespołu Fluttera, ale został wycofany. Status pakietu sprawdzisz na jego stronie w pub.dev (napis *Discontinued* i link do następcy) albo przez API pub.dev:

```console
$ curl -s https://pub.dev/api/packages/flutter_markdown | grep -o '"isDiscontinued":[a-z]*,"replacedBy":"[a-z_]*"'
"isDiscontinued":true,"replacedBy":"flutter_markdown_plus"
```

Pub.dev wskazuje następcę: `flutter_markdown_plus` (tu 1.1.0), utrzymywany fork tamtego pakietu z tym samym API (`Markdown`, `MarkdownBody`, `MarkdownStyleSheet`). Wycofany pakiet nadal się pobierze, ale nie dostanie poprawek, więc nie zaczynaj z nim nowego projektu.

Przed użyciem pakietu z widgetami sprawdź jeszcze jedno: **czy importuje stary `package:flutter/material.dart`**. Pakiety pisane przed wydzieleniem `material_ui` (moduł 0.2) zwykle tak robią. Wystarczy przeszukać kod pakietu w pamięci podręcznej pub:

```console
$ grep -rl "package:flutter/material.dart" ~/.pub-cache/hosted/pub.dev/flutter_markdown_plus-1.1.0/lib
/Users/ty/.pub-cache/hosted/pub.dev/flutter_markdown_plus-1.1.0/lib/src/widget.dart
/Users/ty/.pub-cache/hosted/pub.dev/flutter_markdown_plus-1.1.0/lib/src/builder.dart
/Users/ty/.pub-cache/hosted/pub.dev/flutter_markdown_plus-1.1.0/lib/src/_functions_web.dart
/Users/ty/.pub-cache/hosted/pub.dev/flutter_markdown_plus-1.1.0/lib/src/_functions_io.dart
/Users/ty/.pub-cache/hosted/pub.dev/flutter_markdown_plus-1.1.0/lib/src/style_sheet.dart
```

Importuje. Co z tego wynika, zobaczysz w sekcji 9, gdy notatka trafi do ciemnego motywu. Tym samym poleceniem sprawdzisz `go_router-18.2.0` — nie znajdzie nic, bo ta wersja importuje już `material_ui`.

### Konfiguracja

Języki konfigurujesz tak samo jak w szkielecie. Plik `l10n.yaml` w katalogu projektu:

```yaml
arb-dir: lib/l10n
template-arb-file: app_pl.arb
output-localization-file: app_localizations.dart
nullable-getter: false
```

W `pubspec.yaml` sekcja `flutter:` włącza generowanie tłumaczeń i rejestruje katalog z notatkami. Ukośnik na końcu oznacza wszystkie pliki leżące bezpośrednio w tym katalogu (moduł 2.2):

```yaml
flutter:
  uses-material-design: true
  generate: true
  assets:
    - assets/notatki/
```

Ze szkieletu przenosisz bez zmian `lib/wspolne/motyw.dart` (omówiony w module 2.1). Rozszerzenie `context.l10n` siedziało w szkielecie w `aplikacja.dart`. Tutaj dostaje własny plik, bo używają go wszystkie ekrany, a ekrany nie powinny importować korzenia aplikacji:

```dart
// plik: lib/wspolne/tlumaczenia.dart
import 'package:flutter/widgets.dart';

import '../l10n/app_localizations.dart';

/// Skrót: context.l10n zamiast AppLocalizations.of(context).
extension Tlumaczenia on BuildContext {
  AppLocalizations get l10n => AppLocalizations.of(this);
}
```

## 3. Teksty od początku

Zanim powstanie pierwszy widget, wszystkie teksty interfejsu dostają klucze w ARB. Projekt ma własne pliki ARB, więc klucze nie potrzebują prefiksu modułu. Kilka wpisów wykorzystuje techniki z modułu 2.4:

- `liczbaNotatek` — liczba mnoga z polskimi formami (`=0`, `one`, `few`, `many`) i obowiązkowym `other`. Po angielsku wystarczą `=0`, `one` i `other`.
- `listaData` i `szczegolyData` — parametr typu `DateTime` z formatem. Wygenerowany kod sam wywoła `DateFormat` z językiem aplikacji, więc nie grozi ci pułapka z 2.4 (`DateFormat` bez języka daje zawsze angielski). Ta sama data wychodzi jako „28 lis 2026” albo „Nov 28, 2026” na liście i jako „sobota, 28 listopada 2026” albo „Saturday, November 28, 2026” nad notatką.
- `brakWynikow` i `nieZnalezionoOpis` — parametry tekstowe. Zdanie jest całe w ARB, a cudzysłowy pasują do typografii każdego języka („…” po polsku, “…” po angielsku).

Plik `lib/l10n/app_pl.arb` (szablon):

```json
{
  "@@locale": "pl",
  "tytulAplikacji": "Notatnik",
  "@tytulAplikacji": {"description": "Tytuł karty przeglądarki i paska aplikacji"},
  "szukajPodpowiedz": "Szukaj w notatkach",
  "@szukajPodpowiedz": {"description": "Podpowiedź w pustym polu wyszukiwania"},
  "szukajWyczysc": "Wyczyść",
  "@szukajWyczysc": {"description": "Podpowiedź (tooltip) przycisku czyszczącego pole wyszukiwania"},
  "liczbaNotatek": "{n, plural, =0{Brak notatek} one{1 notatka} few{{n} notatki} many{{n} notatek} other{{n} notatki}}",
  "@liczbaNotatek": {
    "description": "Liczba notatek widocznych na liście (po filtrowaniu)",
    "placeholders": {"n": {"type": "int"}}
  },
  "brakWynikow": "Nic nie pasuje do „{fraza}”.",
  "@brakWynikow": {
    "description": "Komunikat, gdy wyszukiwanie nie znalazło żadnej notatki",
    "placeholders": {"fraza": {"type": "String"}}
  },
  "listaData": "{data}",
  "@listaData": {
    "description": "Krótka data notatki na liście",
    "placeholders": {"data": {"type": "DateTime", "format": "yMMMd"}}
  },
  "szczegolyData": "Zmieniono {data}",
  "@szczegolyData": {
    "description": "Pełna data pod tytułem otwartej notatki",
    "placeholders": {"data": {"type": "DateTime", "format": "yMMMMEEEEd"}}
  },
  "wybierzNotatke": "Wybierz notatkę z listy.",
  "@wybierzNotatke": {"description": "Prawy panel na szerokim ekranie, gdy żadna notatka nie jest otwarta"},
  "wlaczJasny": "Włącz jasny motyw",
  "@wlaczJasny": {"description": "Tooltip przełącznika motywu, gdy aktywny jest ciemny"},
  "wlaczCiemny": "Włącz ciemny motyw",
  "@wlaczCiemny": {"description": "Tooltip przełącznika motywu, gdy aktywny jest jasny"},
  "wrocDoListy": "Wróć do listy",
  "@wrocDoListy": {"description": "Powrót do listy notatek (strzałka w pasku i przycisk na stronie 404)"},
  "nieZnalezionoTytul": "Nie ma takiej strony",
  "@nieZnalezionoTytul": {"description": "Nagłówek strony 404"},
  "nieZnalezionoOpis": "Adres {adres} nie prowadzi do żadnej notatki.",
  "@nieZnalezionoOpis": {
    "description": "Opis na stronie 404",
    "placeholders": {"adres": {"type": "String"}}
  }
}
```

Plik `lib/l10n/app_en.arb`:

```json
{
  "@@locale": "en",
  "tytulAplikacji": "Notebook",
  "szukajPodpowiedz": "Search notes",
  "szukajWyczysc": "Clear",
  "liczbaNotatek": "{n, plural, =0{No notes} one{1 note} other{{n} notes}}",
  "brakWynikow": "Nothing matches “{fraza}”.",
  "listaData": "{data}",
  "szczegolyData": "Edited {data}",
  "wybierzNotatke": "Select a note from the list.",
  "wlaczJasny": "Switch to light theme",
  "wlaczCiemny": "Switch to dark theme",
  "wrocDoListy": "Back to the list",
  "nieZnalezionoTytul": "Page not found",
  "nieZnalezionoOpis": "The address {adres} doesn't lead to any note."
}
```

> **Jak czytać format daty.** `yMMMd` i `yMMMMEEEEd` to nazwy formatów `intl` (te same co nazwy konstruktorów `DateFormat.yMMMd`), a nie dosłowne wzorce. `MMM` znaczy „skrócona nazwa miesiąca”, `MMMM` — pełna, `EEEE` — pełna nazwa dnia tygodnia. Kolejność i interpunkcję dobiera `intl` dla danego języka, dlatego po polsku dzień stoi przed miesiącem, a po angielsku za nim.

## 4. Dane: notatki jako zasoby

### Treść notatek to dane, nie interfejs

Pierwsza decyzja projektowa: czy notatki też tłumaczyć? Nie. Tytuły i treść notatek to **dane użytkownika**, tak jak wiadomości w komunikatorze czy pliki w edytorze. Aplikacja tłumaczy własny interfejs (przyciski, podpowiedzi, komunikaty, format daty), ale nie to, co ktoś napisał. Angielski interfejs pokazuje więc polską notatkę po polsku, tylko z angielską datą. Żeby to było widać, jedna z sześciu notatek („Sprint review notes”) jest po angielsku — tak, jak napisał ją autor.

### Spis i pliki

Każda notatka to plik Markdown. Metadane (tytuł, data) trzymamy osobno w spisie, żeby lista nie musiała parsować Markdownu. Plik `assets/notatki/spis.json`:

```json
[
  {"id": "skroty-fluttera", "tytul": "Skróty Fluttera w terminalu", "data": "2026-12-10"},
  {"id": "tatry", "tytul": "Wycieczka w Tatry", "data": "2026-11-28"},
  {"id": "nalesniki", "tytul": "Naleśniki babci", "data": "2026-11-15"},
  {"id": "ksiazki", "tytul": "Książki na zimę", "data": "2026-10-30"},
  {"id": "sprint-review", "tytul": "Sprint review notes", "data": "2026-10-02"},
  {"id": "zakupy", "tytul": "Zakupy na sobotę", "data": "2026-09-19"}
]
```

Przykładowa notatka, `assets/notatki/tatry.md` (pozostałe pięć znajdziesz w rozwijanym bloku pod nią; testy z tego modułu szukają w ich treści, więc przepisz je dokładnie, jeśli chcesz uzyskać te same wyniki):

```markdown
Plan na długi weekend.

## Trasa

1. Kuźnice → Hala Gąsienicowa,
2. Czarny Staw Gąsienicowy,
3. powrót przez Boczań.

## Spakować

- kurtka przeciwdeszczowa,
- **czołówka** (zmrok o 16:00!),
- termos i kanapki.

> W listopadzie szlaki bywają oblodzone — sprawdzić komunikat TOPR rano.
```

<details><summary>Pozostałe notatki: pięć plików w <code>assets/notatki/</code></summary>

Plik `assets/notatki/skroty-fluttera.md`:

```markdown
Klawisze, które działają w terminalu po `flutter run`:

| Klawisz | Co robi |
|---|---|
| `r` | hot reload — zachowuje stan |
| `R` | hot restart — zaczyna od `main()` |
| `q` | kończy aplikację |

## Przydatne polecenia

- `flutter analyze` — przed każdym commitem,
- `flutter test` — testy widgetów,
- `flutter build web` — wersja do wrzucenia na serwer.

> Hot reload nie wykona ponownie `initState`. Po zmianie inicjalizacji użyj `R`.
```

Plik `assets/notatki/nalesniki.md`:

```markdown
Przepis na około 12 sztuk.

## Składniki

- 2 jajka,
- 1 szklanka mąki,
- 1 szklanka mleka i ½ szklanki wody gazowanej,
- szczypta soli, łyżka oleju.

## Wykonanie

1. Zmiksować wszystko na gładkie ciasto.
2. Odstawić na *15 minut*.
3. Smażyć na mocno rozgrzanej patelni, cienko.

Najlepsze z twarożkiem i dżemem z czarnej porzeczki.
```

Plik `assets/notatki/ksiazki.md`:

```markdown
Lista na długie wieczory.

1. **Lem** — *Solaris* (powtórka),
2. **Tokarczuk** — *Bieguni*,
3. **Sapkowski** — *Ostatnie życzenie*.

## Już przeczytane

- ~~Szymborska — wybór wierszy~~
- ~~Kapuściński — Podróże z Herodotem~~
```

Plik `assets/notatki/sprint-review.md`:

````markdown
Notes from the demo, written in English for the whole team.

## Done

- note list with search,
- **dark theme** toggle in the app bar.

## Next sprint

1. Edit notes in place.
2. Sync between devices.

```
flutter test && flutter build web
```
````

Plik `assets/notatki/zakupy.md`:

```markdown
- chleb żytni,
- masło, ser, jajka,
- jabłka (*szampion* albo *ligol*),
- kawa ziarnista.

Nie zapomnieć o **torbie wielorazowej**.
```

</details>

Pole `id` jest jednocześnie nazwą pliku i fragmentem adresu `/notatka/tatry`. Dlatego zawiera tylko małe litery, cyfry i myślniki — bez polskich znaków i spacji, które w adresie trzeba by kodować.

### Model i wczytywanie

Klasa `Notatka` jest niezmienna i nie wie nic o widgetach. Metoda `pasujeDo` mieści całą regułę wyszukiwania: fraza może wystąpić w tytule albo w treści, a wielkość liter nie ma znaczenia.

Funkcja `wczytajNotatki` przyjmuje `AssetBundle` jako parametr, zamiast sięgać wprost po `rootBundle`. Aplikacja przekaże jej `rootBundle`, ale funkcja nie jest do niego przywiązana. W pętli po spisie działa wzorzec mapy z Darta 3 (zob. [Rekordy i dopasowywanie wzorców](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/07-records-patterns/01-records-patterns.md)): wyciąga trzy pola i sprawdza ich typy. W module 5.1 ten sam wzorzec stał w `if (… case …)` i po cichu pomijał złe elementy. Tu stoi w deklaracji pętli, więc wpis bez pola albo z polem złego typu kończy wczytywanie wyjątkiem. Spis jest częścią aplikacji, a nie danymi z sieci — błąd w nim ma się ujawnić od razu przy starcie. `await` wewnątrz literału listy jest w funkcji `async` dozwolony: pliki wczytują się po kolei.

```dart
// plik: lib/dane/notatka.dart
import 'dart:convert';

import 'package:flutter/services.dart';

/// Jedna notatka: metadane ze spisu i treść w Markdownie.
class Notatka {
  const Notatka({
    required this.id,
    required this.tytul,
    required this.data,
    required this.tresc,
  });

  final String id;
  final String tytul;
  final DateTime data;
  final String tresc;

  /// Czy tytuł albo treść zawiera frazę (bez rozróżniania wielkości liter).
  bool pasujeDo(String fraza) {
    final szukana = fraza.toLowerCase();
    return tytul.toLowerCase().contains(szukana) ||
        tresc.toLowerCase().contains(szukana);
  }
}

/// Wczytuje spis notatek i treść każdej z nich, od najnowszej.
Future<List<Notatka>> wczytajNotatki(AssetBundle zasoby) async {
  final spis = jsonDecode(
    await zasoby.loadString('assets/notatki/spis.json'),
  ) as List<dynamic>;
  final notatki = [
    for (final {'id': String id, 'tytul': String tytul, 'data': String data}
        in spis)
      Notatka(
        id: id,
        tytul: tytul,
        data: DateTime.parse(data),
        tresc: await zasoby.loadString('assets/notatki/$id.md'),
      ),
  ];
  notatki.sort((a, b) => b.data.compareTo(a.data));
  return notatki;
}
```

## 5. Start: wczytaj, potem `runApp`

W module 5.1 dane z zasobu ładował `FutureBuilder`, a ekran pokazywał w tym czasie wskaźnik postępu. Tutaj robimy inaczej: notatki wczytujemy w `main`, **zanim** powstanie pierwszy widget, a korzeń aplikacji dostaje gotową listę.

```dart
// plik: lib/main.dart
import 'package:flutter/services.dart';
import 'package:flutter/widgets.dart';

import 'aplikacja.dart';
import 'dane/notatka.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  final notatki = await wczytajNotatki(rootBundle);
  runApp(Notatnik(notatki: notatki));
}
```

### Jak to działa

`main` jest teraz funkcją `async` i przed `runApp` czeka na `wczytajNotatki`. Odczyt zasobu idzie kanałem do silnika, a kanały działają dopiero po zainicjalizowaniu powiązania z silnikiem (*binding*). Zwykle robi to `runApp`, ale my potrzebujemy zasobów wcześniej. Dlatego pierwsza linia, `WidgetsFlutterBinding.ensureInitialized()`, robi to ręcznie — tak samo jak przed `BrowserContextMenu` w [module 1.5](../01-widgety/05-interakcja.md). Bez niej w trybie debug start przerwie błąd `Binding has not yet been initialized.` (komunikat z `BindingBase.checkInstance` we frameworku).

Dlaczego tak, a nie `FutureBuilder`?

- **Dane są małe i lokalne.** Sześć plików wczytuje się w ułamku sekundy, więc nie ma po co projektować stanu „ładowanie” dla każdego ekranu.
- **Router potrzebuje danych od początku.** Trasa `/notatka/:id` od razu sprawdza, czy taka notatka istnieje. Gdyby lista dopiero się ładowała, każda trasa musiałaby obsłużyć trzeci stan.
- **Testy są prostsze.** `Notatnik(notatki: [...])` przyjmuje listę w konstruktorze, więc test podaje dwie notatki zapisane w kodzie i nie dotyka zasobów (sekcja 11).

Cena: na webie, zanim notatki się wczytają, karta jest pusta. Przy danych z sieci byłoby to nie do przyjęcia — wtedy wraca `FutureBuilder` albo, w kolejnym tutorialu, Riverpod.

## 6. Korzeń: motyw, języki i router

Plik `lib/aplikacja.dart` jest odpowiednikiem `AplikacjaPrzykladu` ze szkieletu, z dwiema różnicami. Trzyma **stan** (aktualny tryb motywu), więc jest `StatefulWidget`. Zamiast `MaterialApp` buduje `MaterialApp.router`.

### Stan motywu w korzeniu

Tryb startowy ustawia `--dart-define=MOTYW`, tak jak w szkielecie. Brak flagi oznacza motyw systemu:

```dart nocheck
  ThemeMode _trybMotywu = switch (_motyw) {
    'jasny' => ThemeMode.light,
    'ciemny' => ThemeMode.dark,
    _ => ThemeMode.system,
  };
```

Przełącznik w pasku wywołuje `_przelaczMotyw`. Metoda dostaje jasność, **którą widać teraz**, i ustawia przeciwną. Samo przestawianie `ThemeMode` z `light` na `dark` i z powrotem nie wystarczy: przy `ThemeMode.system` aplikacja nie wiedziałaby, w którą stronę przełączyć.

```dart nocheck
  /// Przełącza na przeciwny motyw względem tego, który widać teraz.
  void _przelaczMotyw(Brightness obecna) {
    setState(() {
      _trybMotywu = obecna == Brightness.dark
          ? ThemeMode.light
          : ThemeMode.dark;
    });
  }
```

`setState` w korzeniu buduje nowy `MaterialApp.router` z innym `themeMode`. `MaterialApp` podmienia `Theme`, a każdy widget, który wywołał `Theme.of(context)`, przebudowuje się sam — także ekrany głęboko pod routerem. To samo rozwiązanie co w module 2.1, tylko w prawdziwej aplikacji. W kolejnym tutorialu stan ustawień przejmie Riverpod, a wybrany motyw będzie zapamiętywany między uruchomieniami.

### Trasy

Router tworzymy w `initState`, bo jego trasy korzystają z `widget.notatki` i z metody `_przelaczMotyw`. Najważniejszy jest `ShellRoute` z modułu 4.2. Jego `builder` buduje ramę wspólną dla obu tras podrzędnych i dostaje w `child` ekran tej trasy, która akurat pasuje. Trzy rzeczy warto zauważyć:

- `state.pathParameters['id']` w builderze ramy zawiera parametr trasy **podrzędnej**. Rama wie więc, która notatka jest otwarta, i może ją zaznaczyć na liście.
- Trasa `/notatka/:id` pasuje do każdego id, także takiego, którego nie ma w spisie. Ten przypadek obsługuje sama: pokazuje `NieZnaleziono` w prawym panelu, z listą obok.
- `errorBuilder` łapie adresy, które nie pasują do żadnej trasy. Strona 404 zajmuje wtedy cały ekran. Bez `errorBuilder` `go_router` pokazałby własną stronę błędu z angielskimi tekstami na sztywno (moduł 4.2).

```dart nocheck
    _router = GoRouter(
      routes: [
        ShellRoute(
          builder: (context, state, child) => UkladNotatnika(
            notatki: widget.notatki,
            wybraneId: state.pathParameters['id'],
            onPrzelaczMotyw: _przelaczMotyw,
            szczegoly: child,
          ),
          routes: [
            GoRoute(path: '/', builder: (context, state) => const BrakWyboru()),
            GoRoute(
              path: '/notatka/:id',
              builder: (context, state) {
                final id = state.pathParameters['id']!;
                final notatka = _znajdz(id);
                if (notatka == null) {
                  return NieZnaleziono(adres: state.uri.toString());
                }
                return SzczegolyNotatki(notatka: notatka);
              },
            ),
          ],
        ),
      ],
      errorBuilder: (context, state) =>
          Scaffold(body: NieZnaleziono(adres: state.uri.toString())),
    );
```

Dlaczego `ShellRoute`, a nie dwie zwykłe trasy, z których każda buduje listę? Przy zwykłych trasach przejście z `/` na `/notatka/tatry` tworzy nową stronę, a z nią nową listę i nowe pole wyszukiwania. Wpisana fraza znikałaby po każdym kliknięciu w notatkę. Rama `ShellRoute` zostaje w drzewie, gdy zmienia się trasa podrzędna, więc jej stan — kontroler wyszukiwania — przeżywa nawigację. Pilnuje tego osobny test w sekcji 11. Po `StatefulShellRoute` z modułu 4.2 nie sięgamy, bo nie mamy kilku gałęzi z własnymi stosami — jest jedna lista i jeden panel.

> **Pułapka:** router musi powstać raz, w `initState` albo poza widgetem — nigdy w `build`. `build` korzenia wykonuje się przy każdym przełączeniu motywu. Nowy `GoRouter` startuje od adresu początkowego, więc otwarta notatka znika, a aplikacja wraca na listę. Sprawdziliśmy to testem: przy routerze tworzonym w `build` po `context.go('/b')` i zmianie `themeMode` na ekranie znowu jest trasa `/`. Router utworzony w `initState` zwalniasz w `dispose`, tak jak kontrolery w module 1.4.

`MaterialApp.router` dostaje te same parametry co `MaterialApp` w szkielecie, a zamiast `home` — `routerConfig`:

```dart nocheck
    return MaterialApp.router(
      routerConfig: _router,
      onGenerateTitle: (context) => context.l10n.tytulAplikacji,
      theme: motyw(Brightness.light),
      darkTheme: motyw(Brightness.dark),
      themeMode: _trybMotywu,
      localizationsDelegates: AppLocalizations.localizationsDelegates,
      supportedLocales: AppLocalizations.supportedLocales,
      locale: _jezyk.isEmpty ? null : Locale(_jezyk),
      debugShowCheckedModeBanner: false,
    );
```

> **Na webie:** projekt zostaje przy domyślnej strategii adresów z `#` (`…/#/notatka/tatry`). Taka strona działa na każdym serwerze plików statycznych, bo serwer zawsze dostaje żądanie o `/`. Adresy bez `#` wymagają `usePathUrlStrategy()` i serwera, który każdą ścieżkę obsłuży plikiem `index.html` — zob. ćwiczenie 3.

<details><summary>Pełny plik: <code>lib/aplikacja.dart</code> (107 linii)</summary>

```dart
// plik: lib/aplikacja.dart
import 'package:go_router/go_router.dart';
import 'package:material_ui/material_ui.dart';

import 'dane/notatka.dart';
import 'ekrany/nie_znaleziono.dart';
import 'ekrany/szczegoly_notatki.dart';
import 'ekrany/uklad_notatnika.dart';
import 'l10n/app_localizations.dart';
import 'wspolne/motyw.dart';
import 'wspolne/tlumaczenia.dart';

/// Język wymuszony przy uruchomieniu: --dart-define=JEZYK=en.
const _jezyk = String.fromEnvironment('JEZYK');

/// Motyw startowy: --dart-define=MOTYW=ciemny albo jasny.
const _motyw = String.fromEnvironment('MOTYW');

/// Korzeń aplikacji: trzyma motyw i router.
class Notatnik extends StatefulWidget {
  const Notatnik({super.key, required this.notatki});

  final List<Notatka> notatki;

  @override
  State<Notatnik> createState() => _NotatnikState();
}

class _NotatnikState extends State<Notatnik> {
  ThemeMode _trybMotywu = switch (_motyw) {
    'jasny' => ThemeMode.light,
    'ciemny' => ThemeMode.dark,
    _ => ThemeMode.system,
  };

  late final GoRouter _router;

  @override
  void initState() {
    super.initState();
    _router = GoRouter(
      routes: [
        ShellRoute(
          builder: (context, state, child) => UkladNotatnika(
            notatki: widget.notatki,
            wybraneId: state.pathParameters['id'],
            onPrzelaczMotyw: _przelaczMotyw,
            szczegoly: child,
          ),
          routes: [
            GoRoute(path: '/', builder: (context, state) => const BrakWyboru()),
            GoRoute(
              path: '/notatka/:id',
              builder: (context, state) {
                final id = state.pathParameters['id']!;
                final notatka = _znajdz(id);
                if (notatka == null) {
                  return NieZnaleziono(adres: state.uri.toString());
                }
                return SzczegolyNotatki(notatka: notatka);
              },
            ),
          ],
        ),
      ],
      errorBuilder: (context, state) =>
          Scaffold(body: NieZnaleziono(adres: state.uri.toString())),
    );
  }

  @override
  void dispose() {
    _router.dispose();
    super.dispose();
  }

  Notatka? _znajdz(String id) {
    for (final notatka in widget.notatki) {
      if (notatka.id == id) return notatka;
    }
    return null;
  }

  /// Przełącza na przeciwny motyw względem tego, który widać teraz.
  void _przelaczMotyw(Brightness obecna) {
    setState(() {
      _trybMotywu = obecna == Brightness.dark
          ? ThemeMode.light
          : ThemeMode.dark;
    });
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp.router(
      routerConfig: _router,
      onGenerateTitle: (context) => context.l10n.tytulAplikacji,
      theme: motyw(Brightness.light),
      darkTheme: motyw(Brightness.dark),
      themeMode: _trybMotywu,
      localizationsDelegates: AppLocalizations.localizationsDelegates,
      supportedLocales: AppLocalizations.supportedLocales,
      locale: _jezyk.isEmpty ? null : Locale(_jezyk),
      debugShowCheckedModeBanner: false,
    );
  }
}
```

</details>

## 7. Rama: układ, wyszukiwanie i skrót

`UkladNotatnika` to widget, który `ShellRoute` buduje dla każdego poprawnego adresu. Ma cztery zadania: pasek aplikacji z przełącznikiem motywu, wybór układu według szerokości, stan wyszukiwania i skrót Cmd/Ctrl+F.

### Stan wyszukiwania

Kontroler pola i `FocusNode` żyją w stanie ramy, a nie w liście. Powód jest ten sam co przy `ShellRoute`: na wąskim ekranie lista znika z drzewa, gdy otwierasz notatkę, i wraca, gdy wracasz. Stan, który ma przeżyć takie zmiany, musi siedzieć wyżej niż widget, który znika (moduł 2.3: „stan wyżej niż przełączany układ”). Tworzenie w `initState` i zwalnianie w `dispose` to wzorzec z modułów 3.1 i 3.2:

```dart nocheck
  @override
  void initState() {
    super.initState();
    _fraza = TextEditingController();
    _fokusSzukania = FocusNode();
  }
```

Lista do wyświetlenia jest wyliczana przy każdym `build` z pełnej listy i aktualnej frazy. Nie trzymamy w stanie drugiej, „przefiltrowanej” kopii, więc nie ma czego synchronizować. Przy kilku notatkach to nic nie kosztuje:

```dart nocheck
  List<Notatka> get _pasujace {
    final fraza = _fraza.text.trim();
    if (fraza.isEmpty) return widget.notatki;
    return [
      for (final notatka in widget.notatki)
        if (notatka.pasujeDo(fraza)) notatka,
    ];
  }
```

### Układ według szerokości

Próg 840 to granica szerokiej klasy okna z modułu 2.3. Powyżej lista ma stałe 360 pikseli, a notatka zajmuje resztę — dokładnie układ lista + szczegóły z tamtego modułu. Poniżej rama pokazuje **albo** listę (adres `/`), **albo** notatkę (adres `/notatka/…`). Wybór zależy tylko od szerokości i od tego, czy adres wskazuje notatkę. Zmiana rozmiaru okna przełącza więc układ w locie, a otwarta notatka zostaje otwarta.

```dart nocheck
    final Widget tresc;
    if (szeroki) {
      tresc = Row(
        children: [
          SizedBox(width: 360, child: lista),
          const VerticalDivider(width: 1),
          Expanded(child: widget.szczegoly),
        ],
      );
    } else if (widget.wybraneId == null) {
      tresc = lista;
    } else {
      tresc = widget.szczegoly;
    }
```

Na wąskim ekranie z otwartą notatką pasek dostaje strzałkę powrotu. `AppBar` sam jej nie doda: pasek należy do ramy, która stoi nad `Navigatorem` tras podrzędnych, a trasy `/` i `/notatka/:id` są w `ShellRoute` rodzeństwem, nie rodzicem i dzieckiem. Strzałka jest więc zwykłym `IconButton` (z podpowiedzią, jak każdy przycisk z ikoną w module 1.5), który przechodzi na `/`:

```dart nocheck
            leading: !szeroki && widget.wybraneId != null
                ? IconButton(
                    icon: const Icon(Icons.arrow_back),
                    tooltip: context.l10n.wrocDoListy,
                    onPressed: () => context.go('/'),
                  )
                : null,
```

Tak wygląda wąskie okno po angielsku i w ciemnym motywie, z otwartą notatką:

![Wąskie okno, angielski interfejs, ciemny motyw: strzałka powrotu i tytuł Notebook w pasku, polska notatka „Wycieczka w Tatry” z datą „Edited Saturday, November 28, 2026” i jasnym tekstem Markdownu na ciemnym tle](img/m7_1_waski_en_ciemny.png)

Interfejs jest po angielsku: tytuł „Notebook” i data „Edited Saturday, November 28, 2026”. Treść została po polsku, bo to dane (sekcja 4). Tekst Markdownu jest jasny na ciemnym tle, a cytat ma ciemne tło z paskiem w kolorze `primary`. To zasługa mostu z sekcji 9 — bez niego ten zrzut wyglądałby zupełnie inaczej.

### Skrót Cmd/Ctrl+F

Skrót to `CallbackShortcuts` z modułu 3.2, owinięty wokół całej ramy, i ta sama funkcja `naMacu`. Na desktopie `defaultTargetPlatform` to system, na którym działa aplikacja. Na webie Flutter zgaduje system z przeglądarki, więc Chrome na Macu też dostanie Cmd+F:

```dart nocheck
/// Na webie defaultTargetPlatform odpowiada systemowi przeglądarki.
bool get naMacu => defaultTargetPlatform == TargetPlatform.macOS;
```

```dart nocheck
    return CallbackShortcuts(
      bindings: {
        SingleActivator(
          LogicalKeyboardKey.keyF,
          meta: naMacu,
          control: !naMacu,
        ): _fokusSzukania.requestFocus,
      },
      child: Focus(
        autofocus: true,
```

`Focus(autofocus: true)` pod skrótami jest konieczny. `CallbackShortcuts` reaguje tylko wtedy, gdy fokus jest w jego poddrzewie. Zaraz po starcie fokusu nie ma nikt, więc bez tego węzła Cmd+F działałby dopiero po kliknięciu w pole. `autofocus` daje fokus ramie od pierwszej klatki.

> **Na webie:** Cmd+F i Ctrl+F to też wyszukiwanie w przeglądarce. Gdy Flutter obsłuży klawisz, silnik webowy wywołuje na zdarzeniu przeglądarki `preventDefault()`, więc pasek wyszukiwania Chrome się nie otwiera (moduł 3.2). Jeśli fokus jest poza aplikacją, na przykład w pasku adresu, skrót należy do przeglądarki.

### Przełącznik motywu

Mały prywatny widget w tym samym pliku. Ikonę i podpowiedź wybiera według jasności, którą widać, i tę jasność przekazuje do `_przelaczMotyw` w korzeniu:

```dart nocheck
  @override
  Widget build(BuildContext context) {
    final jasnosc = Theme.of(context).brightness;
    final ciemny = jasnosc == Brightness.dark;
    return IconButton(
      icon: Icon(ciemny ? Icons.light_mode : Icons.dark_mode),
      tooltip: ciemny ? context.l10n.wlaczJasny : context.l10n.wlaczCiemny,
      onPressed: () => onPrzelacz(jasnosc),
    );
  }
```

<details><summary>Pełny plik: <code>lib/ekrany/uklad_notatnika.dart</code> (139 linii)</summary>

```dart
// plik: lib/ekrany/uklad_notatnika.dart
import 'package:flutter/foundation.dart';
import 'package:flutter/services.dart';
import 'package:go_router/go_router.dart';
import 'package:material_ui/material_ui.dart';

import '../dane/notatka.dart';
import '../wspolne/tlumaczenia.dart';
import 'lista_notatek.dart';

/// Od tej szerokości lista i notatka stoją obok siebie.
const szerokiEkran = 840.0;

/// Na webie defaultTargetPlatform odpowiada systemowi przeglądarki.
bool get naMacu => defaultTargetPlatform == TargetPlatform.macOS;

/// Wspólna rama wszystkich tras: pasek, lista z wyszukiwaniem i panel notatki.
class UkladNotatnika extends StatefulWidget {
  const UkladNotatnika({
    super.key,
    required this.notatki,
    required this.wybraneId,
    required this.onPrzelaczMotyw,
    required this.szczegoly,
  });

  final List<Notatka> notatki;

  /// Id z adresu /notatka/:id albo null na stronie głównej.
  final String? wybraneId;
  final ValueChanged<Brightness> onPrzelaczMotyw;

  /// Ekran trasy podrzędnej (notatka albo „wybierz notatkę”).
  final Widget szczegoly;

  @override
  State<UkladNotatnika> createState() => _UkladNotatnikaState();
}

class _UkladNotatnikaState extends State<UkladNotatnika> {
  late final TextEditingController _fraza;
  late final FocusNode _fokusSzukania;

  @override
  void initState() {
    super.initState();
    _fraza = TextEditingController();
    _fokusSzukania = FocusNode();
  }

  @override
  void dispose() {
    _fraza.dispose();
    _fokusSzukania.dispose();
    super.dispose();
  }

  List<Notatka> get _pasujace {
    final fraza = _fraza.text.trim();
    if (fraza.isEmpty) return widget.notatki;
    return [
      for (final notatka in widget.notatki)
        if (notatka.pasujeDo(fraza)) notatka,
    ];
  }

  @override
  Widget build(BuildContext context) {
    final szeroki = MediaQuery.sizeOf(context).width >= szerokiEkran;

    final lista = ListaNotatek(
      notatki: _pasujace,
      wybraneId: widget.wybraneId,
      fraza: _fraza,
      fokusSzukania: _fokusSzukania,
      onZmianaFrazy: () => setState(() {}),
    );

    final Widget tresc;
    if (szeroki) {
      tresc = Row(
        children: [
          SizedBox(width: 360, child: lista),
          const VerticalDivider(width: 1),
          Expanded(child: widget.szczegoly),
        ],
      );
    } else if (widget.wybraneId == null) {
      tresc = lista;
    } else {
      tresc = widget.szczegoly;
    }

    return CallbackShortcuts(
      bindings: {
        SingleActivator(
          LogicalKeyboardKey.keyF,
          meta: naMacu,
          control: !naMacu,
        ): _fokusSzukania.requestFocus,
      },
      child: Focus(
        autofocus: true,
        child: Scaffold(
          appBar: AppBar(
            leading: !szeroki && widget.wybraneId != null
                ? IconButton(
                    icon: const Icon(Icons.arrow_back),
                    tooltip: context.l10n.wrocDoListy,
                    onPressed: () => context.go('/'),
                  )
                : null,
            title: Text(context.l10n.tytulAplikacji),
            actions: [_PrzelacznikMotywu(onPrzelacz: widget.onPrzelaczMotyw)],
          ),
          body: tresc,
        ),
      ),
    );
  }
}

/// Ikona słońca albo księżyca w pasku: przełącza motyw na przeciwny.
class _PrzelacznikMotywu extends StatelessWidget {
  const _PrzelacznikMotywu({required this.onPrzelacz});

  final ValueChanged<Brightness> onPrzelacz;

  @override
  Widget build(BuildContext context) {
    final jasnosc = Theme.of(context).brightness;
    final ciemny = jasnosc == Brightness.dark;
    return IconButton(
      icon: Icon(ciemny ? Icons.light_mode : Icons.dark_mode),
      tooltip: ciemny ? context.l10n.wlaczJasny : context.l10n.wlaczCiemny,
      onPressed: () => onPrzelacz(jasnosc),
    );
  }
}
```

</details>

## 8. Lista z wyszukiwaniem

`ListaNotatek` jest bezstanowa: wszystko, co się zmienia, dostaje od ramy. Ma trzy elementy jeden pod drugim — pole wyszukiwania, licznik i listę — w `Column` z `Expanded` wokół listy. Bez `Expanded` `ListView` w `Column` nie dostałby ograniczonej wysokości i skończyłby się błędem `Vertical viewport was given unbounded height.` (moduł 1.3).

Pole wywołuje `onZmianaFrazy` przy każdej zmianie tekstu, a rama robi wtedy `setState`. Przycisk czyszczenia pojawia się tylko wtedy, gdy jest co czyścić. `fraza.clear()` nie wywołuje `onChanged` (ten reaguje tylko na zmiany wpisane przez użytkownika), dlatego przycisk sam woła potem `onZmianaFrazy`:

```dart nocheck
              suffixIcon: fraza.text.isEmpty
                  ? null
                  : IconButton(
                      icon: const Icon(Icons.clear),
                      tooltip: context.l10n.szukajWyczysc,
                      onPressed: () {
                        fraza.clear();
                        onZmianaFrazy();
                      },
                    ),
```

Każdy element listy to `ListTile` w `ListView.builder`. Kliknięcie zmienia adres przez `context.go`, a zaznaczenie wynika z adresu, a nie z osobnej zmiennej. Dzięki temu wejście z zakładki prosto na `/notatka/tatry` od razu zaznacza właściwą pozycję. Tło zaznaczenia ma rolę `secondaryContainer` z motywu:

```dart nocheck
                    return ListTile(
                      title: Text(notatka.tytul),
                      subtitle: Text(context.l10n.listaData(notatka.data)),
                      selected: notatka.id == wybraneId,
                      selectedTileColor: motyw.colorScheme.secondaryContainer,
                      onTap: () => context.go('/notatka/${notatka.id}'),
                    );
```

<details><summary>Pełny plik: <code>lib/ekrany/lista_notatek.dart</code> (84 linii)</summary>

```dart
// plik: lib/ekrany/lista_notatek.dart
import 'package:go_router/go_router.dart';
import 'package:material_ui/material_ui.dart';

import '../dane/notatka.dart';
import '../wspolne/tlumaczenia.dart';

/// Pole wyszukiwania, licznik i lista notatek.
class ListaNotatek extends StatelessWidget {
  const ListaNotatek({
    super.key,
    required this.notatki,
    required this.wybraneId,
    required this.fraza,
    required this.fokusSzukania,
    required this.onZmianaFrazy,
  });

  /// Notatki już przefiltrowane frazą.
  final List<Notatka> notatki;
  final String? wybraneId;
  final TextEditingController fraza;
  final FocusNode fokusSzukania;
  final VoidCallback onZmianaFrazy;

  @override
  Widget build(BuildContext context) {
    final motyw = Theme.of(context);
    return Column(
      crossAxisAlignment: CrossAxisAlignment.stretch,
      children: [
        Padding(
          padding: const EdgeInsets.all(12),
          child: TextField(
            controller: fraza,
            focusNode: fokusSzukania,
            onChanged: (_) => onZmianaFrazy(),
            decoration: InputDecoration(
              prefixIcon: const Icon(Icons.search),
              hintText: context.l10n.szukajPodpowiedz,
              border: const OutlineInputBorder(),
              suffixIcon: fraza.text.isEmpty
                  ? null
                  : IconButton(
                      icon: const Icon(Icons.clear),
                      tooltip: context.l10n.szukajWyczysc,
                      onPressed: () {
                        fraza.clear();
                        onZmianaFrazy();
                      },
                    ),
            ),
          ),
        ),
        Padding(
          padding: const EdgeInsets.symmetric(horizontal: 16),
          child: Text(
            context.l10n.liczbaNotatek(notatki.length),
            style: motyw.textTheme.labelMedium?.copyWith(
              color: motyw.colorScheme.onSurfaceVariant,
            ),
          ),
        ),
        Expanded(
          child: notatki.isEmpty
              ? Center(child: Text(context.l10n.brakWynikow(fraza.text)))
              : ListView.builder(
                  itemCount: notatki.length,
                  itemBuilder: (context, i) {
                    final notatka = notatki[i];
                    return ListTile(
                      title: Text(notatka.tytul),
                      subtitle: Text(context.l10n.listaData(notatka.data)),
                      selected: notatka.id == wybraneId,
                      selectedTileColor: motyw.colorScheme.secondaryContainer,
                      onTap: () => context.go('/notatka/${notatka.id}'),
                    );
                  },
                ),
        ),
      ],
    );
  }
}
```

</details>

## 9. Notatka w Markdownie

`SzczegolyNotatki` to kolumna z nagłówkiem (tytuł w `headlineMedium`, data w kolorze `onSurfaceVariant`), linią podziału i treścią. Treść renderuje widget `Markdown` z `flutter_markdown_plus`. Sam przewija zawartość (w środku jest `ListView`), więc stoi w `Expanded`. Do Markdownu wewnątrz własnego przewijanego widoku pakiet ma nieprzewijalny `MarkdownBody`.

Pierwsza wersja wyglądała naturalnie — `Markdown(data: notatka.tresc)` w `Expanded` — i w jasnym motywie wszystko było w porządku. Tak wyglądała w ciemnym:

![Ta sama aplikacja w ciemnym motywie bez mostu: tytuł i data notatki są jasne, ale treść Markdownu jest prawie niewidoczna — ciemnoszary tekst na ciemnym tle, a cytat ma jasne tło](img/m7_1_markdown_bez_mostu.png)

Pasek, lista, tytuł i data mają kolory z ciemnego motywu, ale treść notatki jest ciemnoszara na ciemnym tle, a cytat ma jasne tło jak w motywie jasnym. Markdown zachowuje się tak, jakby żadnego motywu nie było.

> **Pułapka:** pakiet, który importuje stary `package:flutter/material.dart`, **nie widzi motywu z `material_ui`**. To dwie różne biblioteki z dwiema różnymi klasami `Theme`. `MaterialApp` z `material_ui` wstawia do drzewa swój `Theme`, a `flutter_markdown_plus` woła stare `Theme.of(context)`. Ono nie znajduje w drzewie swojego `Theme`, więc zwraca domyślny jasny `ThemeData`. Arkusz stylów `MarkdownStyleSheet.fromTheme` bierze z niego `bodyMedium` z ciemnym kolorem tekstu i jasne tło cytatu. Analizator tego nie zgłosi, bo kod jest poprawny. Test też nie zgłosi, jeśli nie sprawdza kolorów. Widać to dopiero w ciemnym motywie. Tak samo zachowa się każdy pakiet z widgetami sprzed `material_ui`, który czyta motyw.

Naprawą jest `MaterialUiCompatibilityBridge`, widget z `material_ui` opisany w jego README właśnie do tego celu. Odczytuje bieżący motyw `material_ui`, przepisuje kolory (`colorScheme`) i style tekstu (`textTheme`) na stary `ThemeData`, wstawia stary `Theme` do drzewa i dokłada stare lokalizacje Materiala. Widgety z poddrzewa, które pytają o stary motyw, dostają wtedy nasz.

Most można owinąć wokół całej aplikacji (w `MaterialApp.builder`) albo tylko wokół poddrzewa z cudzym widgetem. Wybraliśmy poddrzewo: od razu widać, który widget go potrzebuje, a gdy pakiet przejdzie na `material_ui`, usuwasz go w jednym miejscu.

```dart
// plik: lib/ekrany/szczegoly_notatki.dart
import 'package:flutter_markdown_plus/flutter_markdown_plus.dart';
import 'package:material_ui/material_ui.dart';

import '../dane/notatka.dart';
import '../wspolne/tlumaczenia.dart';

/// Otwarta notatka: tytuł, data i treść wyrenderowana z Markdownu.
class SzczegolyNotatki extends StatelessWidget {
  const SzczegolyNotatki({super.key, required this.notatka});

  final Notatka notatka;

  @override
  Widget build(BuildContext context) {
    final motyw = Theme.of(context);
    return Column(
      crossAxisAlignment: CrossAxisAlignment.stretch,
      children: [
        Padding(
          padding: const EdgeInsets.fromLTRB(24, 24, 24, 8),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              Text(notatka.tytul, style: motyw.textTheme.headlineMedium),
              const SizedBox(height: 4),
              Text(
                context.l10n.szczegolyData(notatka.data),
                style: motyw.textTheme.bodyMedium?.copyWith(
                  color: motyw.colorScheme.onSurfaceVariant,
                ),
              ),
            ],
          ),
        ),
        const Divider(),
        Expanded(
          // Markdown czyta motyw ze starego flutter/material.dart; most
          // przekłada na niego nasz motyw. Most jest celowo oznaczony jako
          // przestarzały: zniknie, gdy pakiet przejdzie na material_ui.
          // ignore: deprecated_member_use
          child: MaterialUiCompatibilityBridge(
            child: Markdown(
              data: notatka.tresc,
              padding: const EdgeInsets.all(24),
            ),
          ),
        ),
      ],
    );
  }
}
```

Komentarz `// ignore: deprecated_member_use` jest tu świadomy. Klasa mostu ma adnotację `@Deprecated` z wyjaśnieniem, że to tymczasowe narzędzie migracyjne, które zniknie w przyszłej wersji. Bez komentarza `flutter analyze` zgłasza:

```console
$ flutter analyze
Analyzing notatnik...

   info • 'MaterialUiCompatibilityBridge' is deprecated and shouldn't be used. MaterialUiCompatibilityBridge is a temporary migration utility intended for use only while dependencies are being migrated to package:material_ui. This feature was deprecated to indicate it will be removed in a future release. Try replacing the use of the deprecated member with the replacement • lib/ekrany/szczegoly_notatki.dart:41:18 • deprecated_member_use
   info • 'MaterialUiCompatibilityBridge.new' is deprecated and shouldn't be used. MaterialUiCompatibilityBridge is a temporary migration utility intended for use only while dependencies are being migrated to package:material_ui. This feature was deprecated to indicate it will be removed in a future release. Try replacing the use of the deprecated member with the replacement • lib/ekrany/szczegoly_notatki.dart:41:18 • deprecated_member_use

2 issues found. (ran in 1.1s)
```

Przestarzałość mostu jest tu informacją, a nie błędem: przypomina, że gdy `flutter_markdown_plus` wyda wersję na `material_ui`, most trzeba usunąć. Komentarz nad `ignore` mówi, dlaczego tu jest. Efekt widać na zrzucie wąskiego okna w sekcji 7: tekst ma kolor `onSurface`, cytat ciemne tło. Test w sekcji 11 pilnuje tego automatycznie.

> **Pułapka:** most przenosi motyw, ale nie poprawia decyzji samego pakietu. `MarkdownStyleSheet.fromTheme` ustawia kolor linków na sztywno: `a: const TextStyle(color: Colors.blue)`. Nasze notatki nie mają linków, więc problem nie występuje. Jeśli dodasz linki, przekaż do `Markdown` parametr `styleSheet: MarkdownStyleSheet(a: TextStyle(color: Theme.of(context).colorScheme.primary))`. Pakiet scala go z arkuszem domyślnym (`merge`), więc nadpiszesz tylko ten jeden styl.

## 10. Strona 404 i pusty panel

Plik `nie_znaleziono.dart` zawiera dwa małe widgety bez stanu. `NieZnaleziono` pokazuje ikonę, nagłówek, opis z adresem i przycisk „Wróć do listy”. Używają go obie ścieżki błędu z sekcji 6: zły adres dostaje go na całym ekranie, a nieistniejąca notatka — w prawym panelu, obok listy. Rozmiar ikony to wymiar układu, jak szerokość listy; kolory i style pochodzą z motywu:

```dart nocheck
            Icon(Icons.search_off, size: 48, color: motyw.colorScheme.outline),
            const SizedBox(height: 16),
            Text(
              context.l10n.nieZnalezionoTytul,
              style: motyw.textTheme.headlineSmall,
            ),
```

`BrakWyboru` to napis „Wybierz notatkę z listy.” w prawym panelu szerokiego okna, gdy adres to `/`. Na wąskim ekranie pod adresem `/` widać listę, więc ten widget się tam nie pojawia.

<details><summary>Pełny plik: <code>lib/ekrany/nie_znaleziono.dart</code> (65 linii)</summary>

```dart
// plik: lib/ekrany/nie_znaleziono.dart
import 'package:go_router/go_router.dart';
import 'package:material_ui/material_ui.dart';

import '../wspolne/tlumaczenia.dart';

/// Treść strony 404: zły adres albo notatka, której nie ma.
class NieZnaleziono extends StatelessWidget {
  const NieZnaleziono({super.key, required this.adres});

  final String adres;

  @override
  Widget build(BuildContext context) {
    final motyw = Theme.of(context);
    return Center(
      child: Padding(
        padding: const EdgeInsets.all(24),
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            Icon(Icons.search_off, size: 48, color: motyw.colorScheme.outline),
            const SizedBox(height: 16),
            Text(
              context.l10n.nieZnalezionoTytul,
              style: motyw.textTheme.headlineSmall,
            ),
            const SizedBox(height: 8),
            Text(
              context.l10n.nieZnalezionoOpis(adres),
              textAlign: TextAlign.center,
              style: motyw.textTheme.bodyLarge?.copyWith(
                color: motyw.colorScheme.onSurfaceVariant,
              ),
            ),
            const SizedBox(height: 24),
            FilledButton.icon(
              onPressed: () => context.go('/'),
              icon: const Icon(Icons.list),
              label: Text(context.l10n.wrocDoListy),
            ),
          ],
        ),
      ),
    );
  }
}

/// Prawy panel, gdy żadna notatka nie jest otwarta.
class BrakWyboru extends StatelessWidget {
  const BrakWyboru({super.key});

  @override
  Widget build(BuildContext context) {
    final motyw = Theme.of(context);
    return Center(
      child: Text(
        context.l10n.wybierzNotatke,
        style: motyw.textTheme.bodyLarge?.copyWith(
          color: motyw.colorScheme.onSurfaceVariant,
        ),
      ),
    );
  }
}
```

</details>

Tak wygląda adres `…/#/nie/ma/takiej` wpisany w przeglądarce:

![Strona 404: ikona przekreślonej lupy, nagłówek „Nie ma takiej strony”, opis „Adres /nie/ma/takiej nie prowadzi do żadnej notatki.” i przycisk „Wróć do listy”](img/m7_1_404.png)

Adres w opisie to `state.uri` z routera: sama ścieżka, bez `#`, bo `#` należy do strategii adresów na webie, a nie do trasy.

## 11. Testy widgetów

Projekt podsumowujący zasługuje na testy, które sprawdzają obietnice z tego modułu, a nie tylko to, że widgety się budują. Plik `test/notatnik_test.dart` ma dziesięć testów. Omówimy najważniejsze, a pełny plik jest niżej.

### Wspólne przygotowanie

Każdy test widgetu uruchamia `Notatnik` z dwiema notatkami zapisanymi w kodzie — to zysk z decyzji w sekcji 5. Funkcja `uruchom` ustawia polski język (test domyślnie ma en-US) i szerokość okna. Domyślne okno testu ma 2400×1800 pikseli fizycznych przy `devicePixelRatio` 3, czyli 800×600 logicznych. Ustawiamy więc `devicePixelRatio` na 1, żeby piksele fizyczne były logicznymi (moduł 6.1):

```dart nocheck
/// Uruchamia notatnik w oknie o podanej szerokości, po polsku.
Future<void> uruchom(WidgetTester tester, {double szerokosc = 1200}) async {
  tester.platformDispatcher.localesTestValue = [const Locale('pl')];
  addTearDown(tester.platformDispatcher.clearLocalesTestValue);
  tester.view.physicalSize = Size(szerokosc, 800);
  tester.view.devicePixelRatio = 1;
  addTearDown(tester.view.reset);
  await tester.pumpWidget(Notatnik(notatki: _notatki));
  await tester.pumpAndSettle();
}
```

### Wyszukiwanie przeżywa nawigację

Ten test pilnuje decyzji o `ShellRoute` i o stanie w ramie. Gdyby ktoś przeniósł kontroler do listy albo zamienił `ShellRoute` na zwykłe trasy, licznik po kliknięciu pokazałby z powrotem „2 notatki”:

```dart nocheck
  testWidgets('wyszukiwanie przeżywa zmianę notatki', (tester) async {
    await uruchom(tester);
    await tester.enterText(find.byType(TextField), 'tatry');
    await tester.pump();
    await tester.tap(find.text('Wycieczka w Tatry'));
    await tester.pumpAndSettle();
    expect(find.text('1 notatka'), findsOneWidget);
  });
```

### 404 bez paska adresu

Test nie ma paska adresu, ale ma router. `GoRouter.of` z kontekstu dowolnego widgetu pod routerem daje dostęp do `go`, a to działa jak wpisanie adresu. Test sprawdza obie ścieżki błędu: zły adres (strona 404 bez listy) i nieistniejącą notatkę (404 w panelu, lista obok):

```dart nocheck
    final router = GoRouter.of(tester.element(find.byType(Scaffold).first));

    router.go('/nie/ma/takiej');
    await tester.pumpAndSettle();
    expect(find.text('Nie ma takiej strony'), findsOneWidget);
    expect(find.byType(TextField), findsNothing);

    router.go('/notatka/brak');
    await tester.pumpAndSettle();
    expect(find.text('Nie ma takiej strony'), findsOneWidget);
    expect(find.byType(TextField), findsOneWidget);
```

### Ciemny Markdown

Ten test łapie pułapkę z sekcji 9. Po przełączeniu motywu zbiera kolory wszystkich fragmentów akapitu Markdownu i sprawdza, czy każdy to `onSurface` z ciemnego motywu. Sprawdza fragmenty, a nie tylko styl główny `RichText`, bo styl główny pochodzi z `DefaultTextStyle` naszego motywu i ma dobry kolor nawet bez mostu. Kolor ze starego motywu siedzi dopiero we fragmentach podrzędnych. Bez mostu test kończy się porażką z komunikatem `Which: has value Color:<Color(alpha: 1.0000, red: 0.1137, green: 0.1059, blue: 0.1255, …`. To `onSurface` domyślnego **jasnego** motywu, czyli prawie czarny tekst.

```dart nocheck
    // Fragmenty akapitu Markdownu mają kolor tekstu z ciemnego motywu.
    final akapit = tester.widget<RichText>(
      find.descendant(
        of: find.byType(Markdown),
        matching: find.byType(RichText),
      ),
    );
    final kolory = <Color?>{};
    akapit.text.visitChildren((fragment) {
      kolory.add(fragment.style?.color);
      return true;
    });
    expect(kolory.nonNulls, everyElement(schemat.onSurface));
    expect(kolory.nonNulls, isNotEmpty);
```

### Skrót na dwóch platformach

`variant: TargetPlatformVariant.only(...)` uruchamia test z podmienionym `defaultTargetPlatform` (domyślnie w testach to `android`). Dzięki temu skrót z Cmd sprawdzisz jako macOS, a skrót z Ctrl jako Linux, choć oba testy działają na tym samym komputerze. Modyfikator trzeba wcisnąć i puścić osobno, tak jak robi to człowiek:

```dart nocheck
  testWidgets('Cmd+F na macOS przenosi fokus do wyszukiwania', (tester) async {
    await uruchom(tester);
    final pole = tester.widget<TextField>(find.byType(TextField));
    expect(pole.focusNode!.hasFocus, isFalse);

    await tester.sendKeyDownEvent(LogicalKeyboardKey.metaLeft);
    await tester.sendKeyEvent(LogicalKeyboardKey.keyF);
    await tester.sendKeyUpEvent(LogicalKeyboardKey.metaLeft);
    await tester.pump();
    expect(pole.focusNode!.hasFocus, isTrue);
  }, variant: TargetPlatformVariant.only(TargetPlatform.macOS));
```

Ostatni test w pliku to zwykły `test`, a nie `testWidgets`. Wczytuje **prawdziwe** zasoby przez `rootBundle` i sprawdza, że spis i sześć plików `.md` do siebie pasują. Testy widgetów działają na danych z kodu, więc literówka w nazwie pliku przeszłaby przez nie niezauważona, a aplikacja padłaby dopiero przy starcie z `Unable to load asset` (moduł 2.2). Ten test ją złapie. Gdybyś dopisał więcej testów czytających zasoby, dodaj `setUp(rootBundle.clear)` (moduł 6.1).

<details><summary>Pełny plik: <code>test/notatnik_test.dart</code> (188 linii)</summary>

```dart
// plik: test/notatnik_test.dart
import 'package:flutter/services.dart';
import 'package:flutter_markdown_plus/flutter_markdown_plus.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:go_router/go_router.dart';
import 'package:material_ui/material_ui.dart';
import 'package:notatnik/aplikacja.dart';
import 'package:notatnik/dane/notatka.dart';

final _notatki = [
  Notatka(
    id: 'tatry',
    tytul: 'Wycieczka w Tatry',
    data: DateTime(2026, 11, 28),
    tresc: 'Zabrać **czołówkę**.',
  ),
  Notatka(
    id: 'zakupy',
    tytul: 'Zakupy na sobotę',
    data: DateTime(2026, 9, 19),
    tresc: '- chleb\n- masło',
  ),
];

/// Uruchamia notatnik w oknie o podanej szerokości, po polsku.
Future<void> uruchom(WidgetTester tester, {double szerokosc = 1200}) async {
  tester.platformDispatcher.localesTestValue = [const Locale('pl')];
  addTearDown(tester.platformDispatcher.clearLocalesTestValue);
  tester.view.physicalSize = Size(szerokosc, 800);
  tester.view.devicePixelRatio = 1;
  addTearDown(tester.view.reset);
  await tester.pumpWidget(Notatnik(notatki: _notatki));
  await tester.pumpAndSettle();
}

void main() {
  testWidgets('szeroko: lista i notatka obok siebie', (tester) async {
    await uruchom(tester);
    expect(find.text('Wybierz notatkę z listy.'), findsOneWidget);

    await tester.tap(find.text('Wycieczka w Tatry'));
    await tester.pumpAndSettle();

    // Tytuł jest i na liście, i nad treścią notatki.
    expect(find.text('Wycieczka w Tatry'), findsNWidgets(2));
    expect(find.text('Zmieniono sobota, 28 listopada 2026'), findsOneWidget);
    expect(find.byType(TextField), findsOneWidget);
    expect(find.byType(Markdown), findsOneWidget);
  });

  testWidgets('wąsko: osobne ekrany i strzałka powrotu', (tester) async {
    await uruchom(tester, szerokosc: 500);
    await tester.tap(find.text('Zakupy na sobotę'));
    await tester.pumpAndSettle();
    expect(find.byType(TextField), findsNothing);
    expect(find.text('Zmieniono sobota, 19 września 2026'), findsOneWidget);

    await tester.tap(find.byTooltip('Wróć do listy'));
    await tester.pumpAndSettle();
    expect(find.byType(TextField), findsOneWidget);
    expect(find.text('2 notatki'), findsOneWidget);
  });

  testWidgets('wyszukiwanie filtruje listę i liczy po polsku', (tester) async {
    await uruchom(tester);
    await tester.enterText(find.byType(TextField), 'MASŁO');
    await tester.pump();
    expect(find.text('1 notatka'), findsOneWidget);
    expect(find.text('Wycieczka w Tatry'), findsNothing);

    await tester.enterText(find.byType(TextField), 'xyz');
    await tester.pump();
    expect(find.text('Brak notatek'), findsOneWidget);
    expect(find.text('Nic nie pasuje do „xyz”.'), findsOneWidget);

    await tester.tap(find.byTooltip('Wyczyść'));
    await tester.pump();
    expect(find.text('2 notatki'), findsOneWidget);
  });

  testWidgets('wyszukiwanie przeżywa zmianę notatki', (tester) async {
    await uruchom(tester);
    await tester.enterText(find.byType(TextField), 'tatry');
    await tester.pump();
    await tester.tap(find.text('Wycieczka w Tatry'));
    await tester.pumpAndSettle();
    expect(find.text('1 notatka'), findsOneWidget);
  });

  testWidgets('zły adres i nieistniejąca notatka dają 404', (tester) async {
    await uruchom(tester);
    final router = GoRouter.of(tester.element(find.byType(Scaffold).first));

    router.go('/nie/ma/takiej');
    await tester.pumpAndSettle();
    expect(find.text('Nie ma takiej strony'), findsOneWidget);
    expect(find.byType(TextField), findsNothing);

    router.go('/notatka/brak');
    await tester.pumpAndSettle();
    expect(find.text('Nie ma takiej strony'), findsOneWidget);
    expect(find.byType(TextField), findsOneWidget);

    await tester.tap(find.text('Wróć do listy'));
    await tester.pumpAndSettle();
    expect(find.text('Wybierz notatkę z listy.'), findsOneWidget);
  });

  testWidgets('przełącznik motywu i ciemny Markdown', (tester) async {
    await uruchom(tester);
    await tester.tap(find.text('Wycieczka w Tatry'));
    await tester.pumpAndSettle();

    await tester.tap(find.byTooltip('Włącz ciemny motyw'));
    await tester.pumpAndSettle();
    final kontekst = tester.element(find.byType(Markdown));
    final schemat = Theme.of(kontekst).colorScheme;
    expect(schemat.brightness, Brightness.dark);
    expect(find.byTooltip('Włącz jasny motyw'), findsOneWidget);

    // Fragmenty akapitu Markdownu mają kolor tekstu z ciemnego motywu.
    final akapit = tester.widget<RichText>(
      find.descendant(
        of: find.byType(Markdown),
        matching: find.byType(RichText),
      ),
    );
    final kolory = <Color?>{};
    akapit.text.visitChildren((fragment) {
      kolory.add(fragment.style?.color);
      return true;
    });
    expect(kolory.nonNulls, everyElement(schemat.onSurface));
    expect(kolory.nonNulls, isNotEmpty);

    // Przełączenie motywu nie zgubiło otwartej notatki.
    expect(find.text('Zmieniono sobota, 28 listopada 2026'), findsOneWidget);
  });

  testWidgets('Cmd+F na macOS przenosi fokus do wyszukiwania', (tester) async {
    await uruchom(tester);
    final pole = tester.widget<TextField>(find.byType(TextField));
    expect(pole.focusNode!.hasFocus, isFalse);

    await tester.sendKeyDownEvent(LogicalKeyboardKey.metaLeft);
    await tester.sendKeyEvent(LogicalKeyboardKey.keyF);
    await tester.sendKeyUpEvent(LogicalKeyboardKey.metaLeft);
    await tester.pump();
    expect(pole.focusNode!.hasFocus, isTrue);
  }, variant: TargetPlatformVariant.only(TargetPlatform.macOS));

  testWidgets('Ctrl+F na Linuksie przenosi fokus do wyszukiwania', (
    tester,
  ) async {
    await uruchom(tester);
    final pole = tester.widget<TextField>(find.byType(TextField));

    await tester.sendKeyDownEvent(LogicalKeyboardKey.controlLeft);
    await tester.sendKeyEvent(LogicalKeyboardKey.keyF);
    await tester.sendKeyUpEvent(LogicalKeyboardKey.controlLeft);
    await tester.pump();
    expect(pole.focusNode!.hasFocus, isTrue);
  }, variant: TargetPlatformVariant.only(TargetPlatform.linux));

  testWidgets('po angielsku: interfejs i daty, treść bez zmian', (
    tester,
  ) async {
    tester.view.physicalSize = const Size(1200, 800);
    tester.view.devicePixelRatio = 1;
    addTearDown(tester.view.reset);
    await tester.pumpWidget(Notatnik(notatki: _notatki));
    await tester.pumpAndSettle();
    expect(find.text('2 notes'), findsOneWidget);
    expect(find.text('Nov 28, 2026'), findsOneWidget);

    await tester.tap(find.text('Wycieczka w Tatry'));
    await tester.pumpAndSettle();
    expect(find.text('Edited Saturday, November 28, 2026'), findsOneWidget);
  });

  test('assety: wszystkie notatki ze spisu wczytują się', () async {
    TestWidgetsFlutterBinding.ensureInitialized();
    final notatki = await wczytajNotatki(rootBundle);
    expect(notatki, hasLength(6));
    expect(notatki.first.id, 'skroty-fluttera');
    expect(notatki.every((n) => n.tresc.isNotEmpty), isTrue);
  });
}
```

</details>

## 12. Sprawdzenie i budowanie

Przed budowaniem analizator i testy:

```console
$ flutter analyze
Analyzing notatnik...
No issues found! (ran in 0.8s)
$ flutter test
00:01 +10: All tests passed!
```

Uruchomienie deweloperskie z wymuszonym językiem i motywem albo bez flag (wtedy obowiązują ustawienia systemu lub przeglądarki):

```console
$ flutter run -d chrome
$ flutter run -d macos --dart-define=JEZYK=en --dart-define=MOTYW=ciemny
$ flutter run -d linux
```

Wersja webowa do wdrożenia. Zasoby lądują w `build/web/assets/assets/notatki/` i przeglądarka pobiera je przez sieć (moduł 2.2). Cały katalog `build/web` możesz wrzucić na dowolny serwer plików statycznych:

```console
$ flutter build web
Compiling lib/main.dart for the Web...
Wasm dry run succeeded. Consider building and testing your application with the `--wasm` flag. See docs for more info: https://docs.flutter.dev/platform-integration/web/wasm
Use --no-wasm-dry-run to disable these warnings.
Font asset "MaterialIcons-Regular.otf" was tree-shaken, reducing it from 1645184 to 2196 bytes (99.9% reduction). Tree-shaking can be disabled by providing the --no-tree-shake-icons flag when building your app.
Compiling lib/main.dart for the Web...                             25.0s
✓ Built build/web
```

Aplikacja na macOS. Wyjście `xcodebuild` zawiera kilka ostrzeżeń o konfiguracji projektu Xcode (architektura x86_64, faza „Run Script”) — dotyczą szablonu projektu, a nie twojego kodu, i nie przeszkadzają w budowaniu. Ważna jest ostatnia linia:

```console
$ flutter build macos
…
✓ Built build/macos/Build/Products/Release/notatnik.app (46.0MB)
```

Na Linuksie analogicznie `flutter build linux`. Polecenie wymaga narzędzi z modułu 0.2 i buduje się tylko na Linuksie.

> **Na desktopie:** okno aplikacji desktopowej zmieniasz myszą, więc przejście między układem wąskim a szerokim zobaczysz na żywo: przeciągnij krawędź okna przez 840 pikseli z otwartą notatką. Lista pojawi się albo zniknie, a notatka zostanie otwarta, bo o układzie decyduje szerokość, a o treści adres. W przeglądarce ten sam efekt da zmiana szerokości karty.

## Ćwiczenia

1. **Czas czytania.** Pod datą notatki dopisz szacowany czas czytania, np. „3 minuty czytania” / „3 min read”, przyjmując 200 słów na minutę i co najmniej jedną minutę. Tekst ma przejść przez ARB z polską liczbą mnogą.

   <details><summary>Rozwiązanie referencyjne</summary>

   Obliczenie należy do modelu, a nie do widgetu — to wiedza o notatce, nie o wyglądzie. Słowa liczymy, dzieląc treść po białych znakach. Zmiana w `lib/dane/notatka.dart`:

   ```diff
   --- a/lib/dane/notatka.dart
   +++ b/lib/dane/notatka.dart
   @@ -17,6 +17,13 @@ class Notatka {
      final DateTime data;
      final String tresc;
    
   +  /// Minuty czytania przy 200 słowach na minutę, co najmniej jedna.
   +  int get minutyCzytania {
   +    final slowa = tresc.split(RegExp(r'\s+')).where((s) => s.isNotEmpty);
   +    final minuty = (slowa.length / 200).ceil();
   +    return minuty < 1 ? 1 : minuty;
   +  }
   +
      /// Czy tytuł albo treść zawiera frazę (bez rozróżniania wielkości liter).
      bool pasujeDo(String fraza) {
        final szukana = fraza.toLowerCase();
   ```

   Dopisz do `lib/l10n/app_pl.arb`:

   ```json
   "szczegolyCzytanie": "{n, plural, one{1 minuta czytania} few{{n} minuty czytania} many{{n} minut czytania} other{{n} minuty czytania}}",
   "@szczegolyCzytanie": {
     "description": "Szacowany czas czytania notatki (ćwiczenie 1)",
     "placeholders": {"n": {"type": "int"}}
   },
   ```

   Dopisz do `lib/l10n/app_en.arb`:

   ```json
   "szczegolyCzytanie": "{n, plural, one{1 min read} other{{n} min read}}",
   ```

   W `lib/ekrany/szczegoly_notatki.dart` czas czytania to osobny `Text` pod datą. Nie doklejaj go do daty przez `'$data · $czas'`, bo to składanie zdania z kawałków (moduł 2.4):

   ```diff
   --- a/lib/ekrany/szczegoly_notatki.dart
   +++ b/lib/ekrany/szczegoly_notatki.dart
   @@ -30,6 +30,12 @@ class SzczegolyNotatki extends StatelessWidget {
                      color: motyw.colorScheme.onSurfaceVariant,
                    ),
                  ),
   +              Text(
   +                context.l10n.szczegolyCzytanie(notatka.minutyCzytania),
   +                style: motyw.textTheme.bodySmall?.copyWith(
   +                  color: motyw.colorScheme.onSurfaceVariant,
   +                ),
   +              ),
                ],
              ),
            ),
   ```

   Notatka z 450 słowami pokazuje „3 minuty czytania”, a krótka — „1 minuta czytania”.

   </details>

2. **Cmd/Ctrl+F z każdego miejsca.** Na wąskim ekranie z otwartą notatką pola wyszukiwania nie ma w drzewie, więc skrót nic nie robi. Zmień go tak, żeby w tej sytuacji wracał do listy i przenosił fokus do pola.

   <details><summary>Rozwiązanie referencyjne</summary>

   Czy pole jest na ekranie, wynika z tych samych warunków co układ: szerokie okno albo adres bez notatki. Jeśli pola nie ma, `context.go('/')` zmienia adres, a lista z polem pojawi się dopiero przy następnej przebudowie. Mimo to `requestFocus()` można wywołać od razu. `FocusNode`, który nie jest podpięty pod drzewo, zapamiętuje prośbę i spełnia ją, gdy pole go podepnie (w źródłach `focus_manager.dart` to flaga `_requestFocusWhenReparented`):

   ```diff
   --- a/lib/ekrany/uklad_notatnika.dart
   +++ b/lib/ekrany/uklad_notatnika.dart
   @@ -64,6 +64,15 @@ class _UkladNotatnikaState extends State<UkladNotatnika> {
        ];
      }
    
   +  /// Cmd/Ctrl+F: pokazuje listę, jeśli jej nie widać, i przenosi fokus.
   +  void _szukaj() {
   +    final listaWidoczna =
   +        MediaQuery.sizeOf(context).width >= szerokiEkran ||
   +        widget.wybraneId == null;
   +    if (!listaWidoczna) context.go('/');
   +    _fokusSzukania.requestFocus();
   +  }
   +
      @override
      Widget build(BuildContext context) {
        final szeroki = MediaQuery.sizeOf(context).width >= szerokiEkran;
   @@ -97,7 +106,7 @@ class _UkladNotatnikaState extends State<UkladNotatnika> {
              LogicalKeyboardKey.keyF,
              meta: naMacu,
              control: !naMacu,
   -        ): _fokusSzukania.requestFocus,
   +        ): _szukaj,
          },
          child: Focus(
            autofocus: true,
   ```

   Nie sprawdzaj widoczności pola przez `_fokusSzukania.context != null`. Po usunięciu pola z drzewa `context` węzła nadal wskazuje stary, odłączony element (w debugowaniu widać `StatefulElement#…(DEFUNCT)`), więc warunek byłby fałszywie spełniony. Rozwiązanie sprawdza test na szerokości 500: otwórz notatkę, wyślij Ctrl+F, a po `pumpAndSettle` pole wyszukiwania istnieje i ma fokus.

   </details>

3. **Adresy bez `#`.** Co trzeba zmienić w projekcie, żeby adresy na webie wyglądały jak `/notatka/tatry`, a nie `/#/notatka/tatry`? Co się stanie, jeśli zbudowaną stronę wrzucisz na zwykły serwer plików i ktoś odświeży stronę notatki?

   <details><summary>Odpowiedź</summary>

   W `main` przed `runApp` wywołaj `usePathUrlStrategy()` z `package:flutter_web_plugins/url_strategy.dart` i dodaj zależność `flutter_web_plugins` z SDK (moduł 4.2). Nawigacja wewnątrz aplikacji będzie działać, ale odświeżenie `/notatka/tatry` wyśle do serwera żądanie o plik `notatka/tatry`. Zwykły serwer plików odpowie własnym błędem 404 — nie naszym, bo aplikacja nawet się nie wczyta. Serwer musi każdą nieznaną ścieżkę obsłużyć plikiem `index.html`. Dopiero wtedy `go_router` odczyta adres i pokaże notatkę albo naszą stronę 404. Przy strategii z `#` serwer zawsze dostaje żądanie o `/`, dlatego projekt przy niej został.

   </details>

4. **Sortowanie.** Dodaj w pasku przycisk przełączający kolejność listy: od najnowszej (jak teraz) albo alfabetycznie. Gdzie trzymasz ten stan i dlaczego nie w `ListaNotatek`? Na co uważać przy sortowaniu polskich tytułów przez `String.compareTo`?

   <details><summary>Odpowiedź</summary>

   Stan (`bool _alfabetycznie`) należy do `_UkladNotatnikaState`, obok frazy wyszukiwania, z tego samego powodu: `ListaNotatek` znika z drzewa na wąskim ekranie i straciłaby go. Przycisk to `IconButton` w `actions` paska (np. `Icons.sort_by_alpha` / `Icons.schedule`, podpowiedź z ARB), a sortowanie dzieje się w `_pasujace` na kopii listy. Nie sortuj `widget.notatki` w miejscu: to lista z konstruktora, wspólna dla wszystkich. `String.compareTo` porównuje kody znaków UTF-16, a nie kolejność alfabetu. Tytuł „Łąka” trafiłby za „Zakupy”, bo `Ł` ma kod 321, większy niż kod każdej litery ASCII. Przy naszych sześciu tytułach, zaczynających się od liter ASCII, wynik wygląda dobrze. Poprawne sortowanie po polsku wymaga porównania uwzględniającego język (*collation*), a biblioteka standardowa Darta go nie ma.

   </details>

## Ściągawka

| Decyzja | Rozwiązanie w projekcie | Dlaczego |
|---|---|---|
| Treść notatek | jeden język, tak jak je napisano; tłumaczony jest interfejs i format dat | notatki to dane użytkownika, nie tekst aplikacji |
| Wczytanie danych | `wczytajNotatki(rootBundle)` w `main` po `WidgetsFlutterBinding.ensureInitialized()` | małe, lokalne dane; router i testy dostają gotową listę |
| Model | `Notatka` bez widgetów, reguła wyszukiwania w `pasujeDo` | łatwy test, jedno miejsce reguły |
| Daty | parametry `DateTime` z `format` w ARB | język bierze wygenerowany kod; bez pułapki `DateFormat` bez języka |
| Stan motywu | `ThemeMode` w stanie korzenia, `setState`, przełączanie względem widocznej jasności | działa też przy `ThemeMode.system` |
| Router | `GoRouter` w `initState`, zwolniony w `dispose` | w `build` każda zmiana motywu cofa na `/` |
| Wspólna rama | `ShellRoute` → `UkladNotatnika` | stan wyszukiwania przeżywa zmianę trasy |
| Zaznaczenie na liście | z `state.pathParameters['id']` | adres jest jedynym źródłem prawdy |
| 404 | `errorBuilder` (cały ekran) + sprawdzenie id w trasie (panel) | zły adres i brak notatki to różne sytuacje |
| Układ | `MediaQuery.sizeOf(context).width >= 840` w ramie | jeden widget decyduje o układzie dla wszystkich tras |
| Powrót na wąskim ekranie | `IconButton` z `context.go('/')` | pasek ramy nie ma nad sobą trasy do zdjęcia |
| Skrót | `CallbackShortcuts` + `Focus(autofocus: true)`, `meta` na macOS, `control` gdzie indziej | bez fokusu w poddrzewie skrót nie działa |
| Markdown | `flutter_markdown_plus` (następca wycofanego `flutter_markdown`) | utrzymywany, to samo API |
| Pakiet ze starym `material.dart` | `MaterialUiCompatibilityBridge` wokół jego widgetu + `// ignore: deprecated_member_use` | inaczej widzi domyślny jasny motyw |
| Adresy na webie | domyślna strategia z `#` | działa na każdym serwerze plików |
| Testy | dane w kodzie, `localesTestValue`, `view.physicalSize`, `TargetPlatformVariant`, kolory fragmentów `RichText`, jeden test prawdziwych zasobów | sprawdzają obietnice, a nie tylko to, że widgety się budują |

## Podsumowanie

1. Projekt łączy techniki z całego tutorialu. Nowe są tylko pakiet `flutter_markdown_plus` i wczytanie danych przed `runApp` (`WidgetsFlutterBinding.ensureInitialized()`).
2. Przed wyborem pakietu sprawdź na pub.dev, czy nie jest wycofany (`flutter_markdown` → `flutter_markdown_plus`), i przeszukaj jego kod pod kątem `package:flutter/material.dart`.
3. Pakiet ze starym importem Materiala nie widzi motywu `material_ui` i po cichu używa domyślnego jasnego. Widać to dopiero w ciemnym motywie. Naprawia to `MaterialUiCompatibilityBridge` wokół jego widgetu, a test kolorów pilnuje, żeby nikt mostu nie usunął.
4. Router tworzysz raz (`initState`, `dispose`). `ShellRoute` trzyma wspólną ramę, której stan przeżywa nawigację, a adres jest jedynym źródłem informacji o otwartej notatce.
5. Stan trzymaj tak nisko, jak się da, i tak wysoko, jak trzeba: motyw w korzeniu, wyszukiwanie w ramie, lista i notatka bez stanu.
6. Tłumaczysz interfejs i formaty, a nie dane użytkownika. Daty idą przez parametry `DateTime` w ARB, liczby przez `plural`.
7. Testy widgetów sprawdzają układ w dwóch szerokościach, wyszukiwanie, 404, motyw, skróty na dwóch platformach i oba języki. Jeden zwykły test pilnuje, że prawdziwe zasoby się wczytują.
