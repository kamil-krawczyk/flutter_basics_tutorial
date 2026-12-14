---
id: "1.5"
title: "Interakcja: przyciski, gesty i mysz"
difficulty: "beginner"
section: "01-widgety"
prerequisites:
  - "Stan widgetu: StatefulWidget, setState i klucze"
  - "Listy i przewijanie"
---

# 1.5 Interakcja: przyciski, gesty i mysz

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Stan widgetu: StatefulWidget, setState i klucze](04-stan-widgetu.md), [Listy i przewijanie](03-listy.md)
- **Cele nauki:**
  1. Dobierać przyciski Material 3 do wagi akcji: `FilledButton`, `FilledButton.tonal`, `OutlinedButton`, `TextButton`, `IconButton`
  2. Wyłączać przyciski przez `onPressed: null` zamiast osobnej flagi
  3. Wiedzieć, kiedy wystarczy `GestureDetector`, a kiedy potrzebny jest `InkWell`
  4. Obsługiwać mysz: najechanie (`MouseRegion`), kursory (`SystemMouseCursors`), podpowiedzi (`Tooltip`) i prawy przycisk
  5. Znać różnice między desktopem a przeglądarką: kursor nad przyciskami i menu kontekstowe przeglądarki

---

Aplikacja desktopowa i webowa żyje z myszy i klawiatury. Użytkownik oczekuje, że przycisk zareaguje na najechanie, że kursor podpowie, co da się kliknąć, że prawy przycisk zrobi coś sensownego, a dymek wyjaśni ikonę bez podpisu. Flutter wywodzi się z telefonów, ale wszystko to ma: część dostajesz za darmo z widgetów Material, resztę dokładasz kilkoma widgetami z biblioteki bazowej.

W tym module zbudujesz dwa ekrany. Pierwszy to zestaw przycisków Material 3 z przełącznikiem, który je wszystkie wyłącza. Drugi to plac zabaw dla myszy: pole reagujące na najechanie, dwa pola reagujące na lewy i prawy przycisk (jedno na `GestureDetector`, drugie na `InkWell`) i podpowiedź na ikonie.

## 1. Przyciski Material 3

Material 3 ma kilka rodzajów przycisków, które różnią się **wagą wizualną**, a nie zachowaniem. Wszystkie przyjmują `onPressed` i `child`. Wybierasz je według tego, jak ważna jest akcja:

| Przycisk | Wygląd | Kiedy |
|---|---|---|
| `FilledButton` | wypełniony kolorem `primary` | główna akcja ekranu (Zapisz, Wyślij); zwykle jeden na ekran |
| `FilledButton.tonal` | wypełniony kolorem `secondaryContainer` | ważna, ale nie główna (Podgląd) |
| `OutlinedButton` | sama ramka | akcja drugorzędna obok głównej (Eksportuj) |
| `TextButton` | sam tekst | najmniej ważna (Anuluj, Więcej), w dialogach i paskach |
| `IconButton` | sama ikona, warianty `.filled`, `.filledTonal`, `.outlined` | akcje w paskach narzędzi; zawsze z `tooltip` |

Jest jeszcze `ElevatedButton` (z cieniem), w Material 3 używany rzadziej. Przyciski tekstowe mają też warianty z ikoną: `FilledButton.icon`, `FilledButton.tonalIcon`, `OutlinedButton.icon`, `TextButton.icon` (z parametrami `icon` i `label`). `FilledButton.icon` widziałeś w module 1.4.

### Wyłączony przycisk to `onPressed: null`

Przyciski Fluttera nie mają parametru `enabled`. Przycisk jest wyłączony wtedy i tylko wtedy, gdy jego `onPressed` (i `onLongPress`) to `null`. Wygląda to na skrót, ale jest wygodne: warunek aktywności i akcja są w jednym miejscu, a przycisk sam zmienia wygląd, kursor i to, co ogłasza czytnik ekranu.

W przykładzie przełącznik `SwitchListTile` zmienia pole `_aktywne`, a `build` liczy jedną zmienną `akcja`, którą dostają wszystkie przyciski. Typ `VoidCallback?` mówi wprost: funkcja albo `null`.

```dart nocheck
    // null wyłącza przycisk: to jedyny „przełącznik” aktywności.
    final VoidCallback? akcja = _aktywne ? _kliknij : null;
```

Każdy przycisk dostaje tę samą akcję. `IconButton` nie ma tekstu, więc ma `tooltip`: to podpowiedź po najechaniu myszą i jednocześnie etykieta dla czytnika ekranu.

```dart nocheck
                IconButton(
                  onPressed: akcja,
                  tooltip: l10n.interakcjaPrzyciskiUlubione,
                  icon: const Icon(Icons.favorite_border),
                ),
```

Przyciski układa `Wrap` zamiast `Row`: gdy okno jest wąskie, przechodzą do następnego wiersza zamiast przepełniać ekran (przepełnienie `Row` znasz z [modułu 1.2](02-layout.md)).

<details><summary>Pełny plik: <code>lib/m1_5/przyciski.dart</code> (81 linii)</summary>

```dart
// plik: lib/m1_5/przyciski.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranPrzyciskow()));

class EkranPrzyciskow extends StatefulWidget {
  const EkranPrzyciskow({super.key});

  @override
  State<EkranPrzyciskow> createState() => _EkranPrzyciskowState();
}

class _EkranPrzyciskowState extends State<EkranPrzyciskow> {
  bool _aktywne = true;
  int _klikniecia = 0;

  void _kliknij() => setState(() => _klikniecia++);

  @override
  Widget build(BuildContext context) {
    final l10n = context.l10n;
    // null wyłącza przycisk: to jedyny „przełącznik” aktywności.
    final VoidCallback? akcja = _aktywne ? _kliknij : null;
    return Scaffold(
      appBar: AppBar(title: Text(l10n.interakcjaPrzyciskiTytul)),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          spacing: 16,
          children: [
            SwitchListTile(
              title: Text(l10n.interakcjaPrzyciskiAktywne),
              value: _aktywne,
              onChanged: (wartosc) => setState(() => _aktywne = wartosc),
            ),
            Wrap(
              spacing: 12,
              runSpacing: 12,
              crossAxisAlignment: WrapCrossAlignment.center,
              children: [
                FilledButton(
                  onPressed: akcja,
                  child: Text(l10n.interakcjaPrzyciskiZapisz),
                ),
                FilledButton.tonal(
                  onPressed: akcja,
                  child: Text(l10n.interakcjaPrzyciskiPodglad),
                ),
                OutlinedButton(
                  onPressed: akcja,
                  child: Text(l10n.interakcjaPrzyciskiEksportuj),
                ),
                TextButton(
                  onPressed: akcja,
                  child: Text(l10n.interakcjaPrzyciskiAnuluj),
                ),
                IconButton(
                  onPressed: akcja,
                  tooltip: l10n.interakcjaPrzyciskiUlubione,
                  icon: const Icon(Icons.favorite_border),
                ),
                IconButton.filled(
                  onPressed: akcja,
                  tooltip: l10n.interakcjaPrzyciskiDodaj,
                  icon: const Icon(Icons.add),
                ),
              ],
            ),
            Text(
              l10n.interakcjaPrzyciskiKlikniecia(_klikniecia),
              style: Theme.of(context).textTheme.titleMedium,
            ),
          ],
        ),
      ),
    );
  }
}
```

</details>

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "interakcjaPrzyciskiTytul": "Przyciski",
  "@interakcjaPrzyciskiTytul": {"description": "Tytuł ekranu z przyciskami (moduł 1.5)"},
  "interakcjaPrzyciskiAktywne": "Przyciski aktywne",
  "@interakcjaPrzyciskiAktywne": {"description": "Przełącznik włączający i wyłączający przyciski (moduł 1.5)"},
  "interakcjaPrzyciskiZapisz": "Zapisz",
  "@interakcjaPrzyciskiZapisz": {"description": "Przykładowy przycisk główny (moduł 1.5)"},
  "interakcjaPrzyciskiPodglad": "Podgląd",
  "@interakcjaPrzyciskiPodglad": {"description": "Przykładowy przycisk tonalny (moduł 1.5)"},
  "interakcjaPrzyciskiEksportuj": "Eksportuj",
  "@interakcjaPrzyciskiEksportuj": {"description": "Przykładowy przycisk z obramowaniem (moduł 1.5)"},
  "interakcjaPrzyciskiAnuluj": "Anuluj",
  "@interakcjaPrzyciskiAnuluj": {"description": "Przykładowy przycisk tekstowy (moduł 1.5)"},
  "interakcjaPrzyciskiUlubione": "Dodaj do ulubionych",
  "@interakcjaPrzyciskiUlubione": {"description": "Podpowiedź przycisku-ikony z sercem (moduł 1.5)"},
  "interakcjaPrzyciskiDodaj": "Dodaj",
  "@interakcjaPrzyciskiDodaj": {"description": "Podpowiedź wypełnionego przycisku-ikony (moduł 1.5)"},
  "interakcjaPrzyciskiKlikniecia": "Liczba kliknięć: {liczba}",
  "@interakcjaPrzyciskiKlikniecia": {
    "description": "Licznik kliknięć wszystkich przycisków (moduł 1.5)",
    "placeholders": {"liczba": {"type": "int"}}
  },
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "interakcjaPrzyciskiTytul": "Buttons",
  "interakcjaPrzyciskiAktywne": "Buttons enabled",
  "interakcjaPrzyciskiZapisz": "Save",
  "interakcjaPrzyciskiPodglad": "Preview",
  "interakcjaPrzyciskiEksportuj": "Export",
  "interakcjaPrzyciskiAnuluj": "Cancel",
  "interakcjaPrzyciskiUlubione": "Add to favorites",
  "interakcjaPrzyciskiDodaj": "Add",
  "interakcjaPrzyciskiKlikniecia": "Clicks: {liczba}",
```

Uruchom:

```console
$ flutter run -d chrome -t lib/m1_5/przyciski.dart
```

![Sześć przycisków Material 3 od najmocniejszego do najsłabszego](img/m1_5_przyciski.png)

Od lewej: `FilledButton`, `FilledButton.tonal`, `OutlinedButton`, `TextButton`, `IconButton` i `IconButton.filled`. Wszystkie kolory pochodzą z motywu (o motywie w [module 2.1](../02-wyglad/01-motyw.md)), żaden nie jest wpisany w kodzie. Po wyłączeniu przełącznika:

![Te same przyciski wyłączone: wyszarzone](img/m1_5_przyciski_wylaczone.png)

Przyciski są wyszarzone, nie reagują na kliknięcia, a licznik stoi. Nie napisałeś do tego ani linii kodu wyglądu.

> **Pułapka:** `onPressed: () {}` (pusta funkcja) to **włączony** przycisk, który nic nie robi. Jeśli akcja jest chwilowo niedostępna, przekaż `null`, żeby użytkownik to widział.

## 2. Kursor nad przyciskiem: desktop to nie web

Najedź myszą na „Zapisz” w Chrome: kursor zmienia się w rączkę. Uruchom ten sam przykład na desktopie:

```console
$ flutter run -d macos -t lib/m1_5/przyciski.dart
```

Tu kursor nad przyciskiem zostaje **zwykłą strzałką**. To nie błąd, tylko świadoma decyzja frameworka. Przyciski Material i `InkWell` domyślnie używają kursora `WidgetStateMouseCursor.adaptiveClickable`, który w kodzie Fluttera (`widgets/widget_state.dart`) wygląda tak:

```dart nocheck
  static MouseCursor _adaptiveClickable(Set<WidgetState> states) {
    if (states.contains(WidgetState.disabled)) {
      return SystemMouseCursors.basic;
    }
    return kIsWeb ? SystemMouseCursors.click : SystemMouseCursors.basic;
  }
```

W przeglądarce rączka nad klikalnym elementem to norma (tak zachowują się linki i przyciski HTML). W natywnych aplikacjach desktopowych przyciski zwykle nie zmieniają kursora, więc Flutter naśladuje konwencję platformy. Nad wyłączonym przyciskiem kursor jest zawsze strzałką.

> **Na desktopie:** jeśli mimo to chcesz rączki nad jakimś elementem, ustaw ją jawnie: `mouseCursor: SystemMouseCursors.click` w `InkWell`, `style: FilledButton.styleFrom(enabledMouseCursor: SystemMouseCursors.click)` w przycisku albo owiń element w `MouseRegion` (sekcja 4). Rób to oszczędnie, bo przyciski, które zachowują się inaczej niż w reszcie systemu, wyglądają obco.

## 3. `GestureDetector` czy `InkWell`

Przyciski są wygodne, ale czasem klikalny ma być dowolny fragment interfejsu: kafelek, obrazek, wiersz. Są do tego dwa widgety, które z zewnątrz wyglądają podobnie (oba mają `onTap`, `onDoubleTap`, `onLongPress`, `onSecondaryTap`…), a w praktyce bardzo się różnią.

**`GestureDetector`** (biblioteka `widgets`) tylko rozpoznaje gesty. Nie rysuje niczego, nie zmienia kursora, nie da się do niego dojść klawiszem Tab i nie reaguje na Enter. Dobry do gestów „surowych”: przeciągania, skalowania, własnych kontrolek, które same rysują swój stan.

**`InkWell`** (biblioteka `material_ui`) to klikalny obszar w stylu Material: przy kliknięciu rozchodzi się „fala atramentu” (ripple), przy najechaniu i przy fokusie pojawia się podświetlenie, da się do niego dojść Tabem i aktywować Enterem, a na webie kursor zmienia się w rączkę. Na tym oparte są wszystkie przyciski Material i `ListTile`.

Zasada praktyczna: jeśli coś ma się **zachowywać jak przycisk**, użyj przycisku albo `InkWell`. `GestureDetector` zostaw dla gestów, które nie są kliknięciem, i dla miejsc, gdzie świadomie nie chcesz efektów Material.

`InkWell` rysuje falę na najbliższym przodku `Material`, dlatego w przykładzie jest owinięty w `Material` z kolorem tła. Kolor ustawiasz na `Material`, a nie na dziecku `InkWell`: nieprzezroczyste dziecko zasłoniłoby falę.

```dart nocheck
                  child: Material(
                    color: schemat.surfaceContainer,
                    child: InkWell(
                      onTap: _lewyKlik,
                      onSecondaryTapUp: _prawy,
```

> **Pułapka:** `InkWell` bez przodka `Material` nie zbuduje się. W trybie debug zobaczysz czerwony ekran i w konsoli:
>
> ```text
> No Material widget found.
> _InkResponseStateWidget widgets require a Material widget
> ancestor within the closest LookupBoundary.
> ```
>
> `Scaffold`, `Card` i `Dialog` zawierają `Material`, więc w typowym ekranie problem nie występuje. Pojawia się, gdy `InkWell` stoi np. bezpośrednio w `MaterialApp.home` albo w nakładce. Naprawa: owiń go w `Material` (z `color` albo `type: MaterialType.transparency`).

## 4. Mysz: najechanie, kursor, podpowiedź, prawy przycisk

Na telefonie nie ma „najechania”: palec albo dotyka ekranu, albo nie. Mysz cały czas ma pozycję, więc aplikacja desktopowa może reagować, zanim użytkownik cokolwiek kliknie. Służy do tego **`MouseRegion`**:

- `onEnter` i `onExit` — kursor wszedł do obszaru i z niego wyszedł,
- `onHover` — kursor porusza się w obszarze (dostajesz pozycję),
- `cursor` — kursor pokazywany nad obszarem, np. `SystemMouseCursors.click` (rączka), `.text` (kreska do tekstu), `.move`, `.forbidden`, `.resizeLeftRight`.

W przykładzie pole zmienia kolor i napis, gdy kursor jest nad nim. Najechanie to stan jak każdy inny, więc trzymasz go w polu `State` i zmieniasz przez `setState`. Kolory pochodzą z `colorScheme`: kontener w spoczynku ma `surfaceContainerHighest`, a pod kursorem `primaryContainer`; tekst dostaje odpowiadający kolor „on…”, żeby zawsze był czytelny.

```dart nocheck
            MouseRegion(
              cursor: SystemMouseCursors.click,
              onEnter: (_) => setState(() => _nadPolem = true),
              onExit: (_) => setState(() => _nadPolem = false),
```

`MouseRegion` nie obsługuje kliknięć, tylko ruch kursora. Kursor ustawiony w `cursor` działa jednak wszędzie, także na desktopie, bo podajesz go jawnie.

**Prawy przycisk** obsługują `onSecondaryTap` (bez szczegółów) i `onSecondaryTapUp` (z pozycją kliknięcia). Oba są w `GestureDetector` i w `InkWell`. Pozycja przydaje się do pokazania menu kontekstowego w miejscu kliknięcia; tu tylko ją wypisujemy. `localPosition` to współrzędne względem klikniętego widgetu, `globalPosition` względem okna.

```dart nocheck
  void _prawy(TapUpDetails szczegoly) {
    setState(() => _prawyKlik = szczegoly.localPosition);
  }
```

**Podpowiedź** (`Tooltip`) pokazuje się po najechaniu myszą od razu, bez opóźnienia (domyślne `waitDuration` to zero), i znika chwilę po zjechaniu. Na ekranie dotykowym pokazuje się po przytrzymaniu palca. `IconButton` ma parametr `tooltip`, który robi to za ciebie; dowolny inny widget owijasz w `Tooltip(message: …, child: …)`. Tekst podpowiedzi to tekst dla użytkownika, więc idzie przez `l10n`.

<details><summary>Pełny plik: <code>lib/m1_5/mysz.dart</code> (139 linii)</summary>

```dart
// plik: lib/m1_5/mysz.dart
import 'package:flutter/foundation.dart';
import 'package:flutter/services.dart';
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() {
  WidgetsFlutterBinding.ensureInitialized();
  if (kIsWeb) {
    // Na webie prawy klik domyślnie otwiera też menu przeglądarki.
    BrowserContextMenu.disableContextMenu();
  }
  runApp(const AplikacjaPrzykladu(ekran: EkranMyszy()));
}

class EkranMyszy extends StatefulWidget {
  const EkranMyszy({super.key});

  @override
  State<EkranMyszy> createState() => _EkranMyszyState();
}

class _EkranMyszyState extends State<EkranMyszy> {
  bool _nadPolem = false;
  int _lewe = 0;
  Offset? _prawyKlik;

  void _lewyKlik() => setState(() => _lewe++);

  void _prawy(TapUpDetails szczegoly) {
    setState(() => _prawyKlik = szczegoly.localPosition);
  }

  void _wyczysc() {
    setState(() {
      _lewe = 0;
      _prawyKlik = null;
    });
  }

  @override
  Widget build(BuildContext context) {
    final l10n = context.l10n;
    final schemat = Theme.of(context).colorScheme;
    final style = Theme.of(context).textTheme;
    final punkt = _prawyKlik;
    return Scaffold(
      appBar: AppBar(
        title: Text(l10n.interakcjaMyszTytul),
        actions: [
          IconButton(
            onPressed: _wyczysc,
            tooltip: l10n.interakcjaMyszWyczysc,
            icon: const Icon(Icons.clear_all),
          ),
        ],
      ),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.stretch,
          spacing: 16,
          children: [
            // 1. Najechanie kursorem i własny kursor.
            MouseRegion(
              cursor: SystemMouseCursors.click,
              onEnter: (_) => setState(() => _nadPolem = true),
              onExit: (_) => setState(() => _nadPolem = false),
              child: Container(
                height: 72,
                alignment: Alignment.center,
                decoration: BoxDecoration(
                  color: _nadPolem
                      ? schemat.primaryContainer
                      : schemat.surfaceContainerHighest,
                  borderRadius: BorderRadius.circular(12),
                ),
                child: Text(
                  _nadPolem
                      ? l10n.interakcjaMyszNad
                      : l10n.interakcjaMyszNajedz,
                  style: style.titleMedium?.copyWith(
                    color: _nadPolem
                        ? schemat.onPrimaryContainer
                        : schemat.onSurfaceVariant,
                  ),
                ),
              ),
            ),
            // 2. Ten sam gest: surowy GestureDetector i materiałowy InkWell.
            Row(
              spacing: 16,
              children: [
                Expanded(
                  child: GestureDetector(
                    onTap: _lewyKlik,
                    onSecondaryTapUp: _prawy,
                    child: Container(
                      height: 96,
                      alignment: Alignment.center,
                      color: schemat.surfaceContainer,
                      child: Text('GestureDetector', style: style.titleSmall),
                    ),
                  ),
                ),
                Expanded(
                  child: Material(
                    color: schemat.surfaceContainer,
                    child: InkWell(
                      onTap: _lewyKlik,
                      onSecondaryTapUp: _prawy,
                      child: SizedBox(
                        height: 96,
                        child: Center(
                          child: Text('InkWell', style: style.titleSmall),
                        ),
                      ),
                    ),
                  ),
                ),
              ],
            ),
            Text(l10n.interakcjaMyszLewe(_lewe), style: style.bodyLarge),
            Text(
              punkt == null
                  ? l10n.interakcjaMyszBrakPrawego
                  : l10n.interakcjaMyszPrawy(
                      punkt.dx.round(),
                      punkt.dy.round(),
                    ),
              style: style.bodyLarge,
            ),
          ],
        ),
      ),
    );
  }
}
```

</details>

Napisy `GestureDetector` i `InkWell` na polach to nazwy klas, więc zostają w kodzie, jak inne nazwy własne. Resztę dopisz do plików ARB.

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "interakcjaMyszTytul": "Mysz",
  "@interakcjaMyszTytul": {"description": "Tytuł ekranu o obsłudze myszy (moduł 1.5)"},
  "interakcjaMyszWyczysc": "Wyczyść",
  "@interakcjaMyszWyczysc": {"description": "Podpowiedź przycisku zerującego liczniki kliknięć (moduł 1.5)"},
  "interakcjaMyszNajedz": "Najedź tu kursorem",
  "@interakcjaMyszNajedz": {"description": "Pole reagujące na najechanie myszą, stan spoczynkowy (moduł 1.5)"},
  "interakcjaMyszNad": "Kursor jest nad polem",
  "@interakcjaMyszNad": {"description": "Pole reagujące na najechanie myszą, kursor nad polem (moduł 1.5)"},
  "interakcjaMyszLewe": "Liczba kliknięć lewym przyciskiem: {liczba}",
  "@interakcjaMyszLewe": {
    "description": "Licznik kliknięć lewym przyciskiem myszy (moduł 1.5)",
    "placeholders": {"liczba": {"type": "int"}}
  },
  "interakcjaMyszBrakPrawego": "Nie było jeszcze kliknięcia prawym przyciskiem",
  "@interakcjaMyszBrakPrawego": {"description": "Brak kliknięcia prawym przyciskiem myszy (moduł 1.5)"},
  "interakcjaMyszPrawy": "Prawy przycisk w punkcie ({x}, {y})",
  "@interakcjaMyszPrawy": {
    "description": "Pozycja ostatniego kliknięcia prawym przyciskiem względem pola (moduł 1.5)",
    "placeholders": {"x": {"type": "int"}, "y": {"type": "int"}}
  },
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "interakcjaMyszTytul": "Mouse",
  "interakcjaMyszWyczysc": "Clear",
  "interakcjaMyszNajedz": "Hover here",
  "interakcjaMyszNad": "The pointer is over the box",
  "interakcjaMyszLewe": "Left-button clicks: {liczba}",
  "interakcjaMyszBrakPrawego": "No right-button click yet",
  "interakcjaMyszPrawy": "Right button at ({x}, {y})",
```

Uruchom w przeglądarce, kliknij raz lewym przyciskiem pole `InkWell`, potem prawym pole `GestureDetector` i najedź na górne pole:

```console
$ flutter run -d chrome -t lib/m1_5/mysz.dart
```

![Pole pod kursorem zmienia kolor, poniżej liczniki lewego i prawego przycisku](img/m1_5_mysz.png)

Górne pole ma kolor `primaryContainer` i napis „Kursor jest nad polem”, bo kursor stoi nad nim. Lewe kliknięcie w `InkWell` zostało policzone, a prawe kliknięcie w `GestureDetector` zapisało swoją pozycję względem tego pola. Najedź jeszcze na ikonę w prawym górnym rogu: pokaże się podpowiedź „Wyczyść”. Porównaj też oba dolne pola: `InkWell` przy najechaniu lekko ciemnieje i przy kliknięciu rozchodzi się po nim fala, `GestureDetector` nie zmienia się wcale.

Spróbuj też klawiatury: naciśnij Tab dwa razy. Pierwszy Tab zaznacza ikonę „Wyczyść”, drugi od razu pole `InkWell` (podświetla się kolorem fokusu), z pominięciem `GestureDetector`. Enter liczy wtedy kliknięcie, tak jakbyś kliknął myszą.

### Jak to działa: menu kontekstowe przeglądarki

Na desktopie prawy przycisk nad aplikacją Fluttera nie robi nic, czego sam nie zaprogramujesz. W przeglądarce jest inaczej: kliknięcie prawym przyciskiem w stronę otwiera **menu kontekstowe przeglądarki** (Wstecz, Zapisz jako, Zbadaj…). Flutter web domyślnie go nie blokuje, więc bez dodatkowego kodu użytkownik zobaczyłby menu Chrome na wierzchu twojej aplikacji, a twój `onSecondaryTapUp` i tak by się wykonał.

Dlatego `main` tego przykładu wyłącza menu przeglądarki:

```dart nocheck
void main() {
  WidgetsFlutterBinding.ensureInitialized();
  if (kIsWeb) {
    // Na webie prawy klik domyślnie otwiera też menu przeglądarki.
    BrowserContextMenu.disableContextMenu();
  }
  runApp(const AplikacjaPrzykladu(ekran: EkranMyszy()));
}
```

- `BrowserContextMenu` (z `package:flutter/services.dart`) wysyła do silnika komunikat przez kanał platformy. Kanały działają dopiero po zainicjalizowaniu powiązania z silnikiem, a `runApp` robi to dopiero w swoim wnętrzu. Dlatego wcześniej wołamy `WidgetsFlutterBinding.ensureInitialized()`.
- Warunek `if (kIsWeb)` jest konieczny, a nie tylko porządkowy: `disableContextMenu` zaczyna się od `assert(kIsWeb, 'This has no effect on platforms other than web.')`, więc wywołany na desktopie w trybie debug przerwie start aplikacji.
- Wyłączenie działa dla całej aplikacji. Zablokujesz w ten sposób także menu przeglądarki nad polami tekstowymi (z „Kopiuj” i „Wklej”), więc rób to tylko w aplikacjach, które mają własne menu kontekstowe.

> **Na webie:** w ekranie z przyciskami (bez tego kodu) prawy klik otwiera menu Chrome, a w ekranie myszy już nie. Przy przechwytywaniu zdarzeń w przeglądarce wygląda to tak: zdarzenie `contextmenu` w pierwszym przypadku nie jest zablokowane (`defaultPrevented == false`), w drugim jest (`true`).

**Przewijanie kółkiem** nie wymaga żadnego kodu: każda lista i każdy `SingleChildScrollView` reaguje na kółko i gest na touchpadzie, a przeciąganie myszą świadomie nie przewija. Szczegóły, w tym Shift + kółko dla list poziomych, są w [module 1.3](03-listy.md).

## Ćwiczenia

1. W ekranie przycisków główna akcja „Zapisz” ma być aktywna tylko wtedy, gdy licznik kliknięć jest mniejszy niż 5, a pozostałe przyciski tak jak dotąd. Co zmienisz?

   <details><summary>Odpowiedź</summary>

   Wystarczy dać `FilledButton` własny warunek: `onPressed: _aktywne && _klikniecia < 5 ? _kliknij : null`. Po piątym kliknięciu `setState` przebuduje ekran, warunek da `null` i przycisk sam się wyszarzy. Nie potrzebujesz żadnego pola „czy Zapisz jest aktywny”: aktywność wynika ze stanu, który już masz.

   </details>

2. Kolega owinął kafelek w `GestureDetector(onTap: …)` i pyta, dlaczego „przycisk” nie reaguje na Tab i Enter, a na webie nie pokazuje rączki. Co mu doradzisz?

   <details><summary>Odpowiedź</summary>

   `GestureDetector` tylko rozpoznaje gesty wskaźnika: nie bierze udziału w nawigacji fokusem, nie obsługuje klawiszy i nie ustawia kursora. Jeśli kafelek ma zachowywać się jak przycisk, niech użyje `InkWell` w `Material` (albo gotowego `ListTile`, `Card` z `InkWell`, przycisku). Dostanie fokus, Enter, podświetlenie przy najechaniu, falę i kursor zgodny z platformą.

   </details>

3. Dodaj do pola `MouseRegion` wyświetlanie pozycji kursora w czasie ruchu (np. „Kursor w punkcie (120, 30)”). Którego parametru `MouseRegion` użyjesz i czy wystarczy ci istniejący klucz ARB?

   <details><summary>Odpowiedź</summary>

   `onHover: (zdarzenie) => setState(() => _pozycja = zdarzenie.localPosition)`, a w `onExit` wyzeruj `_pozycja`. Istniejący klucz `interakcjaMyszPrawy` mówi o prawym przycisku, więc go nie używaj: dodaj nowy klucz z parametrami `x` i `y`, np. `interakcjaMyszPozycja`: „Kursor w punkcie ({x}, {y})”. Każdy tekst ma znaczyć jedną rzecz, inaczej tłumacz nie będzie wiedział, co przetłumaczyć.

   </details>

## Ściągawka

| Pojęcie / API | Co to jest | Zapamiętaj |
|---|---|---|
| `FilledButton` / `.tonal` | przycisk główny / ważny | jeden główny na ekran |
| `OutlinedButton`, `TextButton` | przyciski drugorzędne | mniejsza waga wizualna |
| `IconButton` (+ `.filled`, `.filledTonal`, `.outlined`) | przycisk z ikoną | zawsze z `tooltip` |
| `onPressed: null` | wyłączony przycisk | brak parametru `enabled`; `() {}` to przycisk włączony |
| kursor nad przyciskiem | `adaptiveClickable` | rączka na webie, strzałka na desktopie |
| `GestureDetector` | surowe gesty | bez efektów, kursora, fokusu i klawiatury |
| `InkWell` | klikalny obszar Material | fala, podświetlenie, fokus, Enter; wymaga przodka `Material` |
| `MouseRegion` | najechanie i kursor | `onEnter`, `onExit`, `onHover`, `cursor` |
| `SystemMouseCursors` | kursory systemowe | `.click`, `.text`, `.move`, `.forbidden`, `.basic` |
| `Tooltip` / `tooltip:` | podpowiedź | najechanie myszą (od razu) albo przytrzymanie palca; tekst z `l10n` |
| `onSecondaryTap(Up)` | prawy przycisk | `TapUpDetails.localPosition` / `globalPosition` |
| `BrowserContextMenu.disableContextMenu()` | wyłącza menu przeglądarki | tylko `if (kIsWeb)`, po `ensureInitialized()` |

## Podsumowanie

1. Przyciski Material 3 różnią się wagą wizualną: `FilledButton` dla głównej akcji, potem `FilledButton.tonal`, `OutlinedButton`, `TextButton`; `IconButton` zawsze z `tooltip`.
2. Przycisk jest wyłączony, gdy `onPressed` to `null`. Warunek aktywności liczysz w `build` ze stanu.
3. Przyciski i `InkWell` pokazują rączkę tylko na webie; na desktopie zostaje strzałka, zgodnie z konwencją natywnych aplikacji.
4. `GestureDetector` to surowe gesty bez efektów i bez klawiatury. Coś, co ma działać jak przycisk, buduj na `InkWell` (w `Material`) albo na gotowym przycisku.
5. `MouseRegion` daje najechanie i własny kursor, `onSecondaryTapUp` prawy przycisk z pozycją, a `Tooltip` podpowiedź po najechaniu.
6. W przeglądarce prawy przycisk otwiera domyślnie menu Chrome; jeśli masz własne menu, wyłącz je przez `BrowserContextMenu.disableContextMenu()` tylko na webie.
