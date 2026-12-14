---
id: "2.1"
title: "Motyw: kolory, style tekstu, jasny i ciemny"
difficulty: "beginner"
section: "02-wyglad"
prerequisites:
  - "Stan widgetu: StatefulWidget, setState i klucze"
  - "Interakcja: przyciski, gesty i mysz"
---

# 2.1 Motyw: kolory, style tekstu, jasny i ciemny

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Stan widgetu: StatefulWidget, setState i klucze](../01-widgety/04-stan-widgetu.md), [Interakcja: przyciski, gesty i mysz](../01-widgety/05-interakcja.md)
- **Cele nauki:**
  1. Rozumieć, dlaczego kolor wpisany w widget (`Colors.blue`) to błąd, i umieć to pokazać
  2. Wiedzieć, co dokładnie robi `lib/wspolne/motyw.dart`: `ThemeData`, `ColorScheme.fromSeed`, jasny i ciemny wariant
  3. Dobierać role kolorów (`primary`/`onPrimary`, `surface`/`onSurface`, `…Container`) i style tekstu z `textTheme`
  4. Rozumieć, jak działa `Theme.of(context)` i kiedy widget przebudowuje się po zmianie motywu
  5. Ustawiać wygląd komponentów w jednym miejscu: `filledButtonTheme`, `cardTheme`, `appBarTheme`
  6. Zbudować przełącznik jasny/ciemny/systemowy przez `setState` nad `MaterialApp`

---

Od modułu 0.2 każdy przykład bierze kolory z `Theme.of(context).colorScheme`, a style tekstu z `textTheme`. Zasada brzmiała: „żadnych kolorów na sztywno”. W tym module zobaczysz, co się dzieje, gdy ją złamiesz, i dowiesz się, skąd właściwie biorą się kolory, których używałeś.

Zbudujesz trzy ekrany: antyprzykład z kolorami wpisanymi w kod obok poprawnej wersji, „wzornik” ról kolorów i stylów tekstu oraz małą aplikację z własnym motywem komponentów i przełącznikiem jasny/ciemny.

## 1. Dlaczego `Colors.blue` w widgecie to błąd

Na pierwszy rzut oka kolor w widgecie nie szkodzi. Panel poniżej ma jasnoniebieskie tło, niebieską ikonę i czarny tekst. Rozmiary czcionek też są wpisane wprost. Przy pisaniu sprawdzasz go w jasnym motywie i wygląda dobrze.

```dart nocheck
/// ❌ Antyprzykład: kolory i rozmiary czcionek wpisane na sztywno.
class PanelNaSztywno extends StatelessWidget {
  const PanelNaSztywno({super.key});

  @override
  Widget build(BuildContext context) {
    final l10n = context.l10n;
    return Column(
      crossAxisAlignment: CrossAxisAlignment.start,
      spacing: 16,
      children: [
        Container(
          padding: const EdgeInsets.all(16),
          decoration: BoxDecoration(
            color: Colors.blue.shade50,
            borderRadius: BorderRadius.circular(12),
          ),
          child: Row(
            spacing: 12,
            children: [
              const Icon(Icons.check_circle, color: Colors.blue),
              Expanded(
                child: Text(
                  l10n.motywAntyKomunikat,
                  style: const TextStyle(color: Colors.black87, fontSize: 16),
                ),
              ),
            ],
          ),
        ),
        Text(
          l10n.motywAntyOpis,
          style: const TextStyle(color: Colors.black, fontSize: 14),
        ),
      ],
    );
  }
}
```

Poprawna wersja ma identyczną strukturę. Różnią się tylko źródła kolorów i stylów: tło ramki to rola `primaryContainer`, ikona i tekst w ramce to `onPrimaryContainer` („kolor treści na `primaryContainer`”), styl tekstu to `bodyLarge` z motywu. Akapit pod ramką nie ma koloru wcale: dostaje domyślny kolor tekstu z motywu.

```dart nocheck
    final schemat = Theme.of(context).colorScheme;
    final style = Theme.of(context).textTheme;
    return Column(
      crossAxisAlignment: CrossAxisAlignment.start,
      spacing: 16,
      children: [
        Container(
          padding: const EdgeInsets.all(16),
          decoration: BoxDecoration(
            color: schemat.primaryContainer,
            borderRadius: BorderRadius.circular(12),
          ),
          child: Row(
            spacing: 12,
            children: [
              Icon(Icons.check_circle, color: schemat.onPrimaryContainer),
              Expanded(
                child: Text(
                  l10n.motywAntyKomunikat,
                  style: style.bodyLarge?.copyWith(
                    color: schemat.onPrimaryContainer,
                  ),
                ),
              ),
            ],
          ),
        ),
        Text(l10n.motywAntyOpis, style: style.bodyMedium),
      ],
    );
```

<details><summary>Pełny plik: <code>lib/m2_1/antyprzyklad.dart</code> (127 linii)</summary>

```dart
// plik: lib/m2_1/antyprzyklad.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranAntyprzykladu()));

class EkranAntyprzykladu extends StatelessWidget {
  const EkranAntyprzykladu({super.key});

  @override
  Widget build(BuildContext context) {
    final l10n = context.l10n;
    final naglowek = Theme.of(context).textTheme.titleMedium;
    return Scaffold(
      appBar: AppBar(title: Text(l10n.motywAntyTytul)),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Row(
          crossAxisAlignment: CrossAxisAlignment.start,
          spacing: 24,
          children: [
            Expanded(
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                spacing: 12,
                children: [
                  Text(l10n.motywAntyNaSztywno, style: naglowek),
                  const PanelNaSztywno(),
                ],
              ),
            ),
            Expanded(
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                spacing: 12,
                children: [
                  Text(l10n.motywAntyZMotywu, style: naglowek),
                  const PanelZMotywu(),
                ],
              ),
            ),
          ],
        ),
      ),
    );
  }
}

/// ❌ Antyprzykład: kolory i rozmiary czcionek wpisane na sztywno.
class PanelNaSztywno extends StatelessWidget {
  const PanelNaSztywno({super.key});

  @override
  Widget build(BuildContext context) {
    final l10n = context.l10n;
    return Column(
      crossAxisAlignment: CrossAxisAlignment.start,
      spacing: 16,
      children: [
        Container(
          padding: const EdgeInsets.all(16),
          decoration: BoxDecoration(
            color: Colors.blue.shade50,
            borderRadius: BorderRadius.circular(12),
          ),
          child: Row(
            spacing: 12,
            children: [
              const Icon(Icons.check_circle, color: Colors.blue),
              Expanded(
                child: Text(
                  l10n.motywAntyKomunikat,
                  style: const TextStyle(color: Colors.black87, fontSize: 16),
                ),
              ),
            ],
          ),
        ),
        Text(
          l10n.motywAntyOpis,
          style: const TextStyle(color: Colors.black, fontSize: 14),
        ),
      ],
    );
  }
}

/// ✅ Ten sam panel: kolory z colorScheme, style z textTheme.
class PanelZMotywu extends StatelessWidget {
  const PanelZMotywu({super.key});

  @override
  Widget build(BuildContext context) {
    final l10n = context.l10n;
    final schemat = Theme.of(context).colorScheme;
    final style = Theme.of(context).textTheme;
    return Column(
      crossAxisAlignment: CrossAxisAlignment.start,
      spacing: 16,
      children: [
        Container(
          padding: const EdgeInsets.all(16),
          decoration: BoxDecoration(
            color: schemat.primaryContainer,
            borderRadius: BorderRadius.circular(12),
          ),
          child: Row(
            spacing: 12,
            children: [
              Icon(Icons.check_circle, color: schemat.onPrimaryContainer),
              Expanded(
                child: Text(
                  l10n.motywAntyKomunikat,
                  style: style.bodyLarge?.copyWith(
                    color: schemat.onPrimaryContainer,
                  ),
                ),
              ),
            ],
          ),
        ),
        Text(l10n.motywAntyOpis, style: style.bodyMedium),
      ],
    );
  }
}
```

</details>

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "motywAntyTytul": "Kolory na sztywno i z motywu",
  "@motywAntyTytul": {"description": "Tytuł ekranu z antyprzykładem kolorów (moduł 2.1)"},
  "motywAntyNaSztywno": "Na sztywno (błąd)",
  "@motywAntyNaSztywno": {"description": "Nagłówek panelu z kolorami wpisanymi w kod (moduł 2.1)"},
  "motywAntyZMotywu": "Z motywu",
  "@motywAntyZMotywu": {"description": "Nagłówek panelu z kolorami z motywu (moduł 2.1)"},
  "motywAntyKomunikat": "Zmiany w projekcie zostały zapisane.",
  "@motywAntyKomunikat": {"description": "Przykładowy komunikat w kolorowej ramce (moduł 2.1)"},
  "motywAntyOpis": "Ten akapit stoi bezpośrednio na tle ekranu.",
  "@motywAntyOpis": {"description": "Przykładowy akapit na tle ekranu (moduł 2.1)"},
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "motywAntyTytul": "Hard-coded and themed colors",
  "motywAntyNaSztywno": "Hard-coded (wrong)",
  "motywAntyZMotywu": "From the theme",
  "motywAntyKomunikat": "Your project changes have been saved.",
  "motywAntyOpis": "This paragraph sits directly on the screen background.",
```

Uruchom przykład najpierw w jasnym motywie:

```console
$ flutter run -d chrome -t lib/m2_1/antyprzyklad.dart --dart-define=MOTYW=jasny
```

![Oba panele w jasnym motywie wyglądają poprawnie](img/m2_1_antyprzyklad_jasny.png)

Oba panele są czytelne. Lewy ma po prostu inny odcień niebieskiego niż reszta aplikacji: `Colors.blue` to niebieski z palety Material 2, który nie ma nic wspólnego z kolorem źródłowym projektu. Teraz ciemny motyw:

```console
$ flutter run -d chrome -t lib/m2_1/antyprzyklad.dart --dart-define=MOTYW=ciemny
```

![W ciemnym motywie lewy panel świeci jasną plamą, a akapit pod nim prawie znika](img/m2_1_antyprzyklad_ciemny.png)

Prawy panel przeszedł na ciemny wariant palety: ramka jest ciemnoniebieska, tekst jasny. Lewy nie zmienił się wcale, bo nikt mu nie powiedział, że motyw jest ciemny. Jasna ramka świeci na ciemnym tle, a czarny akapit na tle ekranu jest prawie niewidoczny. Policzony według WCAG kontrast tego akapitu z tłem wynosi 1,13:1 (czyli prawie zero), a wersji z motywu 14,41:1. Minimum dla zwykłego tekstu to 4,5:1.

To samo stałoby się przy zmianie koloru źródłowego marki (lewy panel zostałby niebieski), przy trybie wysokiego kontrastu i przy każdej przyszłej zmianie wyglądu. Kolor w widgecie to decyzja, której nie da się już zmienić z jednego miejsca. Dlatego w tym tutorialu `Colors.…` i `TextStyle(fontSize: …)` w widgetach traktujemy jako błąd.

## 2. Co robi `lib/wspolne/motyw.dart`

Cały wygląd przykładów pochodzi z pliku, który utworzyłeś w [module 0.2](../00-start/02-narzedzia-i-projekt.md). Ma kilkanaście linii, ale każda coś znaczy:

```dart nocheck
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

### `const kolorZrodlowy = Color(0xFF3F6FB5)`

Kolor zapisany jako liczba szesnastkowa `0xAARRGGBB`: pierwsze dwie cyfry to krycie (`FF` = nieprzezroczysty), dalej czerwony, zielony i niebieski. To **jedyny** konkretny kolor w całym projekcie. Jest `const`, bo jest znany w czasie kompilacji i nigdy się nie zmienia.

### `ColorScheme.fromSeed(seedColor: …, brightness: …)`

`ColorScheme` to zestaw kilkudziesięciu nazwanych kolorów (ról): `primary`, `onPrimary`, `surface`, `outline` i tak dalej. Można go wypełnić ręcznie, ale Material 3 ma lepszy sposób: z jednego koloru źródłowego algorytm wylicza palety tonalne (ten sam odcień w wielu jasnościach) i z nich dobiera wszystkie role tak, żeby pary „tło + treść” miały wystarczający kontrast. Domyślny wariant algorytmu to `DynamicSchemeVariant.tonalSpot`.

Najważniejsza konsekwencja: **`primary` to nie jest twój kolor źródłowy**. Dla `0xFF3F6FB5` algorytm daje:

| Rola | Jasny | Ciemny |
|---|---|---|
| `primary` | `0xFF3F5F90` | `0xFFA9C7FF` |
| `surface` | `0xFFF9F9FF` | `0xFF111318` |

W jasnym motywie `primary` jest ciemniejszy od koloru źródłowego (żeby biały tekst na nim był czytelny), w ciemnym znacznie jaśniejszy (żeby odcinał się od ciemnego tła). Tło `surface` nie jest czystą bielą ani czernią, tylko ma lekki odcień koloru źródłowego.

> **Pułapka:** grafik daje ci kolor marki i oczekuje go „dokładnie” na przyciskach. `fromSeed` go przesunie. Jeśli to naprawdę konieczne, nadpisz konkretną rolę: `ColorScheme.fromSeed(seedColor: marka, primary: marka)` daje `primary` równe kolorowi marki, a resztę palety nadal wylicza. Wtedy sam odpowiadasz za kontrast `onPrimary` i za wariant ciemny.

Parametr `brightness` wybiera wariant: `Brightness.light` albo `Brightness.dark`. Oba powstają z tego samego koloru źródłowego, więc aplikacja w obu motywach wygląda jak ta sama aplikacja.

### `ThemeData(colorScheme: …)`

`ThemeData` to cały motyw: paleta, style tekstu, gęstość, kształty i domyślny wygląd każdego komponentu Material. Podajesz tylko paletę, a resztę `ThemeData` wylicza z niej:

- `useMaterial3` jest domyślnie `true`,
- `brightness` motywu jest brana z palety,
- `textTheme` to zestaw stylów Material 3 z kolorem `onSurface` (w ciemnym motywie styl `bodyMedium` ma kolor `colorScheme.onSurface`, czyli jasny),
- komponenty (przyciski, karty, paski, pola tekstowe) mają domyślne kolory z ról palety: `FilledButton` to `primary`/`onPrimary`, `AppBar` to `surface`/`onSurface` i tak dalej.

### Dlaczego funkcja, a nie dwie stałe

`motyw(Brightness)` to funkcja, bo `AplikacjaPrzykladu` potrzebuje dwóch motywów zbudowanych **tak samo**, różniących się tylko jasnością. Każda zmiana (nowy kolor źródłowy, motyw komponentu) w jednym miejscu trafia od razu do obu wariantów. Nie da się zapomnieć o ciemnym motywie. `ThemeData` nie ma konstruktora `const`, więc stała i tak nie wchodzi w grę.

## 3. Role kolorów i style tekstu

Zamiast myśleć „ten tekst ma być ciemnoniebieski”, myślisz „to jest tło kontenera z wyróżnieniem, a to treść na nim”. Zasada jest prosta: **każda rola tła ma swoją parę „on…”** na treść, która na nim stoi.

| Tło | Treść na nim | Do czego |
|---|---|---|
| `primary` | `onPrimary` | najważniejsze elementy: główny przycisk, aktywny przełącznik |
| `primaryContainer` | `onPrimaryContainer` | wyróżnione kontenery: komunikat, zaznaczona karta |
| `secondary`, `secondaryContainer` | `onSecondary`, `onSecondaryContainer` | mniej ważne wyróżnienia: przycisk tonalny, filtry |
| `tertiary`, `tertiaryContainer` | `onTertiary`, `onTertiaryContainer` | akcenty kontrastujące z `primary` |
| `error`, `errorContainer` | `onError`, `onErrorContainer` | błędy i akcje niszczące |
| `surface` | `onSurface`, `onSurfaceVariant` | tło ekranu i zwykły tekst; `onSurfaceVariant` dla tekstu drugorzędnego |
| `surfaceContainerLowest` … `surfaceContainerHighest` | `onSurface`, `onSurfaceVariant` | tła kart, pasków i paneli o różnym „wzniesieniu” |
| `outline`, `outlineVariant` | — | ramki i linie podziału |

Jeśli postawisz tekst `onPrimary` na tle `surface`, możesz dostać biały tekst na białym tle. Pary istnieją po to, żeby kontrast był zagwarantowany w obu motywach.

Style tekstu działają podobnie: nie podajesz rozmiaru, tylko **rolę** tekstu. `TextTheme` ma pięć grup (`display`, `headline`, `title`, `body`, `label`) po trzy rozmiary (`Large`, `Medium`, `Small`). `body` to zwykły tekst, `title` to tytuły sekcji i kart, `label` to napisy na przyciskach i drobne etykiety, `headline` i `display` to duże nagłówki. Gdy potrzebujesz zmienić tylko kolor albo grubość, robisz `copyWith` na stylu z motywu, tak jak w poprawnym panelu z sekcji 1.

Wzornik poniżej pokazuje najważniejsze role i style. Lista ról to lista rekordów: nazwa, kolor tła, kolor treści. Nazwy ról i stylów są tu nazwami z API, więc zostają w kodzie jak nazwy własne.

```dart nocheck
    // Pary „tło + kolor treści na nim”. Nazwy ról to nazwy z API.
    final role = [
      ('primary', schemat.primary, schemat.onPrimary),
```

Każdy kafelek rysuje tło w kolorze roli i nazwę w kolorze pary „on…”. Destrukturyzacja rekordu w pętli `for` to składnia Darta znana z [tutorialu o rekordach i wzorcach](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/07-records-patterns/01-records-patterns.md).

```dart nocheck
              for (final (nazwa, tlo, tresc) in role)
                Container(
                  width: 200,
                  height: 56,
                  alignment: Alignment.center,
                  decoration: BoxDecoration(
                    color: tlo,
                    border: Border.all(color: schemat.outlineVariant),
                    borderRadius: BorderRadius.circular(8),
                  ),
                  child: Text(
                    nazwa,
                    style: style.labelLarge?.copyWith(color: tresc),
                  ),
                ),
```

<details><summary>Pełny plik: <code>lib/m2_1/role_kolorow.dart</code> (83 linie)</summary>

```dart
// plik: lib/m2_1/role_kolorow.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranRolKolorow()));

class EkranRolKolorow extends StatelessWidget {
  const EkranRolKolorow({super.key});

  @override
  Widget build(BuildContext context) {
    final l10n = context.l10n;
    final schemat = Theme.of(context).colorScheme;
    final style = Theme.of(context).textTheme;
    // Pary „tło + kolor treści na nim”. Nazwy ról to nazwy z API.
    final role = [
      ('primary', schemat.primary, schemat.onPrimary),
      (
        'primaryContainer',
        schemat.primaryContainer,
        schemat.onPrimaryContainer,
      ),
      ('secondary', schemat.secondary, schemat.onSecondary),
      (
        'secondaryContainer',
        schemat.secondaryContainer,
        schemat.onSecondaryContainer,
      ),
      ('tertiary', schemat.tertiary, schemat.onTertiary),
      ('error', schemat.error, schemat.onError),
      ('surface', schemat.surface, schemat.onSurface),
      (
        'surfaceContainerHighest',
        schemat.surfaceContainerHighest,
        schemat.onSurfaceVariant,
      ),
    ];
    final przykladyStylow = [
      ('headlineSmall', style.headlineSmall),
      ('titleLarge', style.titleLarge),
      ('titleMedium', style.titleMedium),
      ('bodyLarge', style.bodyLarge),
      ('bodyMedium', style.bodyMedium),
      ('labelSmall', style.labelSmall),
    ];
    return Scaffold(
      appBar: AppBar(title: Text(l10n.motywRoleTytul)),
      body: ListView(
        padding: const EdgeInsets.all(16),
        children: [
          Text(l10n.motywRoleKolory, style: style.titleMedium),
          const SizedBox(height: 8),
          Wrap(
            spacing: 8,
            runSpacing: 8,
            children: [
              for (final (nazwa, tlo, tresc) in role)
                Container(
                  width: 200,
                  height: 56,
                  alignment: Alignment.center,
                  decoration: BoxDecoration(
                    color: tlo,
                    border: Border.all(color: schemat.outlineVariant),
                    borderRadius: BorderRadius.circular(8),
                  ),
                  child: Text(
                    nazwa,
                    style: style.labelLarge?.copyWith(color: tresc),
                  ),
                ),
            ],
          ),
          const SizedBox(height: 16),
          Text(l10n.motywRoleStyle, style: style.titleMedium),
          const SizedBox(height: 8),
          for (final (nazwa, styl) in przykladyStylow) Text(nazwa, style: styl),
        ],
      ),
    );
  }
}
```

</details>

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "motywRoleTytul": "Role kolorów i style tekstu",
  "@motywRoleTytul": {"description": "Tytuł ekranu z paletą motywu (moduł 2.1)"},
  "motywRoleKolory": "Role kolorów",
  "@motywRoleKolory": {"description": "Nagłówek sekcji z rolami kolorów (moduł 2.1)"},
  "motywRoleStyle": "Style tekstu",
  "@motywRoleStyle": {"description": "Nagłówek sekcji ze stylami tekstu (moduł 2.1)"},
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "motywRoleTytul": "Color roles and text styles",
  "motywRoleKolory": "Color roles",
  "motywRoleStyle": "Text styles",
```

```console
$ flutter run -d chrome -t lib/m2_1/role_kolorow.dart --dart-define=MOTYW=jasny
```

![Wzornik ról kolorów i stylów tekstu w jasnym motywie](img/m2_1_role_jasny.png)

Te same widgety z `--dart-define=MOTYW=ciemny`:

![Ten sam wzornik w ciemnym motywie](img/m2_1_role_ciemny.png)

Porównaj oba zrzuty. W jasnym `primary` jest ciemny z jasnym tekstem, w ciemnym odwrotnie. `primaryContainer` zamienił się z jasnoniebieskiego na ciemnoniebieski. `surface` przeszedł z prawie białego na prawie czarny. Style tekstu mają te same rozmiary, a zmienił się tylko ich kolor. Kod ekranu jest w obu przypadkach ten sam, a każdy napis pozostał czytelny.

## 4. Jak działa `Theme.of(context)`

`MaterialApp` wstawia do drzewa widget `Theme` z aktualnym `ThemeData`. `Theme.of(context)` idzie od twojego widgetu w górę drzewa i zwraca dane najbliższego `Theme`. Robi to przez mechanizm **InheritedWidget**: oprócz zwrócenia danych rejestruje twój widget jako zależny od motywu.

Ta rejestracja to powód, dla którego przełączanie motywu „po prostu działa”. Gdy `MaterialApp` dostaje nowy motyw, każdy widget, który w `build` wywołał `Theme.of(context)`, jest przebudowywany. W stanowym widgecie wywoła się przy tym `didChangeDependencies` (widziałeś to w [module 1.4](../01-widgety/04-stan-widgetu.md), gdy stoper reagował na zmianę jasności systemu).

Dwie praktyczne zasady:

1. Odczytuj motyw w `build`, nie zapisuj go w polu `State` w `initState`. Zapisany motyw nie zaktualizuje się po przełączeniu.
2. Gdy fragment ekranu ma mieć inny motyw (np. ciemny panel w jasnej aplikacji), owiń go w `Theme(data: …, child: …)`. `Theme.of` pod nim zwróci nowe dane, a reszta aplikacji zostanie bez zmian.

## 5. Motywy komponentów

Paleta i style tekstu to nie wszystko. Często chcesz, żeby **każdy** `FilledButton` w aplikacji miał większe wypełnienie, a **każda** karta ramkę zamiast cienia. Wpisywanie tego w każdym miejscu użycia to ten sam błąd co `Colors.blue`, tylko w innej skali. `ThemeData` ma do tego motywy komponentów: `filledButtonTheme`, `outlinedButtonTheme`, `cardTheme`, `appBarTheme`, `inputDecorationTheme` i kilkadziesiąt innych.

Szkieletu nie zmieniamy, więc przykład ma własny plik motywu. Zaczyna od `motyw(jasnosc)` (paleta i style bez zmian) i przez `copyWith` dodaje trzy motywy komponentów. Zwróć uwagę, że nawet tu kolory pochodzą z ról palety, a styl tekstu przycisku z `textTheme`. Liczby to odstępy i zaokrąglenia, czyli dokładnie te decyzje, które mają mieszkać w motywie, a nie w ekranach.

```dart
// plik: lib/m2_1/motyw_aplikacji.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/motyw.dart';

/// Motyw przykładu 2.1: wspólna baza z motyw.dart plus motywy komponentów.
ThemeData motywAplikacji(Brightness jasnosc) {
  final baza = motyw(jasnosc);
  final schemat = baza.colorScheme;
  return baza.copyWith(
    appBarTheme: AppBarTheme(
      backgroundColor: schemat.primaryContainer,
      foregroundColor: schemat.onPrimaryContainer,
    ),
    filledButtonTheme: FilledButtonThemeData(
      style: FilledButton.styleFrom(
        padding: const EdgeInsets.symmetric(horizontal: 32, vertical: 20),
        shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(8)),
        textStyle: baza.textTheme.titleMedium,
      ),
    ),
    cardTheme: CardThemeData(
      elevation: 0,
      color: schemat.surfaceContainerLow,
      shape: RoundedRectangleBorder(
        side: BorderSide(color: schemat.outlineVariant),
        borderRadius: BorderRadius.circular(16),
      ),
    ),
  );
}
```

- **`appBarTheme`**: pasek dostaje tło `primaryContainer` zamiast domyślnego `surface`, więc odcina się od treści.
- **`filledButtonTheme`**: `FilledButton.styleFrom` tworzy `ButtonStyle` z większym wypełnieniem, mniejszym zaokrągleniem i stylem tekstu `titleMedium`. Kolory zostają domyślne (`primary`/`onPrimary`).
- **`cardTheme`**: karty bez cienia, z ramką `outlineVariant` i tłem `surfaceContainerLow`.

Kolejność pierwszeństwa jest zawsze taka sama: parametr podany w konkretnym widgecie (np. `style:` przycisku) wygrywa z motywem komponentu, a motyw komponentu z wartościami domyślnymi wyliczonymi z palety.

## 6. Przełącznik jasny i ciemny

`AplikacjaPrzykladu` wybiera motyw przez `--dart-define=MOTYW`, czyli przy uruchomieniu. W prawdziwej aplikacji użytkownik chce przełączać motyw w trakcie działania. To jest **stan**, a stan, jak wiesz z modułu 1.4, mieszka w `State` i zmienia się przez `setState`. Pytanie tylko: w którym `State`?

Motyw jest parametrem `MaterialApp` (`themeMode`). Żeby zmiana stanu dała nowy `MaterialApp`, stan musi żyć **nad nim**: w widgecie, którego `build` zwraca `MaterialApp`. Dlatego ten przykład nie używa `AplikacjaPrzykladu`. Jest bezstanowa i bierze `themeMode` ze stałej kompilacji, a my potrzebujemy korzenia ze stanem. Budujemy więc własny `MaterialApp` z tymi samymi delegatami lokalizacji, listą języków i obsługą `--dart-define=JEZYK` co w szkielecie, ale z motywem z `motyw_aplikacji.dart` i z `themeMode` ze stanu.

Korzeń trzyma tylko `ThemeMode` i metodę, która go zmienia:

```dart nocheck
class _AplikacjaZPrzelacznikiemState extends State<AplikacjaZPrzelacznikiem> {
  ThemeMode _tryb = ThemeMode.system;

  void _ustawTryb(ThemeMode tryb) => setState(() => _tryb = tryb);
```

W `build` przekazuje oba motywy i aktualny tryb. `ThemeMode.system` oznacza „jak w systemie albo przeglądarce”, `light` i `dark` wymuszają wariant. Ekran dostaje tryb i funkcję do jego zmiany jako zwykłe parametry:

```dart nocheck
      theme: motywAplikacji(Brightness.light),
      darkTheme: motywAplikacji(Brightness.dark),
      themeMode: _tryb,
```

```dart nocheck
      home: EkranMotywu(tryb: _tryb, naZmiane: _ustawTryb),
```

Sam ekran jest bezstanowy. `SegmentedButton<ThemeMode>` pokazuje trzy opcje; `selected` to zbiór (ten przycisk umie też wybór wielokrotny), więc przekazujemy `{tryb}`, a z wyniku bierzemy `wybor.single`:

```dart nocheck
                selected: {tryb},
                onSelectionChanged: (wybor) => naZmiane(wybor.single),
```

<details><summary>Pełny plik: <code>lib/m2_1/przelacznik.dart</code> (107 linii)</summary>

```dart
// plik: lib/m2_1/przelacznik.dart
import 'package:material_ui/material_ui.dart';

import '../l10n/app_localizations.dart';
import '../wspolne/aplikacja.dart';
import 'motyw_aplikacji.dart';

/// Jak w AplikacjaPrzykladu: --dart-define=JEZYK=en wymusza język.
const _jezyk = String.fromEnvironment('JEZYK');

void main() => runApp(const AplikacjaZPrzelacznikiem());

/// Korzeń aplikacji: tu żyje stan „który motyw”, nad MaterialApp.
class AplikacjaZPrzelacznikiem extends StatefulWidget {
  const AplikacjaZPrzelacznikiem({super.key});

  @override
  State<AplikacjaZPrzelacznikiem> createState() =>
      _AplikacjaZPrzelacznikiemState();
}

class _AplikacjaZPrzelacznikiemState extends State<AplikacjaZPrzelacznikiem> {
  ThemeMode _tryb = ThemeMode.system;

  void _ustawTryb(ThemeMode tryb) => setState(() => _tryb = tryb);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      onGenerateTitle: (context) => context.l10n.tytulAplikacji,
      theme: motywAplikacji(Brightness.light),
      darkTheme: motywAplikacji(Brightness.dark),
      themeMode: _tryb,
      localizationsDelegates: AppLocalizations.localizationsDelegates,
      supportedLocales: AppLocalizations.supportedLocales,
      locale: _jezyk.isEmpty ? null : Locale(_jezyk),
      debugShowCheckedModeBanner: false,
      home: EkranMotywu(tryb: _tryb, naZmiane: _ustawTryb),
    );
  }
}

/// Ekran nie trzyma stanu: dostaje tryb i funkcję do jego zmiany.
class EkranMotywu extends StatelessWidget {
  const EkranMotywu({super.key, required this.tryb, required this.naZmiane});

  final ThemeMode tryb;
  final ValueChanged<ThemeMode> naZmiane;

  @override
  Widget build(BuildContext context) {
    final l10n = context.l10n;
    final style = Theme.of(context).textTheme;
    return Scaffold(
      appBar: AppBar(title: Text(l10n.motywPrzelacznikTytul)),
      body: Center(
        child: ConstrainedBox(
          constraints: const BoxConstraints(maxWidth: 480),
          child: Column(
            mainAxisSize: MainAxisSize.min,
            spacing: 24,
            children: [
              SegmentedButton<ThemeMode>(
                segments: [
                  ButtonSegment(
                    value: ThemeMode.system,
                    icon: const Icon(Icons.brightness_auto),
                    label: Text(l10n.motywTrybSystem),
                  ),
                  ButtonSegment(
                    value: ThemeMode.light,
                    icon: const Icon(Icons.light_mode),
                    label: Text(l10n.motywTrybJasny),
                  ),
                  ButtonSegment(
                    value: ThemeMode.dark,
                    icon: const Icon(Icons.dark_mode),
                    label: Text(l10n.motywTrybCiemny),
                  ),
                ],
                selected: {tryb},
                onSelectionChanged: (wybor) => naZmiane(wybor.single),
              ),
              Card(
                child: Padding(
                  padding: const EdgeInsets.all(16),
                  child: Column(
                    crossAxisAlignment: CrossAxisAlignment.start,
                    spacing: 8,
                    children: [
                      Text(l10n.motywKartaTytul, style: style.titleLarge),
                      Text(l10n.motywKartaOpis, style: style.bodyMedium),
                    ],
                  ),
                ),
              ),
              FilledButton(
                onPressed: () {},
                child: Text(l10n.motywPrzyciskZapisz),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

</details>

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "motywPrzelacznikTytul": "Motyw aplikacji",
  "@motywPrzelacznikTytul": {"description": "Tytuł ekranu z przełącznikiem motywu (moduł 2.1)"},
  "motywTrybSystem": "Systemowy",
  "@motywTrybSystem": {"description": "Motyw zgodny z ustawieniem systemu (moduł 2.1)"},
  "motywTrybJasny": "Jasny",
  "@motywTrybJasny": {"description": "Motyw jasny (moduł 2.1)"},
  "motywTrybCiemny": "Ciemny",
  "@motywTrybCiemny": {"description": "Motyw ciemny (moduł 2.1)"},
  "motywKartaTytul": "Karta z motywu",
  "@motywKartaTytul": {"description": "Tytuł przykładowej karty (moduł 2.1)"},
  "motywKartaOpis": "Ramka, zaokrąglenie i brak cienia pochodzą z cardTheme, a nie z kodu tego ekranu.",
  "@motywKartaOpis": {"description": "Opis przykładowej karty (moduł 2.1)"},
  "motywPrzyciskZapisz": "Zapisz",
  "@motywPrzyciskZapisz": {"description": "Przykładowy przycisk ostylowany motywem (moduł 2.1)"},
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "motywPrzelacznikTytul": "App theme",
  "motywTrybSystem": "System",
  "motywTrybJasny": "Light",
  "motywTrybCiemny": "Dark",
  "motywKartaTytul": "Themed card",
  "motywKartaOpis": "The border, the rounded corners and the missing shadow come from cardTheme, not from this screen's code.",
  "motywPrzyciskZapisz": "Save",
```

Uruchom i kliknij „Jasny”, a potem „Ciemny”:

```console
$ flutter run -d chrome -t lib/m2_1/przelacznik.dart
```

![Przełącznik w trybie jasnym: pasek w kolorze primaryContainer, karta z ramką](img/m2_1_przelacznik_jasny.png)

![Po kliknięciu „Ciemny” cała aplikacja przechodzi na ciemny wariant](img/m2_1_przelacznik_ciemny.png)

Widać tu działanie motywów komponentów: pasek ma tło `primaryContainer`, karta ma ramkę i nie ma cienia, a przycisk „Zapisz” ma mniejsze zaokrąglenie niż domyślna „pigułka”. Ekran nie zawiera żadnej z tych decyzji. Po kliknięciu „Ciemny” `setState` w korzeniu buduje nowy `MaterialApp` z `ThemeMode.dark` i zmienia się wszystko naraz. `MaterialApp` nie przeskakuje między motywami, tylko płynnie je przenika (domyślnie przez 200 ms, parametr `themeAnimationDuration`).

> **Pułapka:** w `build` korzenia **nie ma jeszcze** ani motywu, ani tłumaczeń, bo `MaterialApp` wstawia je dopiero pod sobą. `Theme.of(context)` wywołane w `_AplikacjaZPrzelacznikiemState.build` nie rzuci błędu, tylko po cichu zwróci motyw zastępczy Fluttera (fioletowy, `primary` równe `0xFF6750A4`), a `context.l10n` skończy się wyjątkiem `Null check operator used on a null value`. Dlatego tytuł okna ustawiamy przez `onGenerateTitle: (context) => …`: ta funkcja dostaje `context` spod `MaterialApp`, w którym tłumaczenia już są. Wszystko, co zależy od motywu i języka, umieszczaj w widgetach pod `MaterialApp` (tu: w `EkranMotywu`).

Wybór motywu przepada po zamknięciu aplikacji, a do ekranu ustawień trzeba by przekazywać `tryb` i `naZmiane` przez wszystkie pośrednie widgety. W kolejnych tutorialach serii stan ustawień przejmie Riverpod: przełącznik będzie można umieścić w dowolnym miejscu aplikacji, a wybór zostanie zapamiętany (moduł [2.7 tutorialu o Riverpodzie](https://github.com/kamil-krawczyk/flutter_riverpod_tutorial/blob/main/02-aplikacja/07-ustawienia.md)).

## Ćwiczenia

1. Zamiast `SegmentedButton` z trzema opcjami zrób w pasku `AppBar` jeden `IconButton`, który przełącza między jasnym i ciemnym (ikona `Icons.dark_mode` w jasnym, `Icons.light_mode` w ciemnym). Podpowiedź przycisku idzie przez nowy klucz ARB z prefiksem `motyw`.

   <details><summary>Rozwiązanie referencyjne</summary>

   Stan to `bool _ciemny`, a `themeMode` liczysz z niego. Najciekawsze jest miejsce przycisku: musi stać **pod** `MaterialApp` (potrzebuje `context.l10n`), a jednocześnie wywołać `setState` korzenia. `Builder` daje nowy `context` wewnątrz `home`, a funkcja z `setState` jest domknięciem w `State` korzenia, więc można jej użyć niżej:

   ```dart nocheck
         themeMode: _ciemny ? ThemeMode.dark : ThemeMode.light,
   ```

   ```dart nocheck
         home: Builder(
           // Builder daje context POD MaterialApp, więc l10n już działa.
           builder: (context) => Scaffold(
             appBar: AppBar(
               title: Text(context.l10n.motywPrzelacznikTytul),
               actions: [
                 IconButton(
                   onPressed: () => setState(() => _ciemny = !_ciemny),
                   tooltip: context.l10n.motywCwiczeniePrzelacz,
                   icon: Icon(_ciemny ? Icons.light_mode : Icons.dark_mode),
                 ),
               ],
             ),
           ),
         ),
   ```

   W ARB: `"motywCwiczeniePrzelacz": "Przełącz jasny i ciemny"` (z opisem) i `"motywCwiczeniePrzelacz": "Toggle light and dark"`. W większej aplikacji zamiast `Builder` wydzielisz ekran do osobnej klasy, jak `EkranMotywu`.

   </details>

2. Ktoś napisał w widgecie `color: Theme.of(context).colorScheme.onPrimary` dla tekstu, który stoi bezpośrednio na tle `Scaffold`. W jasnym motywie tekstu nie widać. Dlaczego i jak to naprawić?

   <details><summary>Odpowiedź</summary>

   `onPrimary` to kolor treści **na tle `primary`**. W jasnym motywie `primary` jest ciemny, więc `onPrimary` jest prawie biały, a tło `Scaffold` (`surface`) też jest prawie białe. Tekst na `surface` powinien mieć kolor `onSurface` (albo `onSurfaceVariant` dla drugorzędnego), a najprościej nie podawać koloru wcale: style z `textTheme` mają już `onSurface`. Zasada: rola „on…” zawsze w parze ze swoim tłem.

   </details>

3. Grafik chce, żeby `primary` w jasnym motywie miało dokładnie kolor marki `0xFF3F6FB5`, a nie `0xFF3F5F90`, który wylicza `fromSeed`. Jak to zrobić bez porzucania `fromSeed` i co musisz potem sprawdzić?

   <details><summary>Odpowiedź</summary>

   `ColorScheme.fromSeed(seedColor: kolorZrodlowy, brightness: jasnosc, primary: kolorZrodlowy)`: nadpisana rola przyjmuje dokładnie podaną wartość, reszta palety jest nadal wyliczana. Potem sprawdź kontrast `onPrimary` na nowym `primary` i wygląd ciemnego wariantu: w ciemnym motywie ten sam kolor może być za ciemny na ciemnym tle, więc dla `Brightness.dark` zwykle lepiej nadpisania nie stosować.

   </details>

## Ściągawka

| Pojęcie / API | Co to jest | Zapamiętaj |
|---|---|---|
| `ThemeData` | cały motyw: paleta, tekst, komponenty | `useMaterial3` domyślnie `true` |
| `ColorScheme.fromSeed` | paleta z jednego koloru | `primary` ≠ kolor źródłowy; `brightness` daje wariant |
| role „on…” | kolor treści na danym tle | `onPrimary` tylko na `primary`, `onSurface` na `surface` |
| `…Container` | spokojniejsze tło wyróżnienia | `primaryContainer` + `onPrimaryContainer` |
| `surfaceContainer…` | tła kart i paneli | od `Lowest` do `Highest` |
| `TextTheme` | 5 ról × 3 rozmiary | `display`, `headline`, `title`, `body`, `label`; zmiany przez `copyWith` |
| `Theme.of(context)` | najbliższy motyw w górę drzewa | rejestruje zależność: zmiana motywu = przebudowa |
| `Theme(data:, child:)` | inny motyw dla poddrzewa | np. `Theme.of(context).copyWith(...)` |
| `filledButtonTheme`, `cardTheme`, `appBarTheme` | motywy komponentów | jeden wygląd dla wszystkich wystąpień |
| `theme` / `darkTheme` / `themeMode` | dwa motywy i wybór | `system`, `light`, `dark` |
| stan motywu | `State` nad `MaterialApp` | `setState` w korzeniu buduje nowy `MaterialApp` |
| `context` korzenia | nad `MaterialApp` | brak motywu i tłumaczeń; używaj `onGenerateTitle` i widgetów pod spodem |
| `Colors.blue`, `TextStyle(fontSize:)` w widgecie | kolor i rozmiar na sztywno | ignoruje motyw ciemny i zmiany marki |

## Podsumowanie

1. Kolor lub rozmiar czcionki wpisany w widget nie reaguje na motyw: w ciemnym motywie czarny tekst ma kontrast 1,13:1 zamiast wymaganych 4,5:1.
2. `motyw.dart` buduje `ThemeData` z palety `ColorScheme.fromSeed`. Z jednego koloru źródłowego powstają oba warianty, a `primary` jest przesunięty względem koloru źródłowego, żeby zapewnić kontrast.
3. Kolory dobierasz przez role i ich pary „on…”, a style tekstu przez role `TextTheme` i `copyWith`.
4. `Theme.of(context)` rejestruje zależność, więc widgety same przebudowują się po zmianie motywu. Motyw czytaj w `build`.
5. Wygląd komponentów ustawiasz raz, w motywie (`filledButtonTheme`, `cardTheme`, `appBarTheme`), a nie w każdym ekranie.
6. Przełącznik motywu to stan nad `MaterialApp`: `setState` w korzeniu zmienia `themeMode`. W `build` korzenia nie ma jeszcze motywu ani tłumaczeń.
