---
id: "1.1"
title: "Widgety bezstanowe"
difficulty: "beginner"
section: "01-widgety"
prerequisites:
  - "Flutter w pigułce"
  - "Narzędzia i pierwszy projekt"
---

# 1.1 Widgety bezstanowe

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Flutter w pigułce](../00-start/01-flutter-w-pigulce.md), [Narzędzia i pierwszy projekt](../00-start/02-narzedzia-i-projekt.md)
- **Cele nauki:**
  1. Pisać własne widgety jako klasy `StatelessWidget` z metodą `build`
  2. Rozumieć, czym jest `BuildContext` i dlaczego `Theme.of(context)` oraz `context.l10n` go potrzebują
  3. Składać ekran z podstawowych widgetów: `Scaffold`, `AppBar`, `Center`, `Padding`, `Text`, `Icon`, `Card`
  4. Wiedzieć, co daje `const` przed konstruktorem widgetu i kiedy nie da się go użyć
  5. Wydzielać fragmenty interfejsu do osobnych klas zamiast do metod pomocniczych

---

W module 0.2 uruchomiłeś pierwszy ekran: pasek z tytułem i powitanie na środku. Działał, ale był jednym blokiem kodu. Prawdziwy interfejs to setki elementów i trzymanie ich w jednej metodzie szybko staje się nieczytelne. We Flutterze rozwiązuje się to zawsze tak samo: dzieli się interfejs na małe widgety, z których każdy robi jedną rzecz, i składa z nich większe.

W tym module zbudujesz dwa ekrany. Pierwszy to powitanie, na którym poznasz anatomię widgetu bezstanowego. Drugi to wizytówka złożona z trzech własnych widgetów. Przy okazji zobaczysz, skąd widget bierze kolory i teksty, po co mu `const` i dlaczego kawałki interfejsu wydziela się do klas, a nie do metod.

## 1. Anatomia widgetu bezstanowego

Widget to opis fragmentu interfejsu: „tu ma być tekst o takiej treści i takim stylu”. Sam niczego nie rysuje. Flutter czyta ten opis i na jego podstawie tworzy obiekty, które zajmują się układem i rysowaniem (o trzech drzewach przeczytasz w module 0.1). Dlatego widget jest niezmienny: wszystkie jego pola są `final`. Gdy coś ma wyglądać inaczej, Flutter nie modyfikuje starego widgetu, tylko prosi o nowy opis.

**Widget bezstanowy** (`StatelessWidget`) to widget, którego wygląd zależy wyłącznie od dwóch rzeczy: od parametrów konstruktora i od otoczenia w drzewie (motywu, języka, rozmiaru okna). Nie pamięta niczego między przebudowami. Widgety, które coś pamiętają, na przykład stan przełącznika, poznasz w module 1.4.

Każdy widget bezstanowy ma tę samą budowę:

- klasa dziedziczy po `StatelessWidget`,
- konstruktor jest `const` i przyjmuje `super.key`,
- metoda `build(BuildContext context)` zwraca drzewo innych widgetów.

Pierwszy przykład to ekran powitania. Zapisz go w nowym katalogu `lib/m1_1/`:

```dart
// plik: lib/m1_1/powitanie.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranPowitania()));

class EkranPowitania extends StatelessWidget {
  const EkranPowitania({super.key});

  @override
  Widget build(BuildContext context) {
    final teksty = Theme.of(context).textTheme;
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.widgetyTytulPowitania)),
      body: Center(
        child: Padding(
          padding: const EdgeInsets.all(24),
          child: Text(
            context.l10n.widgetyPowitanie,
            textAlign: TextAlign.center,
            style: teksty.headlineSmall,
          ),
        ),
      ),
    );
  }
}
```

Uruchom go tak samo jak w module 0.2, wskazując plik przełącznikiem `-t`:

```console
$ flutter run -d chrome -t lib/m1_1/powitanie.dart
```

### Jak to działa

Metoda `build` zwraca drzewo czterech widgetów z biblioteki Material i jednego tekstu w pasku:

```text
Scaffold
├── appBar: AppBar
│           └── title: Text  (widgetyTytulPowitania)
└── body: Center
          └── Padding
                └── Text  (widgetyPowitanie)
```

- **`Scaffold`** to szkielet ekranu Material: ma miejsca na pasek aplikacji (`appBar`), treść (`body`) i kilka innych elementów, które poznasz później. Maluje też tło w kolorze `surface` z motywu.
- **`AppBar`** to pasek u góry ekranu. Jego `title` to zwykły widget, najczęściej `Text`.
- **`Center`** ustawia swoje dziecko na środku dostępnego miejsca.
- **`Padding`** dodaje pusty margines wokół dziecka. `EdgeInsets.all(24)` oznacza 24 piksele logiczne z każdej strony.
- **`Text`** wyświetla napis. `textAlign` mówi, jak wyrównać linie, gdy tekst się zawinie, a `style` podaje styl z motywu.

Zwróć uwagę na nazwy parametrów: `child` dla jednego dziecka, `children` dla listy, a w `Scaffold` nazwane miejsca (`appBar`, `body`). Każdy widget sam decyduje, ile dzieci przyjmuje i gdzie je umieszcza.

> **Na desktopie:** tytuł w `AppBar` na macOS jest wyśrodkowany, a na Linuksie wyrównany do lewej. `AppBar` sam wybiera to ustawienie na podstawie platformy (`centerTitle` domyślnie zależy od `Theme.of(context).platform`). W Chrome platformą jest system, na którym działa przeglądarka, więc ten sam build webowy wyśrodkuje tytuł na Macu, a na Linuksie nie. Jeśli chcesz jednego wyglądu wszędzie, ustaw `centerTitle: true` albo `false` jawnie.

## 2. Teksty zawsze przez `context.l10n`

Na ekranie powitania nie ma ani jednego napisu w cudzysłowie. Oba teksty pochodzą z plików ARB, tak jak ustaliliśmy w module 0.2. Powtórzmy ten rytuał, bo będziesz go wykonywać przy każdym nowym tekście.

**Krok 1.** Dopisz klucz z opisem do szablonu, czyli pliku polskiego. Klucze tego modułu zaczynają się od `widgety`, żeby nie zderzyły się z kluczami innych modułów.

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "widgetyTytulPowitania": "Widgety bezstanowe",
  "@widgetyTytulPowitania": {"description": "Tytuł paska aplikacji w przykładzie powitania (moduł 1.1)"},
  "widgetyPowitanie": "Każdy element tego ekranu to widget.",
  "@widgetyPowitanie": {"description": "Tekst na środku ekranu powitania (moduł 1.1)"},
```

**Krok 2.** Dopisz ten sam klucz do pliku angielskiego, już bez opisu.

Dopisz do `lib/l10n/app_en.arb`:

```json
  "widgetyTytulPowitania": "Stateless widgets",
  "widgetyPowitanie": "Every element of this screen is a widget.",
```

**Krok 3.** Wygeneruj klasę `AppLocalizations` na nowo. Robią to `flutter pub get`, `flutter run` i `flutter build`. Od tej chwili w kodzie masz getter `context.l10n.widgetyPowitanie`.

> **Pułapka:** `flutter analyze` nie generuje lokalizacji. Jeśli dopiszesz klucz do ARB i od razu uruchomisz analizę, dostaniesz błąd `The getter 'widgetyPowitanie' isn't defined for the type 'AppLocalizations'`, choć klucz w pliku jest. Najpierw `flutter pub get`, potem analiza. Edytor zwykle sam uruchamia `pub get` po zapisaniu ARB, ale nie zawsze.

> **Pułapka:** jeśli zapomnisz o kroku 2, nic się nie wysypie. `flutter pub get` wypisze tylko ostrzeżenie (tu dla dwóch brakujących kluczy):
>
> ```console
> "en": 2 untranslated message(s).
> To see a detailed report, use the untranslated-messages-file 
> option in the l10n.yaml file:
> ```
>
> a w wersji angielskiej pojawi się polski tekst z szablonu. Generator uzupełnia brakujące tłumaczenia tekstem z szablonu, więc aplikacja się kompiluje. Ten komunikat warto traktować jak błąd.

Sprawdź obie wersje językowe, przekazując język przy uruchomieniu:

```console
$ flutter run -d chrome -t lib/m1_1/powitanie.dart --dart-define=JEZYK=en
```

## 3. `BuildContext`: miejsce widgetu w drzewie

Metoda `build` dostaje parametr `context` typu `BuildContext`. To uchwyt do miejsca, w którym ten konkretny widget siedzi w drzewie. Technicznie jest to element, czyli obiekt z drugiego z trzech drzew, ten, który Flutter utworzył dla twojego widgetu.

Po co widgetowi jego miejsce w drzewie? Żeby mógł zapytać przodków o dane. Gdy piszesz:

```dart nocheck
    final teksty = Theme.of(context).textTheme;
```

Flutter idzie od twojego miejsca w górę drzewa i szuka najbliższego widgetu `Theme`. Ten, który tu znajdzie, wstawił `MaterialApp` w `AplikacjaPrzykladu` na podstawie `motyw(...)` z `lib/wspolne/motyw.dart`. Tak samo działa `context.l10n`: to skrót do `AppLocalizations.of(context)`, który szuka najbliższych lokalizacji wstawionych przez `MaterialApp`.

Z tego wynikają dwie praktyczne zasady:

1. **Kolory i style bierzesz z kontekstu, nie wpisujesz ich.** `Theme.of(context).colorScheme.primary` zamiast `Colors.blue`, `textTheme.headlineSmall` zamiast `TextStyle(fontSize: 24)`. Wtedy ten sam widget wygląda poprawnie w jasnym i ciemnym motywie, co zobaczysz za chwilę na wizytówce.
2. **Widget, który pyta o `Theme` albo `l10n`, zostaje przebudowany, gdy one się zmienią.** `Theme.of` i `AppLocalizations.of` rejestrują zależność. Zmiana motywu albo języka sama przebuduje wszystkie zależne widgety i nie musisz o tym pamiętać.

## 4. Kompozycja: wizytówka z trzech widgetów

Teraz coś większego: karta z imieniem, rolą i dwoma wierszami kontaktu. Zamiast pisać wszystko w jednym `build`, podzielimy ją na trzy klasy:

- `EkranWizytowki` to cały ekran ze `Scaffold` i paskiem,
- `Wizytowka` to karta z danymi, które dostaje przez konstruktor,
- `WierszKontaktu` to jeden wiersz z ikoną i tekstem, użyty dwa razy.

Plik ma kilkadziesiąt linii, więc najpierw omówimy go po kawałku, a pełną wersję znajdziesz na końcu sekcji.

Zacznijmy od klasy `Wizytowka`. Dane przychodzą przez konstruktor jako pola `final`. Imię, adres e-mail i telefon to dane, a nie teksty interfejsu, więc nie trafiają do ARB, tak jak nie tłumaczy się nazwiska. Rola („Programistka Fluttera”) jest już tekstem interfejsu, więc pochodzi z `context.l10n`.

```dart nocheck
class Wizytowka extends StatelessWidget {
  const Wizytowka({
    super.key,
    required this.imie,
    required this.email,
    required this.telefon,
  });

  final String imie;
  final String email;
  final String telefon;
```

Konstruktor wygląda jak każdy konstruktor Darta z parametrami nazwanymi i `required` (zobacz [Klasy i konstruktory](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/05-oop/01-classes-constructors.md) w tutorialu Darta). Parametr `super.key` przekazuje opcjonalny klucz do klasy bazowej. Klucze omówimy w module 1.4. Na razie wystarczy, że każdy publiczny widget go przyjmuje, a lint `use_key_in_widget_constructors` o tym przypomina.

Metoda `build` składa kartę. `Card` rysuje zaokrąglone tło z cieniem w kolorach z motywu, `Padding` odsuwa treść od krawędzi, a `Column` ustawia dzieci jedno pod drugim. `Column` i `Row` dokładnie poznasz w następnym module. Tu wystarczy wiedzieć, że `mainAxisSize: MainAxisSize.min` każe kolumnie być tak wysoką jak jej zawartość, a `CrossAxisAlignment.start` wyrównuje dzieci do lewej.

```dart nocheck
  @override
  Widget build(BuildContext context) {
    final motyw = Theme.of(context);
    return Card(
      child: Padding(
        padding: const EdgeInsets.all(24),
        child: Column(
          mainAxisSize: MainAxisSize.min,
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Text(imie, style: motyw.textTheme.headlineSmall),
            Text(
              context.l10n.widgetyRola,
              style: motyw.textTheme.titleMedium?.copyWith(
                color: motyw.colorScheme.primary,
              ),
            ),
            const SizedBox(height: 16),
            WierszKontaktu(ikona: Icons.email_outlined, tekst: email),
            WierszKontaktu(ikona: Icons.phone_outlined, tekst: telefon),
          ],
        ),
      ),
    );
  }
```

Rola ma styl `titleMedium` z motywu, a w nim podmieniony tylko kolor. `copyWith` tworzy kopię stylu z jedną zmienioną właściwością, więc rozmiar i krój nadal pochodzą z motywu. Znak `?.` jest potrzebny, bo style w `TextTheme` są typu `TextStyle?`. `SizedBox(height: 16)` to po prostu pusta przestrzeń między rolą a kontaktami.

Ostatni klocek to `WierszKontaktu`. Dostaje ikonę (`IconData`, czyli identyfikator znaku z fontu ikon, na przykład `Icons.email_outlined`) i tekst, a buduje z nich wiersz. Widget `Icon` rysuje ikonę w kolorze `primary`.

```dart nocheck
  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.symmetric(vertical: 4),
      child: Row(
        mainAxisSize: MainAxisSize.min,
        children: [
          Icon(ikona, color: Theme.of(context).colorScheme.primary),
          const SizedBox(width: 12),
          Text(tekst),
        ],
      ),
    );
  }
```

Wiersz występuje w karcie dwa razy z różnymi danymi. Gdyby trzeba było zmienić odstęp między ikoną a tekstem, robisz to w jednym miejscu. To jest właśnie kompozycja: małe widgety z parametrami, złożone w większe.

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "widgetyTytulWizytowki": "Wizytówka",
  "@widgetyTytulWizytowki": {"description": "Tytuł paska aplikacji w przykładzie wizytówki (moduł 1.1)"},
  "widgetyRola": "Programistka Fluttera",
  "@widgetyRola": {"description": "Rola zawodowa pokazana pod imieniem na wizytówce (moduł 1.1)"},
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "widgetyTytulWizytowki": "Business card",
  "widgetyRola": "Flutter developer",
```

<details><summary>Pełny plik: <code>lib/m1_1/wizytowka.dart</code> (87 linii)</summary>

```dart
// plik: lib/m1_1/wizytowka.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranWizytowki()));

class EkranWizytowki extends StatelessWidget {
  const EkranWizytowki({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.widgetyTytulWizytowki)),
      body: const Center(
        child: Wizytowka(
          imie: 'Ada Lovelace',
          email: 'ada@example.com',
          telefon: '+48 600 100 200',
        ),
      ),
    );
  }
}

/// Karta z imieniem, rolą i danymi kontaktowymi.
class Wizytowka extends StatelessWidget {
  const Wizytowka({
    super.key,
    required this.imie,
    required this.email,
    required this.telefon,
  });

  final String imie;
  final String email;
  final String telefon;

  @override
  Widget build(BuildContext context) {
    final motyw = Theme.of(context);
    return Card(
      child: Padding(
        padding: const EdgeInsets.all(24),
        child: Column(
          mainAxisSize: MainAxisSize.min,
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Text(imie, style: motyw.textTheme.headlineSmall),
            Text(
              context.l10n.widgetyRola,
              style: motyw.textTheme.titleMedium?.copyWith(
                color: motyw.colorScheme.primary,
              ),
            ),
            const SizedBox(height: 16),
            WierszKontaktu(ikona: Icons.email_outlined, tekst: email),
            WierszKontaktu(ikona: Icons.phone_outlined, tekst: telefon),
          ],
        ),
      ),
    );
  }
}

/// Jeden wiersz: ikona i tekst obok niej.
class WierszKontaktu extends StatelessWidget {
  const WierszKontaktu({super.key, required this.ikona, required this.tekst});

  final IconData ikona;
  final String tekst;

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.symmetric(vertical: 4),
      child: Row(
        mainAxisSize: MainAxisSize.min,
        children: [
          Icon(ikona, color: Theme.of(context).colorScheme.primary),
          const SizedBox(width: 12),
          Text(tekst),
        ],
      ),
    );
  }
}
```

</details>

```console
$ flutter run -d chrome -t lib/m1_1/wizytowka.dart
```

![Wizytówka w jasnym motywie, po polsku](img/m1_1_wizytowka.png)

Na środku jasnego tła stoi karta: imię dużą czcionką, pod nim rola w kolorze `primary` (niebieskim, wyliczonym z koloru źródłowego motywu) i dwa wiersze z ikonami w tym samym kolorze. Karta jest dokładnie tak szeroka jak najdłuższy wiersz, bo zarówno kolumna, jak i wiersze mają `MainAxisSize.min`.

Teraz ten sam kod uruchomiony z `--dart-define=JEZYK=en --dart-define=MOTYW=ciemny`:

![Wizytówka w ciemnym motywie, po angielsku](img/m1_1_wizytowka_en_ciemny.png)

Zmieniły się tytuł, rola, tło, kolor karty i odcień `primary`, który w ciemnym motywie jest jaśniejszy, żeby był czytelny. W kodzie wizytówki nie zmieniła się ani jedna linia. To jest powód obu zasad z modułu 0.2: gdyby rola miała `color: Colors.blue`, a tytuł byłby wpisany po polsku, ten zrzut wyglądałby źle w dwóch miejscach.

## 5. `const`: widget, którego nie trzeba budować drugi raz

W kodzie wizytówki słowo `const` pojawia się w kilku miejscach: przed `EdgeInsets.all(24)`, przed `SizedBox(height: 16)` i przed `Center` w ekranie:

```dart nocheck
      body: const Center(
        child: Wizytowka(
          imie: 'Ada Lovelace',
          email: 'ada@example.com',
          telefon: '+48 600 100 200',
        ),
      ),
```

Z tutorialu Darta wiesz, że `const` tworzy obiekt w czasie kompilacji, a dwa identyczne wyrażenia `const` dają ten sam obiekt. Flutter wykorzystuje to przy przebudowie. Gdy rodzic buduje się ponownie, Flutter porównuje stare dziecko z nowym. Jeśli to dokładnie ten sam obiekt (`identical`), wie, że opis się nie zmienił, i w ogóle nie wywołuje `build` tego dziecka ani niczego poniżej. Widget utworzony bez `const` jest przy każdej przebudowie nowym obiektem, więc Flutter musi go zbudować ponownie, nawet gdy wszystkie pola mają te same wartości.

Różnica jest mierzalna. Gdy rodzic przebudował się dwa razy, dziecko z `const` miało `build` wywołane raz (przy pierwszym zbudowaniu), a to samo dziecko bez `const` trzy razy. Przebudowę rodzica wywołasz sam w module 1.4, gdy poznasz `setState`.

`const` przed `Center` działa na całe wyrażenie, więc `Wizytowka` w środku też jest stała. Dlatego jej konstruktor musi być `const`, a wszystkie argumenty muszą być stałymi. Napisy w cudzysłowie są stałymi, więc to się kompiluje.

Jedno zastrzeżenie: `const` chroni tylko przed przebudową z powodu rodzica. `Wizytowka` czyta `Theme.of(context)` i `context.l10n`, więc gdy zmieni się motyw albo język, Flutter przebuduje ją i tak. Właśnie tego chcesz.

> **Pułapka:** tekstu z `context.l10n` nie da się użyć w `const`. Gdy w `Wizytowka.build` dopiszesz `const` przed tekstem roli:
>
> ```dart nocheck
>             // ❌ BŁĄD KOMPILACJI
>             const Text(
>               context.l10n.widgetyRola,
> ```
>
> analizator zgłosi:
>
> ```console
> $ flutter analyze
>   error • Invalid constant value • lib/m1_1/wizytowka.dart:51:15 • invalid_constant
> ```
>
> Kod się nie skompiluje, bo wartość `context.l10n.widgetyRola` powstaje dopiero w trakcie działania programu, zależnie od języka. Dlatego w tym tutorialu `Text` z tłumaczeniem nigdy nie jest `const`, a `const SizedBox`, `const EdgeInsets` i `const Icon(Icons.search)` są nim bardzo często.

Skąd wiedzieć, gdzie wstawić `const`? Analizator zgłasza błąd tylko wtedy, gdy `const` jest niedozwolone, a nie wtedy, gdy go brakuje. Reguły `prefer_const_constructors` i pokrewne usunięto z zestawu `flutter_lints` w wersji 5.0, więc domyślny projekt o brakującym `const` milczy. Możesz je włączyć w `analysis_options.yaml` w sekcji `linter: rules:`. Wtedy `dart fix --apply` dopisze brakujące `const` za ciebie. Wpływ pojedynczego `const` na wydajność jest niewielki, ale nawyk pisania go przy stałych widgetach nic nie kosztuje.

## 6. Klasy zamiast metod pomocniczych

Gdy `build` robi się długi, pierwszy odruch to wydzielić kawałek do metody:

```dart nocheck
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.widgetyTytulPowitania)),
      body: Center(child: _naglowek(context)),
    );
  }

  Widget _naglowek(BuildContext context) {
    final motyw = Theme.of(context);
    return Padding(
```

To działa i kod jest czytelniejszy niż jeden długi `build`. We Flutterze lepiej jednak wydzielić taki fragment do osobnej klasy, tak jak zrobiliśmy z `WierszKontaktu`. Są trzy powody.

1. **Klasa może być `const`, a wynik metody nie.** Metoda tworzy nowe widgety przy każdym wywołaniu `build` rodzica, więc Flutter zawsze buduje je ponownie. Klasa z konstruktorem `const` jest pomijana, gdy się nie zmieniła (sekcja 5).
2. **Klasa ma własne miejsce w drzewie.** Dostaje własny `BuildContext` i jest widoczna jako osobny węzeł w narzędziach (Flutter Inspector) i w komunikatach błędów. W module 1.2 zobaczysz komunikat o błędzie układu, w którym ścieżka do zepsutego widgetu brzmi `Row ← WierszWiadomosci ← Padding ← …`. Gdyby wiersz był metodą, jego nazwy w tej ścieżce by nie było.
3. **Klasę da się użyć i przetestować osobno.** `WierszKontaktu` możesz wstawić w innym ekranie albo znaleźć w teście przez `find.byType(WierszKontaktu)`. Metoda prywatna jest uwięziona w klasie, w której ją napisałeś.

Reguła praktyczna: metoda pomocnicza jest w porządku dla czegoś, co nie jest widgetem (na przykład dla obliczenia wartości). Fragment drzewa widgetów wydzielaj do klasy. Zamiana metody na klasę zajmuje minutę, co przećwiczysz w ćwiczeniu 3.

## Ćwiczenia

1. Dodaj do wizytówki trzeci wiersz kontaktu z miastem (ikona `Icons.location_on_outlined`). Nazwa miasta ma się zmieniać z językiem: „Londyn” po polsku, „London” po angielsku.

   <details><summary>Rozwiązanie referencyjne</summary>

   Nazwa miasta jest tekstem, który się tłumaczy, więc trafia do ARB, inaczej niż imię czy e-mail.

   Dopisz do `lib/l10n/app_pl.arb`:

   ```json
     "widgetyMiasto": "Londyn",
     "@widgetyMiasto": {"description": "Miasto na wizytówce, ćwiczenie 1 (moduł 1.1)"},
   ```

   Dopisz do `lib/l10n/app_en.arb`:

   ```json
     "widgetyMiasto": "London",
   ```

   W `Wizytowka.build` dopisz trzeci wiersz. Nie może być `const`, bo tekst pochodzi z `context.l10n`:

   ```diff
                WierszKontaktu(ikona: Icons.email_outlined, tekst: email),
                WierszKontaktu(ikona: Icons.phone_outlined, tekst: telefon),
   +            WierszKontaktu(
   +              ikona: Icons.location_on_outlined,
   +              tekst: context.l10n.widgetyMiasto,
   +            ),
              ],
   ```

   Po `flutter pub get` i uruchomieniu z `--dart-define=JEZYK=en` zobaczysz „London”.

   </details>

2. Dlaczego `const Center(child: Wizytowka(imie: 'Ada Lovelace', …))` się kompiluje, choć `Wizytowka` w środku używa `context.l10n`, a `const Text(context.l10n.widgetyRola)` się nie kompiluje?

   <details><summary>Odpowiedź</summary>

   `const` dotyczy argumentów konstruktora, a nie tego, co widget zrobi później w `build`. Argumenty `Wizytowka` to trzy literały napisowe, czyli stałe, więc obiekt `Wizytowka` można utworzyć w czasie kompilacji. `context.l10n` jest wywoływane dopiero w `build`, w trakcie działania programu. W `const Text(context.l10n.widgetyRola)` argumentem konstruktora jest wartość znana dopiero w trakcie działania, więc stałej utworzyć się nie da.

   </details>

3. Przerób metodę `_naglowek` z sekcji 6 na klasę `Naglowek` z konstruktorem `const`. Pełny kod wyjściowy:

   ```dart nocheck
   class EkranZNaglowkiem extends StatelessWidget {
     const EkranZNaglowkiem({super.key});

     @override
     Widget build(BuildContext context) {
       return Scaffold(
         appBar: AppBar(title: Text(context.l10n.widgetyTytulPowitania)),
         body: Center(child: _naglowek(context)),
       );
     }

     Widget _naglowek(BuildContext context) {
       final motyw = Theme.of(context);
       return Padding(
         padding: const EdgeInsets.all(16),
         child: Row(
           mainAxisSize: MainAxisSize.min,
           children: [
             Icon(Icons.widgets_outlined, color: motyw.colorScheme.primary),
             const SizedBox(width: 8),
             Text(
               context.l10n.widgetyPowitanie,
               style: motyw.textTheme.titleLarge,
             ),
           ],
         ),
       );
     }
   }
   ```

   <details><summary>Rozwiązanie referencyjne</summary>

   Ciało metody przenosi się bez zmian do `build` nowej klasy. Parametr `context` metody zastępuje własny `context` widgetu. Wywołanie zmienia się na `const Naglowek()`, a dzięki temu `const` można dopisać przed `Center`:

   ```dart nocheck
   class EkranZNaglowkiem extends StatelessWidget {
     const EkranZNaglowkiem({super.key});

     @override
     Widget build(BuildContext context) {
       return Scaffold(
         appBar: AppBar(title: Text(context.l10n.widgetyTytulPowitania)),
         body: const Center(child: Naglowek()),
       );
     }
   }

   class Naglowek extends StatelessWidget {
     const Naglowek({super.key});

     @override
     Widget build(BuildContext context) {
       final motyw = Theme.of(context);
       return Padding(
         padding: const EdgeInsets.all(16),
         child: Row(
           mainAxisSize: MainAxisSize.min,
           children: [
             Icon(Icons.widgets_outlined, color: motyw.colorScheme.primary),
             const SizedBox(width: 8),
             Text(
               context.l10n.widgetyPowitanie,
               style: motyw.textTheme.titleLarge,
             ),
           ],
         ),
       );
     }
   }
   ```

   </details>

## Ściągawka

| Pojęcie | Co zapamiętać |
|---|---|
| `StatelessWidget` | Wygląd zależy tylko od parametrów konstruktora i otoczenia w drzewie. Pola `final`, konstruktor `const`, metoda `build`. |
| `build(BuildContext context)` | Zwraca opis interfejsu jako drzewo widgetów. Flutter wywołuje ją, kiedy chce, więc nie rób w niej nic poza budowaniem. |
| `BuildContext` | Miejsce widgetu w drzewie. Przez nie `Theme.of(context)` i `context.l10n` szukają danych u przodków. |
| `Scaffold` / `AppBar` | Szkielet ekranu Material (`appBar`, `body`) i pasek z tytułem. `centerTitle` domyślnie zależy od platformy. |
| `Center`, `Padding`, `SizedBox` | Środek, margines wewnętrzny (`EdgeInsets`), stały rozmiar albo odstęp. |
| `Text`, `Icon`, `Card` | Napis ze stylem z `textTheme`, ikona z `Icons.…`, karta w kolorach motywu. |
| Nowy tekst | Klucz z prefiksem modułu do `app_pl.arb` (z `@opisem`) i `app_en.arb`, `flutter pub get`, `context.l10n.klucz`. |
| Kolor i styl | `Theme.of(context).colorScheme.…`, `textTheme.…`, zmiany przez `copyWith`. Nigdy `Colors.…`. |
| `const` | Ten sam obiekt, więc Flutter pomija przebudowę dziecka. Niedozwolone z `context.l10n`. Lint `prefer_const_constructors` jest domyślnie wyłączony. |
| Klasa zamiast metody | Fragment drzewa wydzielaj do `StatelessWidget`: może być `const`, ma własny kontekst, widać go w Inspectorze i w błędach. |

## Podsumowanie

1. Widget to niezmienny opis fragmentu interfejsu. `StatelessWidget` buduje ten opis w `build` z parametrów konstruktora i z danych odczytanych przez `BuildContext`.
2. `BuildContext` to miejsce widgetu w drzewie. `Theme.of(context)` i `context.l10n` szukają motywu i tłumaczeń u przodków i rejestrują zależność, więc zmiana motywu lub języka sama przebudowuje zależne widgety.
3. Każdy tekst dodajesz w trzech krokach: klucz do obu plików ARB, `flutter pub get`, `context.l10n.klucz`. Brak tłumaczenia to tylko ostrzeżenie generatora, więc pilnuj go sam.
4. Ekran składasz z małych klas z parametrami (`Wizytowka`, `WierszKontaktu`), a nie z jednego długiego `build`.
5. `const` przed widgetem pozwala Flutterowi pominąć jego przebudowę, gdy przebudowuje się rodzic. Teksty z `context.l10n` nie mogą być `const`.
6. Fragmenty drzewa wydzielaj do klas, nie do metod: klasa może być `const`, ma własny kontekst i jest widoczna w narzędziach i komunikatach błędów.

W następnym module zajmiesz się tym, co do tej pory przemilczeliśmy: jak `Row` i `Column` rozkładają dzieci, skąd widget wie, ile ma miejsca, i co się dzieje, gdy miejsca brakuje.
