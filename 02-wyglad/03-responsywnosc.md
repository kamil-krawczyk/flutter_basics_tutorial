---
id: "2.3"
title: "Responsywność: jeden kod na wąskie i szerokie okna"
difficulty: "intermediate"
section: "02-wyglad"
prerequisites:
  - "Layout: Row, Column i ograniczenia"
  - "Listy i przewijanie"
  - "Stan widgetu"
---

# 2.3 Responsywność: jeden kod na wąskie i szerokie okna

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Layout: Row, Column i ograniczenia](../01-widgety/02-layout.md), [Listy i przewijanie](../01-widgety/03-listy.md), [Stan widgetu](../01-widgety/04-stan-widgetu.md)
- **Cele nauki:**
  1. Odróżniać rozmiar okna (`MediaQuery.sizeOf`) od miejsca, które widget dostał od rodzica (`LayoutBuilder`), i wiedzieć, kiedy użyć którego
  2. Dzielić szerokości na klasy (wąska, średnia, szeroka) według progów Material 3: 600 i 840 px
  3. Zbudować układ „lista i szczegóły”, który na szerokim oknie pokazuje oba panele obok siebie, a na wąskim jeden po drugim
  4. Wybierać nawigację do szerokości: `NavigationBar` na dole wąskiego okna, `NavigationRail` z boku szerszego
  5. Rozumieć, co się dzieje, gdy użytkownik zmienia rozmiar okna desktopowego albo karty przeglądarki

---

Na telefonie ekran ma jeden rozmiar i rzadko się zmienia. Na desktopie i w przeglądarce jest odwrotnie: użytkownik ciągnie krawędź okna, dzieli ekran na pół, otwiera kartę obok konsoli programisty. Ta sama aplikacja musi wyglądać sensownie przy 500 i przy 1500 pikselach szerokości, i musi przechodzić między tymi układami płynnie, bez utraty tego, co użytkownik właśnie robił.

Flutter nie ma osobnego mechanizmu „responsywności”. Wystarcza to, co już znasz: `build` wywołuje się ponownie, gdy zmieni się rozmiar, a ty zwracasz inne drzewo widgetów zależnie od dostępnego miejsca. W tym module zbudujesz skrzynkę pocztową, która ma trzy układy: wąski (lista na całą szerokość i pasek nawigacji na dole), średni (pasek nawigacji z boku) i szeroki (lista i treść wiadomości obok siebie).

## 1. Rozmiar okna a miejsce od rodzica

Zanim zdecydujesz, jak ułożyć ekran, musisz wiedzieć, ile masz miejsca. Flutter daje dwie odpowiedzi na to pytanie i łatwo je pomylić:

- **`MediaQuery.sizeOf(context)`** zwraca rozmiar całego okna aplikacji (na webie: obszaru karty przeglądarki) w pikselach logicznych. Nie zależy od tego, gdzie w drzewie stoi widget.
- **`LayoutBuilder`** wywołuje swoją funkcję `builder` z ograniczeniami (`BoxConstraints`), które dał mu rodzic. To jest miejsce dla tego konkretnego widgetu: okno minus paski boczne, marginesy i sąsiedzi w `Row`.

Najprościej zobaczyć różnicę na ekranie, który pokazuje obie wartości. Lewy panel ma stałe 240 px i wypisuje szerokość okna. Prawa część, w `Expanded`, wypisuje szerokość z `LayoutBuilder`. Obie wartości przepuszczamy przez tę samą funkcję klasyfikującą (opisaną w sekcji 2).

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "responsywnoscRozmiaryTytul": "Okno a miejsce",
  "@responsywnoscRozmiaryTytul": {"description": "Tytuł ekranu porównującego MediaQuery i LayoutBuilder"},
  "responsywnoscOkno": "Okno: {szerokosc} px",
  "@responsywnoscOkno": {
    "description": "Szerokość całego okna w pikselach logicznych",
    "placeholders": {"szerokosc": {"type": "int"}}
  },
  "responsywnoscMiejsce": "Miejsce od rodzica: {szerokosc} px",
  "@responsywnoscMiejsce": {
    "description": "Maksymalna szerokość przekazana widgetowi przez rodzica",
    "placeholders": {"szerokosc": {"type": "int"}}
  },
  "responsywnoscKlasaWaska": "Klasa: wąska (< 600 px)",
  "@responsywnoscKlasaWaska": {"description": "Nazwa klasy szerokości okna poniżej 600 px"},
  "responsywnoscKlasaSrednia": "Klasa: średnia (600–839 px)",
  "@responsywnoscKlasaSrednia": {"description": "Nazwa klasy szerokości okna 600–839 px"},
  "responsywnoscKlasaSzeroka": "Klasa: szeroka (≥ 840 px)",
  "@responsywnoscKlasaSzeroka": {"description": "Nazwa klasy szerokości okna od 840 px"},
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "responsywnoscRozmiaryTytul": "Window and space",
  "responsywnoscOkno": "Window: {szerokosc} px",
  "responsywnoscMiejsce": "Space from parent: {szerokosc} px",
  "responsywnoscKlasaWaska": "Class: compact (< 600 px)",
  "responsywnoscKlasaSrednia": "Class: medium (600–839 px)",
  "responsywnoscKlasaSzeroka": "Class: expanded (≥ 840 px)",
```

```dart
// plik: lib/m2_3/rozmiary.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';
import 'klasa_szerokosci.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranRozmiarow()));

class EkranRozmiarow extends StatelessWidget {
  const EkranRozmiarow({super.key});

  @override
  Widget build(BuildContext context) {
    // Rozmiar całego okna (karty przeglądarki) w pikselach logicznych.
    final okno = MediaQuery.sizeOf(context);
    final kolory = Theme.of(context).colorScheme;
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.responsywnoscRozmiaryTytul)),
      body: Row(
        children: [
          // Panel boczny o stałej szerokości zabiera część miejsca.
          Container(
            width: 240,
            color: kolory.surfaceContainerHigh,
            padding: const EdgeInsets.all(16),
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Text(context.l10n.responsywnoscOkno(okno.width.round())),
                Text(nazwaKlasy(context, klasaSzerokosci(okno.width))),
              ],
            ),
          ),
          Expanded(
            // LayoutBuilder podaje ograniczenia od rodzica, nie rozmiar okna.
            child: LayoutBuilder(
              builder: (context, ograniczenia) {
                final miejsce = ograniczenia.maxWidth;
                return Padding(
                  padding: const EdgeInsets.all(16),
                  child: Column(
                    crossAxisAlignment: CrossAxisAlignment.start,
                    children: [
                      Text(context.l10n.responsywnoscMiejsce(miejsce.round())),
                      Text(nazwaKlasy(context, klasaSzerokosci(miejsce))),
                    ],
                  ),
                );
              },
            ),
          ),
        ],
      ),
    );
  }
}
```

Przy oknie szerokim na 900 px:

![Okno 900 px: panel boczny pokazuje okno 900 px i klasę szeroką, prawa część pokazuje miejsce 660 px i klasę średnią](img/m2_3_rozmiary.png)

Okno ma 900 px, więc jest „szerokie”. Ale prawa część dostała tylko 660 px (900 minus 240 panelu) i według tych samych progów jest „średnia”. Obie odpowiedzi są poprawne, tylko odpowiadają na różne pytania.

### Jak to działa

- `MediaQuery` to widget, który `MaterialApp` (dokładniej: `WidgetsApp`) wstawia u góry drzewa z danymi o oknie: rozmiarem, gęstością pikseli, wielkością tekstu ustawioną w systemie. `MediaQuery.sizeOf(context)` czyta z niego tylko rozmiar i rejestruje zależność tylko od rozmiaru. Starszy zapis `MediaQuery.of(context).size` też działa, ale przebudowuje widget przy zmianie *dowolnej* wartości w `MediaQuery`, nie tylko rozmiaru. Dokumentacja Fluttera zaleca `sizeOf`.
- `LayoutBuilder` działa w fazie układu, nie budowania: rodzic najpierw ustala ograniczenia (pamiętasz zasadę z [1.2](../01-widgety/02-layout.md): ograniczenia idą w dół), a dopiero wtedy `LayoutBuilder` woła `builder`. Dlatego zna miejsce dla siebie, czego `MediaQuery` wiedzieć nie może.
- Piksele logiczne to te same jednostki, w których podajesz `width: 240` czy `EdgeInsets.all(16)`. Na ekranie Retina jeden piksel logiczny to dwa fizyczne, ale progi i tak liczysz w logicznych.

Reguła wyboru:

| Pytanie | Narzędzie |
|---|---|
| Jaki układ ma cały ekran? Gdzie dać nawigację? | `MediaQuery.sizeOf(context)` |
| Ile kolumn zmieści ta karta / ten panel? | `LayoutBuilder` |

Widget, który ma działać w dowolnym miejscu (np. kafelek, który raz stoi na całej szerokości, a raz w wąskim panelu), powinien pytać `LayoutBuilder`. Decyzja o szkielecie całego ekranu dotyczy okna, więc pyta `MediaQuery`. Tak działa też Flutter: strona licencji z `material_ui` (`LicensePage`) przechodzi na układ „lista obok szczegółów”, gdy `LayoutBuilder` zgłosi co najmniej 840 px.

## 2. Klasy szerokości

Gdyby każdy ekran sam wymyślał swoje progi („tu 700, tam 750”), aplikacja zmieniałaby układ w przypadkowych miejscach. Material 3 proponuje wspólne progi zwane klasami szerokości okna (*window size classes*): poniżej 600 px **compact**, od 600 do 839 px **medium**, od 840 px **expanded**. Dokumentacja Androida dokłada do tych trzech klas jeszcze dwie, z myślą o dużych monitorach: **large** od 1200 px i **extra-large** od 1600 px. W tym module wystarczą nam trzy klasy z Material 3. `material_ui` nie ma gotowego typu na te klasy, więc piszemy własny: enum i funkcję, która zamienia szerokość na klasę.

Wyrażenie `switch` z wzorcami relacyjnymi (`< 600`) sprawdza przypadki po kolei, więc drugi przypadek dotyczy już tylko szerokości od 600 w górę. Funkcja `nazwaKlasy` tłumaczy klasę na tekst dla ekranu, bo nazwy enumów nie są tekstem dla użytkownika.

```dart
// plik: lib/m2_3/klasa_szerokosci.dart
import 'package:flutter/widgets.dart';

import '../wspolne/aplikacja.dart';

/// Klasy szerokości okna w duchu Material 3.
enum KlasaSzerokosci { waska, srednia, szeroka }

/// Granice: poniżej 600 px wąska, poniżej 840 px średnia, dalej szeroka.
KlasaSzerokosci klasaSzerokosci(double szerokosc) => switch (szerokosc) {
  < 600 => KlasaSzerokosci.waska,
  < 840 => KlasaSzerokosci.srednia,
  _ => KlasaSzerokosci.szeroka,
};

/// Przetłumaczona nazwa klasy do pokazania na ekranie.
String nazwaKlasy(BuildContext context, KlasaSzerokosci klasa) =>
    switch (klasa) {
      KlasaSzerokosci.waska => context.l10n.responsywnoscKlasaWaska,
      KlasaSzerokosci.srednia => context.l10n.responsywnoscKlasaSrednia,
      KlasaSzerokosci.szeroka => context.l10n.responsywnoscKlasaSzeroka,
    };
```

Plik importuje tylko `package:flutter/widgets.dart`: potrzebuje `BuildContext`, a niczego z Material. Rozszerzenie `context.l10n` pochodzi ze szkieletu.

## 3. Skrzynka: trzy układy z jednego kodu

Teraz właściwy przykład. Skrzynka ma trzy foldery (Odebrane, Wysłane, Archiwum) i listę 20 wiadomości. Układ zależy od klasy okna:

| Klasa | Nawigacja między folderami | Treść |
|---|---|---|
| wąska (< 600) | `NavigationBar` na dole | lista albo treść wiadomości z przyciskiem powrotu |
| średnia (600–839) | `NavigationRail` z boku | lista albo treść wiadomości z przyciskiem powrotu |
| szeroka (≥ 840) | `NavigationRail` z boku | lista i treść obok siebie |

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "responsywnoscOdebrane": "Odebrane",
  "@responsywnoscOdebrane": {"description": "Folder wiadomości odebranych"},
  "responsywnoscWyslane": "Wysłane",
  "@responsywnoscWyslane": {"description": "Folder wiadomości wysłanych"},
  "responsywnoscArchiwum": "Archiwum",
  "@responsywnoscArchiwum": {"description": "Folder wiadomości zarchiwizowanych"},
  "responsywnoscWiadomosc": "Wiadomość nr {numer}",
  "@responsywnoscWiadomosc": {
    "description": "Tytuł wiadomości na liście",
    "placeholders": {"numer": {"type": "int"}}
  },
  "responsywnoscTresc": "To jest treść wiadomości nr {numer}. Na szerokim oknie widzisz ją obok listy, na wąskim zamiast niej.",
  "@responsywnoscTresc": {
    "description": "Treść wiadomości w panelu szczegółów",
    "placeholders": {"numer": {"type": "int"}}
  },
  "responsywnoscWybierz": "Wybierz wiadomość z listy",
  "@responsywnoscWybierz": {"description": "Podpowiedź w pustym panelu szczegółów"},
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "responsywnoscOdebrane": "Inbox",
  "responsywnoscWyslane": "Sent",
  "responsywnoscArchiwum": "Archive",
  "responsywnoscWiadomosc": "Message #{numer}",
  "responsywnoscTresc": "This is the body of message #{numer}. On a wide window you see it next to the list, on a narrow one instead of it.",
  "responsywnoscWybierz": "Select a message from the list",
```

Plik ma ponad 150 linii, więc najpierw omówimy jego części, a pełny plik znajdziesz na końcu sekcji.

### Stan: wybrany folder i otwarta wiadomość

`EkranSkrzynki` jest `StatefulWidget` i trzyma dwie rzeczy: indeks folderu i numer otwartej wiadomości (`null`, gdy żadna nie jest otwarta). Zmiana folderu zamyka otwartą wiadomość.

```dart nocheck
class _EkranSkrzynkiState extends State<EkranSkrzynki> {
  int _folder = 0;
  int? _wybrana; // numer otwartej wiadomości albo null

  void _wybierzFolder(int folder) => setState(() {
    _folder = folder;
    _wybrana = null;
  });

  void _wybierzWiadomosc(int? numer) => setState(() => _wybrana = numer);
```

Ważne: **stan nie zależy od układu**. Ani `_folder`, ani `_wybrana` nie wiedzą, czy okno jest wąskie, czy szerokie. Układ to tylko sposób pokazania tego stanu, wyliczany na nowo w każdym `build`.

### Wybór treści: `switch` na parze (klasa, wybrana wiadomość)

`build` najpierw ustala klasę okna z `MediaQuery.sizeOf`, potem buduje listę (raz, bo przyda się w dwóch przypadkach), a następnie wybiera treść wyrażeniem `switch` na rekordzie `(klasa, _wybrana)`:

```dart nocheck
    final klasa = klasaSzerokosci(MediaQuery.sizeOf(context).width);

    final lista = ListaWiadomosci(
      wybrana: _wybrana,
      onWybor: _wybierzWiadomosc,
    );
    final Widget tresc = switch ((klasa, _wybrana)) {
      // Szerokie okno: lista i szczegóły obok siebie.
      (KlasaSzerokosci.szeroka, final wybrana) => Row(
        children: [
          SizedBox(width: 320, child: lista),
          const VerticalDivider(width: 1),
          Expanded(child: SzczegolyWiadomosci(numer: wybrana)),
        ],
      ),
      // Węższe okna: albo lista, albo szczegóły z przyciskiem powrotu.
      (_, null) => lista,
      (_, final int wybrana) => SzczegolyWiadomosci(
        numer: wybrana,
        onWstecz: () => _wybierzWiadomosc(null),
      ),
    };
```

Przypadki czyta się od góry: na szerokim oknie zawsze dwa panele (szczegóły dostają numer albo `null` i wtedy pokazują podpowiedź). Na węższych oknach bez otwartej wiadomości sama lista, a z otwartą sama treść z przyciskiem powrotu. Wzorzec `final int wybrana` dopasowuje tylko wartość różną od `null` i od razu daje zmienną typu `int`. Kompilator sprawdza, że przypadki pokrywają wszystkie możliwości ([wzorce w Darcie](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/02-control-flow/02-switch-patterns.md)).

Przycisk powrotu nie korzysta z `Navigator` (to temat [4.1](../04-nawigacja/01-navigator-dialogi.md)). Na węższym oknie „wejście” w wiadomość to po prostu ustawienie `_wybrana`, a „powrót” to ustawienie `null`. Dzięki temu, gdy użytkownik rozszerzy okno z otwartą wiadomością, ta sama wiadomość pojawi się w prawym panelu.

### Nawigacja: `NavigationBar` albo `NavigationRail`

Material 3 ma dwa komponenty do przełączania głównych sekcji aplikacji. `NavigationBar` to pasek na dole, wygodny przy wąskim oknie. `NavigationRail` to wąska kolumna z boku, która nie zabiera wysokości, a na szerszym ekranie wysokość jest cenniejsza niż szerokość. Oba przyjmują ten sam rodzaj danych: `selectedIndex` i `onDestinationSelected`. Dlatego oba podłączamy do tych samych `_folder` i `_wybierzFolder`, a listę folderów trzymamy raz, jako listę rekordów `(ikona, nazwa)`:

```dart nocheck
    final foldery = [
      (Icons.inbox, l10n.responsywnoscOdebrane),
      (Icons.send, l10n.responsywnoscWyslane),
      (Icons.archive, l10n.responsywnoscArchiwum),
    ];
```

Na wąskim oknie `Scaffold` dostaje `NavigationBar` w `bottomNavigationBar`, a `body` to sama treść. Na szerszym `body` to `Row` z `NavigationRail`, pionową linią i treścią w `Expanded`:

```dart nocheck
      body: klasa == KlasaSzerokosci.waska
          ? tresc
          : Row(
              children: [
                NavigationRail(
                  selectedIndex: _folder,
                  onDestinationSelected: _wybierzFolder,
                  labelType: NavigationRailLabelType.all,
                  destinations: [
                    for (final (ikona, nazwa) in foldery)
                      NavigationRailDestination(
                        icon: Icon(ikona),
                        label: Text(nazwa),
                      ),
                  ],
                ),
                const VerticalDivider(width: 1),
                Expanded(child: tresc),
              ],
            ),
      bottomNavigationBar: klasa == KlasaSzerokosci.waska
          ? NavigationBar(
              selectedIndex: _folder,
              onDestinationSelected: _wybierzFolder,
              destinations: [
                for (final (ikona, nazwa) in foldery)
                  NavigationDestination(icon: Icon(ikona), label: nazwa),
              ],
            )
          : null,
```

Drobna różnica w API: `NavigationRailDestination.label` to widget (`Text(nazwa)`), a `NavigationDestination.label` to zwykły `String`. `labelType: NavigationRailLabelType.all` pokazuje podpisy pod wszystkimi ikonami raila, nie tylko pod zaznaczoną.

> **Pułapka:** `NavigationRail` potrzebuje ograniczonej wysokości, więc stoi w `Row` wewnątrz `body`, a nie na przykład w `Column` z przewijaniem. A `VerticalDivider` w `Row` bez podanej `width` zajmie domyślne 16 px: dlatego `width: 1`.

### Lista i szczegóły

`ListaWiadomosci` to `ListView.builder` z [1.3](../01-widgety/03-listy.md). Zaznacza otwartą wiadomość (`selected`) i zgłasza kliknięcie przez `onWybor`, czyli sama nie trzyma stanu. `SzczegolyWiadomosci` pokazuje podpowiedź, gdy `numer` to `null`, a przycisk powrotu tylko wtedy, gdy dostała `onWstecz`. Podpowiedź na przycisku powrotu („Wstecz”) pochodzi z `MaterialLocalizations`, czyli z gotowych tłumaczeń `material_ui` (więcej w [2.4](04-jezyki.md)), więc nie potrzebuje własnego klucza:

```dart nocheck
        if (onWstecz != null)
          Align(
            alignment: AlignmentDirectional.centerStart,
            child: IconButton(
              icon: const BackButtonIcon(),
              tooltip: MaterialLocalizations.of(context).backButtonTooltip,
              onPressed: onWstecz,
            ),
          ),
```

`BackButtonIcon` to ikona strzałki zgodna z platformą, a `AlignmentDirectional.centerStart` ustawia przycisk na początku wiersza (po lewej w językach pisanych od lewej, po prawej w pisanych od prawej).

<details><summary>Pełny plik: <code>lib/m2_3/skrzynka.dart</code> (@@LINIE lib/m2_3/skrzynka.dart@@ linii)</summary>

```dart
// plik: lib/m2_3/skrzynka.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';
import 'klasa_szerokosci.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranSkrzynki()));

class EkranSkrzynki extends StatefulWidget {
  const EkranSkrzynki({super.key});

  @override
  State<EkranSkrzynki> createState() => _EkranSkrzynkiState();
}

class _EkranSkrzynkiState extends State<EkranSkrzynki> {
  int _folder = 0;
  int? _wybrana; // numer otwartej wiadomości albo null

  void _wybierzFolder(int folder) => setState(() {
    _folder = folder;
    _wybrana = null;
  });

  void _wybierzWiadomosc(int? numer) => setState(() => _wybrana = numer);

  @override
  Widget build(BuildContext context) {
    final l10n = context.l10n;
    final foldery = [
      (Icons.inbox, l10n.responsywnoscOdebrane),
      (Icons.send, l10n.responsywnoscWyslane),
      (Icons.archive, l10n.responsywnoscArchiwum),
    ];
    final klasa = klasaSzerokosci(MediaQuery.sizeOf(context).width);

    final lista = ListaWiadomosci(
      wybrana: _wybrana,
      onWybor: _wybierzWiadomosc,
    );
    final Widget tresc = switch ((klasa, _wybrana)) {
      // Szerokie okno: lista i szczegóły obok siebie.
      (KlasaSzerokosci.szeroka, final wybrana) => Row(
        children: [
          SizedBox(width: 320, child: lista),
          const VerticalDivider(width: 1),
          Expanded(child: SzczegolyWiadomosci(numer: wybrana)),
        ],
      ),
      // Węższe okna: albo lista, albo szczegóły z przyciskiem powrotu.
      (_, null) => lista,
      (_, final int wybrana) => SzczegolyWiadomosci(
        numer: wybrana,
        onWstecz: () => _wybierzWiadomosc(null),
      ),
    };

    return Scaffold(
      appBar: AppBar(title: Text(foldery[_folder].$2)),
      body: klasa == KlasaSzerokosci.waska
          ? tresc
          : Row(
              children: [
                NavigationRail(
                  selectedIndex: _folder,
                  onDestinationSelected: _wybierzFolder,
                  labelType: NavigationRailLabelType.all,
                  destinations: [
                    for (final (ikona, nazwa) in foldery)
                      NavigationRailDestination(
                        icon: Icon(ikona),
                        label: Text(nazwa),
                      ),
                  ],
                ),
                const VerticalDivider(width: 1),
                Expanded(child: tresc),
              ],
            ),
      bottomNavigationBar: klasa == KlasaSzerokosci.waska
          ? NavigationBar(
              selectedIndex: _folder,
              onDestinationSelected: _wybierzFolder,
              destinations: [
                for (final (ikona, nazwa) in foldery)
                  NavigationDestination(icon: Icon(ikona), label: nazwa),
              ],
            )
          : null,
    );
  }
}

class ListaWiadomosci extends StatelessWidget {
  const ListaWiadomosci({
    super.key,
    required this.wybrana,
    required this.onWybor,
  });

  final int? wybrana;
  final ValueChanged<int> onWybor;

  @override
  Widget build(BuildContext context) {
    return ListView.builder(
      itemCount: 20,
      itemBuilder: (context, indeks) {
        final numer = indeks + 1;
        return ListTile(
          leading: const Icon(Icons.mail_outline),
          title: Text(context.l10n.responsywnoscWiadomosc(numer)),
          selected: numer == wybrana,
          onTap: () => onWybor(numer),
        );
      },
    );
  }
}

class SzczegolyWiadomosci extends StatelessWidget {
  const SzczegolyWiadomosci({super.key, required this.numer, this.onWstecz});

  final int? numer;
  final VoidCallback? onWstecz; // null: przycisk powrotu niepotrzebny

  @override
  Widget build(BuildContext context) {
    final numer = this.numer;
    final tekst = Theme.of(context).textTheme;
    if (numer == null) {
      return Center(child: Text(context.l10n.responsywnoscWybierz));
    }
    return ListView(
      padding: const EdgeInsets.all(24),
      children: [
        if (onWstecz != null)
          Align(
            alignment: AlignmentDirectional.centerStart,
            child: IconButton(
              icon: const BackButtonIcon(),
              tooltip: MaterialLocalizations.of(context).backButtonTooltip,
              onPressed: onWstecz,
            ),
          ),
        Text(
          context.l10n.responsywnoscWiadomosc(numer),
          style: tekst.headlineSmall,
        ),
        const SizedBox(height: 16),
        Text(context.l10n.responsywnoscTresc(numer), style: tekst.bodyLarge),
      ],
    );
  }
}
```

</details>

### Trzy szerokości, ten sam kod

Uruchom przykład i zmieniaj szerokość okna albo karty przeglądarki:

```console
$ flutter run -d chrome -t lib/m2_3/skrzynka.dart
$ flutter run -d macos -t lib/m2_3/skrzynka.dart
```

Przy 500 px okno jest wąskie: lista na całą szerokość, foldery w pasku na dole.

![Skrzynka przy 500 px: lista wiadomości i NavigationBar na dole](img/m2_3_skrzynka_500.png)

Przy 800 px (klasa średnia) foldery przechodzą do `NavigationRail` po lewej, ale treść nadal jest jednym panelem: lista albo wiadomość.

![Skrzynka przy 800 px: NavigationRail po lewej i lista](img/m2_3_skrzynka_800.png)

Przy 1200 px mieszczą się oba panele. Po kliknięciu „Wiadomość nr 2” jej treść pojawia się po prawej, a wiadomość na liście jest zaznaczona.

![Skrzynka przy 1200 px: rail, lista z zaznaczoną wiadomością nr 2 i jej treść po prawej](img/m2_3_skrzynka_1200.png)

### Jak to działa

Gdy zmieniasz rozmiar okna, silnik zgłasza nowy rozmiar, `MediaQuery` u góry drzewa dostaje nowe dane, a każdy widget, który wywołał `MediaQuery.sizeOf(context)`, jest oznaczany do przebudowy. W następnej klatce `build` w `_EkranSkrzynkiState` liczy klasę od nowa i zwraca inne drzewo. Obiekt `State` przeżywa tę zmianę, bo `EkranSkrzynki` stoi w tym samym miejscu drzewa: zmienia się tylko to, co zwraca jego `build`. Dlatego otwarta wiadomość zostaje otwarta, gdy zwężasz okno z 1200 do 500 px (test to potwierdza: przy 500 px widać treść wiadomości nr 2 i `NavigationBar`).

Inaczej jest z widgetami *pod* przełączanym fragmentem. `ListaWiadomosci` na szerokim oknie stoi w `SizedBox` wewnątrz `Row`, a na wąskim bezpośrednio w `Scaffold`. Dla Fluttera to inne miejsce w drzewie, więc powstają nowe elementy i nowy stan (np. pozycja przewinięcia listy). Dlatego ważne dane, takie jak `_wybrana`, trzymamy wyżej, w widgecie, którego pozycja się nie zmienia. To ta sama zasada co przy kluczach w [1.4](../01-widgety/04-stan-widgetu.md).

> **Na desktopie:** okno nowej aplikacji ma rozmiar zapisany w projekcie natywnym. W szablonie `flutter create` okno macOS ma 800 × 600 (plik `macos/Runner/Base.lproj/MainMenu.xib`), a okno Linuksa 1280 × 720 (`gtk_window_set_default_size` w `linux/runner/my_application.cc`). Ta sama skrzynka startuje więc na macOS w układzie średnim, a na Linuksie w szerokim. Gdy testujesz responsywność, nie polegaj na rozmiarze startowym: ciągnij krawędź okna.

> **Na webie:** szerokość to szerokość obszaru strony w karcie, a nie ekranu. Otwarte obok narzędzia programisty Chrome zwężają ją tak samo jak zmniejszenie okna. Powiększenie strony (Cmd/Ctrl i `+`) zmienia przelicznik pikseli logicznych na fizyczne, więc okno, które przy powiększeniu 100% ma dla Fluttera 1200 px szerokości, przy 200% ma tylko 600 px i zmienia klasę.

## Ćwiczenia

1. Na bardzo szerokim oknie chcesz rozwinąć rail, tak żeby podpisy stały obok ikon (`extended: true`). Dopisujesz `extended: true` i zostawiasz `labelType: NavigationRailLabelType.all`. Co się stanie i jak to poprawić?

   <details><summary>Odpowiedź</summary>

   Konstruktor `NavigationRail` ma asercję, która w trybie debug przerywa budowanie:

   ```console
   'package:material_ui/src/navigation_rail.dart': Failed assertion: line 130 pos 15: '!extended || (labelType == null || labelType == NavigationRailLabelType.none)': is not true.
   ```

   Rozwinięty rail sam pokazuje podpisy obok ikon, więc `labelType` musi być wtedy `null` albo `none`. Poprawnie: `extended: rozwiniety, labelType: rozwiniety ? null : NavigationRailLabelType.all`, gdzie `rozwiniety` to np. `MediaQuery.sizeOf(context).width >= 1200`.

   </details>

2. Kolega proponuje, żeby w skrzynce zamiast `MediaQuery.sizeOf` użyć `LayoutBuilder` owiniętego wokół całego `body`. Dlaczego przy oknie szerokim na 900 px skrzynka pokazałaby wtedy inny układ, niż się spodziewasz?

   <details><summary>Odpowiedź</summary>

   Decyzja o nawigacji dotyczy całego okna, a `LayoutBuilder` w `body` widzi tylko to, co zostało po `AppBar` i (na szerokim oknie) po railu. Gorzej: gdyby treść liczyła klasę po odjęciu raila (900 − 81 = 819 px), wyszłaby klasa średnia, czyli jeden panel, choć nawigacja zachowuje się jak dla szerokiego okna. Decyzje o szkielecie ekranu podejmuj na podstawie okna, a `LayoutBuilder` zostaw dla części, które mają się dopasować do swojego miejsca.

   </details>

3. Uruchamiasz skrzynkę na macOS bez zmiany rozmiaru okna. Którą klasę i jaki układ zobaczysz? A w przeglądarce w oknie szerokim na 1400 px z otwartymi narzędziami programisty zajmującymi 700 px?

   <details><summary>Odpowiedź</summary>

   Na macOS okno z szablonu ma 800 px szerokości, czyli klasę średnią: `NavigationRail` i jeden panel. W przeglądarce strona ma około 700 px (1400 minus narzędzia), więc też klasa średnia. Flutter widzi szerokość obszaru strony, a nie okna przeglądarki ani ekranu.

   </details>

## Ściągawka

| Pojęcie / API | Co robi | Kiedy |
|---|---|---|
| `MediaQuery.sizeOf(context)` | rozmiar okna (karty) w pikselach logicznych | szkielet ekranu, nawigacja |
| `MediaQuery.of(context).size` | to samo, ale przebudowa przy każdej zmianie `MediaQuery` | lepiej `sizeOf` |
| `LayoutBuilder(builder: (context, ograniczenia) …)` | miejsce od rodzica (`maxWidth`, `maxHeight`) | komponenty, które stoją w różnych miejscach |
| klasy szerokości M3 | < 600 wąska (compact), 600–839 średnia (medium), ≥ 840 szeroka (expanded) | wspólne progi dla całej aplikacji |
| `switch (szerokosc) { < 600 => … }` | wzorce relacyjne | zamiana szerokości na klasę |
| `NavigationBar` + `NavigationDestination` (`label: String`) | pasek nawigacji na dole | wąskie okno |
| `NavigationRail` + `NavigationRailDestination` (`label: Widget`) | kolumna nawigacji z boku, w `Row` | średnie i szerokie okno |
| `extended: true` | rail z podpisami obok ikon | wymaga `labelType` `null` albo `none` |
| lista + szczegóły | `Row(SizedBox(lista), VerticalDivider, Expanded(szczegóły))` | szerokie okno |
| stan wyżej niż przełączany układ | `State` nie ginie przy zmianie szerokości | otwarta wiadomość, wybrany folder |

## Podsumowanie

1. Responsywność we Flutterze to zwykłe `build`: gdy zmienia się rozmiar okna, widget buduje się ponownie i zwraca inne drzewo.
2. `MediaQuery.sizeOf` mówi, jak duże jest okno, a `LayoutBuilder`, ile miejsca dostał konkretny widget. Szkielet ekranu decyduje według okna, komponenty według swojego miejsca.
3. Wspólne progi (600 i 840 px, jak w Material 3) zamknięte w jednej funkcji sprawiają, że cała aplikacja zmienia układ w tych samych miejscach.
4. Na wąskim oknie nawigacja idzie do `NavigationBar` na dole, na szerszym do `NavigationRail` z boku. Oba korzystają z tego samego stanu.
5. Układ „lista i szczegóły” to `Row` z dwoma panelami na szerokim oknie i jeden panel z przyciskiem powrotu na węższym. Stan otwartej wiadomości jest niezależny od układu, więc przeżywa zmianę szerokości.
6. Okno desktopowe i karta przeglądarki zmieniają rozmiar w trakcie działania. Rozmiar startowy okna zależy od projektu natywnego (800 × 600 na macOS, 1280 × 720 na Linuksie w szablonie).
