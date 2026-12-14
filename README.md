# Flutter od podstaw: desktop i web

Samouczek dla osób, które znają już Darta (np. z [samouczka języka Dart](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/README.md)) i chcą pisać we Flutterze aplikacje **desktopowe (macOS, Linux) i webowe**. Prowadzi od pierwszego widgetu przez układ, stan, motywy, języki, formularze, klawiaturę, nawigację z adresami URL i dane asynchroniczne po testy widgetów. Kończy się projektem: przeglądarką notatek Markdown działającą na desktopie i w przeglądarce.

**Urządzenia mobilne i Windows są świadomie pominięte.** Większość kodu działa także tam, ale przykłady, uwagi o platformach i zrzuty dotyczą tylko macOS, Linuksa i przeglądarki.

Dwie zasady obowiązują od pierwszego przykładu:

1. **Żadnych tekstów na sztywno.** Każdy napis widoczny dla użytkownika pochodzi z plików tłumaczeń (ARB), a każdy przykład działa po polsku i po angielsku.
2. **Żadnych kolorów ani stylów na sztywno.** Kolory i style tekstu pochodzą z motywu, więc każdy ekran wygląda poprawnie w trybie jasnym i ciemnym.

Dzięki temu aplikacja jest od początku gotowa na zmianę języka i ostylowania, a nie przerabiana pod nie po fakcie.

To pierwszy tutorial serii Flutter. Kolejne części rozwiną zarządzanie stanem ([Riverpod](https://github.com/kamil-krawczyk/flutter_riverpod_tutorial/blob/main/README.md)), języki i motywy zmieniane w trakcie działania, specyfikę desktopu i webu, zaawansowany interfejs oraz testy i wydajność.

## Środowisko

- Przykłady sprawdzono na macOS (Apple Silicon) z **Flutterem 3.50.2** (Dart 3.14.2) z Homebrew: jako aplikację macOS i w Chrome. Każdy przykład ma testy widgetów, a zrzuty ekranu pochodzą z prawdziwych buildów webowych.
- Material Design jest od Fluttera 3.47 osobnym pakietem **`material_ui`**. Tutorial używa `import 'package:material_ui/material_ui.dart';`. Starszy `package:flutter/material.dart`, który pokazuje wiele kursów w sieci, jest oznaczony jako przestarzały (moduł 0.2 wyjaśnia, jak przerobić stary kod).
- Projekty tworzymy od razu z platformami macOS, Linux i web, a kod przykładów nie korzysta z niczego, co zależy od systemu. Tam, gdzie zachowanie różni się między platformami (np. wyrównanie tytułu w `AppBar` czy domyślny rozmiar okna), moduły mówią o tym w ramkach „Na desktopie”. Wymagania narzędzi do budowania na Linuksie opisuje moduł 0.2. Build linuksowy (`flutter build linux`, x86_64) wybranych przykładów i projektu końcowego sprawdzono w kontenerze Debiana uruchomionym przez Podman. Aplikacje uruchomiono tam na wirtualnym ekranie (Xvfb): okno GTK ma 1280 × 720, tytuł w `AppBar` jest wyrównany do lewej, a język interfejsu pochodzi z systemu (`LANG`).
- Pomocnicze narzędzia (ImageMagick, curl) pobieramy przez `nix-shell -p …`.
- Urządzenia mobilne i Windows są poza zakresem tutorialu.

## Jak korzystać

1. Sprawdź instalację: `flutter --version` (wymagany Flutter 3.50 lub nowszy) i `flutter doctor`.
2. Przejdź moduł 0.2. Tworzysz w nim projekt `podstawy`, w którym rosną przykłady z kolejnych modułów: każdy moduł ma własny katalog `lib/mX_Y/`.
3. Każdy przykład to osobny punkt wejścia. Uruchamiasz go poleceniem z opcją `-t`:
   ```console
   $ flutter run -d chrome -t lib/m1_2/osie.dart
   $ flutter run -d macos -t lib/m1_2/osie.dart
   ```
   Język i motyw możesz wymusić: `--dart-define=JEZYK=en`, `--dart-define=MOTYW=ciemny`.
4. Bloki zaczynające się od `// plik: lib/...` zapisuj pod podaną ścieżką, a wpisy z bloków „Dopisz do `lib/l10n/app_pl.arb`” dopisuj do obu plików tłumaczeń.
5. Moduły czytaj po kolei. Projekt końcowy (7.1) jest osobnym projektem `notatnik` i korzysta ze wszystkiego, co było wcześniej.
6. Rób ćwiczenia, zanim zajrzysz do rozwiązań.

### Konwencje

| Oznaczenie | Znaczenie |
|------------|-----------|
| **Ściągawka** | Na końcu modułu, przed podsumowaniem: najważniejsze pojęcia, API i decyzje w jednej tabeli |
| **Pełny plik** | Długie pliki pokazujemy najpierw we fragmentach z objaśnieniem, a w całości w rozwijanym bloku pod nimi |
| **Pułapka** | Miejsce, w którym łatwo o błąd, często znalezione podczas pisania tego tutorialu |
| **Na desktopie** / **Na webie** | Różnice między platformami: mysz, klawiatura, okno, przeglądarka |
| `// plik: lib/...` | Pełny plik: zapisz go pod tą ścieżką |
| `// ❌ BŁĄD KOMPILACJI` | Kod celowo niepoprawny, z dosłownym komunikatem analizatora |
| `// Oczekiwane wyjście:` | Dokładnie to, co wypisze program |

## Spis treści

### 0. Start
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 0.1 | [Flutter w pigułce](00-start/01-flutter-w-pigulce.md) | beginner | Framework, silnik i embedder; trzy drzewa (widgetów, elementów, render); deklaratywne UI i przebieg klatki. |
| 0.2 | [Narzędzia i pierwszy projekt](00-start/02-narzedzia-i-projekt.md) | beginner | `flutter doctor`, projekt `podstawy`, `material_ui`, tłumaczenia i motyw od pierwszego ekranu, hot reload i hot restart. |

### 1. Widgety
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 1.1 | [Widgety bezstanowe](01-widgety/01-widgety-bezstanowe.md) | beginner | `StatelessWidget`, `build`, `BuildContext`, kompozycja, `const`, `Scaffold` i `AppBar`. |
| 1.2 | [Układ: Row, Column, Stack i ograniczenia](01-widgety/02-layout.md) | beginner | Zasada „ograniczenia w dół, rozmiary w górę”, `Expanded`, `Flexible`, `Stack`, błąd przepełnienia i jego naprawa. |
| 1.3 | [Listy i przewijanie](01-widgety/03-listy.md) | beginner | `ListView.builder`, `itemExtent`, `GridView`, pasek przewijania na desktopie, błąd nieograniczonej wysokości. |
| 1.4 | [Stan widgetu: StatefulWidget, setState i klucze](01-widgety/04-stan-widgetu.md) | beginner | `setState`, cykl życia `State`, sprzątanie w `dispose`, klucze przy zmianie kolejności. |
| 1.5 | [Interakcja: przyciski, gesty i mysz](01-widgety/05-interakcja.md) | beginner | Przyciski Material 3, `InkWell` i `GestureDetector`, hover, kursory, prawy przycisk, menu kontekstowe na webie. |

### 2. Wygląd
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 2.1 | [Motyw: kolory, style tekstu, jasny i ciemny](02-wyglad/01-motyw.md) | beginner | `ColorScheme.fromSeed`, role kolorów, `textTheme`, motywy komponentów, przełącznik jasny/ciemny. |
| 2.2 | [Zasoby: obrazy, fonty i ikony](02-wyglad/02-zasoby.md) | beginner | Assety i warianty rozdzielczości, własny font z licencją OFL, ikony i ich przycinanie, zasoby na webie. |
| 2.3 | [Responsywność: jeden kod na wąskie i szerokie okna](02-wyglad/03-responsywnosc.md) | intermediate | `LayoutBuilder` i `MediaQuery`, klasy szerokości okna, lista ze szczegółami obok, `NavigationRail` i `NavigationBar`. |
| 2.4 | [Języki od pierwszego dnia](02-wyglad/04-jezyki.md) | intermediate | `l10n.yaml`, ARB, parametry, polska liczba mnoga, `select`, daty, liczby i waluty z `intl`, wybór języka. |

### 3. Formularze i klawiatura
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 3.1 | [Formularze: pola, walidacja i kontrolki wyboru](03-formularze/01-formularze.md) | intermediate | `TextField` i kontrolery, `Form` z walidacją, tryby `AutovalidateMode`, `Checkbox`, `Switch`, `DropdownMenu`. |
| 3.2 | [Fokus i klawiatura](03-formularze/02-fokus-klawiatura.md) | intermediate | `FocusNode`, kolejność Tab, Enter wysyła formularz, skróty Cmd/Ctrl zależne od platformy, skróty a przeglądarka. |

### 4. Nawigacja
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 4.1 | [Navigator i dialogi](04-nawigacja/01-navigator-dialogi.md) | intermediate | Stos ekranów, przekazywanie wyniku, `showDialog`, arkusz dolny, `SnackBar`. |
| 4.2 | [Nawigacja z adresami: go_router](04-nawigacja/02-go-router.md) | intermediate | Trasy i parametry, `go` a `push`, stała nawigacja w `StatefulShellRoute`, strona 404, adresy URL i serwer. |

### 5. Dane asynchroniczne
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 5.1 | [Dane asynchroniczne: FutureBuilder i StreamBuilder](05-async/01-dane-asynchroniczne.md) | intermediate | Stany wczytywania, błąd i ponowienie, pułapka `Future` w `build`; dlaczego to się nie skaluje. |

### 6. Testy
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 6.1 | [Testy widgetów](06-testy/01-testy-widgetow.md) | intermediate | `testWidgets`, findery, symulowanie myszy i klawiatury, język, motyw i rozmiar okna w teście, testy w Chrome. |

### 7. Projekt
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 7.1 | [Projekt: przeglądarka notatek](07-projekt/01-przegladarka-notatek.md) | intermediate | Notatki Markdown na desktop i web: lista ze szczegółami, adresy URL, wyszukiwanie, dwa języki, tryb jasny i ciemny, skróty, testy. |
