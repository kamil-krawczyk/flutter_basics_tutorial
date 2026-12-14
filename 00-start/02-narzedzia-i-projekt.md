---
id: "0.2"
title: "Narzędzia i pierwszy projekt"
difficulty: "beginner"
section: "00-start"
prerequisites:
  - "Flutter w pigułce"
---

# 0.2 Narzędzia i pierwszy projekt

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Flutter w pigułce](01-flutter-w-pigulce.md), [Narzędzia i struktura projektu](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/00-start/02-narzedzia-i-projekt.md) z tutorialu Darta (`pubspec.yaml`, `dart format`, `dart fix`)
- **Cele nauki:**
  1. Zainstalować Fluttera, sprawdzić instalację i umieć czytać `flutter doctor`
  2. Utworzyć projekt `podstawy` dla macOS, Linuksa i webu oraz rozumieć jego katalogi
  3. Wiedzieć, dlaczego importujesz `package:material_ui/material_ui.dart`, i umieć przenieść stary kod
  4. Przygotować tłumaczenia (`intl`, `l10n.yaml`, pliki ARB) i wspólny szkielet z motywem jasnym i ciemnym
  5. Uruchamiać przykłady na webie i desktopie z wybranym językiem i motywem
  6. Wiedzieć, co zachowuje hot reload, a co dopiero hot restart, i sprawdzać kod przez `flutter analyze`

---

W tym module przygotujesz projekt, w którym będziesz pracować przez cały tutorial. To jeden projekt Fluttera o nazwie `podstawy`. Każdy moduł dokłada do niego katalog `lib/mX_Y/` z przykładami, a każdy przykład ma własne `main` i uruchamiasz go osobno.

Zanim powstanie pierwszy ekran, projekt dostanie dwie rzeczy, które zwykle dodaje się „kiedyś później”: tłumaczenia (polski i angielski) oraz motyw jasny i ciemny. Dodane później wymagają przejrzenia każdego pliku. Dodane teraz kosztują kilka minut i od pierwszego przykładu pilnują dwóch zasad tutorialu: żadnych tekstów i żadnych kolorów na sztywno. Na końcu modułu uruchomisz pierwszy ekran po polsku w jasnym motywie i po angielsku w ciemnym, bez zmiany ani jednej linii kodu.

## 1. Instalacja i sprawdzenie

Na macOS zainstaluj Fluttera przez Homebrew. Flutter jest tam *caskiem* (aplikacją), a nie zwykłą formułą:

```console
$ brew install --cask flutter
```

SDK trafia do `/opt/homebrew/share/flutter`, a polecenia `flutter` i `dart` do `/opt/homebrew/bin`. Osobna instalacja Darta nie jest potrzebna: `dart` z Homebrew to dowiązanie do Darta wbudowanego we Fluttera. Jeśli z tutorialu Darta masz jeszcze inną instalację, usuń ją z `PATH`, żeby `which dart` wskazywało na Fluttera.

> **Pułapka:** cask `flutter` jest oznaczony jako `auto_updates`, więc `brew upgrade` go pomija. Fluttera aktualizujesz poleceniem `flutter upgrade`. Skutek uboczny: `brew info --cask flutter` pokazuje wersję z dnia instalacji (np. `flutter 3.47.4`), a `flutter --version` wersję faktyczną. Wierz temu drugiemu.

Na Linuksie zainstaluj SDK według instrukcji na [docs.flutter.dev](https://docs.flutter.dev/get-started/install). Do budowania aplikacji desktopowej potrzebujesz jeszcze narzędzi, które sprawdza `flutter doctor` w sekcji `Linux toolchain - develop for Linux desktop`. Lista pochodzi wprost z kodu `flutter_tools`:

| Wymaganie | Minimalna wersja | Przykładowy pakiet (Debian/Ubuntu, z komunikatów `flutter doctor`) |
|---|---|---|
| `clang++` | 3.4 | `clang` |
| `cmake` | 3.10 | `cmake` |
| `ninja` | 1.8 | `ninja-build` |
| `pkg-config` | 0.29 | `pkg-config` |
| biblioteki GTK 3: `gtk+-3.0`, `glib-2.0`, `gio-2.0` | — | `libgtk-3-dev` |

Brak `eglinfo` (pakiet `mesa-utils`) `flutter doctor` zgłasza tylko jako podpowiedź. Służy do wypisania informacji o sterowniku grafiki i nie blokuje budowania.

Sprawdź wersję:

```console
$ flutter --version
Flutter 3.50.2 • channel stable • https://github.com/flutter/flutter.git
Framework • revision 7ba05ddf9b (9 days ago) • 2026-12-04 15:16:04 -0800
Engine • hash 30b324ad2b91dcbebcffcb12b29235730e06170e (revision 243fd89367) (10 days ago) • 2026-12-02 22:13:26.000Z
Tools • Dart 3.14.2 • DevTools 2.61.0
```

Ostatnia linia mówi, którego Darta używa Flutter. Ta wersja decyduje o dostępnych funkcjach języka, tak jak w tutorialu Darta.

### Jak czytać `flutter doctor`

`flutter doctor` sprawdza wszystkie platformy, na które Flutter umie budować, także te, których nie potrzebujesz. Na macOS bez narzędzi Androida wynik wygląda tak:

```console
$ flutter doctor
Doctor summary (to see all details, run flutter doctor -v):
[✓] Flutter (Channel stable, 3.50.2, on macOS 27.2.1 26B131 darwin-arm64, locale en-PL)
[✗] Android toolchain - develop for Android devices
    ✗ Unable to locate Android SDK.
      Install Android Studio from: https://developer.android.com/studio/index.html
      On first launch it will assist you in installing the Android SDK components.
      (or visit https://flutter.dev/to/macos-android-setup for detailed instructions).
      If the Android SDK has been installed to a custom location, please use
      `flutter config --android-sdk` to update to that location.

[!] Xcode - develop for iOS and macOS (Xcode 27.2)
    ✗ Unable to get list of installed Simulator runtimes.
[✓] Chrome - develop for the web
[✓] Connected device (2 available)
[✓] Network resources

! Doctor found issues in 2 categories.
```

Dwa problemy i oba bez znaczenia dla tego tutorialu:

- **Android toolchain** jest potrzebny tylko do aplikacji na Androida.
- **Xcode** ma `[!]`, ale zgłoszony błąd dotyczy symulatorów iOS. Do budowania na macOS wystarczy sam Xcode z narzędziami wiersza poleceń, a ten jest wykryty (`Xcode 27.2`).

Liczą się linie `Chrome - develop for the web` i `Connected device`. Na Linuksie zamiast Xcode zobaczysz sekcję `Linux toolchain` i to ona musi mieć `[✓]`. Listę urządzeń, na których możesz uruchomić aplikację, pokazuje `flutter devices`:

```console
$ flutter devices
Found 2 connected devices:
  macOS (desktop) • macos  • darwin-arm64   • macOS 27.2.1 26B131 darwin-arm64
  Chrome (web)    • chrome • web-javascript • Google Chrome 159.0.8154.59
```

Druga kolumna (`macos`, `chrome`, na Linuksie `linux`) to identyfikator, który podajesz w `flutter run -d`.

## 2. Tworzymy projekt

Przejdź do katalogu, w którym ma powstać projekt, i wykonaj:

```console
$ flutter create --empty --platforms macos,linux,web --org pl.tutorial podstawy
Creating project podstawy...
Got dependencies in `podstawy`.
Wrote 52 files.

All done!
You can find general documentation for Flutter at: https://docs.flutter.dev/
Detailed API documentation is available at: https://api.flutter.dev/
If you prefer video documentation, consider: https://www.youtube.com/c/flutterdev

In order to run your empty application, type:

  $ cd podstawy
  $ flutter run

Your empty application code is in podstawy/lib/main.dart.
```

Co robią opcje:

- **`--empty`** tworzy minimalny `lib/main.dart` bez komentarzy i bez katalogu `test/`. Domyślny szablon to rozbudowany licznik z kilkudziesięcioma liniami komentarzy, które i tak byś usunął.
- **`--platforms macos,linux,web`** generuje katalogi tylko dla tych platform. Bez tej opcji dostałbyś też `android/`, `ios/` i `windows/`.
- **`--org pl.tutorial`** to odwrócona domena twojej organizacji. Z niej i z nazwy projektu powstaje identyfikator aplikacji: `PRODUCT_BUNDLE_IDENTIFIER = pl.tutorial.podstawy` w `macos/Runner/Configs/AppInfo.xcconfig` i `APPLICATION_ID "pl.tutorial.podstawy"` w `linux/CMakeLists.txt`. Domyślne `com.example` trzeba by i tak zmienić przed publikacją, a później jest to trudniejsze.
- **`podstawy`** to nazwa katalogu i pakietu Darta (małe litery i podkreślenia).

Wygenerowany `lib/main.dart` wygląda tak:

```dart nocheck
import 'package:material_ui/material_ui.dart';

void main() {
  runApp(const MainApp());
}

class MainApp extends StatelessWidget {
  const MainApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: Scaffold(body: Center(child: Text('Hello World!'))),
    );
  }
}
```

Działa, ale łamie obie zasady tutorialu: `'Hello World!'` to tekst na sztywno, a aplikacja nie ma motywu. Za chwilę zastąpisz ten plik.

## 3. Co jest w projekcie

```
podstawy/
├── lib/                    twój kod Darta
│   └── main.dart
├── macos/                  projekt Xcode: okno i aplikacja macOS (Swift)
├── linux/                  projekt CMake: okno GTK 3 (C++)
├── web/                    index.html, manifest.json, ikony
├── pubspec.yaml            nazwa, zależności, ustawienia Fluttera
├── pubspec.lock            dokładne wersje zależności
├── analysis_options.yaml   reguły analizatora (flutter_lints)
├── .metadata               wersja Fluttera, z której powstał projekt
├── .gitignore
├── README.md
└── podstawy.iml, .idea/    pliki projektu dla IntelliJ / Android Studio
```

Prawie cały czas pracujesz w `lib/` i w `pubspec.yaml`. Katalogi `macos/`, `linux/` i `web/` to embedder z [modułu 0.1](01-flutter-w-pigulce.md#1-trzy-warstwy-framework-silnik-embedder): zaglądasz do nich, gdy trzeba zmienić coś na poziomie platformy, np. ikonę, uprawnienia aplikacji macOS (`macos/Runner/*.entitlements`) albo tytuł okna. Katalog `build/` powstanie przy pierwszym budowaniu i jest w `.gitignore`.

`pubspec.yaml` z szablonu `--empty`:

```yaml
name: podstawy
description: "A new Flutter project."
publish_to: 'none'
version: 0.1.0+1

environment:
  sdk: ^3.14.2

dependencies:
  flutter:
    sdk: flutter
  material_ui: ^1.1.0

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^6.0.0

flutter:
  uses-material-design: true
```

Format znasz z tutorialu Darta. Nowe są trzy rzeczy:

- `flutter: sdk: flutter` i `flutter_test: sdk: flutter` to pakiety z SDK Fluttera, a nie z pub.dev. Dlatego nie mają wersji.
- `material_ui` to Material Design 3 jako osobny pakiet (o tym zaraz). Ograniczenie `^1.1.0` dopuszcza każdą wersję 1.x od 1.1.0, a `pubspec.lock` zapisał najnowszą pasującą: 1.13.0.
- Sekcja `flutter:` na dole dotyczy samego Fluttera, a nie Darta. `uses-material-design: true` dołącza czcionkę z ikonami Material (`Icons.add` i inne, [moduł 2.2](../02-wyglad/02-zasoby.md)).

## 4. `material_ui` zamiast `flutter/material.dart`

Jak wiesz z modułu 0.1, komponenty Material są od Fluttera 3.47 w osobnym pakiecie. Szablon `flutter create` już go dodaje i importuje:

```dart nocheck
import 'package:material_ui/material_ui.dart';
```

Ten jeden import daje komponenty Material i wszystko z `package:flutter/widgets.dart`. Pakiet `material_ui` zależy też od `flutter_localizations` i dostarcza tłumaczenia samych komponentów Material (np. podpowiedź „Wstecz” przy przycisku powrotu) w klasie `GlobalMaterialLocalizations`. Za chwilę z tego skorzystasz.

> **Pułapka:** kod skopiowany z internetu albo ze starszego projektu ma zwykle `import 'package:flutter/material.dart';`. Skompiluje się, ale analizator zgłosi:
>
> ```
> info • 'package:flutter/material.dart' is deprecated and shouldn't be used. Use package:material_ui/material_ui.dart instead. This feature was deprecated after v3.47.0-0.0.pre. Try replacing the use of the deprecated member with the replacement • lib/stary/stary.dart:1:1 • deprecated_member_use
> ```
>
> Nie poprawiaj importów ręcznie. `material_ui` ma wbudowaną automatyczną poprawkę dla `dart fix`:
>
> ```console
> $ dart fix --apply --code=migrate_design_widgets
> Applying fixes...
>
> lib/stary/stary.dart
>   migrate_design_widgets - 1 fix
>
> 1 fix made in 1 file.
> ```
>
> Według dokumentacji pakietu poprawka działa jak dodanie `material_ui` do projektu plus zamiana importów. Jeśli zależny pakiet z pub.dev wciąż używa starego importu, jego widgety mogą nie widzieć twojego motywu. README `material_ui` opisuje na tę okazję `MaterialUiCompatibilityBridge`. Spotkasz go w projekcie końcowym.

## 5. Tłumaczenia: `intl`, `l10n.yaml` i pliki ARB

Wszystkie teksty widoczne dla użytkownika trzymasz w plikach ARB (JSON z tłumaczeniami), po jednym na język. Narzędzie `flutter gen-l10n` generuje z nich klasę Darta z getterem dla każdego tekstu. W kodzie piszesz `context.l10n.tytulAplikacji` zamiast `'Podstawy Fluttera'`, a język wybiera się sam. Dokładne omówienie (parametry, liczba mnoga po polsku, daty) jest w [module 2.4](../02-wyglad/04-jezyki.md). Tu przygotujesz minimum.

### Krok 1: zależność `intl`

Wejdź do katalogu projektu i dodaj pakiet `intl`, z którego korzysta wygenerowany kod:

```console
$ cd podstawy
$ flutter pub add intl:any
Resolving dependencies...
Downloading packages...
  intl 0.20.3 (from transitive dependency to direct dependency)
  material_color_utilities 0.13.0 (0.13.1 available)
  test_api 0.7.14 (0.7.16 available)
  vector_math 2.4.3 (2.4.4 available)
Changed 1 dependency!
3 packages have newer versions incompatible with dependency constraints.
Try `flutter pub outdated` for more information.
```

Linia `from transitive dependency to direct dependency` wyjaśnia, co się stało. `intl` już był w projekcie jako zależność `material_ui` (przez `flutter_localizations`, który wymaga `intl: ^0.20.3`). Teraz jest też twoją bezpośrednią zależnością. Ograniczenie `any` oznacza: „dowolna wersja, która pasuje do reszty”. O wersji `intl` decyduje więc SDK Fluttera i nie musisz jej uzgadniać przy każdej aktualizacji.

Czy to konieczne, skoro `intl` i tak jest w projekcie? Tak. Gdy w module 2.4 napiszesz we własnym pliku `import 'package:intl/intl.dart';` bez bezpośredniej zależności, analizator zgłosi `The imported package 'intl' isn't a dependency of the importing package.` (reguła `depend_on_referenced_packages`). Opieranie się na cudzej zależności jest kruche: wystarczy, że `material_ui` kiedyś z niej zrezygnuje.

### Krok 2: `generate: true`

Dopisz na końcu `pubspec.yaml`, w sekcji `flutter:`, jedną linię:

```diff
 flutter:
   uses-material-design: true
+  generate: true
```

Dzięki niej klasy tłumaczeń generują się same przy `flutter pub get`, `flutter run` i przy hot reload. Nie musisz pamiętać o ręcznym `flutter gen-l10n`.

<details><summary>Pełny plik po zmianach: <code>pubspec.yaml</code></summary>

```yaml
name: podstawy
description: "A new Flutter project."
publish_to: 'none'
version: 0.1.0+1

environment:
  sdk: ^3.14.2

dependencies:
  flutter:
    sdk: flutter
  intl: any
  material_ui: ^1.1.0

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^6.0.0

flutter:
  uses-material-design: true
  generate: true
```

</details>

### Krok 3: `l10n.yaml`

W katalogu głównym projektu (obok `pubspec.yaml`) utwórz plik `l10n.yaml`. Mówi on generatorowi, gdzie są pliki ARB i co wygenerować:

- `arb-dir` — katalog z plikami ARB i zarazem katalog wyjściowy wygenerowanego kodu,
- `template-arb-file` — plik wzorcowy. To on wyznacza listę kluczy i zawiera opisy. Wzorcem jest polski, bo po polsku piszesz najpierw,
- `output-localization-file` — nazwa głównego wygenerowanego pliku,
- `nullable-getter: false` — `AppLocalizations.of(context)` zwraca obiekt, a nie `AppLocalizations?`, więc nie piszesz `!` przy każdym tekście.

```yaml
arb-dir: lib/l10n
template-arb-file: app_pl.arb
output-localization-file: app_localizations.dart
nullable-getter: false
```

### Krok 4: pliki ARB

Utwórz katalog `lib/l10n/` i w nim dwa pliki. Wzorzec po polsku, `lib/l10n/app_pl.arb`. Każdy klucz ma wpis `@klucz` z opisem `description`, który mówi tłumaczowi (i tobie za pół roku), gdzie tekst się pojawia:

```json
{
  "@@locale": "pl",
  "tytulAplikacji": "Podstawy Fluttera",
  "@tytulAplikacji": {"description": "Tytuł paska aplikacji i karty przeglądarki"},
  "pierwszyEkranPowitanie": "Cześć, Flutterze!",
  "@pierwszyEkranPowitanie": {"description": "Powitanie na pierwszym ekranie (moduł 0.2)"}
}
```

Angielski, `lib/l10n/app_en.arb`. Te same klucze, bez opisów (opisy są tylko we wzorcu):

```json
{
  "@@locale": "en",
  "tytulAplikacji": "Flutter basics",
  "pierwszyEkranPowitanie": "Hello, Flutter!"
}
```

Klucze nazywamy w stylu `camelCase` z przedrostkiem modułu lub ekranu (`pierwszyEkran…`). Każdy moduł tutorialu ma własny przedrostek, więc klucze z różnych modułów się nie zderzają.

### Krok 5: generowanie

Wygeneruj klasy (albo po prostu wykonaj `flutter pub get`, co przy `generate: true` daje ten sam efekt):

```console
$ flutter gen-l10n
Because l10n.yaml exists, the options defined there will be used instead.
To use the command line arguments, delete the l10n.yaml file in the Flutter project.
```

Komunikat wygląda jak ostrzeżenie, ale to tylko informacja, że opcje pochodzą z `l10n.yaml`. W `lib/l10n/` pojawiły się trzy pliki: `app_localizations.dart` (klasa abstrakcyjna `AppLocalizations` z getterami `tytulAplikacji` i `pierwszyEkranPowitanie`, lista `supportedLocales` i delegaty), `app_localizations_pl.dart` i `app_localizations_en.dart` (implementacje dla każdego języka). Nie edytuj ich ręcznie. Każda zmiana w ARB je nadpisze.

> **Pułapka:** komentarz na górze wygenerowanego `app_localizations.dart` każe dodać do `pubspec.yaml` pakiet `flutter_localizations`. Ten komentarz jest nieaktualny. Wygenerowany kod importuje `GlobalMaterialLocalizations` z `material_ui` (`import 'package:material_ui/material_ui.dart' show GlobalMaterialLocalizations;`), a `material_ui` sam zależy od `flutter_localizations`. Projekt kompiluje się i działa bez tej zależności.

## 6. Wspólny szkielet: motyw i aplikacja

Każdy przykład w tutorialu potrzebuje tego samego: `MaterialApp` z motywem jasnym i ciemnym, z tłumaczeniami i z możliwością wymuszenia języka i motywu przy uruchomieniu. Zamiast powtarzać to w każdym pliku, umieścisz to w katalogu `lib/wspolne/`. Tutaj tylko krótko, co robią te pliki. Szczegóły motywu omawia [moduł 2.1](../02-wyglad/01-motyw.md), a języków [moduł 2.4](../02-wyglad/04-jezyki.md).

### `motyw.dart`

Material 3 potrafi z jednego koloru źródłowego wyliczyć całą paletę: kolor główny, kolor tekstu na nim, tła, obramowania, a do tego osobny wariant dla trybu ciemnego. Funkcja `motyw` dostaje jasność (`Brightness.light` albo `Brightness.dark`) i zwraca `ThemeData` z paletą `ColorScheme.fromSeed`. To jedyne miejsce w projekcie, w którym pojawia się konkretny kolor. Wszystkie widgety biorą kolory z `Theme.of(context).colorScheme`.

Utwórz `lib/wspolne/motyw.dart`:

```dart
// plik: lib/wspolne/motyw.dart
import 'package:material_ui/material_ui.dart';

/// Kolor źródłowy: Material 3 wylicza z niego całą paletę barw.
const kolorZrodlowy = Color(0xFF3F6FB5);

/// Motyw jasny i ciemny z tego samego koloru źródłowego.
ThemeData motyw(Brightness jasnosc) => ThemeData(
  colorScheme: ColorScheme.fromSeed(
    seedColor: kolorZrodlowy,
    brightness: jasnosc,
  ),
);
```

### `aplikacja.dart`

`AplikacjaPrzykladu` to `StatelessWidget`, który opakowuje dowolny ekran w `MaterialApp`. Przed kodem omówmy jego elementy, bo jest ich kilka:

- **`String.fromEnvironment('JEZYK')`** odczytuje wartość podaną przy uruchomieniu jako `--dart-define=JEZYK=en`. To stała czasu kompilacji (dlatego `const`), więc zmiana wymaga ponownego `flutter run`, a nie hot reload. Bez `--dart-define` wartość to pusty napis.
- **`onGenerateTitle`** zamiast `title`: tytuł musi być przetłumaczony, a tłumaczenia są dostępne dopiero w kontekście poniżej `MaterialApp`. Funkcja dostaje taki kontekst.
- **`theme`, `darkTheme`, `themeMode`**: dwa motywy z `motyw.dart` i wybór między nimi. Wyrażenie `switch` zamienia `MOTYW=jasny` i `MOTYW=ciemny` na `ThemeMode.light` i `ThemeMode.dark`, a wszystko inne (także brak wartości) na `ThemeMode.system`, czyli „jak w systemie albo przeglądarce”.
- **`localizationsDelegates` i `supportedLocales`** pochodzą z wygenerowanej klasy. Delegaty to twoje teksty plus `GlobalMaterialLocalizations.delegates` (teksty komponentów Material, Cupertino i podstawowych widgetów).
- **`locale`**: `null` znaczy „wybierz najlepiej pasujący do języków systemu”. `Locale('en')` wymusza angielski.
- **`debugShowCheckedModeBanner: false`** chowa czerwoną wstęgę „DEBUG” w rogu, żeby nie zasłaniała zrzutów ekranu.
- **Rozszerzenie `Tlumaczenia`** dodaje do `BuildContext` getter `l10n`. Zamiast `AppLocalizations.of(context).pierwszyEkranPowitanie` piszesz `context.l10n.pierwszyEkranPowitanie`. Rozszerzenia znasz z [tutorialu Darta](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/09-libraries/02-extensions.md).

Utwórz `lib/wspolne/aplikacja.dart`:

```dart
// plik: lib/wspolne/aplikacja.dart
import 'package:material_ui/material_ui.dart';

import '../l10n/app_localizations.dart';
import 'motyw.dart';

/// Język wymuszony przy uruchomieniu: --dart-define=JEZYK=en.
/// Pusty napis oznacza język systemu (albo przeglądarki).
const _jezyk = String.fromEnvironment('JEZYK');

/// Motyw wymuszony przy uruchomieniu: --dart-define=MOTYW=ciemny albo jasny.
const _motyw = String.fromEnvironment('MOTYW');

/// Wspólna rama wszystkich przykładów: motyw jasny i ciemny oraz języki.
class AplikacjaPrzykladu extends StatelessWidget {
  const AplikacjaPrzykladu({super.key, required this.ekran});

  /// Ekran, który pokazuje dany przykład.
  final Widget ekran;

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      onGenerateTitle: (context) => context.l10n.tytulAplikacji,
      theme: motyw(Brightness.light),
      darkTheme: motyw(Brightness.dark),
      themeMode: switch (_motyw) {
        'jasny' => ThemeMode.light,
        'ciemny' => ThemeMode.dark,
        _ => ThemeMode.system,
      },
      localizationsDelegates: AppLocalizations.localizationsDelegates,
      supportedLocales: AppLocalizations.supportedLocales,
      locale: _jezyk.isEmpty ? null : Locale(_jezyk),
      debugShowCheckedModeBanner: false,
      home: ekran,
    );
  }
}

/// Skrót: context.l10n zamiast AppLocalizations.of(context).
extension Tlumaczenia on BuildContext {
  AppLocalizations get l10n => AppLocalizations.of(this);
}
```

Gdy język systemu nie jest ani polskim, ani angielskim (np. niemiecki), Flutter wybiera pierwszy język z `supportedLocales`. `gen-l10n` układa tę listę alfabetycznie (`en`, `pl`), więc będzie to angielski. Jak to zmienić, pokazuje moduł 2.4.

> **Na desktopie:** `onGenerateTitle` ustawia tytuł karty w przeglądarce. Tytułu okna na macOS i Linuksie Flutter nie zmienia: pochodzi z projektu natywnego. Na macOS jest to nazwa produktu (`PRODUCT_NAME = podstawy` w `macos/Runner/Configs/AppInfo.xcconfig`, wstawiana do okna z `macos/Runner/Base.lproj/MainMenu.xib`), na Linuksie wywołanie `gtk_window_set_title(window, "podstawy");` w `linux/runner/my_application.cc`. Dlatego okno nazywa się „podstawy” niezależnie od języka.

## 7. Pierwszy ekran

Teraz możesz napisać pierwszy ekran zgodny z zasadami tutorialu. Wszystkie przykłady modułu 0.2 lądują w katalogu `lib/m0_2/`. Ekran składa się ze `Scaffold` (podstawowy układ strony Material: pasek u góry i treść), `AppBar` z tytułem i wyśrodkowanego tekstu. Oba teksty pochodzą z `context.l10n`, a styl tekstu z motywu (`textTheme.headlineMedium`). Nie ma tu ani jednego napisu ani koloru.

Plik zaczyna się od `main`, dzięki czemu można go uruchomić bezpośrednio przez `-t lib/m0_2/pierwszy_ekran.dart`. Każdy przykład w tutorialu ma tę samą budowę: `main` z `AplikacjaPrzykladu` i ekran pod spodem.

Utwórz `lib/m0_2/pierwszy_ekran.dart`:

```dart
// plik: lib/m0_2/pierwszy_ekran.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: PierwszyEkran()));

class PierwszyEkran extends StatelessWidget {
  const PierwszyEkran({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.tytulAplikacji)),
      body: Center(
        child: Text(
          context.l10n.pierwszyEkranPowitanie,
          style: Theme.of(context).textTheme.headlineMedium,
        ),
      ),
    );
  }
}
```

Na koniec zastąp wygenerowany `lib/main.dart`. To domyślny punkt wejścia (gdy uruchamiasz `flutter run` bez `-t`) i pokazuje pierwszy ekran:

```dart
// plik: lib/main.dart
import 'package:material_ui/material_ui.dart';

import 'm0_2/pierwszy_ekran.dart';
import 'wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: PierwszyEkran()));
```

> **Jak to działa.** `main.dart` importuje plik, który też ma funkcję `main`. To nie jest konflikt: deklaracja w bibliotece przesłania nazwy z importów, więc `main` w `main.dart` to ta zdefiniowana w nim samym. Z importu korzysta tylko klasa `PierwszyEkran`.

Projekt ma teraz taki układ (bez katalogów platform):

```
lib/
├── l10n/
│   ├── app_en.arb
│   ├── app_pl.arb
│   ├── app_localizations.dart       wygenerowany
│   ├── app_localizations_en.dart    wygenerowany
│   └── app_localizations_pl.dart    wygenerowany
├── m0_2/
│   └── pierwszy_ekran.dart
├── wspolne/
│   ├── aplikacja.dart
│   └── motyw.dart
└── main.dart
l10n.yaml
pubspec.yaml
```

## 8. Uruchamianie

Uruchom pierwszy ekran w Chrome:

```console
$ flutter run -d chrome -t lib/m0_2/pierwszy_ekran.dart
```

Opcja `-d` wybiera urządzenie z `flutter devices`, a `-t` (`--target`) plik z funkcją `main`. Bez `-t` Flutter uruchamia `lib/main.dart`. To samo na desktopie:

```console
$ flutter run -d macos -t lib/m0_2/pierwszy_ekran.dart
$ flutter run -d linux -t lib/m0_2/pierwszy_ekran.dart
```

Pierwsze uruchomienie na danej platformie trwa dłużej (Xcode, CMake albo kompilator webowy budują wszystko od zera). Kolejne są szybkie. Po starcie terminal pokazuje listę klawiszy:

```console
Flutter run key commands.
r Hot reload. 🔥🔥🔥
R Hot restart.
h List all available interactive commands.
d Detach (terminate "flutter run" but leave application running).
c Clear the screen
q Quit (terminate the application on the device).
```

Ekran w domyślnym języku (polski) i motywie jasnym:

![Pierwszy ekran po polsku w jasnym motywie](img/m0_2_pierwszy_ekran_pl_jasny.png)

Na górze jest tytuł „Podstawy Fluttera” w `AppBar`, a na środku powitanie w stylu nagłówka. Pasek nie odcina się od reszty, bo w Material 3 `AppBar` ma domyślnie kolor tła `colorScheme.surface`, ten sam co `Scaffold`. Tło ma lekki odcień koloru źródłowego, a nie czystą biel. To efekt palety wyliczonej przez `ColorScheme.fromSeed`.

> **Na desktopie:** tytuł w `AppBar` jest wyśrodkowany na macOS, a na Linuksie wyrównany do lewej. `AppBar` dobiera wyrównanie do platformy (`TargetPlatform.macOS` i `iOS` na środek, pozostałe do lewej). W Chrome decyduje system, na którym działa przeglądarka, dlatego na zrzucie z Chrome na Macu tytuł jest na środku.

Teraz to samo po angielsku w ciemnym motywie. Wystarczą dwie opcje `--dart-define`, a kod zostaje bez zmian:

```console
$ flutter run -d chrome -t lib/m0_2/pierwszy_ekran.dart --dart-define=JEZYK=en --dart-define=MOTYW=ciemny
```

![Pierwszy ekran po angielsku w ciemnym motywie](img/m0_2_pierwszy_ekran_en_ciemny.png)

Zmieniły się teksty (tytuł i powitanie z `app_en.arb`) i wszystkie kolory (tło, tekst, pasek z ciemnego wariantu palety). To jest zysk z dwóch zasad tutorialu: ekran nie zawiera ani jednego napisu ani koloru, więc język i motyw zmieniają się bez dotykania kodu ekranu.

Bez `--dart-define` aplikacja idzie za ustawieniami systemu: na macOS za językiem i trybem ciemnym z Ustawień systemowych, w Chrome za językiem i motywem przeglądarki.

> **Na webie:** `flutter run -d chrome` otwiera osobne okno Chrome z tymczasowym, pustym profilem (bez twoich rozszerzeń i zalogowanych kont). Każde uruchomienie zaczyna od czystego stanu: bez ciasteczek i bez zapisanych danych strony.

## 9. Hot reload i hot restart

Podczas `flutter run` nie musisz uruchamiać aplikacji od nowa po każdej zmianie. Zapisujesz plik i naciskasz w terminalu `r` (hot reload) albo `R` (hot restart). Różnica jest istotna, bo decyduje o tym, czy aplikacja zachowa swój stan.

Żeby ją zobaczyć, potrzebujesz przykładu ze stanem. Poniższy ekran liczy sekundy od uruchomienia (`StatefulWidget` z zegarem, szczegóły w [module 1.4](../01-widgety/04-stan-widgetu.md)), a każde wywołanie `build` wypisuje do terminala swoją „wersję”, liczbę sekund i licznik wszystkich budowań trzymany w zmiennej globalnej. Na ekranie widać tylko liczbę, więc nie potrzeba tłumaczeń.

```dart
// plik: lib/m0_2/przeladowanie.dart
import 'dart:async';

import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: Przeladowanie()));

/// Zmienna globalna: liczy wszystkie wywołania build() od startu programu.
var liczbaBudowan = 0;

class Przeladowanie extends StatefulWidget {
  const Przeladowanie({super.key});

  @override
  State<Przeladowanie> createState() => _PrzeladowanieState();
}

class _PrzeladowanieState extends State<Przeladowanie> {
  var _sekundy = 0;
  late final Timer _zegar;

  @override
  void initState() {
    super.initState();
    debugPrint('initState');
    _zegar = Timer.periodic(
      const Duration(seconds: 1),
      (_) => setState(() => _sekundy++),
    );
  }

  @override
  void dispose() {
    _zegar.cancel();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    liczbaBudowan++;
    debugPrint('wersja 1: sekundy=$_sekundy, budowania=$liczbaBudowan');
    return Scaffold(
      body: Center(
        child: Text(
          '$_sekundy',
          style: Theme.of(context).textTheme.displayLarge,
        ),
      ),
    );
  }
}
```

Uruchom go na macOS:

```console
$ flutter run -d macos -t lib/m0_2/przeladowanie.dart
```

Po starcie terminal pokazuje (pomijam linie o budowaniu i adresy DevTools):

```console
flutter: initState
flutter: wersja 1: sekundy=0, budowania=1
…
flutter: wersja 1: sekundy=11, budowania=12
```

Teraz, nie zamykając aplikacji, zmień w pliku trzy rzeczy: napis `wersja 1:` na `wersja 2:` w `build`, inicjalizator pola `var _sekundy = 0;` na `var _sekundy = 100;` i inicjalizator zmiennej globalnej `var liczbaBudowan = 0;` na `var liczbaBudowan = 500;`. Zapisz plik i naciśnij `r`:

```console
Performing hot reload...
flutter: wersja 2: sekundy=11, budowania=13
Reloaded 5 of 1056 libraries in 172ms (compile: 28 ms, reload: 42 ms, reassemble: 29 ms).
flutter: wersja 2: sekundy=12, budowania=14
flutter: wersja 2: sekundy=13, budowania=15
```

### Jak to działa: hot reload

Nowy kod `build` działa od razu (`wersja 2`), ale **stan został**: licznik sekund liczy dalej od 11, a licznik budowań od 12. Nowe inicjalizatory (`100`, `500`) nie zadziałały. Hot reload wstrzykuje do działającego programu nowe wersje bibliotek, a potem framework woła `reassemble` na całym drzewie elementów, co oznacza każdy element do przebudowy. Istniejące obiekty, w tym `State`, zostają, więc inicjalizatory ich pól nie są wykonywane ponownie. Zmienna globalna była już zainicjalizowana, więc też zachowuje wartość. Nie jest też wołane ponownie `initState` ani `main`.

Teraz naciśnij `R`:

```console
Performing hot restart...
Restarted application in 397ms.
flutter: initState
flutter: wersja 2: sekundy=100, budowania=501
flutter: wersja 2: sekundy=101, budowania=502
```

### Jak to działa: hot restart

Hot restart uruchamia kod Darta od nowa, od `main`: wszystkie obiekty i zmienne globalne powstają ponownie, więc działają nowe inicjalizatory (`100`, `500`), a `initState` wykonuje się jeszcze raz. Okno aplikacji nie jest jednak zamykane, a projekt natywny nie jest budowany od nowa, dlatego trwa to poniżej sekundy, a nie kilkadziesiąt sekund jak pierwsze `flutter run`.

Po eksperymencie przywróć w pliku pierwotne wartości (`wersja 1`, `0`, `0`).

> **Na webie:** w Flutterze 3.50 hot reload działa także w `flutter run -d chrome` i tak samo zachowuje stan. Na webie wyjście `debugPrint` nie ma przedrostka `flutter: `. Ten sam eksperyment w Chrome daje identyczny wynik: po `r` licznik liczy dalej z nowym tekstem, po `R` zaczyna od nowych wartości i ponownie wypisuje `initState`. Wyjątek: z opcją `--wasm` (kompilacja do WebAssembly) klawisz `r` wykonuje hot restart, co widać w kodzie `flutter_tools` (`reloadIsRestart` zwraca `true` dla `webUseWasm`).

Podsumowanie, co przeżywa który rodzaj przeładowania:

| | Hot reload (`r`) | Hot restart (`R`) | Ponowne `flutter run` |
|---|---|---|---|
| nowy kod metod, w tym `build` | tak | tak | tak |
| stan obiektów `State` | **zachowany** | utracony | utracony |
| `initState` | nie jest wołane ponownie | wołane | wołane |
| nowe inicjalizatory pól i zmiennych globalnych | nie działają na istniejące obiekty i zainicjalizowane zmienne | działają | działają |
| `main` | nie jest wołane | wołane | wołane |
| zmiana w pliku ARB | widoczna (tłumaczenia generują się na nowo) | widoczna | widoczna |
| zmiana `--dart-define` | — | — | potrzebne |

Praktyczna zasada: zmieniasz wygląd albo logikę w `build` → `r`. Zmieniasz to, co dzieje się „na starcie” (`initState`, inicjalizatory, `main`) albo widzisz dziwny stan → `R`. Zmieniasz opcje uruchomienia → `q` i nowe `flutter run`.

## 10. `flutter analyze`

Analizator sprawdza kod bez uruchamiania go: błędy typów, przestarzałe API i reguły z `flutter_lints` (dołączone w `analysis_options.yaml`). W tym tutorialu każdy przykład przechodzi go bez żadnej uwagi, także bez `info`:

```console
$ flutter analyze
Analyzing podstawy...
No issues found! (ran in 1.0s)
```

Uruchamiaj go po każdym przykładzie. Wychwyci m.in. stary import `flutter/material.dart` i brakujące `const`, które w edytorze łatwo przeoczyć. Formatowanie sprawdzasz jak w Darcie: `dart format lib`.

## Ćwiczenia

### Ćwiczenie 1: Angielski, ciemny, desktop (Zadanie)

Uruchom `lib/main.dart` na macOS (albo na Linuksie) po angielsku i w ciemnym motywie. Jakie polecenie wpiszesz i jaki tytuł będzie miało okno?

<details>
<summary>Odpowiedź</summary>

```console
$ flutter run -d macos --dart-define=JEZYK=en --dart-define=MOTYW=ciemny
```

Opcja `-t` nie jest potrzebna, bo domyślnym celem jest `lib/main.dart`, który pokazuje pierwszy ekran. W `AppBar` zobaczysz „Flutter basics”, ale okno nazywa się „podstawy”: tytuł okna desktopowego pochodzi z projektu natywnego, a nie z `onGenerateTitle`.

</details>

### Ćwiczenie 2: Zmiana tłumaczenia w trakcie działania (Przewidź wynik)

Aplikacja działa przez `flutter run -d macos -t lib/m0_2/pierwszy_ekran.dart`. W `lib/l10n/app_pl.arb` zmieniasz wartość `pierwszyEkranPowitanie`, zapisujesz plik i naciskasz `r`. Czy nowy tekst się pojawi? Czy trzeba uruchamiać `flutter gen-l10n`?

<details>
<summary>Odpowiedź</summary>

Pojawi się po samym `r`. Przy `generate: true` hot reload najpierw generuje na nowo klasy z `lib/l10n/`, a potem przeładowuje kod. Ręczne `flutter gen-l10n` nie jest potrzebne. Pamiętaj tylko, żeby nowy klucz dopisać do obu plików ARB.

</details>

### Ćwiczenie 3: Trzeci język (Przewidź wynik)

Dodajesz `lib/l10n/app_de.arb` z `"@@locale": "de"` i tylko kluczem `tytulAplikacji`. Zapominasz o `pierwszyEkranPowitanie`. Co zrobi `flutter gen-l10n`, jaki tekst powitania zobaczy użytkownik z niemieckim systemem i co zmieni się dla użytkownika z systemem po francusku?

<details>
<summary>Odpowiedź</summary>

`flutter gen-l10n` nie zgłosi błędu, tylko ostrzeżenie `"de": 1 untranslated message(s).`. W wygenerowanym `app_localizations_de.dart` brakujący klucz dostaje wartość z szablonu, więc niemiecki użytkownik zobaczy tytuł po niemiecku, a powitanie po polsku: `Cześć, Flutterze!`. Dlatego warto dodać do `l10n.yaml` opcję `untranslated-messages-file` i sprawdzać ten raport (moduł 2.4).

Dla francuskiego systemu zmieni się język zapasowy. `supportedLocales` jest układane alfabetycznie, więc lista to teraz `de`, `en`, `pl`, a Flutter przy braku dopasowania bierze pierwszy element. Francuz zobaczy aplikację po niemiecku zamiast po angielsku. Kolejność można ustalić opcją `preferred-supported-locales` w `l10n.yaml`.

</details>

### Ćwiczenie 4: Kod z forum (Zadanie)

Wklejasz do `lib/m0_2/` przykład z forum, który zaczyna się od `import 'package:flutter/material.dart';`. Aplikacja działa. Co pokaże `flutter analyze` i jak to naprawić jednym poleceniem?

<details>
<summary>Odpowiedź</summary>

`flutter analyze` zgłosi `info • 'package:flutter/material.dart' is deprecated and shouldn't be used. Use package:material_ui/material_ui.dart instead. …` (reguła `deprecated_member_use`). Naprawa:

```console
$ dart fix --apply --code=migrate_design_widgets
```

Zamienia import na `package:material_ui/material_ui.dart`. Potem sprawdź jeszcze, czy przykład nie ma tekstów i kolorów na sztywno. Kod z forów prawie zawsze ma.

</details>

## Ściągawka

| Zadanie | Polecenie / plik |
|---|---|
| instalacja (macOS) | `brew install --cask flutter`; aktualizacja `flutter upgrade` |
| sprawdzenie | `flutter --version`, `flutter doctor`, `flutter devices` |
| nowy projekt | `flutter create --empty --platforms macos,linux,web --org pl.tutorial podstawy` |
| Material | `import 'package:material_ui/material_ui.dart';` (nigdy `flutter/material.dart`) |
| migracja starego kodu | `dart fix --apply --code=migrate_design_widgets` |
| tłumaczenia | `flutter pub add intl:any`, `generate: true`, `l10n.yaml`, `lib/l10n/app_pl.arb` (wzorzec) i `app_en.arb` |
| generowanie tłumaczeń | samo przy `pub get` / `run` / hot reload; ręcznie `flutter gen-l10n` |
| tekst w widgecie | `context.l10n.klucz` |
| kolor i styl w widgecie | `Theme.of(context).colorScheme…`, `Theme.of(context).textTheme…` |
| przykład w tutorialu | `void main() => runApp(const AplikacjaPrzykladu(ekran: MojEkran()));` |
| uruchomienie | `flutter run -d chrome\|macos\|linux -t lib/mX_Y/plik.dart` |
| wymuszenie języka i motywu | `--dart-define=JEZYK=pl\|en --dart-define=MOTYW=jasny\|ciemny` |
| hot reload / restart | `r` (stan zostaje) / `R` (od `main`, stan znika) |
| analiza | `flutter analyze` → `No issues found!` |

## Podsumowanie

1. Na macOS Flutter pochodzi z caska Homebrew i aktualizuje się przez `flutter upgrade`. `flutter doctor` zgłasza problemy z Androidem i symulatorami iOS, które dla desktopu i webu nie mają znaczenia.
2. `flutter create --empty --platforms macos,linux,web --org …` tworzy projekt tylko dla potrzebnych platform. Katalogi `macos/`, `linux/` i `web/` to kod embeddera, a twój kod żyje w `lib/`.
3. Komponenty Material importujesz z `package:material_ui/material_ui.dart`. Stary import naprawia `dart fix --apply --code=migrate_design_widgets`.
4. Tłumaczenia to pliki ARB w `lib/l10n/` (polski jako wzorzec z opisami), `l10n.yaml` i `generate: true`. Wygenerowana klasa `AppLocalizations` daje getter dla każdego tekstu, a rozszerzenie `context.l10n` skraca dostęp. `flutter_localizations` nie jest potrzebny, bo dostarcza go `material_ui`.
5. `AplikacjaPrzykladu` z `lib/wspolne/` daje każdemu przykładowi motyw jasny i ciemny z jednego koloru źródłowego, tłumaczenia oraz wybór języka i motywu przez `--dart-define`.
6. Przykłady uruchamiasz przez `flutter run -d chrome|macos|linux -t lib/mX_Y/plik.dart`. Ten sam ekran działa po polsku i angielsku, jasno i ciemno, bez zmian w kodzie.
7. Hot reload (`r`) podmienia kod i zachowuje stan, także w Chrome. Hot restart (`R`) uruchamia Darta od `main` i stan znika. Zmiana `--dart-define` wymaga nowego `flutter run`.
8. `flutter analyze` ma kończyć się `No issues found!`. To pierwsza kontrola każdego przykładu.
