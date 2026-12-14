---
id: "1.3"
title: "Listy i przewijanie"
difficulty: "beginner"
section: "01-widgety"
prerequisites:
  - "Widgety bezstanowe"
  - "Układ: Row, Column, Stack i ograniczenia"
---

# 1.3 Listy i przewijanie

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Widgety bezstanowe](01-widgety-bezstanowe.md), [Układ: Row, Column, Stack i ograniczenia](02-layout.md)
- **Cele nauki:**
  1. Wybierać między `SingleChildScrollView` a `ListView` w zależności od ilości treści
  2. Budować długie listy leniwie przez `ListView.builder` i rozumieć, co daje `itemExtent`
  3. Używać `ListView.separated`, `ListTile` i `GridView` z siatką dopasowaną do szerokości okna
  4. Wiedzieć, jak przewijanie działa na desktopie i w przeglądarce: pasek przewijania, kółko myszy, touchpad, przeciąganie
  5. Rozpoznawać błędy nieograniczonej wysokości (`Vertical viewport was given unbounded height`) i naprawiać je

---

W module 1.2 treść, która się nie mieściła, była błędem. Często jednak treści jest po prostu więcej niż okna: regulamin, lista kontaktów, tysiące wierszy z bazy danych. Wtedy trzeba ją przewijać, a w przypadku tysięcy wierszy także nie budować wszystkiego naraz.

W tym module zbudujesz cztery ekrany: przewijany tekst regulaminu, listę dziesięciu tysięcy pozycji, listę kontaktów z separatorami i siatkę ikon, która sama dopasowuje liczbę kolumn do szerokości okna. Na koniec zepsujesz listę w kolumnie i zobaczysz, że błąd „nieograniczonej wysokości” wynika z tej samej zasady układu co przepełnienie.

## 1. `SingleChildScrollView`: przewijanie małej treści

Najprostszy przypadek: ekran ma kilka elementów, które zwykle się mieszczą, ale w niskim oknie już nie. Owijasz wtedy całą treść w `SingleChildScrollView`. Jak mówi nazwa, ma ono jedno dziecko (najczęściej `Column`) i pozwala je przewijać, gdy jest wyższe niż dostępne miejsce.

Ekran regulaminu ma nagłówek i trzy akapity:

```dart
// plik: lib/m1_3/regulamin.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranRegulaminu()));

class EkranRegulaminu extends StatelessWidget {
  const EkranRegulaminu({super.key});

  @override
  Widget build(BuildContext context) {
    final l10n = context.l10n;
    final teksty = Theme.of(context).textTheme;
    return Scaffold(
      appBar: AppBar(title: Text(l10n.listaTytulRegulaminu)),
      body: SingleChildScrollView(
        padding: const EdgeInsets.all(24),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Text(l10n.listaRegulaminNaglowek, style: teksty.headlineSmall),
            const SizedBox(height: 16),
            Text(l10n.listaRegulaminAkapit1),
            const SizedBox(height: 12),
            Text(l10n.listaRegulaminAkapit2),
            const SizedBox(height: 12),
            Text(l10n.listaRegulaminAkapit3),
          ],
        ),
      ),
    );
  }
}
```

Dwa szczegóły w kodzie. `final l10n = context.l10n;` zapisuje tłumaczenia w zmiennej, bo używamy ich pięć razy. To nic nie zmienia w działaniu, tylko skraca kod. Parametr `padding` jest w samym `SingleChildScrollView`, a nie w `Padding` dookoła. Dzięki temu margines przewija się razem z treścią, a pasek przewijania stoi przy samej krawędzi okna, a nie 24 piksele od niej.

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "listaTytulRegulaminu": "Regulamin",
  "@listaTytulRegulaminu": {"description": "Tytuł ekranu z przewijanym tekstem regulaminu (moduł 1.3)"},
  "listaRegulaminNaglowek": "Zasady korzystania z aplikacji",
  "@listaRegulaminNaglowek": {"description": "Nagłówek nad akapitami regulaminu (moduł 1.3)"},
  "listaRegulaminAkapit1": "Aplikacja służy do nauki Fluttera. Możesz ją uruchamiać, zmieniać i rozbierać na części, ile tylko chcesz. Każdy przykład jest osobnym punktem wejścia, więc zepsucie jednego nie wpływa na pozostałe.",
  "@listaRegulaminAkapit1": {"description": "Pierwszy akapit regulaminu (moduł 1.3)"},
  "listaRegulaminAkapit2": "Teksty widoczne na ekranie pochodzą z plików ARB, a kolory z motywu. Jeśli zobaczysz w kodzie napis albo kolor wpisany na sztywno, potraktuj to jako błąd do poprawienia, a nie jako wzór do naśladowania.",
  "@listaRegulaminAkapit2": {"description": "Drugi akapit regulaminu (moduł 1.3)"},
  "listaRegulaminAkapit3": "Jeżeli okno jest niższe niż ten tekst, pojawia się pasek przewijania. Przewiń kółkiem myszy, gestem na touchpadzie albo przeciągnij suwak paska. Na tym ekranie wszystkie akapity powstają od razu, bo jest ich tylko kilka.",
  "@listaRegulaminAkapit3": {"description": "Trzeci akapit regulaminu (moduł 1.3)"},
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "listaTytulRegulaminu": "Terms of use",
  "listaRegulaminNaglowek": "Rules for using the app",
  "listaRegulaminAkapit1": "This app is for learning Flutter. You may run it, change it and take it apart as much as you like. Every example is a separate entry point, so breaking one does not affect the others.",
  "listaRegulaminAkapit2": "Texts visible on screen come from ARB files, and colors come from the theme. If you see a string or a color hard-coded in the code, treat it as a bug to fix, not as a pattern to follow.",
  "listaRegulaminAkapit3": "If the window is shorter than this text, a scroll bar appears. Scroll with the mouse wheel, swipe on the touchpad or drag the scroll bar thumb. On this screen all paragraphs are built at once, because there are only a few of them.",
```

Uruchom przykład i zmniejsz okno (albo kartę przeglądarki), aż tekst przestanie się mieścić:

```console
$ flutter run -d macos -t lib/m1_3/regulamin.dart
```

### Jak to działa

`SingleChildScrollView` odwraca to, co znasz z modułu 1.2. Zwykle rodzic daje dziecku najwyżej tyle wysokości, ile sam ma. Widget przewijany daje dziecku wysokość **nieograniczoną** wzdłuż kierunku przewijania i pyta: „ile potrzebujesz?”. Kolumna odpowiada sumą wysokości dzieci. Jeśli ta suma jest większa niż okno, różnicę można przewinąć.

Wynika z tego, że `SingleChildScrollView` buduje i układa **całą** treść od razu, także tę niewidoczną. Dla trzech akapitów to bez znaczenia. Dla tysiąca wierszy oznaczałoby zbudowanie tysiąca widgetów, z których widać dziesięć. Do tego służy `ListView`.

## 2. `ListView.builder`: lista, która buduje tylko to, co widać

`ListView` to przewijana lista. Ma kilka konstruktorów. Najprostszy, `ListView(children: [...])`, przyjmuje gotową listę widgetów i nie różni się wiele od `SingleChildScrollView` z kolumną, bo wszystkie dzieci i tak trzeba najpierw utworzyć. Właściwa siła `ListView` to konstruktor `ListView.builder`, w którym zamiast listy dzieci podajesz:

- `itemCount`, czyli liczbę pozycji,
- `itemBuilder`, czyli funkcję `(context, indeks)`, która buduje jedną pozycję.

Lista woła `itemBuilder` tylko dla pozycji, które są widoczne albo zaraz będą. Przewijasz w dół, więc buduje kolejne, a te, które zniknęły u góry, wyrzuca. Dzięki temu lista dziesięciu tysięcy pozycji jest tak samo lekka jak lista dwudziestu.

Każda pozycja to `ListTile`, gotowy wiersz listy z Material: ikona na początku (`leading`), tytuł (`title`) i opcjonalnie podtytuł (`subtitle`) oraz element na końcu (`trailing`). `ListTile` sam dobiera wysokość, odstępy i style tekstu z motywu. W `itemBuilder` jest też `debugPrint`, żeby było widać, kiedy lista buduje którą pozycję:

```dart
// plik: lib/m1_3/dluga_lista.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranDlugiejListy()));

class EkranDlugiejListy extends StatelessWidget {
  const EkranDlugiejListy({super.key});

  static const liczbaPozycji = 10000;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.listaTytulDlugiej)),
      body: ListView.builder(
        itemCount: liczbaPozycji,
        itemExtent: 56,
        itemBuilder: (context, indeks) {
          debugPrint('buduję pozycję $indeks');
          return ListTile(
            leading: const Icon(Icons.label_outline),
            title: Text(context.l10n.listaPozycja(indeks + 1)),
          );
        },
      ),
    );
  }
}
```

Tytuł pozycji zawiera numer, więc klucz ARB ma parametr. Nawiasy `{numer}` w tekście oznaczają miejsce na wartość, a sekcja `placeholders` w opisie podaje jej typ. Generator robi z takiego klucza metodę `listaPozycja(int numer)` zamiast gettera. Parametry, ich formatowanie i liczbę mnogą dokładnie omawia moduł [2.4 Języki](../02-wyglad/04-jezyki.md). Tutaj wystarczy prosty przypadek.

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "listaTytulDlugiej": "Dziesięć tysięcy pozycji",
  "@listaTytulDlugiej": {"description": "Tytuł ekranu z bardzo długą listą (moduł 1.3)"},
  "listaPozycja": "Pozycja {numer}",
  "@listaPozycja": {
    "description": "Tytuł jednej pozycji długiej listy (moduł 1.3)",
    "placeholders": {"numer": {"type": "int"}}
  },
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "listaTytulDlugiej": "Ten thousand items",
  "listaPozycja": "Item {numer}",
```

W pliku angielskim nie powtarzasz sekcji `placeholders`. Typ parametru pochodzi z szablonu.

Uruchom przykład w oknie wysokim na 600 pikseli i spójrz na konsolę:

```console
$ flutter run -d chrome -t lib/m1_3/dluga_lista.dart
```

```dart nocheck
// Przykładowe wyjście (zależy od wysokości okna):
// buduję pozycję 0
// buduję pozycję 1
// …
// buduję pozycję 14
```

Na desktopie każda linia ma jeszcze przedrostek `flutter: `. Z dziesięciu tysięcy pozycji zbudowanych zostało piętnaście. Gdy przewiniesz kółkiem myszy, w konsoli pojawią się kolejne numery, po kilka na każdy ruch kółka.

### Jak to działa

Skąd piętnaście? Lista ma do dyspozycji 600 − 56 = 544 piksele (56 zajmuje pasek aplikacji). To niecałe dziesięć pozycji po 56 pikseli. Lista buduje jednak także pozycje tuż poza ekranem, w **obszarze zapasu** (ang. *cache extent*), domyślnie 250 pikseli przed widocznym obszarem i za nim. Dzięki temu przy przewijaniu kolejna pozycja jest już gotowa, zanim się pojawi. 544 + 250 = 794 piksele, czyli 15 pozycji (od 0 do 14).

Zapas można zmienić parametrem `scrollCacheExtent`, na przykład `scrollCacheExtent: const ScrollCacheExtent.pixels(500)`. W starszych przykładach z internetu znajdziesz `cacheExtent: 500`. Ten parametr jest przestarzały od Fluttera 3.41.

**`itemExtent: 56`** mówi liście, że każda pozycja ma dokładnie 56 pikseli wysokości. To nie jest konieczne, bo lista umie zmierzyć pozycje sama, ale bardzo pomaga, gdy przewijanie skacze daleko. Lista ze stałą wysokością pozycji wie, że pozycja 5000 zaczyna się w punkcie 5000 × 56, i buduje tylko pozycje wokół niej. Lista bez `itemExtent` musi zbudować i zmierzyć po kolei wszystkie pozycje po drodze. Przy skoku z początku na pozycję 5000 (na przykład po przeciągnięciu suwaka paska przewijania) lista z `itemExtent` zbudowała 21 pozycji, a ta sama lista bez niego około pięciu tysięcy. Jeśli wszystkie pozycje mają tę samą wysokość, podawaj `itemExtent`. Jeśli wysokość jest wspólna, ale nie znasz jej z góry, użyj `prototypeItem`, czyli przykładowej pozycji, którą lista zmierzy raz.

> **Pułapka:** `itemBuilder` jest wołany wtedy, kiedy lista tego potrzebuje, także wielokrotnie dla tej samej pozycji (gdy wraca na ekran po przewinięciu). Nie rób w nim nic kosztownego ani nic, co ma skutki uboczne, na przykład pobierania danych z sieci. Ma tylko zbudować widget z danych, które już masz.

## 3. Przewijanie na desktopie i w przeglądarce

Przewijana lista działa bez żadnej konfiguracji, ale zachowuje się inaczej niż na telefonie. Warto wiedzieć, co dokładnie dostajesz.

**Pasek przewijania pojawia się sam.** `MaterialApp` używa `MaterialScrollBehavior`, który na macOS, Linuksie i Windowsie owija każdą listę przewijaną pionowo w widget `Scrollbar`. Na Androidzie i iOS tego nie robi. W przeglądarce platformą jest system, na którym działa Chrome, więc pasek też się pojawi. Domyślnie suwak pokazuje się podczas przewijania i po chwili znika. Możesz go chwycić myszą i przeciągnąć.

**Kółko myszy i touchpad przewijają.** Gest dwoma palcami na touchpadzie przewija płynnie, tak jak w innych aplikacjach.

**Przeciąganie myszą nie przewija.** Na telefonie listę przesuwa się palcem. Na desktopie wciśnięcie przycisku myszy na liście i przeciągnięcie nic nie robi. To celowe: `ScrollBehavior.dragDevices` domyślnie zawiera dotyk, rysik i touchpad, ale nie mysz, bo na desktopie przeciąganie myszą służy do zaznaczania i przeciągania elementów. Jeśli w jakimś miejscu chcesz przewijania przeciąganiem (na przykład w karuzeli obrazków), możesz to zmienić przez `ScrollConfiguration` z własnym `dragDevices`.

**Lista pozioma nie ma automatycznego paska.** `MaterialScrollBehavior` dodaje `Scrollbar` tylko listom pionowym. Kółko myszy przewija listę poziomą dopiero z wciśniętym klawiszem Shift (domyślne `pointerAxisModifiers` to lewy i prawy Shift). Jak to wygląda w praktyce, sprawdzisz w ćwiczeniu 2.

> **Na desktopie:** jeśli chcesz, żeby suwak był widoczny cały czas, owiń listę w `Scrollbar(thumbVisibility: true, …)` i podaj obu ten sam `ScrollController`. Kontrolery to obiekty ze stanem, więc tworzy się je w `StatefulWidget`. Poznasz je w module 1.4.

## 4. `ListView.separated` i `ListTile`: lista kontaktów

Między pozycjami listy często chcesz cienkiej linii. Dodawanie jej do każdej pozycji jest kłopotliwe, bo po ostatniej linii być nie powinno. `ListView.separated` ma osobną funkcję `separatorBuilder`, którą woła między pozycjami, więc separatorów jest zawsze o jeden mniej niż pozycji.

Dane kontaktów to stała lista rekordów (`(imie: …, email: …)`, zobacz [Rekordy i wzorce](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/07-records-patterns/01-records-patterns.md) w tutorialu Darta). Imiona i adresy to nazwy własne, więc nie trafiają do ARB.

```dart
// plik: lib/m1_3/kontakty.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranKontaktow()));

/// Dane przykładowe: imiona i adresy to nazwy własne, nie teksty interfejsu.
const kontakty = [
  (imie: 'Ada Lovelace', email: 'ada@example.com'),
  (imie: 'Alan Turing', email: 'alan@example.com'),
  (imie: 'Grace Hopper', email: 'grace@example.com'),
  (imie: 'Edsger Dijkstra', email: 'edsger@example.com'),
  (imie: 'Margaret Hamilton', email: 'margaret@example.com'),
  (imie: 'Donald Knuth', email: 'donald@example.com'),
  (imie: 'Barbara Liskov', email: 'barbara@example.com'),
  (imie: 'Niklaus Wirth', email: 'niklaus@example.com'),
];

class EkranKontaktow extends StatelessWidget {
  const EkranKontaktow({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.listaTytulKontaktow)),
      body: ListView.separated(
        itemCount: kontakty.length,
        itemBuilder: (context, indeks) {
          final kontakt = kontakty[indeks];
          return ListTile(
            leading: CircleAvatar(child: Text(kontakt.imie[0])),
            title: Text(kontakt.imie),
            subtitle: Text(kontakt.email),
            trailing: const Icon(Icons.chevron_right),
          );
        },
        separatorBuilder: (context, indeks) => const Divider(height: 1),
      ),
    );
  }
}
```

`CircleAvatar` pokazuje pierwszą literę imienia w kółku w kolorach motywu, `Divider(height: 1)` to linia o grubości jednego piksela bez dodatkowego odstępu nad i pod nią.

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "listaTytulKontaktow": "Kontakty",
  "@listaTytulKontaktow": {"description": "Tytuł ekranu z listą kontaktów (moduł 1.3)"},
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "listaTytulKontaktow": "Contacts",
```

![Lista kontaktów z awatarami, adresami i separatorami](img/m1_3_kontakty.png)

Każdy wiersz to jeden `ListTile`: awatar w miejscu `leading`, imię jako `title`, adres mniejszą, szarszą czcionką jako `subtitle` i strzałka jako `trailing`. Style tytułu i podtytułu pochodzą z motywu, nie podaliśmy żadnego. Linie między wierszami narysował `separatorBuilder`. Pod ostatnim kontaktem linii nie ma.

## 5. `GridView`: siatka, która dopasowuje się do okna

Na desktopie okno ma bardzo różne szerokości: od wąskiego panelu obok innej aplikacji po pełny ekran. Siatka o stałej liczbie kolumn wygląda wtedy źle w jednym albo drugim przypadku. `GridView.builder` z `SliverGridDelegateWithMaxCrossAxisExtent` rozwiązuje to inaczej: nie podajesz liczby kolumn, tylko największą szerokość kafla. Siatka sama wylicza, ile kolumn się zmieści.

`GridView.builder` działa leniwie tak jak `ListView.builder`. `gridDelegate` opisuje układ siatki: `maxCrossAxisExtent: 160` to największa szerokość kafla, a `mainAxisSpacing` i `crossAxisSpacing` to odstępy między rzędami i kolumnami. Kafel to `Card.filled`, czyli wypełniona karta M3, z ikoną w kolorach `secondaryContainer` i `onSecondaryContainer`.

```dart
// plik: lib/m1_3/siatka.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranSiatki()));

const ikony = [
  Icons.home_outlined,
  Icons.star_outline,
  Icons.favorite_outline,
  Icons.settings_outlined,
  Icons.search,
  Icons.mail_outline,
  Icons.calendar_today_outlined,
  Icons.photo_outlined,
  Icons.music_note_outlined,
  Icons.map_outlined,
  Icons.cloud_outlined,
  Icons.bookmark_outline,
  Icons.folder_outlined,
  Icons.lock_outline,
  Icons.print_outlined,
  Icons.code,
  Icons.terminal,
  Icons.lightbulb_outline,
];

class EkranSiatki extends StatelessWidget {
  const EkranSiatki({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.listaTytulSiatki)),
      body: GridView.builder(
        padding: const EdgeInsets.all(16),
        gridDelegate: const SliverGridDelegateWithMaxCrossAxisExtent(
          maxCrossAxisExtent: 160,
          mainAxisSpacing: 12,
          crossAxisSpacing: 12,
        ),
        itemCount: ikony.length,
        itemBuilder: (context, indeks) => KafelIkony(ikona: ikony[indeks]),
      ),
    );
  }
}

class KafelIkony extends StatelessWidget {
  const KafelIkony({super.key, required this.ikona});

  final IconData ikona;

  @override
  Widget build(BuildContext context) {
    final kolory = Theme.of(context).colorScheme;
    return Card.filled(
      color: kolory.secondaryContainer,
      child: Icon(ikona, size: 40, color: kolory.onSecondaryContainer),
    );
  }
}
```

Siatka nie ma tekstów poza tytułem, więc dopisujesz tylko jeden klucz.

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "listaTytulSiatki": "Siatka ikon",
  "@listaTytulSiatki": {"description": "Tytuł ekranu z siatką ikon (moduł 1.3)"},
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "listaTytulSiatki": "Icon grid",
```

Ten sam przykład w oknie szerokim na 900 i na 500 pikseli:

![Siatka ikon w oknie szerokim na 900 pikseli: sześć kolumn](img/m1_3_siatka_900.png)

![Siatka ikon w oknie szerokim na 500 pikseli: trzy kolumny](img/m1_3_siatka_500.png)

W szerokim oknie jest sześć kolumn, w wąskim trzy, a kafle są kwadratowe w obu przypadkach. Liczbę kolumn siatka liczy tak: szerokość bez marginesów podzielona przez (największa szerokość kafla + odstęp) i zaokrąglona w górę. Dla 900 pikseli to 868 / 172 ≈ 5,05, czyli 6 kolumn. Dla 500 pikseli to 468 / 172 ≈ 2,7, czyli 3 kolumny. Potem dzieli szerokość równo między kolumny, więc kafle są zawsze trochę węższe niż 160 pikseli, nigdy szersze. Wysokość kafla wynika z `childAspectRatio`, domyślnie 1, czyli kwadrat.

Jeśli liczba kolumn ma być stała, użyj `SliverGridDelegateWithFixedCrossAxisCount(crossAxisCount: 3)`. Do układów zależnych od szerokości okna wrócisz w module [2.3 Responsywność](../02-wyglad/03-responsywnosc.md).

## 6. Lista w kolumnie: nieograniczona wysokość

Typowy ekran: nagłówek z liczbą kontaktów, a pod nim lista. Intuicja podpowiada `Column` z dwoma dziećmi: tekstem i `ListView`. Liczba kontaktów jest parametrem klucza, tak jak numer pozycji w sekcji 2. Zapisaliśmy ją jako „Kontakty: 8”, a nie „8 kontaktów”, żeby ominąć polską liczbę mnogą (1 kontakt, 2 kontakty, 5 kontaktów). Jak zrobić to porządnie, pokazuje moduł 2.4.

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "listaLiczbaKontaktow": "Kontakty: {liczba}",
  "@listaLiczbaKontaktow": {
    "description": "Nagłówek nad listą kontaktów z ich liczbą (moduł 1.3)",
    "placeholders": {"liczba": {"type": "int"}}
  },
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "listaLiczbaKontaktow": "Contacts: {liczba}",
```

Pierwsza wersja, z błędem:

```dart
// plik: lib/m1_3/naglowek_i_lista_blad.dart
// Ten przykład celowo zawiera błąd układu.
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';
import 'kontakty.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranNaglowkaIListy()));

class EkranNaglowkaIListy extends StatelessWidget {
  const EkranNaglowkaIListy({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.listaTytulKontaktow)),
      body: Column(
        crossAxisAlignment: CrossAxisAlignment.stretch,
        children: [
          Padding(
            padding: const EdgeInsets.all(16),
            child: Text(
              context.l10n.listaLiczbaKontaktow(kontakty.length),
              style: Theme.of(context).textTheme.titleMedium,
            ),
          ),
          ListView.builder(
            itemCount: kontakty.length,
            itemBuilder: (context, indeks) =>
                ListTile(title: Text(kontakty[indeks].imie)),
          ),
        ],
      ),
    );
  }
}
```

Ekran nie ułoży się poprawnie, a w konsoli pojawi się seria błędów. Pierwszy z nich to ten właściwy:

```console
Vertical viewport was given unbounded height.
Viewports expand in the scrolling direction to fill their container. In this case, a vertical viewport was given an unlimited amount of vertical space in which to expand. This situation typically happens when a scrollable widget is nested inside another scrollable widget.
If this widget is always nested in a scrollable widget there is no need to use a viewport because there will always be enough vertical space for the children. In this case, consider using a Column or Wrap instead. Otherwise, consider using a CustomScrollView to concatenate arbitrary slivers into a single scrollable.
```

Za nim idzie kilkanaście komunikatów `RenderBox was not laid out: …`, a na końcu `Null check operator used on a null value`. To skutki pierwszego błędu: skoro lista nie dostała rozmiaru, widgety nad nią też nie mogą się ułożyć. Przy błędach układu zawsze czytaj pierwszy komunikat.

### Jak to działa

To ten sam mechanizm co przepełnienie w module 1.2, tylko w pionie. `Column` daje dzieciom bez `flex` nieograniczoną wysokość i pyta: „ile potrzebujesz?”. Tekst odpowiada wysokością jednej linii. `ListView` nie ma dobrej odpowiedzi. Lista z definicji zajmuje całe dostępne miejsce w kierunku przewijania i przewija to, co się nie mieści. W nieskończonej wysokości zmieściłoby się wszystko, więc lista nie ma czego przewijać i nie wie, jaka ma być wysoka. Zamiast zgadywać, Flutter zgłasza błąd.

Naprawa jest taka sama jak w module 1.2: lista ma zająć to, co zostało pod nagłówkiem, czyli trafić do `Expanded`. Wtedy dostaje ciasną, skończoną wysokość:

```diff
-          ListView.builder(
-            itemCount: kontakty.length,
-            itemBuilder: (context, indeks) =>
-                ListTile(title: Text(kontakty[indeks].imie)),
+          Expanded(
+            child: ListView.builder(
+              itemCount: kontakty.length,
+              itemBuilder: (context, indeks) =>
+                  ListTile(title: Text(kontakty[indeks].imie)),
+            ),
           ),
```

Zapisz poprawioną wersję jako `lib/m1_3/naglowek_i_lista.dart` (zmień też komentarz `// plik:` i usuń komentarz o błędzie).

<details><summary>Pełny plik po zmianach: <code>lib/m1_3/naglowek_i_lista.dart</code> (37 linii)</summary>

```dart
// plik: lib/m1_3/naglowek_i_lista.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';
import 'kontakty.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranNaglowkaIListy()));

class EkranNaglowkaIListy extends StatelessWidget {
  const EkranNaglowkaIListy({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.listaTytulKontaktow)),
      body: Column(
        crossAxisAlignment: CrossAxisAlignment.stretch,
        children: [
          Padding(
            padding: const EdgeInsets.all(16),
            child: Text(
              context.l10n.listaLiczbaKontaktow(kontakty.length),
              style: Theme.of(context).textTheme.titleMedium,
            ),
          ),
          Expanded(
            child: ListView.builder(
              itemCount: kontakty.length,
              itemBuilder: (context, indeks) =>
                  ListTile(title: Text(kontakty[indeks].imie)),
            ),
          ),
        ],
      ),
    );
  }
}
```

</details>

Nagłówek stoi teraz nad listą i się nie przewija, a lista przewija się pod nim.

> **Pułapka:** w internecie często pada rada „dodaj `shrinkWrap: true`”. To też usuwa błąd: lista z `shrinkWrap` przestaje wypełniać miejsce i ma wysokość sumy swoich pozycji. Żeby ją znać, musi jednak zbudować wszystkie pozycje naraz. `ListView.builder` z tysiącem pozycji i `shrinkWrap: true` wewnątrz `SingleChildScrollView` zbudował wszystkie tysiąc, czyli stracił całą zaletę z sekcji 2. Gdy lista ma zająć resztę ekranu, używaj `Expanded`. `shrinkWrap` zostaw dla krótkich list, które naprawdę mają być tak wysokie jak ich treść.

## Ćwiczenia

1. Poniższy ekran wstawia do `ListView` kolumnę, a w niej tekst w `Expanded`. Bez uruchamiania: czy to zadziała? Jeśli nie, jaki będzie pierwszy błąd i dlaczego?

   ```dart nocheck
         body: ListView(
           children: [
             Column(
               children: [
                 Text(context.l10n.listaRegulaminNaglowek),
                 Expanded(child: Text(context.l10n.listaRegulaminAkapit1)),
               ],
             ),
           ],
         ),
   ```

   <details><summary>Odpowiedź</summary>

   Nie zadziała. Kolumna w `ListView` dostaje nieograniczoną wysokość (lista pyta „ile potrzebujesz?”), a `Expanded` w kolumnie znaczy „zajmij całą resztę wysokości”. Reszty nieskończoności nie da się zająć, więc kolumna zgłasza:

   ```console
   RenderFlex children have non-zero flex but incoming height constraints are unbounded.
   ```

   Dalsza część komunikatu wyjaśnia, że kolumna w przewijanym rodzicu próbuje dopasować się do dzieci, a `Expanded` chce dopasować się do rodzica, i że te dwa polecenia się wykluczają. Naprawa: usuń `Expanded`, bo w przewijanej liście tekst i tak może być tak wysoki, jak potrzebuje.

   </details>

2. Przerób siatkę ikon na jeden poziomy rząd kafli o wysokości 120 pikseli, przewijany w bok. Potem uruchom go na desktopie albo w Chrome i sprawdź: czy jest pasek przewijania? Czy kółko myszy przewija ten rząd?

   <details><summary>Rozwiązanie referencyjne</summary>

   Lista pozioma to `ListView` z `scrollDirection: Axis.horizontal`. W poziomie `itemExtent` to szerokość pozycji. Wysokość listy trzeba ograniczyć, bo lista pozioma wypełnia całą wysokość, jaką dostanie. Tu robi to `SizedBox(height: 120)`. Kafel `KafelIkony` i listę `ikony` importujemy z `siatka.dart`:

   ```dart nocheck
         body: SizedBox(
           height: 120,
           child: ListView.builder(
             scrollDirection: Axis.horizontal,
             padding: const EdgeInsets.all(8),
             itemCount: ikony.length,
             itemExtent: 120,
             itemBuilder: (context, indeks) => KafelIkony(ikona: ikony[indeks]),
           ),
         ),
   ```

   Paska przewijania nie ma, bo `MaterialScrollBehavior` dodaje go tylko listom pionowym. Samo kółko myszy nie przewija rzędu, bo kręci w pionie. Z wciśniętym Shiftem kółko przewija w poziomie. Gest dwoma palcami w bok na touchpadzie działa od razu.

   </details>

3. Usuń `itemExtent: 56` z `dluga_lista.dart`. Czy lista nadal działa? Kiedy zauważysz różnicę?

   <details><summary>Odpowiedź</summary>

   Lista działa i przy zwykłym przewijaniu kółkiem nie widać różnicy: buduje te same pozycje, tylko mierzy każdą po zbudowaniu. Różnica pojawia się przy dalekim skoku, na przykład gdy przeciągniesz suwak paska przewijania na środek. Lista bez `itemExtent` nie wie, gdzie zaczyna się pozycja 5000, więc buduje i mierzy po kolei wszystkie pozycje po drodze: w konsoli przeleci kilka tysięcy linii `buduję pozycję …`. Z `itemExtent` lista od razu liczy 5000 × 56 i buduje tylko około dwudziestu pozycji wokół celu.

   </details>

## Ściągawka

| Pojęcie | Co zapamiętać |
|---|---|
| `SingleChildScrollView` | Jedno dziecko (zwykle `Column`), przewijane, gdy się nie mieści. Buduje całą treść od razu. Dla kilku–kilkunastu elementów. |
| `ListView(children: …)` | Lista z gotowych dzieci. Wszystkie dzieci powstają od razu. |
| `ListView.builder` | `itemCount` + `itemBuilder(context, indeks)`. Buduje tylko widoczne pozycje i zapas 250 px (`scrollCacheExtent`). |
| `itemExtent` / `prototypeItem` | Stała wysokość pozycji. Daleki skok nie wymaga budowania pozycji po drodze. |
| `ListView.separated` | `separatorBuilder` między pozycjami, separatorów o jeden mniej. |
| `ListTile` | Gotowy wiersz: `leading`, `title`, `subtitle`, `trailing`, style z motywu. |
| `GridView.builder` | Leniwa siatka. `SliverGridDelegateWithMaxCrossAxisExtent` dobiera liczbę kolumn do szerokości. |
| Pasek przewijania | Dodawany sam na desktopie (i w Chrome na desktopie), tylko dla list pionowych. Stały suwak: `Scrollbar(thumbVisibility: true)` + `ScrollController`. |
| Mysz | Kółko przewija, Shift + kółko przewija w poziomie, przeciąganie myszą nie przewija (`dragDevices`). |
| `Vertical viewport was given unbounded height.` | Lista w `Column` bez ograniczenia wysokości. Naprawa: `Expanded`. Czytaj pierwszy błąd z serii. |
| `shrinkWrap: true` | Lista tak wysoka jak treść, ale buduje wszystkie pozycje. Tylko dla krótkich list. |
| Parametr w ARB | `"Pozycja {numer}"` + `placeholders` z typem w szablonie → `context.l10n.listaPozycja(numer)`. |

## Podsumowanie

1. Widget przewijany daje dziecku nieograniczoną wysokość i przewija nadmiar. `SingleChildScrollView` buduje przy tym całą treść, więc nadaje się do małych ekranów.
2. `ListView.builder` buduje tylko pozycje widoczne i z niewielkiego zapasu. Lista dziesięciu tysięcy pozycji w oknie wysokim na 600 pikseli zbudowała na start piętnaście.
3. `itemExtent` pozwala liście policzyć położenie pozycji zamiast je mierzyć. Bez niego daleki skok buduje wszystkie pozycje po drodze.
4. `ListView.separated` i `ListTile` dają typową listę z separatorami i spójnymi stylami z motywu. `GridView` z `MaxCrossAxisExtent` dopasowuje liczbę kolumn do szerokości okna.
5. Na desktopie i w przeglądarce listy pionowe dostają pasek przewijania automatycznie, kółko i touchpad przewijają, a przeciąganie myszą nie.
6. Lista w `Column` bez `Expanded` daje błąd `Vertical viewport was given unbounded height.` z tego samego powodu co przepełnienie: dziecko bez `flex` dostało nieograniczony wymiar. `Expanded` naprawia oba błędy, a `shrinkWrap` kosztuje utratę leniwego budowania.

W następnym module ekrany przestaną być nieruchome: poznasz `StatefulWidget`, `setState` i zasady obchodzenia się z obiektami, które mają własny cykl życia, takimi jak `ScrollController` potrzebny do stale widocznego paska przewijania.
