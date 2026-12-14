---
id: "2.4"
title: "Języki od pierwszego dnia"
difficulty: "intermediate"
section: "02-wyglad"
prerequisites:
  - "Narzędzia i pierwszy projekt"
  - "Widgety bezstanowe"
---

# 2.4 Języki od pierwszego dnia

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Narzędzia i pierwszy projekt](../00-start/02-narzedzia-i-projekt.md), [Widgety bezstanowe](../01-widgety/01-widgety-bezstanowe.md)
- **Cele nauki:**
  1. Rozumieć, co robi szkielet z modułu 0.2: `l10n.yaml`, pliki ARB, wygenerowana klasa `AppLocalizations` i `context.l10n`
  2. Pisać komunikaty z parametrami, liczbą mnogą (z polskimi formami `one`/`few`/`many`) i rodzajem gramatycznym (`select`)
  3. Formatować daty, liczby i kwoty zgodnie z językiem, w ARB i w kodzie (`DateFormat`, `NumberFormat`)
  4. Wiedzieć, jak Flutter wybiera język i co się dzieje, gdy języka użytkownika nie ma na liście
  5. Unikać sklejania zdań z kawałków

---

Od modułu 0.2 każdy tekst w przykładach idzie przez `context.l10n` i ma wpis w dwóch plikach ARB. Do tej pory było to przepisywanie zasady. Teraz zobaczysz, co stoi za nią: jak z plików JSON powstaje klasa Darta, skąd aplikacja wie, którego języka użyć, i dlaczego „Masz 5 nowych wiadomości” wymaga czegoś więcej niż `'Masz $n nowych wiadomości'`.

Polski jest tu dobrym nauczycielem. Angielski ma dwie formy liczby („1 message”, „2 messages”), polski trzy, a do tego rodzaj („dodał”, „dodała”) i własne formaty dat i liczb („13 grudnia 2026”, „1 234,50 zł”). Jeśli aplikacja poprawnie mówi po polsku, z innymi językami też sobie poradzi. Zbudujemy ekran, który pokazuje wszystkie te przypadki naraz, w obu językach.

## 1. Jak to działa: od pliku ARB do `context.l10n`

Tłumaczenia nie są wczytywane z JSON-a w czasie działania aplikacji. Narzędzie `gen-l10n` (część `flutter`) czyta pliki ARB i generuje z nich zwykły kod Darta, a ten kod kompiluje się razem z aplikacją. Dzięki temu literówka w nazwie klucza to błąd kompilacji, nie pusty napis na ekranie.

```mermaid
flowchart LR
    yaml["l10n.yaml"] --> gen
    pl["app_pl.arb<br/>(szablon)"] --> gen
    en["app_en.arb"] --> gen
    gen["gen-l10n<br/>(flutter pub get / run / build)"] --> dart["app_localizations*.dart<br/>klasa AppLocalizations"]
    dart --> app["MaterialApp<br/>localizationsDelegates<br/>supportedLocales"]
    sys["języki systemu<br/>albo przeglądarki"] --> app
    app --> loc["Localizations<br/>(wybrany język)"]
    loc --> widget["context.l10n.klucz<br/>w build()"]
```

Krok po kroku:

1. **`generate: true`** w `pubspec.yaml` każe narzędziom uruchamiać `gen-l10n` przy `flutter pub get`, a więc też przy `flutter run` i `flutter build`. Ręcznie uruchomisz je poleceniem `flutter gen-l10n`.
2. **`gen-l10n`** czyta `l10n.yaml`, potem plik szablonu (`app_pl.arb`) i pozostałe pliki ARB, i zapisuje do `lib/l10n/` trzy pliki: `app_localizations.dart` (klasa abstrakcyjna z metodą lub getterem na każdy klucz) oraz `app_localizations_pl.dart` i `app_localizations_en.dart` (implementacje).
3. **`MaterialApp`** w `wspolne/aplikacja.dart` dostaje dwie listy z wygenerowanej klasy: `AppLocalizations.localizationsDelegates` (kto umie wczytać tłumaczenia) i `AppLocalizations.supportedLocales` (jakie języki aplikacja zna).
4. **`Localizations`**, widget wstawiany przez `MaterialApp`, wybiera język (sekcja 6), wczytuje tłumaczenia i udostępnia je widgetom w poddrzewie.
5. **`context.l10n`** to rozszerzenie ze szkieletu, skrót od `AppLocalizations.of(context)`.

> **Pułapka:** `flutter analyze` i `flutter test` nie uruchamiają generatora. Gdy dopiszesz klucz do ARB i od razu sprawdzisz kod analizatorem albo testem, dostaniesz błąd `The getter 'jezykiNowy' isn't defined for the type 'AppLocalizations'`, choć klucz `jezykiNowy` jest w pliku. Po każdej zmianie ARB uruchom `flutter pub get` (albo `flutter gen-l10n`).

Wygenerowana klasa wygląda tak (fragment `lib/l10n/app_localizations.dart`, nie edytuj go ręcznie, bo kolejne generowanie go nadpisze):

```dart nocheck
  static const List<LocalizationsDelegate<dynamic>> localizationsDelegates =
      <LocalizationsDelegate<dynamic>>[
        delegate,
        ...GlobalMaterialLocalizations.delegates,
      ];

  /// A list of this localizations delegate's supported locales.
  static const List<Locale> supportedLocales = <Locale>[
    Locale('en'),
    Locale('pl'),
  ];
```

Zwróć uwagę na `GlobalMaterialLocalizations.delegates`. To tłumaczenia samych widgetów Material i Cupertino: podpowiedź „Wstecz” na przycisku powrotu, „Anuluj” i „OK” w oknach dialogowych, nazwy miesięcy w kalendarzu. Dostajesz je za darmo, bo pochodzą z pakietu `material_ui`. Ten sam delegat ładuje dane `intl` o formatach dat dla wszystkich języków, co będzie ważne w sekcji 5.

> **Pułapka:** komentarz w wygenerowanym pliku każe dodać do `pubspec.yaml` pakiet `flutter_localizations`. Przy `material_ui` nie jest potrzebny: `GlobalMaterialLocalizations` pochodzi z `material_ui`, a projekt kompiluje się bez tej zależności. Komentarz to pozostałość z czasów, gdy Material był częścią frameworka.

### Opcje `l10n.yaml`

Szkielet używa czterech opcji:

```yaml
arb-dir: lib/l10n
template-arb-file: app_pl.arb
output-localization-file: app_localizations.dart
nullable-getter: false
```

Pełną listę pokazuje `flutter gen-l10n -h`; w `l10n.yaml` piszesz te same nazwy bez `--`. Najważniejsze opcje i wartości domyślne (sprawdzone w źródłach `flutter_tools`):

| Opcja | Domyślnie | Co robi |
|---|---|---|
| `arb-dir` | `lib/l10n` | katalog z plikami ARB |
| `template-arb-file` | `app_en.arb` | szablon: z niego biorą się klucze, typy parametrów i opisy. U nas polski, bo to nasz język źródłowy |
| `output-dir` | jak `arb-dir` | gdzie zapisać wygenerowane pliki |
| `output-localization-file` | `app_localizations.dart` | nazwa głównego wygenerowanego pliku |
| `output-class` | `AppLocalizations` | nazwa wygenerowanej klasy |
| `nullable-getter` | `true` | przy `true` `AppLocalizations.of(context)` zwraca typ nullowalny i wszędzie trzeba pisać `!`. Szkielet ustawia `false` |
| `preferred-supported-locales` | brak (kolejność alfabetyczna) | które języki mają stać na początku `supportedLocales`; pierwszy jest językiem zapasowym (sekcja 6) |
| `untranslated-messages-file` | brak | plik JSON z listą nieprzetłumaczonych kluczy (sekcja 7) |
| `use-named-parameters` | `false` | parametry metod jako nazwane: `jezykiPowitanie(imie: 'Ola')` |
| `required-resource-attributes` | `false` | wymaga wpisu `@klucz` przy każdym kluczu |
| `format` | `true` | formatuje wygenerowane pliki przez `dart format` |
| `use-escaping` | `false` | pozwala ujmować `{` i `}` w apostrofy, żeby były zwykłym tekstem |
| `relax-syntax` | `false` | traktuje niesparowane `{`/`}` jak tekst; zostawione dla zgodności, może ukryć błędy |
| `suppress-warnings` | `false` | wycisza ostrzeżenia generatora |
| `header`, `header-file` | brak | tekst dopisywany na początku wygenerowanych plików |
| `use-deferred-loading` | `false` | na webie ładuje tłumaczenia języka dopiero, gdy są potrzebne; przydaje się przy wielu językach |

Opcja `synthetic-package` (stary pakiet `package:flutter_gen`) została usunięta. Jeśli trafisz na nią w starszym projekcie, `false` daje tylko ostrzeżenie, a `true` przerywa generowanie.

## 2. Plik ARB: klucz, opis, parametry

ARB (Application Resource Bundle) to JSON z dwoma rodzajami wpisów. Klucz bez `@` to tekst. Klucz z `@` to metadane tego tekstu: opis dla tłumacza i parametry. `@@locale` mówi, którego języka dotyczy plik.

Szablon (`app_pl.arb`) jest źródłem prawdy. Z niego generator bierze listę kluczy, typy parametrów i komentarze dokumentacji. Pozostałe pliki (`app_en.arb`) zawierają tylko teksty, bez wpisów `@`.

Zacznijmy od powitania z imieniem. Parametr zapisujesz w klamrach, a w metadanych podajesz jego typ.

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "jezykiTytul": "Języki i formaty",
  "@jezykiTytul": {"description": "Tytuł ekranu przykładu z modułu 2.4"},
  "jezykiPowitanie": "Cześć, {imie}!",
  "@jezykiPowitanie": {
    "description": "Powitanie z imieniem użytkownika",
    "placeholders": {"imie": {"type": "String", "example": "Ola"}}
  },
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "jezykiTytul": "Languages and formats",
  "jezykiPowitanie": "Hello, {imie}!",
```

Generator zrobi z tego getter `jezykiTytul` i metodę `String jezykiPowitanie(String imie)`. Opis z `description` trafia do komentarza dokumentacji, więc widzisz go w podpowiedziach edytora.

### Jak to działa

- `description` nie jest ozdobą. Tłumacz widzi tylko napis „Odebrane” i nie wie, czy to folder poczty, czy stan przesyłki. Opis rozstrzyga takie wątpliwości.
- Typ parametru (`String`, `int`, `double`, `num`, `DateTime`) decyduje o typie argumentu metody. Bez wpisu w `placeholders` generator też zadziała, ale nada parametrowi typ `Object` (a w liczbie mnogiej `num`). Wtedy kompilator nie złapie wywołania z niewłaściwym argumentem.
- Tłumaczenie nie musi używać wszystkich parametrów. Zobaczysz to przy rodzaju gramatycznym w sekcji 4.

> **Pułapka:** imion w parametrach nie odmienisz. „Konto dla {imie}” daje „Konto dla Ola”, a poprawnie byłoby „dla Oli”. Układaj zdania tak, żeby parametr stał w mianowniku: „Założono konto: {imie}”.

## 3. Liczba mnoga po polsku

W angielskim wystarczy rozróżnić „1” i „resztę”. W polskim forma zależy od końcówki liczby: „1 wiadomość”, „2 wiadomości”, „5 wiadomości”, „22 wiadomości”, a przy przymiotniku różnica jest jeszcze wyraźniejsza: „1 nowa”, „2 nowe”, „5 nowych”, „22 nowe”.

Format ICU, którego używa ARB, ma na to konstrukcję `plural`. Wypisujesz w niej warianty dla kategorii, a biblioteka `intl` wybiera kategorię według reguł danego języka (reguły CLDR):

| Kategoria | Polski (liczby całkowite) | Przykłady |
|---|---|---|
| `one` | dokładnie 1 | 1 |
| `few` | końcówka 2–4, ale nie 12–14 | 2, 3, 4, 22, 23, 104 |
| `many` | pozostałe liczby całkowite, w tym 0 | 0, 5, 11, 12, 21, 25, 112 |
| `other` | ułamki | 1,5 |
| `=0`, `=1`, `=2` | konkretna liczba, ma pierwszeństwo | |

Zwróć uwagę na dwie rzeczy. Po pierwsze, 21 to `many`, nie `one` („21 nowych wiadomości”). Po drugie, `other` jest obowiązkowe, choć dla liczb całkowitych w polskim nigdy nie zostanie użyte. Bez niego generator zgłosi błąd:

```console
$ flutter gen-l10n
[app_pl.arb:jezykiNoweWiadomosci] ICU Syntax Error: Plural expressions must have an "other" case.
```

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "jezykiSekcjaLiczbaMnoga": "Liczba mnoga",
  "@jezykiSekcjaLiczbaMnoga": {"description": "Nagłówek sekcji z przykładami liczby mnogiej"},
  "jezykiNoweWiadomosci": "{liczba, plural, =0{Brak nowych wiadomości} one{Masz {liczba} nową wiadomość} few{Masz {liczba} nowe wiadomości} many{Masz {liczba} nowych wiadomości} other{Masz {liczba} wiadomości}}",
  "@jezykiNoweWiadomosci": {
    "description": "Liczba nowych wiadomości w skrzynce",
    "placeholders": {"liczba": {"type": "int"}}
  },
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "jezykiSekcjaLiczbaMnoga": "Plurals",
  "jezykiNoweWiadomosci": "{liczba, plural, =0{No new messages} one{You have {liczba} new message} other{You have {liczba} new messages}}",
```

Każdy język wypisuje tylko te kategorie, których potrzebuje: angielski `one` i `other`, polski `one`, `few`, `many` i `other`. Wewnątrz wariantu możesz znów użyć `{liczba}`.

### Jak to działa

Generator zamienia komunikat na wywołanie `Intl.pluralLogic` (fragment `lib/l10n/app_localizations_pl.dart`):

```dart nocheck
  String jezykiNoweWiadomosci(int liczba) {
    String _temp0 = intl.Intl.pluralLogic(
      liczba,
      locale: localeName,
      other: 'Masz $liczba wiadomości',
      many: 'Masz $liczba nowych wiadomości',
      few: 'Masz $liczba nowe wiadomości',
      one: 'Masz $liczba nową wiadomość',
      zero: 'Brak nowych wiadomości',
    );
    return '$_temp0';
  }
```

`=0` zamienia się w argument `zero:`. `Intl.pluralLogic` najpierw sprawdza dokładne liczby: dla 0 bierze `zero`, jeśli jest; dla 1 `one`; dla 2 `two`. Dopiero potem stosuje reguły języka. Dlatego `=1` i `one` znaczą w ARB to samo (generator traktuje je jednakowo), a `=0` działa także w języku, którego reguły w ogóle nie znają kategorii „zero”.

Dla polskiego test daje dokładnie takie wyniki:

| Liczba | Kategoria `intl` | Tekst |
|---|---|---|
| 0 | `many` (ale wygrywa `=0`) | Brak nowych wiadomości |
| 1 | `one` | Masz 1 nową wiadomość |
| 2 | `few` | Masz 2 nowe wiadomości |
| 5 | `many` | Masz 5 nowych wiadomości |
| 12 | `many` | Masz 12 nowych wiadomości |
| 21 | `many` | Masz 21 nowych wiadomości |
| 22 | `few` | Masz 22 nowe wiadomości |
| 25 | `many` | Masz 25 nowych wiadomości |
| 112 | `many` | Masz 112 nowych wiadomości |
| 1,5 | `other` | (parametr typu `num` albo `double`) |

> **Pułapka:** kusi, żeby `other` w polskim traktować jak „resztę” i pominąć `many`. Wtedy 5, 12 i 21 wpadną do `other` tylko dlatego, że `many` nie istnieje, i tekst będzie poprawny przypadkiem. Pisz wszystkie trzy formy jawnie, a `other` przeznacz na ułamki.

## 4. Rodzaj gramatyczny: `select`

Po polsku czasownik w czasie przeszłym zależy od rodzaju: „Anna dodała”, „Jan dodał”. Konstrukcja `select` wybiera wariant według wartości parametru tekstowego. Wartości są dowolne, ale `other` jest znowu obowiązkowe (brak daje błąd `Select expressions must have an "other" case.`).

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "jezykiSekcjaRodzaj": "Rodzaj gramatyczny",
  "@jezykiSekcjaRodzaj": {"description": "Nagłówek sekcji z przykładami select"},
  "jezykiDodalPlik": "{rodzaj, select, kobieta{{imie} dodała plik} mezczyzna{{imie} dodał plik} other{{imie} dodał(a) plik}}",
  "@jezykiDodalPlik": {
    "description": "Informacja, kto dodał plik; rodzaj: kobieta, mezczyzna albo inny",
    "placeholders": {"imie": {"type": "String"}, "rodzaj": {"type": "String"}}
  },
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "jezykiSekcjaRodzaj": "Grammatical gender",
  "jezykiDodalPlik": "{imie} added a file",
```

Angielski nie odmienia czasownika przez rodzaje, więc jego tłumaczenie w ogóle nie używa `select` ani parametru `rodzaj`. Metoda nadal przyjmuje oba parametry, bo jej sygnaturę wyznacza szablon. Tak właśnie powinno być: kod wywołujący podaje wszystkie informacje, a każdy język bierze z nich tyle, ile potrzebuje.

## 5. Daty, liczby i kwoty

Ta sama data to „niedziela, 13 grudnia 2026” po polsku i „Sunday, December 13, 2026” po angielsku. Ta sama liczba to „1 234 567” i „1,234,567”. Masz dwa sposoby, żeby to dostać: parametr z formatem w ARB albo `DateFormat`/`NumberFormat` w kodzie.

### W ARB: parametr z formatem

Parametr typu `DateTime` dostaje `format` z nazwą wzorca `DateFormat` (np. `yMMMMEEEEd`: dzień tygodnia, dzień, miesiąc słownie, rok). Parametr liczbowy dostaje nazwę konstruktora `NumberFormat` (np. `decimalPattern`, `compactLong`, `simpleCurrency`), a konstruktory z parametrami nazwanymi przyjmują je w `optionalParameters`.

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "jezykiSekcjaFormaty": "Daty i liczby",
  "@jezykiSekcjaFormaty": {"description": "Nagłówek sekcji z datami i liczbami"},
  "jezykiDataWydania": "Data wydania: {data}",
  "@jezykiDataWydania": {
    "description": "Data wydania wersji",
    "placeholders": {"data": {"type": "DateTime", "format": "yMMMMEEEEd"}}
  },
  "jezykiPobrania": "Pobrania: {liczba}",
  "@jezykiPobrania": {
    "description": "Liczba pobrań aplikacji",
    "placeholders": {"liczba": {"type": "int", "format": "decimalPattern"}}
  },
  "jezykiCena": "Cena: {kwota}",
  "@jezykiCena": {
    "description": "Cena w złotych",
    "placeholders": {
      "kwota": {
        "type": "double",
        "format": "simpleCurrency",
        "optionalParameters": {"name": "PLN"}
      }
    }
  },
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "jezykiSekcjaFormaty": "Dates and numbers",
  "jezykiDataWydania": "Release date: {data}",
  "jezykiPobrania": "Downloads: {liczba}",
  "jezykiCena": "Price: {kwota}",
```

Format podajesz tylko w szablonie; tłumaczenia go dziedziczą. Generator tworzy z tego kod w rodzaju `intl.DateFormat.yMMMMEEEEd(localeName).format(data)`, czyli formatuje zawsze w języku, który aplikacja właśnie wybrała.

Wyniki (dosłownie, z testu):

| | `pl` | `en` |
|---|---|---|
| `jezykiDataWydania(DateTime(2026, 12, 13))` | Data wydania: niedziela, 13 grudnia 2026 | Release date: Sunday, December 13, 2026 |
| `jezykiPobrania(1234567)` | Pobrania: 1 234 567 | Downloads: 1,234,567 |
| `jezykiCena(1234.5)` | Cena: 1 234,50 zł | Price: zł1,234.50 |

Odstępy w polskich liczbach to nie zwykłe spacje, tylko twarde spacje (U+00A0), żeby liczba nie łamała się na końcu wiersza. Jeśli piszesz test, który porównuje taki napis, użyj `'1 234 567'`.

> **Pułapka:** waluta to dane, a nie język. `simpleCurrency` bez parametru `name` bierze walutę z języka: po polsku byłyby to złote, po angielsku dolary (`$1,234.50`), choć kwota jest ta sama. Dlatego podajemy `"name": "PLN"`. Angielska wersja pokazuje wtedy `zł1,234.50`: symbol złotego, ale angielskie separatory. Tak samo pamiętaj, że kwot nie trzymasz w `double` ([Dart 10.1](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/01-dart-core.md)): przechowuj grosze jako `int` i dziel przez 100 dopiero przy wyświetlaniu.

### Pełny ekran przykładu

Ekran wyświetla wszystko z sekcji 2–5: powitanie, liczbę mnogą dla liczb z tabeli, oba rodzaje i trzy formaty. Lista `liczbyPrzykladowe` jest stałą najwyższego poziomu, żeby test mógł użyć tych samych liczb.

```dart
// plik: lib/m2_4/jezyki.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranJezykow()));

/// Liczby, na których najlepiej widać polską liczbę mnogą.
const liczbyPrzykladowe = [0, 1, 2, 5, 12, 21, 22, 25, 112];

class EkranJezykow extends StatelessWidget {
  const EkranJezykow({super.key});

  @override
  Widget build(BuildContext context) {
    final l10n = context.l10n;
    final naglowek = Theme.of(context).textTheme.titleMedium;
    return Scaffold(
      appBar: AppBar(title: Text(l10n.jezykiTytul)),
      body: ListView(
        padding: const EdgeInsets.all(16),
        children: [
          Text(
            l10n.jezykiPowitanie('Ola'),
            style: Theme.of(context).textTheme.headlineSmall,
          ),
          const SizedBox(height: 16),
          Text(l10n.jezykiSekcjaLiczbaMnoga, style: naglowek),
          for (final liczba in liczbyPrzykladowe)
            Text(l10n.jezykiNoweWiadomosci(liczba)),
          const SizedBox(height: 16),
          Text(l10n.jezykiSekcjaRodzaj, style: naglowek),
          Text(l10n.jezykiDodalPlik('Anna', 'kobieta')),
          Text(l10n.jezykiDodalPlik('Jan', 'mezczyzna')),
          const SizedBox(height: 16),
          Text(l10n.jezykiSekcjaFormaty, style: naglowek),
          Text(l10n.jezykiDataWydania(DateTime(2026, 12, 13))),
          Text(l10n.jezykiPobrania(1234567)),
          // Kwoty trzymaj w groszach (int), dziel dopiero do wyświetlenia.
          Text(l10n.jezykiCena(123450 / 100)),
        ],
      ),
    );
  }
}
```

Uruchom go w obu językach:

```console
$ flutter run -d chrome -t lib/m2_4/jezyki.dart --dart-define=JEZYK=pl
$ flutter run -d macos -t lib/m2_4/jezyki.dart --dart-define=JEZYK=en
```

Po polsku widać trzy formy liczby mnogiej (zwróć uwagę na 21 i 22), oba rodzaje czasownika i polskie formaty z twardymi spacjami:

![Ekran przykładu po polsku](img/m2_4_jezyki_pl.png)

Ten sam kod po angielsku: dwie formy liczby, jedno zdanie dla obu osób, amerykański zapis daty i liczb:

![Ekran przykładu po angielsku](img/m2_4_jezyki_en.png)

### W kodzie: `DateFormat` i `NumberFormat`

Nie każdy sformatowany napis jest częścią zdania. Data w nagłówku tabeli albo liczba w komórce nie potrzebuje klucza ARB. Wtedy formatujesz w kodzie, ale zawsze z jawnie podanym językiem. Język, który Flutter wybrał dla aplikacji, daje `Localizations.localeOf(context)` (to samo zawiera `context.l10n.localeName`).

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "jezykiFormatyTytul": "Formaty w kodzie",
  "@jezykiFormatyTytul": {"description": "Tytuł ekranu z DateFormat i NumberFormat"},
  "jezykiDataDluga": "Data długa",
  "@jezykiDataDluga": {"description": "Etykieta daty w formacie długim"},
  "jezykiDataKrotka": "Data krótka",
  "@jezykiDataKrotka": {"description": "Etykieta daty w formacie liczbowym"},
  "jezykiGodzina": "Godzina",
  "@jezykiGodzina": {"description": "Etykieta godziny"},
  "jezykiLiczba": "Liczba",
  "@jezykiLiczba": {"description": "Etykieta liczby z separatorami"},
  "jezykiLiczbaSlownie": "Liczba w skrócie",
  "@jezykiLiczbaSlownie": {"description": "Etykieta liczby w formie skróconej (np. 1,23 miliona)"},
  "jezykiBezJezyka": "Data bez podanego języka (błąd)",
  "@jezykiBezJezyka": {"description": "Etykieta antyprzykładu: DateFormat bez języka"},
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "jezykiFormatyTytul": "Formats in code",
  "jezykiDataDluga": "Long date",
  "jezykiDataKrotka": "Short date",
  "jezykiGodzina": "Time",
  "jezykiLiczba": "Number",
  "jezykiLiczbaSlownie": "Compact number",
  "jezykiBezJezyka": "Date without a locale (bug)",
```

Ekran buduje listę par (etykieta, wartość) jako rekordy i wyświetla je w `ListTile`. Ostatnia para to celowy błąd: `DateFormat` bez języka.

```dart
// plik: lib/m2_4/formaty.dart
import 'package:intl/intl.dart';
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranFormatow()));

class EkranFormatow extends StatelessWidget {
  const EkranFormatow({super.key});

  @override
  Widget build(BuildContext context) {
    final l10n = context.l10n;
    // Język, który Flutter wybrał dla aplikacji, np. "pl" albo "en".
    final jezyk = Localizations.localeOf(context).toString();
    final chwila = DateTime(2026, 12, 13, 14, 30);
    const liczba = 1234567.891;

    final wiersze = [
      (l10n.jezykiDataDluga, DateFormat.yMMMMd(jezyk).format(chwila)),
      (l10n.jezykiDataKrotka, DateFormat.yMd(jezyk).format(chwila)),
      (l10n.jezykiGodzina, DateFormat.jm(jezyk).format(chwila)),
      (l10n.jezykiLiczba, NumberFormat.decimalPattern(jezyk).format(liczba)),
      (
        l10n.jezykiLiczbaSlownie,
        NumberFormat.compactLong(locale: jezyk).format(liczba),
      ),
      // ❌ Bez języka intl używa angielskiego, nawet w polskiej aplikacji.
      (l10n.jezykiBezJezyka, DateFormat.yMMMMd().format(chwila)),
    ];

    return Scaffold(
      appBar: AppBar(title: Text(l10n.jezykiFormatyTytul)),
      body: ListView(
        children: [
          for (final (etykieta, wartosc) in wiersze)
            ListTile(title: Text(wartosc), subtitle: Text(etykieta)),
        ],
      ),
    );
  }
}
```

Wyniki:

| Wzorzec | `pl` | `en` |
|---|---|---|
| `DateFormat.yMMMMd` | 13 grudnia 2026 | December 13, 2026 |
| `DateFormat.yMd` | 13.12.2026 | 12/13/2026 |
| `DateFormat.jm` | 14:30 | 2:30 PM |
| `NumberFormat.decimalPattern` | 1 234 567,891 | 1,234,567.891 |
| `NumberFormat.compactLong` | 1,23 miliona | 1.23 million |
| `DateFormat.yMMMMd()` bez języka | December 13, 2026 | December 13, 2026 |

`jm` to „godzina i minuty w zwyczaju danego języka”: po polsku zegar 24-godzinny, po angielsku 12-godzinny z AM/PM (między „2:30” a „PM” stoi wąska twarda spacja U+202F).

### Jak to działa

`DateFormat` i `NumberFormat` należą do pakietu `intl`, który nic nie wie o Flutterze. Gdy nie podasz języka, `intl` używa `Intl.defaultLocale`, a Flutter tej wartości nie ustawia. W efekcie `DateFormat.yMMMMd()` w polskiej aplikacji zwraca „December 13, 2026”. Stąd zasada: zawsze przekazuj język jawnie.

Formaty liczb `intl` ma wbudowane. Formaty dat musi najpierw wczytać i to robi za ciebie delegat `GlobalMaterialLocalizations` przy starcie aplikacji. Poza drzewem widgetów, np. w czystym teście jednostkowym bez `pumpWidget`, `DateFormat.yMMMMd('pl')` rzuca wyjątek:

```console
LocaleDataException: Locale data has not been initialized, call initializeDateFormatting(<locale>).
```

## 6. Jak Flutter wybiera język

Systemy i przeglądarki podają nie jeden język, tylko listę w kolejności preferencji (na macOS: Ustawienia systemowe → Ogólne → Język i region; w Chrome: Ustawienia → Języki). Flutter porównuje ją z `supportedLocales` i wybiera pierwszy język użytkownika, który aplikacja zna. Dopasowanie idzie od najdokładniejszego: język + skrypt + region, potem język + region, potem sam język. Gdy nic nie pasuje, wybiera **pierwszy** element `supportedLocales`.

Wyniki z testu dla naszej aplikacji (`supportedLocales` to `en`, `pl` w tej kolejności):

| Języki użytkownika | Wybrany | Dlaczego |
|---|---|---|
| `pl_PL` | `pl` | zgadza się sam język |
| `en_GB` | `en` | zgadza się sam język |
| `de` | `en` | nic nie pasuje, pierwszy z `supportedLocales` |
| `de`, `pl` | `pl` | niemieckiego brak, więc następny na liście użytkownika |
| `fr`, `en`, `pl` | `en` | pierwszy pasujący w kolejności użytkownika |

Trzeci wiersz zaskakuje: polska aplikacja z polskim szablonem dla Niemca startuje po angielsku. Generator ustawia języki alfabetycznie, a `en` jest przed `pl`. Jeśli chcesz, żeby językiem zapasowym był polski, dopisz do `l10n.yaml`:

```yaml
preferred-supported-locales: [pl]
```

Wtedy wygenerowana lista zaczyna się od `Locale('pl')`. Dla polskiej aplikacji z angielskim tłumaczeniem zwykle lepszy jest jednak angielski, który rozumie więcej osób. To decyzja projektowa, nie techniczna.

### `--dart-define=JEZYK`

Szkielet z modułu 0.2 pozwala wymusić język bez zmiany ustawień systemu. Gdy `JEZYK` jest ustawiony, `AplikacjaPrzykladu` przekazuje `MaterialApp` parametr `locale: Locale(_jezyk)`. Język podany w `locale` ma pierwszeństwo przed językami systemu, ale przechodzi przez ten sam algorytm dopasowania.

> **Pułapka:** `--dart-define=JEZYK=de` nie daje „języka systemu jako zapasowego”. Aplikacja z `locale: Locale('de')` na polskim systemie startuje po angielsku: `de` nie pasuje do niczego, więc wygrywa pierwszy element `supportedLocales`, a języki systemu nie są już brane pod uwagę.

Przełączanie języka w działającej aplikacji (z menu ustawień) i zapamiętywanie wyboru między uruchomieniami to temat kolejnych tutoriali. Wymaga stanu na poziomie całej aplikacji, a do tego posłuży Riverpod. Mechanizm będzie ten sam: zmieni się wartość `locale` w `MaterialApp` (moduł [2.7 tutorialu o Riverpodzie](https://github.com/kamil-krawczyk/flutter_riverpod_tutorial/blob/main/02-aplikacja/07-ustawienia.md)).

## 7. Brakujące tłumaczenia

Co się stanie, gdy dodasz klucz do `app_pl.arb`, a zapomnisz o `app_en.arb`? Generator nie przerwie pracy. Wypisze ostrzeżenie:

```console
"en": 1 untranslated message(s).
To see a detailed report, use the untranslated-messages-file
option in the l10n.yaml file:
```

a w klasie angielskiej wstawi tekst z szablonu. Angielski użytkownik zobaczy polskie zdanie. Ostrzeżenie łatwo przeoczyć w wyjściu `flutter pub get` czy `flutter run`, dlatego warto dopisać do `l10n.yaml`:

```yaml
untranslated-messages-file: brakujace_tlumaczenia.json
```

Po każdym generowaniu ten plik (w katalogu projektu) zawiera listę brakujących kluczy dla każdego języka, np. `{"en": ["jezykiCena"]}`. Pusty obiekt `{}` znaczy, że wszystko jest przetłumaczone, więc łatwo to sprawdzać w CI.

## 8. Dlaczego nie składać zdań z kawałków

Najczęstszy błąd w wielojęzycznych aplikacjach to budowanie zdania z kilku kluczy i liczby:

```dart nocheck
// ❌ Źle: zdanie sklejone z trzech kawałków
Text('${l10n.masz} $liczba ${l10n.nowychWiadomosci}')
```

Po polsku to działa tylko dla 5, 6, 7... („Masz 2 nowych wiadomości” jest błędne). Po angielsku pierwszy kawałek to „You have”, ale w niemieckim czasownik może trafić na koniec zdania, a w japońskim liczba stoi w innym miejscu. Tłumacz, który dostaje osobno „Masz” i „nowych wiadomości”, nie wie, że to jedno zdanie.

```dart nocheck
// ✅ Dobrze: całe zdanie to jeden klucz, liczba jest parametrem
Text(l10n.jezykiNoweWiadomosci(liczba))
```

Zasada: **jeden klucz to jedno pełne zdanie**, a wszystko, co się zmienia (liczby, imiona, daty), jest jego parametrem. Kolejność parametrów w zdaniu ustala tłumacz, nie programista.

## Ćwiczenia

1. Dodaj klucz `jezykiMinutTemu` z parametrem `minuty` (`int`), który daje: dla 0 „przed chwilą”, dalej „1 minutę temu”, „2 minuty temu”, „5 minut temu”, „22 minuty temu”. Napisz też wersję angielską („just now”, „1 minute ago”, „5 minutes ago”).

   <details><summary>Rozwiązanie referencyjne</summary>

   Dopisz do `lib/l10n/app_pl.arb`:

   ```json
     "jezykiMinutTemu": "{minuty, plural, =0{przed chwilą} one{{minuty} minutę temu} few{{minuty} minuty temu} many{{minuty} minut temu} other{{minuty} minuty temu}}",
     "@jezykiMinutTemu": {
       "description": "Ile minut temu coś się stało (ćwiczenie z modułu 2.4)",
       "placeholders": {"minuty": {"type": "int"}}
     }
   ```

   Dopisz do `lib/l10n/app_en.arb`:

   ```json
     "jezykiMinutTemu": "{minuty, plural, =0{just now} one{{minuty} minute ago} other{{minuty} minutes ago}}"
   ```

   Biernik „minutę” pojawia się tylko w `one`. Forma `other` („1,5 minuty temu”) obsłużyłaby ułamki, gdyby parametr był typu `num`.

   </details>

2. Uruchamiasz aplikację z `--dart-define=JEZYK=cs` (czeski). W jakim języku się pokaże? Co trzeba zmienić, żeby w takiej sytuacji pokazywała się po polsku?

   <details><summary>Odpowiedź</summary>

   Po angielsku. Czeskiego nie ma w `supportedLocales`, więc wygrywa pierwszy element listy, a generator ustawia języki alfabetycznie (`en`, `pl`). Żeby zapasowym był polski, dopisz do `l10n.yaml` `preferred-supported-locales: [pl]`. Lista zacznie się wtedy od `Locale('pl')`.

   </details>

3. Kolega dodał klucz `jezykiOstatniaZmiana` z parametrem `data` typu `DateTime` bez `format` i w `build` pisze `l10n.jezykiOstatniaZmiana(DateFormat.yMd().format(zmiana))`, zmieniając typ parametru na `String`. Wskaż dwa problemy.

   <details><summary>Odpowiedź</summary>

   Po pierwsze, `DateFormat.yMd()` bez języka formatuje po angielsku (`12/13/2026`), nawet w polskiej aplikacji. Po drugie, format daty to decyzja języka, a nie kodu wywołującego: lepiej zostawić parametr jako `DateTime` z `"format": "yMd"` w szablonie. Wtedy generator sam wywoła `DateFormat.yMd(localeName)`, a kod wywołujący przekazuje tylko datę.

   </details>

## Ściągawka

| Pojęcie / API | Co robi | Uwagi |
|---|---|---|
| `generate: true` (`pubspec.yaml`) | uruchamia `gen-l10n` przy `pub get`/`run`/`build` | ręcznie: `flutter gen-l10n` |
| `l10n.yaml` | konfiguracja generatora | opcje jak w `flutter gen-l10n -h`, bez `--` |
| `template-arb-file` | szablon: klucze, typy, opisy | u nas `app_pl.arb` |
| `"@klucz": {"description": …}` | opis dla tłumacza | trafia do dokumentacji metody |
| `{imie}` + `placeholders` | parametr z typem | bez typu: `Object` |
| `{n, plural, =0{…} one{…} few{…} many{…} other{…}}` | liczba mnoga | po polsku: 1 → `one`, 2–4/22–24 → `few`, 0/5–21/25 → `many`; `other` obowiązkowe |
| `{x, select, a{…} b{…} other{…}}` | wariant według wartości | `other` obowiązkowe |
| `"type": "DateTime", "format": "yMMMMd"` | data w języku aplikacji | nazwy wzorców jak w `DateFormat` |
| `"format": "simpleCurrency", "optionalParameters": {"name": "PLN"}` | kwota z walutą | waluty nie bierz z języka |
| `Localizations.localeOf(context)` | wybrany język | `DateFormat.x(jezyk)`, `NumberFormat.x(jezyk)` |
| `DateFormat.yMMMMd()` bez języka | **zawsze angielski** | Flutter nie ustawia `Intl.defaultLocale` |
| `supportedLocales` | języki aplikacji | pierwszy = zapasowy; kolejność: `preferred-supported-locales` |
| `MaterialApp.locale` | wymusza język | nieobsługiwany → pierwszy z `supportedLocales` |
| `untranslated-messages-file` | lista brakujących tłumaczeń | brak tłumaczenia = tekst z szablonu |

## Podsumowanie

1. Pliki ARB są wejściem dla generatora `gen-l10n`, który tworzy klasę `AppLocalizations`. Dlatego brakujący klucz to błąd kompilacji, a nie pusty tekst.
2. Szablon (`app_pl.arb`) wyznacza klucze, typy parametrów i opisy. Pozostałe pliki zawierają tylko teksty.
3. Polska liczba mnoga potrzebuje `one`, `few` i `many`. 21 to `many`, 22 to `few`, a 0 to `many` (chyba że dodasz `=0`). `other` jest obowiązkowe i obsługuje ułamki.
4. `select` rozwiązuje rodzaj gramatyczny. Język, który go nie potrzebuje, po prostu go pomija.
5. Daty, liczby i kwoty formatuj zawsze z jawnym językiem: przez `format` w ARB albo przez `DateFormat`/`NumberFormat` z `Localizations.localeOf(context)`. Walutę podawaj jawnie.
6. Flutter wybiera pierwszy język użytkownika, który aplikacja zna. Gdy żaden nie pasuje, bierze pierwszy z `supportedLocales`, a ten domyślnie jest alfabetyczny.
7. Jedno zdanie to jeden klucz. Liczby, imiona i daty są parametrami, a nie kawałkami sklejanymi w kodzie.
