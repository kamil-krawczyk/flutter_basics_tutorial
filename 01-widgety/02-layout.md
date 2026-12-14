---
id: "1.2"
title: "Układ: Row, Column, Stack i ograniczenia"
difficulty: "beginner"
section: "01-widgety"
prerequisites:
  - "Widgety bezstanowe"
---

# 1.2 Układ: Row, Column, Stack i ograniczenia

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Widgety bezstanowe](01-widgety-bezstanowe.md)
- **Cele nauki:**
  1. Układać widgety w wierszu i kolumnie (`Row`, `Column`) i wyrównywać je wzdłuż obu osi
  2. Dzielić wolne miejsce między dzieci przez `Expanded` i `Flexible` i rozumieć różnicę między nimi
  3. Nakładać widgety warstwami przez `Stack` i `Positioned`
  4. Rozumieć zasadę „ograniczenia idą w dół, rozmiary w górę, rodzic ustala pozycję” i przewidywać na jej podstawie rozmiar widgetu
  5. Rozpoznawać błąd przepełnienia (żółto-czarne pasy), czytać jego komunikat i naprawiać go
  6. Wybierać między `Container` a widgetami o jednym zadaniu i oglądać układ przez `debugPaintSizeEnabled`

---

W module 1.1 użyłeś `Row` i `Column`, nie wnikając, jak działają. Wizytówka wyglądała dobrze, bo wszystko się mieściło. W prawdziwej aplikacji teksty bywają dłuższe, okno desktopowe użytkownik zwęża myszą, a tłumaczenie angielskie ma inną długość niż polskie. Wtedy układ, który „jakoś działał”, nagle pokazuje żółto-czarne pasy.

Ten moduł wyjaśnia, jak Flutter ustala rozmiar i położenie każdego widgetu. Zaczniesz od wyrównywania w wierszu i kolumnie, potem podzielisz miejsce przez `Expanded` i `Flexible`, nałożysz warstwy przez `Stack`, a na koniec poznasz jedną zasadę, z której to wszystko wynika. Dzięki niej zepsujesz i naprawisz wiersz wiadomości tak, jak naprawia się go w prawdziwym projekcie.

## 1. `Row` i `Column`: oś główna i poprzeczna

`Row` ustawia dzieci obok siebie, od lewej do prawej. `Column` ustawia je jedno pod drugim. Oba są odmianami tego samego widgetu `Flex` i mają te same parametry, tylko w innym kierunku. Dlatego mówi się o dwóch osiach, a nie o „poziomie” i „pionie”:

- **oś główna** to kierunek, w którym układane są dzieci: poziomo w `Row`, pionowo w `Column`,
- **oś poprzeczna** jest do niej prostopadła: pionowo w `Row`, poziomo w `Column`.

`mainAxisAlignment` mówi, co zrobić z wolnym miejscem na osi głównej, a `crossAxisAlignment` jak wyrównać dzieci na osi poprzecznej. Najłatwiej zrozumieć to, widząc wszystkie wartości naraz. Poniższy przykład rysuje sześć wierszy, każdy z trzema kafelkami i inną wartością `MainAxisAlignment`.

Przykład ma trzy klasy. `EkranOsi` przechodzi pętlą `for` po `MainAxisAlignment.values` (wszystkie wartości wyliczenia) i dla każdej tworzy `PrzykladWyrownania`:

```dart nocheck
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: [
            for (final wyrownanie in MainAxisAlignment.values)
              PrzykladWyrownania(wyrownanie: wyrownanie),
          ],
        ),
```

`CrossAxisAlignment.stretch` w kolumnie rozciąga każde dziecko na całą szerokość. Bez tego wiersze z kafelkami miałyby tylko szerokość swoich kafelków i nie byłoby widać, gdzie jest wolne miejsce.

`PrzykladWyrownania` rysuje podpis i wiersz w ramce. Podpis to `wyrownanie.name`, czyli nazwa wartości z API (`start`, `spaceBetween`). To jedyny w tym module tekst spoza ARB: nazwy z kodu Fluttera się nie tłumaczy, tak jak nie tłumaczy się nazw własnych. Ramkę rysuje `DecoratedBox` z kolorem `outlineVariant` z motywu:

```dart nocheck
          DecoratedBox(
            decoration: BoxDecoration(
              border: Border.all(color: motyw.colorScheme.outlineVariant),
            ),
            child: Row(
              mainAxisAlignment: wyrownanie,
              children: const [Kafelek(), Kafelek(), Kafelek()],
            ),
          ),
```

`Kafelek` to prostokąt 48 × 32 w kolorze `primary` z odstępem 4 dookoła. `SizedBox` nadaje mu rozmiar, a `ColoredBox` maluje tło.

<details><summary>Pełny plik: <code>lib/m1_2/osie.dart</code> (74 linie)</summary>

```dart
// plik: lib/m1_2/osie.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranOsi()));

class EkranOsi extends StatelessWidget {
  const EkranOsi({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.ukladTytulOsi)),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: [
            for (final wyrownanie in MainAxisAlignment.values)
              PrzykladWyrownania(wyrownanie: wyrownanie),
          ],
        ),
      ),
    );
  }
}

/// Podpis z nazwą wartości i wiersz trzech kafelków wyrównany według niej.
class PrzykladWyrownania extends StatelessWidget {
  const PrzykladWyrownania({super.key, required this.wyrownanie});

  final MainAxisAlignment wyrownanie;

  @override
  Widget build(BuildContext context) {
    final motyw = Theme.of(context);
    return Padding(
      padding: const EdgeInsets.only(bottom: 8),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          // Nazwa wartości z API, a nie tekst dla użytkownika.
          Text(wyrownanie.name, style: motyw.textTheme.labelLarge),
          DecoratedBox(
            decoration: BoxDecoration(
              border: Border.all(color: motyw.colorScheme.outlineVariant),
            ),
            child: Row(
              mainAxisAlignment: wyrownanie,
              children: const [Kafelek(), Kafelek(), Kafelek()],
            ),
          ),
        ],
      ),
    );
  }
}

class Kafelek extends StatelessWidget {
  const Kafelek({super.key});

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.all(4),
      child: SizedBox(
        width: 48,
        height: 32,
        child: ColoredBox(color: Theme.of(context).colorScheme.primary),
      ),
    );
  }
}
```

</details>

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "ukladTytulOsi": "Wyrównanie wzdłuż osi głównej",
  "@ukladTytulOsi": {"description": "Tytuł ekranu z wartościami MainAxisAlignment (moduł 1.2)"},
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "ukladTytulOsi": "Alignment along the main axis",
```

```console
$ flutter run -d chrome -t lib/m1_2/osie.dart
```

![Sześć wartości MainAxisAlignment](img/m1_2_osie.png)

Każdy wiersz ma tę samą szerokość i te same trzy kafelki. Różni się tylko tym, gdzie trafia wolne miejsce:

- `start`, `end`, `center` zbijają kafelki razem i wolne miejsce zostawiają za nimi, przed nimi albo po obu stronach,
- `spaceBetween` rozdziela wolne miejsce tylko między kafelkami, więc skrajne dotykają krawędzi,
- `spaceAround` daje każdemu kafelkowi tyle samo miejsca z obu stron, więc przy krawędziach odstęp jest o połowę mniejszy niż między kafelkami,
- `spaceEvenly` robi wszystkie odstępy równe, łącznie z tymi przy krawędziach.

`CrossAxisAlignment` ma wartości `start`, `end`, `center` (domyślna), `stretch` i `baseline`. Ta ostatnia wyrównuje teksty o różnych rozmiarach do linii bazowej pisma. Wymaga podania `textBaseline`.

Uwaga: `start` nie zawsze znaczy „lewo”. W `Row` kierunek wyznacza `Directionality` z otoczenia, a `MaterialApp` ustawia ją według języka. Dla języków pisanych od prawej do lewej (arabski, hebrajski) `start` to prawa krawędź. Dlatego używa się `start` i `end`, a nie „lewo” i „prawo”, i ta sama aplikacja działa w obu kierunkach.

## 2. `Expanded` i `Flexible`: jak podzielić miejsce

`MainAxisAlignment` rozdziela wolne miejsce na odstępy. Często chcesz czegoś innego: żeby to dziecko urosło i zajęło wolne miejsce. Do tego służą `Expanded` i `Flexible`. Owijasz nimi dziecko `Row` albo `Column`, a wiersz dzieli między nie to, co zostało po pozostałych dzieciach.

Parametr `flex` (domyślnie 1) to waga przy podziale. Dwa dzieci z `flex: 2` i `flex: 1` dostają odpowiednio dwie trzecie i jedną trzecią wolnego miejsca.

Różnica między nimi jest jedna:

- **`Expanded`** zmusza dziecko, żeby zajęło dokładnie przydzieloną część,
- **`Flexible`** pozwala dziecku zająć najwyżej przydzieloną część, więc może być mniejsze.

W poniższym przykładzie oba wiersze mają po dwa paski. W pierwszym oba są w `Expanded` z wagami 2 i 1. W drugim pierwszy pasek chce mieć 120 pikseli i stoi we `Flexible`, a drugi jest w `Expanded`:

```dart nocheck
            Row(
              children: [
                Expanded(flex: 2, child: Pasek(kolor: kolory.primary)),
                Expanded(child: Pasek(kolor: kolory.tertiary)),
              ],
            ),
```

```dart nocheck
            Row(
              children: [
                Flexible(child: Pasek(kolor: kolory.primary, szerokosc: 120)),
                Expanded(child: Pasek(kolor: kolory.tertiary)),
              ],
            ),
```

`Pasek` to `SizedBox` o wysokości 40. Bez podanej szerokości ma `width: double.infinity`, czyli „tyle, ile się da”.

```dart
// plik: lib/m1_2/proporcje.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranProporcji()));

class EkranProporcji extends StatelessWidget {
  const EkranProporcji({super.key});

  @override
  Widget build(BuildContext context) {
    final kolory = Theme.of(context).colorScheme;
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.ukladTytulProporcji)),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Text(context.l10n.ukladOpisExpanded),
            const SizedBox(height: 8),
            Row(
              children: [
                Expanded(flex: 2, child: Pasek(kolor: kolory.primary)),
                Expanded(child: Pasek(kolor: kolory.tertiary)),
              ],
            ),
            const SizedBox(height: 24),
            Text(context.l10n.ukladOpisFlexible),
            const SizedBox(height: 8),
            Row(
              children: [
                Flexible(child: Pasek(kolor: kolory.primary, szerokosc: 120)),
                Expanded(child: Pasek(kolor: kolory.tertiary)),
              ],
            ),
          ],
        ),
      ),
    );
  }
}

/// Kolorowy pasek o wysokości 40. Bez [szerokosc] zajmuje, ile dostanie.
class Pasek extends StatelessWidget {
  const Pasek({super.key, required this.kolor, this.szerokosc});

  final Color kolor;
  final double? szerokosc;

  @override
  Widget build(BuildContext context) {
    return SizedBox(
      width: szerokosc ?? double.infinity,
      height: 40,
      child: ColoredBox(color: kolor),
    );
  }
}
```

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "ukladTytulProporcji": "Expanded i Flexible",
  "@ukladTytulProporcji": {"description": "Tytuł ekranu porównującego Expanded i Flexible (moduł 1.2)"},
  "ukladOpisExpanded": "Expanded z flex 2 i 1: miejsce dzielone w proporcji 2 : 1",
  "@ukladOpisExpanded": {"description": "Podpis nad wierszem z dwoma Expanded (moduł 1.2)"},
  "ukladOpisFlexible": "Flexible (120 px) i Expanded: Flexible nie musi zająć swojej połowy",
  "@ukladOpisFlexible": {"description": "Podpis nad wierszem z Flexible i Expanded (moduł 1.2)"},
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "ukladTytulProporcji": "Expanded and Flexible",
  "ukladOpisExpanded": "Expanded with flex 2 and 1: space split in a 2 : 1 ratio",
  "ukladOpisFlexible": "Flexible (120 px) and Expanded: Flexible does not have to fill its half",
```

### Jak to działa

W oknie szerokim na 900 pikseli, po odjęciu marginesów (2 × 16), wiersz ma 868 pikseli. W pierwszym wierszu paski mają około 578,7 i 289,3 piksela, czyli proporcję 2 : 1.

W drugim wierszu oba dzieci mają wagę 1, więc każde dostaje 434 piksele. `Expanded` musi zająć całe 434. `Flexible` pozwala paskowi zostać przy swoich 120 pikselach. Pozostałe 314 pikseli nie trafia do drugiego paska, tylko zostaje puste na końcu wiersza. To częste zaskoczenie: niewykorzystana część `Flexible` nie jest oddawana innym. Jeśli chcesz, żeby drugi pasek zajął całą resztę, pierwszy nie powinien być we `Flexible` w ogóle. Wtedy wiersz najpierw da mu jego 120 pikseli, a resztę odda `Expanded`.

`Flexible` przydaje się głównie dla tekstu, który ma się zmieścić, ale nie musi wypełniać miejsca. `Expanded` to typowy wybór dla elementu „zajmij, co zostało”: pola wyszukiwania na pasku, treści obok ikony, panelu obok menu.

> **Pułapka:** `Spacer()` to po prostu `Expanded` z pustym dzieckiem. `Row(children: [tytuł, Spacer(), ikony])` spycha ikony do prawej krawędzi. Jeśli jednak jakieś inne dziecko wiersza też jest w `Expanded`, `Spacer` dostaje tylko swoją część według wagi, a nie całe wolne miejsce.

## 3. `Stack` i `Positioned`: warstwy

`Row` i `Column` układają dzieci obok siebie. `Stack` kładzie je na sobie: pierwsze dziecko na spodzie, każde następne wyżej. Dzieci owinięte w `Positioned` przypinasz do krawędzi stosu odległościami `top`, `right`, `bottom`, `left`. Pozostałe dzieci `Stack` umieszcza w lewym górnym rogu (dokładniej według `alignment`, domyślnie `AlignmentDirectional.topStart`).

Przykład to okładka książki o rozmiarze 240 × 160 z trzema warstwami. Spodnia wypełnia cały stos. `Positioned.fill` to skrót od `Positioned(top: 0, right: 0, bottom: 0, left: 0)`:

```dart nocheck
          Positioned.fill(
            child: ColoredBox(
              color: kolory.primaryContainer,
              child: Icon(
                Icons.menu_book_outlined,
                size: 48,
                color: kolory.onPrimaryContainer,
              ),
            ),
          ),
```

Druga warstwa to etykieta „NOWOŚĆ” przypięta 8 pikseli od górnej i prawej krawędzi. Podano tylko `top` i `right`, więc szerokość i wysokość etykieta ustala sama, według tekstu:

```dart nocheck
          Positioned(
            top: 8,
            right: 8,
```

Trzecia warstwa to tytuł przy dolnej krawędzi. Ma podane i `left`, i `right`, więc jego szerokość jest wymuszona: 240 − 12 − 12 = 216 pikseli. Gdyby tytuł był dłuższy, zawinąłby się w tej szerokości:

```dart nocheck
          Positioned(
            left: 12,
            right: 12,
            bottom: 8,
```

Kolory są parami z motywu: `primaryContainer` z `onPrimaryContainer` i `tertiary` z `onTertiary`. Kolor „on…” jest zawsze dobrany tak, żeby był czytelny na swoim tle, w jasnym i ciemnym motywie.

<details><summary>Pełny plik: <code>lib/m1_2/okladka.dart</code> (80 linii)</summary>

```dart
// plik: lib/m1_2/okladka.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranOkladki()));

class EkranOkladki extends StatelessWidget {
  const EkranOkladki({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.ukladTytulOkladki)),
      body: const Center(child: Okladka()),
    );
  }
}

/// Kafel 240×160: tło z ikoną, a na nim dwie warstwy przypięte do krawędzi.
class Okladka extends StatelessWidget {
  const Okladka({super.key});

  @override
  Widget build(BuildContext context) {
    final motyw = Theme.of(context);
    final kolory = motyw.colorScheme;
    return SizedBox(
      width: 240,
      height: 160,
      child: Stack(
        children: [
          // Warstwa 1: wypełnia cały Stack.
          Positioned.fill(
            child: ColoredBox(
              color: kolory.primaryContainer,
              child: Icon(
                Icons.menu_book_outlined,
                size: 48,
                color: kolory.onPrimaryContainer,
              ),
            ),
          ),
          // Warstwa 2: etykieta w prawym górnym rogu.
          Positioned(
            top: 8,
            right: 8,
            child: DecoratedBox(
              decoration: BoxDecoration(
                color: kolory.tertiary,
                borderRadius: BorderRadius.circular(8),
              ),
              child: Padding(
                padding: const EdgeInsets.symmetric(horizontal: 8, vertical: 2),
                child: Text(
                  context.l10n.ukladEtykietaNowe,
                  style: motyw.textTheme.labelSmall?.copyWith(
                    color: kolory.onTertiary,
                  ),
                ),
              ),
            ),
          ),
          // Warstwa 3: tytuł przy dolnej krawędzi, od lewej do prawej.
          Positioned(
            left: 12,
            right: 12,
            bottom: 8,
            child: Text(
              context.l10n.ukladTytulKsiazki,
              style: motyw.textTheme.titleMedium?.copyWith(
                color: kolory.onPrimaryContainer,
              ),
            ),
          ),
        ],
      ),
    );
  }
}
```

</details>

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "ukladTytulOkladki": "Stack i Positioned",
  "@ukladTytulOkladki": {"description": "Tytuł ekranu z okładką zbudowaną ze Stack (moduł 1.2)"},
  "ukladEtykietaNowe": "NOWOŚĆ",
  "@ukladEtykietaNowe": {"description": "Etykieta w rogu okładki nowej książki (moduł 1.2)"},
  "ukladTytulKsiazki": "Flutter od podstaw",
  "@ukladTytulKsiazki": {"description": "Tytuł książki na okładce (moduł 1.2)"},
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "ukladTytulOkladki": "Stack and Positioned",
  "ukladEtykietaNowe": "NEW",
  "ukladTytulKsiazki": "Flutter from scratch",
```

Tytuł książki też trafia do ARB, bo w tej aplikacji to tekst interfejsu, a angielskie wydanie ma inny tytuł.

> **Pułapka:** `Stack` domyślnie przycina dzieci do swoich granic (`clipBehavior: Clip.hardEdge`). Etykieta z `top: -8`, która miała „wystawać” ponad okładkę, zostanie ucięta. Jeśli wystawanie jest zamierzone, ustaw `clipBehavior: Clip.none`. Do licznika na ikonie (np. liczby nieprzeczytanych wiadomości) nie musisz budować własnego stosu: Material ma widget `Badge`, który robi to samo przez `Stack` i `Positioned`.

## 4. Zasada układu: ograniczenia w dół, rozmiary w górę

Do tej pory podawałeś rozmiary (`SizedBox(width: 48)`, `Positioned(left: 12)`) i Flutter ich słuchał. Nie zawsze tak jest. Zobacz najprostszy możliwy przykład: kwadrat 200 × 200 jako cały ekran.

```dart
// plik: lib/m1_2/ograniczenia.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: Kwadrat()));

/// Chce mieć 200×200. Czy dostanie?
class Kwadrat extends StatelessWidget {
  const Kwadrat({super.key});

  @override
  Widget build(BuildContext context) {
    return SizedBox(
      width: 200,
      height: 200,
      child: ColoredBox(color: Theme.of(context).colorScheme.primary),
    );
  }
}
```

```console
$ flutter run -d chrome -t lib/m1_2/ograniczenia.dart
```

Zamiast kwadratu zobaczysz całe okno w kolorze `primary`. `SizedBox` dostał `width: 200` i zignorował to. Żeby zrozumieć dlaczego, trzeba znać zasadę, według której Flutter robi układ. Jest jedna i obowiązuje każdy widget:

1. **Ograniczenia idą w dół.** Rodzic mówi dziecku, jaki rozmiar jest dozwolony: najmniejszą i największą szerokość oraz najmniejszą i największą wysokość. To są `BoxConstraints`.
2. **Rozmiary idą w górę.** Dziecko wybiera swój rozmiar, ale musi on mieścić się w ograniczeniach. Wybór zgłasza rodzicowi.
3. **Rodzic ustala pozycję.** Dziecko nie wie, gdzie stoi. Rodzic, znając rozmiary dzieci, decyduje, gdzie je umieścić.

Ekran przykładu trafia do `MaterialApp` jako `home`, a ten wypełnia całe okno. Okno ma rozmiar, który ustalił użytkownik albo przeglądarka, i przekazuje go w dół jako **ciasne ograniczenia** (ang. *tight*): minimum równe maksimum, czyli „masz mieć dokładnie 900 × 600”. `SizedBox` chce 200 × 200, ale musi zmieścić się w ograniczeniach, więc dostaje 900 × 600. W ciasnych ograniczeniach dziecko nie ma wyboru.

Rozwiązanie to wstawić rodzica, który daje **luźne ograniczenia** (ang. *loose*): od zera do maksimum. Taki jest `Center`. Sam zajmuje całe okno, a dziecku mówi „możesz mieć od 0 do 900 × 600”. Wtedy `SizedBox` wybiera swoje 200 × 200, a `Center` stawia go na środku:

```diff
-void main() => runApp(const AplikacjaPrzykladu(ekran: Kwadrat()));
+void main() =>
+    runApp(const AplikacjaPrzykladu(ekran: Center(child: Kwadrat())));
```

Tak samo działają `Align`, `Scaffold` (treść w `body` dostaje luźne ograniczenia) i wszystkie widgety, które „ustawiają dziecko w jakimś miejscu”. Każdy z nich musi dawać luźne ograniczenia, bo inaczej nie byłoby czego ustawiać.

### Jak to działa: `Row` krok po kroku

Ta sama zasada tłumaczy, jak `Row` dzieli miejsce między dzieci. Poniżej jest wiersz wiadomości z następnej sekcji w oknie szerokim na 700 pikseli. Wiersz ma 668 pikseli szerokości (700 minus dwa marginesy po 16) i cztery dzieci: awatar, odstęp `SizedBox(width: 12)`, kolumnę z tekstami w `Expanded` i ikonę strzałki.

```mermaid
sequenceDiagram
    participant R as Row (szerokość do 668)
    participant A as CircleAvatar
    participant E as Expanded → Column
    Note over R: najpierw dzieci bez flex
    R->>A: szerokość 0…∞
    A-->>R: rozmiar 40 × 40
    Note over R: tak samo SizedBox (12) i Icon (24)
    Note over R: reszta: 668 − 40 − 12 − 24 = 592
    R->>E: szerokość dokładnie 592
    E-->>R: rozmiar 592 × wysokość dwóch linii
    Note over R: pozycje: awatar x = 0,<br/>kolumna x = 52, ikona x = 644
```

Najważniejsza linia to pierwsza strzałka. Dzieci bez `flex` dostają szerokość **nieograniczoną** (od 0 do nieskończoności). `Row` pyta je: „ile potrzebujesz?”, bo musi to wiedzieć, zanim podzieli resztę. Awatarowi to nie szkodzi, bo i tak chce 40 pikseli. Ale tekst zapytany „ile potrzebujesz?” przy nieograniczonej szerokości odpowiada: „tyle, ile ma całe zdanie w jednej linii”. Dokładnie to zobaczysz w następnej sekcji.

## 5. Przepełnienie: żółto-czarne pasy

Wiersz wiadomości to klasyczny element interfejsu: awatar, autor, podgląd treści i strzałka. Pierwsza wersja jest napisana tak, jak pisze się ją intuicyjnie, i zawiera błąd:

```dart
// plik: lib/m1_2/wiadomosc_przepelnienie.dart
// Ten przykład celowo zawiera błąd układu.
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranWiadomosci()));

class EkranWiadomosci extends StatelessWidget {
  const EkranWiadomosci({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.ukladTytulWiadomosci)),
      body: const Padding(
        padding: EdgeInsets.all(16),
        child: WierszWiadomosci(autor: 'Ada Lovelace', inicjaly: 'AL'),
      ),
    );
  }
}

class WierszWiadomosci extends StatelessWidget {
  const WierszWiadomosci({
    super.key,
    required this.autor,
    required this.inicjaly,
  });

  final String autor;
  final String inicjaly;

  @override
  Widget build(BuildContext context) {
    final teksty = Theme.of(context).textTheme;
    return Row(
      children: [
        CircleAvatar(child: Text(inicjaly)),
        const SizedBox(width: 12),
        Column(
          mainAxisSize: MainAxisSize.min,
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Text(autor, style: teksty.titleMedium),
            Text(context.l10n.ukladTrescWiadomosci),
          ],
        ),
        const Icon(Icons.chevron_right),
      ],
    );
  }
}
```

Inicjały `AL` i imię autora to nazwy własne, więc są danymi, nie tekstami z ARB. Treść wiadomości jest tekstem interfejsu i jest celowo długa.

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "ukladTytulWiadomosci": "Wiadomości",
  "@ukladTytulWiadomosci": {"description": "Tytuł ekranu z wierszem wiadomości (moduł 1.2)"},
  "ukladTrescWiadomosci": "Cześć! Przesyłam poprawioną wersję raportu kwartalnego. Zerknij proszę na rozdział trzeci, bo zmieniłam w nim wykresy i wnioski.",
  "@ukladTrescWiadomosci": {"description": "Długi podgląd treści wiadomości, celowo nie mieści się w wierszu (moduł 1.2)"},
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "ukladTytulWiadomosci": "Messages",
  "ukladTrescWiadomosci": "Hi! I'm sending the corrected version of the quarterly report. Please take a look at chapter three, because I changed the charts and conclusions there.",
```

Uruchom przykład w trybie debug (zwykłe `flutter run`) w oknie szerokim na 700 pikseli:

![Wiersz wiadomości z żółto-czarnym paskiem przepełnienia przy prawej krawędzi](img/m1_2_przepelnienie.png)

Tekst wychodzi poza prawą krawędź, strzałki nie widać, a przy krawędzi pojawił się żółto-czarny pasek z pionowym napisem `RIGHT OVERFLOWED BY 250 PIXELS`. Jednocześnie w konsoli (w terminalu `flutter run` albo w konsoli przeglądarki) pojawia się komunikat. Oto jego najważniejsza część z tego uruchomienia:

```console
══╡ EXCEPTION CAUGHT BY RENDERING LIBRARY ╞═════════════════════════════════════════════════════════
The following assertion was thrown during layout:
A RenderFlex overflowed by 250 pixels on the right.
…
The overflowing RenderFlex has an orientation of Axis.horizontal.
The edge of the RenderFlex that is overflowing has been marked in the rendering with a yellow and
black striped pattern. This is usually caused by the contents being too big for the RenderFlex.
Consider applying a flex factor (e.g. using an Expanded widget) to force the children of the
RenderFlex to fit within the available space instead of being sized to their natural size.
This is considered an error condition because it indicates that there is content that cannot be
seen. If the content is legitimately bigger than the available space, consider clipping it with a
ClipRect widget before putting it in the flex, or using a scrollable container rather than a Flex,
like a ListView.
The specific RenderFlex in question is: RenderFlex#486bf relayoutBoundary=up2 OVERFLOWING:
  creator: Row ← WierszWiadomosci ← Padding ← KeyedSubtree-[GlobalKey#0448c] ← _BodyBuilder ←
    MediaQuery ← LayoutId-[<_ScaffoldSlot.body>] ← CustomMultiChildLayout ← _ActionsScope ← Actions ←
    Builder ← DefaultTextStyle ← ⋯
  parentData: offset=Offset(16.0, 16.0) (can use size)
  constraints: BoxConstraints(0.0<=w<=668.0, 0.0<=h<=132.0)
  size: Size(668.0, 44.0)
```

Liczba pikseli zależy od szerokości okna i czcionki, reszta jest zawsze taka sama. W `flutter run` komunikat ma jeszcze, zaraz po pierwszym zdaniu, wskazanie miejsca w kodzie, na przykład `The relevant error-causing widget was: Row` z odnośnikiem do pliku i linii (`wiadomosc_przepelnienie.dart:37:12`). Większość IDE robi z niego klikalny link.

### Jak czytać ten komunikat

- **`RenderFlex`** to obiekt układu, który tworzą `Row` i `Column`. `overflowed by 250 pixels on the right` znaczy: dzieci potrzebują o 250 pikseli więcej, niż wiersz ma.
- **`creator: Row ← WierszWiadomosci ← Padding ← …`** to ścieżka od zepsutego widgetu w górę drzewa. Pierwsza twoja klasa na tej ścieżce (`WierszWiadomosci`) wskazuje, gdzie szukać. To jeden z powodów z modułu 1.1, żeby fragmenty interfejsu były klasami, a nie metodami: metody na tej ścieżce by nie było.
- **`constraints: BoxConstraints(0.0<=w<=668.0, …)`** to ograniczenia, które wiersz dostał od rodzica: najwyżej 668 pikseli szerokości.
- Sam komunikat podpowiada rozwiązanie: *Consider applying a flex factor (e.g. using an Expanded widget)*.

Przyczyna wynika wprost z diagramu z sekcji 4. Kolumna z tekstami nie ma `flex`, więc `Row` dał jej nieograniczoną szerokość i zapytał, ile potrzebuje. Tekst w nieograniczonej szerokości się nie zawija, więc kolumna odpowiedziała szerokością całego zdania w jednej linii. Suma szerokości dzieci przekroczyła 668 pikseli.

### Naprawa

Kolumna z tekstami ma zająć to, co zostało po awatarze i strzałce, a nie tyle, ile chce. To dokładnie zadanie `Expanded`. Gdy kolumna dostanie ciasną szerokość 592 pikseli, tekst musi się w niej zmieścić. Domyślnie by się zawinął, ale w podglądzie wiadomości chcemy jednej linii zakończonej wielokropkiem, stąd `maxLines: 1` i `overflow: TextOverflow.ellipsis`:

```diff
       children: [
         CircleAvatar(child: Text(inicjaly)),
         const SizedBox(width: 12),
-        Column(
-          mainAxisSize: MainAxisSize.min,
-          crossAxisAlignment: CrossAxisAlignment.start,
-          children: [
-            Text(autor, style: teksty.titleMedium),
-            Text(context.l10n.ukladTrescWiadomosci),
-          ],
+        Expanded(
+          child: Column(
+            mainAxisSize: MainAxisSize.min,
+            crossAxisAlignment: CrossAxisAlignment.start,
+            children: [
+              Text(autor, style: teksty.titleMedium),
+              Text(
+                context.l10n.ukladTrescWiadomosci,
+                maxLines: 1,
+                overflow: TextOverflow.ellipsis,
+              ),
+            ],
+          ),
         ),
         const Icon(Icons.chevron_right),
       ],
```

Zapisz poprawioną wersję jako `lib/m1_2/wiadomosc.dart` (pierwsza linia z komentarzem `// plik:` też się zmienia, a komentarz o celowym błędzie znika).

<details><summary>Pełny plik po zmianach: <code>lib/m1_2/wiadomosc.dart</code> (58 linii)</summary>

```dart
// plik: lib/m1_2/wiadomosc.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranWiadomosci()));

class EkranWiadomosci extends StatelessWidget {
  const EkranWiadomosci({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.ukladTytulWiadomosci)),
      body: const Padding(
        padding: EdgeInsets.all(16),
        child: WierszWiadomosci(autor: 'Ada Lovelace', inicjaly: 'AL'),
      ),
    );
  }
}

class WierszWiadomosci extends StatelessWidget {
  const WierszWiadomosci({
    super.key,
    required this.autor,
    required this.inicjaly,
  });

  final String autor;
  final String inicjaly;

  @override
  Widget build(BuildContext context) {
    final teksty = Theme.of(context).textTheme;
    return Row(
      children: [
        CircleAvatar(child: Text(inicjaly)),
        const SizedBox(width: 12),
        Expanded(
          child: Column(
            mainAxisSize: MainAxisSize.min,
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              Text(autor, style: teksty.titleMedium),
              Text(
                context.l10n.ukladTrescWiadomosci,
                maxLines: 1,
                overflow: TextOverflow.ellipsis,
              ),
            ],
          ),
        ),
        const Icon(Icons.chevron_right),
      ],
    );
  }
}
```

</details>

Teraz tekst kończy się wielokropkiem tuż przed strzałką, a strzałka stoi przy prawej krawędzi. Działa w każdej szerokości okna i w obu językach, bo nic nie zależy od długości tekstu.

`mainAxisSize: MainAxisSize.min` w kolumnie było potrzebne już w wersji z błędem. Kolumna domyślnie zajmuje całą dostępną wysokość (`MainAxisSize.max`), a `Scaffold` daje treści do dyspozycji całą wysokość okna pod paskiem. Bez `min` kolumna miałaby wysokość okna, a awatar (wyśrodkowany na osi poprzecznej wiersza) zjechałby na jej środek, daleko pod teksty.

> **Pułapka:** pasków nie ma w buildzie release. Żółto-czarne pasy i komunikat w konsoli to narzędzia trybu debug: rysuje je kod w `assert`, który kompilator usuwa z buildu release. Ten sam przykład zbudowany przez `flutter build web` (domyślnie release) wygląda tak, jakby tekst był po prostu ucięty przy prawej krawędzi, bez żadnego ostrzeżenia, a strzałki nadal nie widać. Dlatego układ sprawdzaj w `flutter run`, w wąskim oknie i w obu językach, zanim zbudujesz wersję do wydania. Testy widgetów (moduł 6.1) też wykrywają przepełnienie: zgłaszają je jako błąd testu.

## 6. `Container` i widgety o jednym zadaniu

W cudzym kodzie Fluttera bardzo często zobaczysz `Container`. W tym module nie było go ani razu i to celowo. `Container` to widget wygodny, który nie robi nic własnego. Jego `build` składa inne widgety zależnie od podanych parametrów: `padding` daje `Padding`, `color` daje `ColoredBox`, `decoration` daje `DecoratedBox`, `width` i `height` dają ograniczenia jak w `SizedBox`, `margin` daje drugi `Padding` na zewnątrz, `alignment` daje `Align`.

Przykład: `Container(padding: …, color: …, child: …)` buduje dokładnie `ColoredBox(color: …, child: Padding(padding: …, child: …))`.

Kiedy używać którego?

- Gdy potrzebujesz jednej rzeczy, użyj widgetu, który robi tę jedną rzecz: `Padding`, `SizedBox`, `ColoredBox`, `DecoratedBox`, `Align`. Kod mówi wprost, co się dzieje, a widgety z konstruktorem `const` (`SizedBox`, `Padding` ze stałym `EdgeInsets`) mogą być stałe.
- Gdy potrzebujesz kilku naraz (marginesu, tła z zaokrągleniem, wewnętrznego odstępu i stałej szerokości), `Container` oszczędza zagnieżdżania i jest w porządku.

Analizator pilnuje dwóch typowych nadużyć. Pusty `Container` z samym rozmiarem, jako odstęp, daje:

```console
info • Use a 'SizedBox' to add whitespace to a layout. Try using a 'SizedBox' rather than a 'Container' • … • sized_box_for_whitespace
```

a `Container` z samym `child` i bez żadnych parametrów:

```console
info • Unnecessary instance of 'Container'. Try removing the 'Container' (but not its children) from the widget tree • … • avoid_unnecessary_containers
```

> **Pułapka:** `Container` nie pozwala podać naraz `color` i `decoration`. Kończy się to asercją z komunikatem `Cannot provide both a color and a decoration.` Kolor tła z zaokrągleniem albo ramką podajesz wewnątrz dekoracji: `decoration: BoxDecoration(color: …, borderRadius: …)`, tak jak etykieta na okładce w sekcji 3.

## 7. Jak zobaczyć układ: `debugPaintSizeEnabled` i Flutter Inspector

Gdy układ nie wygląda tak, jak się spodziewasz, najszybciej jest go zobaczyć. Flutter potrafi narysować na ekranie granice każdego obiektu układu. Włącza to zmienna `debugPaintSizeEnabled` z biblioteki `rendering`, ustawiona przed `runApp`:

```dart
// plik: lib/m1_2/rysuj_rozmiary.dart
import 'package:flutter/rendering.dart';
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';
import 'wiadomosc.dart';

void main() {
  debugPaintSizeEnabled = true; // działa tylko w trybie debug
  runApp(const AplikacjaPrzykladu(ekran: EkranWiadomosci()));
}
```

Ten plik nie ma własnych widgetów. Uruchamia ekran z `wiadomosc.dart` z włączonym rysowaniem rozmiarów:

```console
$ flutter run -d chrome -t lib/m1_2/rysuj_rozmiary.dart
```

![Poprawiony wiersz wiadomości z narysowanymi granicami widgetów](img/m1_2_rysuj_rozmiary.png)

Każdy obiekt układu ma turkusową ramkę, odstępy (`Padding`) są zaznaczone niebieskim tłem, a strzałki i linie pokazują wyrównanie. Widać, że wiersz zajmuje całą szerokość między marginesami, kolumna z tekstami wypełnia miejsce aż do ikony, a podgląd kończy się wielokropkiem przed nią.

Nie musisz zmieniać kodu, żeby to włączyć. W terminalu z działającym `flutter run` naciśnij `p` (*Toggle the display of construction lines*). Drugie naciśnięcie wyłącza rysowanie. Tak jak pasy przepełnienia, działa to tylko w trybie debug.

Pełniejsze narzędzie to **Flutter Inspector** w DevTools. `flutter run` wypisuje przy starcie adres DevTools, a VS Code i IntelliJ mają Inspector wbudowany. Inspector pokazuje drzewo widgetów, a po kliknięciu widgetu jego ograniczenia, rozmiar i parametry. Dla `Row` i `Column` ma widok układu (*Layout Explorer*), w którym możesz zmieniać `mainAxisAlignment` czy `flex` i od razu widzieć efekt. Twoje klasy (`WierszWiadomosci`, `EkranWiadomosci`) są w tym drzewie osobnymi węzłami, a gdyby były metodami, nie byłoby ich tam.

## Ćwiczenia

1. Bez uruchamiania: jaki rozmiar i jakie położenie będzie miał `Kwadrat` z sekcji 4 w oknie 900 × 600, gdy ekranem będzie `Align(alignment: Alignment.bottomRight, child: Kwadrat())`? Potem sprawdź.

   <details><summary>Odpowiedź</summary>

   `Align`, tak jak `Center`, sam zajmuje całe okno (dostaje ciasne ograniczenia 900 × 600), a dziecku daje luźne: od 0 do 900 × 600. `Kwadrat` wybiera więc swoje 200 × 200, a `Align` stawia go w prawym dolnym rogu: lewy górny róg kwadratu jest w punkcie (700, 400).

   ```dart nocheck
   void main() => runApp(
     const AplikacjaPrzykladu(
       ekran: Align(alignment: Alignment.bottomRight, child: Kwadrat()),
     ),
   );
   ```

   </details>

2. W poprawionym `wiadomosc.dart` usuń z podglądu treści `maxLines: 1` i `overflow: TextOverflow.ellipsis`, zostawiając `Expanded`. Czy wróci błąd przepełnienia?

   <details><summary>Odpowiedź</summary>

   Nie. Kolumna nadal jest w `Expanded`, więc ma ciasną szerokość 592 pikseli (w oknie 700). Tekst w ograniczonej szerokości po prostu się zawija: podgląd zajmie dwie albo trzy linie, a wiersz urośnie w pionie. Przepełnienie brało się z nieograniczonej szerokości, a nie z długości tekstu. `maxLines` i `ellipsis` decydują już tylko o wyglądzie: jedna linia z wielokropkiem czy pełna treść.

   </details>

3. Zbuduj pasek narzędzi: ikona skrzynki (`Icons.inbox_outlined`), obok tytuł z klucza `ukladTytulWiadomosci`, a przy prawej krawędzi dwie ikony (`Icons.search` i `Icons.more_vert`) z odstępem 16 między nimi. Nie używaj `MainAxisAlignment`.

   <details><summary>Rozwiązanie referencyjne</summary>

   `Spacer` między tytułem a ikonami zajmuje całe wolne miejsce i spycha ikony do prawej. Z `MainAxisAlignment.spaceBetween` też by się udało, ale tylko przy dokładnie dwóch grupach. Z trzema elementami (ikona, tytuł, ikony) tytuł trafiłby na środek.

   ```dart nocheck
   class PasekNarzedzi extends StatelessWidget {
     const PasekNarzedzi({super.key});

     @override
     Widget build(BuildContext context) {
       return Row(
         children: [
           const Icon(Icons.inbox_outlined),
           const SizedBox(width: 12),
           Text(
             context.l10n.ukladTytulWiadomosci,
             style: Theme.of(context).textTheme.titleMedium,
           ),
           const Spacer(),
           const Icon(Icons.search),
           const SizedBox(width: 16),
           const Icon(Icons.more_vert),
         ],
       );
     }
   }
   ```

   </details>

## Ściągawka

| Pojęcie | Co zapamiętać |
|---|---|
| `Row` / `Column` | Dzieci obok siebie / jedno pod drugim. Oś główna to kierunek układania, oś poprzeczna jest prostopadła. |
| `mainAxisAlignment` | Gdzie trafia wolne miejsce na osi głównej: `start`, `end`, `center`, `spaceBetween`, `spaceAround`, `spaceEvenly`. |
| `crossAxisAlignment` | Wyrównanie na osi poprzecznej: `start`, `end`, `center` (domyślne), `stretch`, `baseline`. |
| `mainAxisSize` | `max` (domyślnie): zajmij całą oś główną. `min`: tyle, ile dzieci. |
| `Expanded` | Dziecko zajmuje dokładnie swoją część wolnego miejsca (według `flex`). |
| `Flexible` | Dziecko zajmuje najwyżej swoją część. Niewykorzystana reszta zostaje pusta. |
| `Spacer` | `Expanded` z pustym dzieckiem, spycha sąsiadów. |
| `Stack` / `Positioned` | Warstwy, pierwsze dziecko na spodzie. `Positioned` przypina do krawędzi, `Positioned.fill` wypełnia. Domyślnie przycina do granic. |
| Zasada układu | Ograniczenia w dół, rozmiary w górę, rodzic ustala pozycję. Ciasne ograniczenia nie zostawiają dziecku wyboru. |
| `Center`, `Align` | Dają dziecku luźne ograniczenia, więc `SizedBox` może mieć swój rozmiar. |
| Dzieci bez flex w `Row` | Dostają nieograniczoną szerokość. Tekst w nich się nie zawija. |
| Przepełnienie | `A RenderFlex overflowed by N pixels on the right.` Naprawa: `Expanded`/`Flexible` (+ `maxLines`, `TextOverflow.ellipsis`). Pasy tylko w debug. |
| `Container` | Skrót do `Padding` + `ColoredBox`/`DecoratedBox` + `SizedBox` + `Align`. Do jednej rzeczy użyj widgetu od tej jednej rzeczy. |
| Podgląd układu | `debugPaintSizeEnabled = true` albo `p` w `flutter run`. Flutter Inspector w DevTools. |

## Podsumowanie

1. `Row` i `Column` układają dzieci wzdłuż osi głównej. `mainAxisAlignment` rozdziela wolne miejsce, `crossAxisAlignment` wyrównuje na osi poprzecznej, a `start`/`end` zależą od kierunku pisma.
2. `Expanded` i `Flexible` dzielą wolne miejsce według `flex`. `Expanded` wymusza zajęcie całej części, `Flexible` pozwala na mniej, ale nie oddaje reszty innym.
3. `Stack` kładzie dzieci warstwami, a `Positioned` przypina je do krawędzi. Podanie dwóch przeciwległych krawędzi wymusza rozmiar.
4. Każdy układ wynika z jednej zasady: ograniczenia idą w dół, rozmiary w górę, rodzic ustala pozycję. Dlatego `SizedBox` w ciasnych ograniczeniach ignoruje swój rozmiar, a w `Center` go dostaje.
5. Przepełnienie w `Row` powstaje najczęściej dlatego, że dziecko bez `flex` dostało nieograniczoną szerokość. Komunikat mówi, o ile pikseli, pokazuje ścieżkę do twojej klasy i podpowiada `Expanded`. W release nie ma ani pasków, ani komunikatu.
6. `Container` to skrót łączący kilka prostszych widgetów. Do jednej rzeczy używaj widgetu od tej rzeczy, a układ oglądaj przez `debugPaintSizeEnabled` (`p` w `flutter run`) albo Flutter Inspector.

W następnym module treść przestanie się mieścić w oknie celowo: poznasz listy i przewijanie, a przy okazji błąd, który jest bratem przepełnienia, czyli nieograniczoną wysokość.
