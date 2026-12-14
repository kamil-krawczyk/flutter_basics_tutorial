---
id: "1.4"
title: "Stan widgetu: StatefulWidget, setState i klucze"
difficulty: "beginner"
section: "01-widgety"
prerequisites:
  - "Widgety bezstanowe"
  - "Układ: Row, Column, Stack i ograniczenia"
---

# 1.4 Stan widgetu: StatefulWidget, setState i klucze

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Widgety bezstanowe](01-widgety-bezstanowe.md), [Układ: Row, Column, Stack i ograniczenia](02-layout.md)
- **Cele nauki:**
  1. Napisać `StatefulWidget` z klasą `State` i rozumieć, dlaczego to dwie klasy
  2. Wiedzieć, co naprawdę robi `setState` (i czego nie robi)
  3. Znać cykl życia `State`: `initState`, `didChangeDependencies`, `didUpdateWidget`, `dispose`
  4. Tworzyć i zwalniać zasoby (zegary, kontrolery) we właściwych miejscach
  5. Rozpoznać sytuację, w której potrzebny jest klucz (`ValueKey`), i wiedzieć, co się dzieje bez niego
  6. Rozumieć, co hot reload zachowuje, a co resetuje

---

Do tej pory każdy ekran był funkcją swoich parametrów: te same dane wejściowe dawały zawsze ten sam obraz. Prawdziwe aplikacje pamiętają jednak rzeczy, które się zmieniają: licznik kliknięć, zaznaczone pole, upływający czas. `StatelessWidget` nie ma gdzie tego trzymać, bo jego pola są `final`, a sam obiekt jest wyrzucany przy każdej przebudowie.

W tym module zbudujesz trzy małe przykłady: licznik (najprostszy stan), stoper, który pokazuje cały cykl życia stanu, oraz listę zadań, na której zobaczysz, jak bez klucza zaznaczenie „przeskakuje” na niewłaściwe zadanie.

## 1. Pierwszy stan: licznik

`StatefulWidget` składa się z dwóch klas. Pierwsza, sam widget, jest tak samo niezmienna jak `StatelessWidget`: trzyma tylko konfigurację od rodzica i ma jedną metodę, `createState()`. Druga, podklasa `State<T>`, to obiekt, który Flutter tworzy **raz** i trzyma przy elemencie w drzewie tak długo, jak widget stoi w tym samym miejscu. To w niej są zmienne pola i to ona ma metodę `build`.

Dlaczego dwie klasy, a nie jedna ze zmiennymi polami? Bo widgety są tanie i jednorazowe: rodzic przy każdej swojej przebudowie tworzy nowy obiekt `EkranLicznika`. Gdyby licznik siedział w widgecie, ginąłby przy każdej przebudowie rodzica. `State` żyje obok, w drzewie elementów (pamiętasz trzy drzewa z [modułu 0.1](../00-start/01-flutter-w-pigulce.md)?), i przeżywa kolejne wersje widgetu.

> **Jak czytać kod.** Podkreślnik na początku nazwy (`_EkranLicznikaState`, `_licznik`) to w Darcie prywatność na poziomie biblioteki. Klasa stanu jest prywatna, bo nikt poza widgetem nie powinien jej tworzyć ani wołać.

```dart
// plik: lib/m1_4/licznik.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranLicznika()));

/// Widget: niezmienna konfiguracja. Tu nie ma żadnych pól.
class EkranLicznika extends StatefulWidget {
  const EkranLicznika({super.key});

  @override
  State<EkranLicznika> createState() => _EkranLicznikaState();
}

/// State: obiekt, który przeżywa kolejne wywołania build.
class _EkranLicznikaState extends State<EkranLicznika> {
  int _licznik = 0;

  void _zwieksz() {
    setState(() {
      _licznik++;
    });
  }

  @override
  Widget build(BuildContext context) {
    final l10n = context.l10n;
    return Scaffold(
      appBar: AppBar(title: Text(l10n.stanLicznikTytul)),
      body: Center(
        child: Text(
          l10n.stanLicznikWartosc(_licznik),
          style: Theme.of(context).textTheme.headlineMedium,
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: _zwieksz,
        tooltip: l10n.stanLicznikZwieksz,
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

Uruchom przykład:

```console
$ flutter run -d chrome -t lib/m1_4/licznik.dart
```

Każde kliknięcie przycisku `+` zwiększa liczbę na środku ekranu. Podpowiedź („Zwiększ”) pokaże się, gdy przytrzymasz nad przyciskiem kursor myszy.

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "stanLicznikTytul": "Licznik",
  "@stanLicznikTytul": {"description": "Tytuł ekranu licznika (moduł 1.4)"},
  "stanLicznikWartosc": "Licznik: {wartosc}",
  "@stanLicznikWartosc": {
    "description": "Aktualna wartość licznika (moduł 1.4)",
    "placeholders": {"wartosc": {"type": "int"}}
  },
  "stanLicznikZwieksz": "Zwiększ",
  "@stanLicznikZwieksz": {"description": "Podpowiedź przycisku zwiększającego licznik (moduł 1.4)"},
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "stanLicznikTytul": "Counter",
  "stanLicznikWartosc": "Counter: {wartosc}",
  "stanLicznikZwieksz": "Increment",
```

Parametr `{wartosc}` z typem `int` sprawia, że `gen-l10n` wygeneruje metodę `stanLicznikWartosc(int wartosc)` zamiast gettera. Szczegóły parametrów (i polskiej liczby mnogiej, której tu celowo unikamy) są w [module 2.4](../02-wyglad/04-jezyki.md).

## 2. Co naprawdę robi `setState`

Nazwa sugeruje, że `setState` „ustawia stan”. Tak nie jest: stan ustawiasz ty, zwykłym przypisaniem wewnątrz funkcji. W kodzie frameworka (`packages/flutter/lib/src/widgets/framework.dart`) `setState` po kilku sprawdzeniach w trybie debug robi dwie rzeczy:

1. **Od razu i synchronicznie** wywołuje twoją funkcję (`_licznik++`).
2. Oznacza element jako „brudny” (`markNeedsBuild()`), czyli zapisuje: „przy najbliższej klatce wywołaj `build` jeszcze raz”.

Nic więcej. Nie ma tu kopiowania stanu, porównywania wartości ani natychmiastowego rysowania. Z tego wynikają trzy praktyczne wnioski.

**Przebudowa jest odłożona do następnej klatki.** Jeśli w jednej metodzie wywołasz `setState` trzy razy, `build` i tak wykona się raz. Test widgetu pokazuje to wprost: po `tester.tap` licznik w drzewie wciąż pokazuje 0, a dopiero `tester.pump()` (czyli „narysuj klatkę”) daje 1.

**Zmiana pola bez `setState` nie odświeża ekranu.** Wartość w polu się zmieni, ale Flutter o tym nie wie, więc nie wywoła `build`. Zobaczysz ją dopiero przy następnej przebudowie z jakiegokolwiek innego powodu. To podstępny błąd, bo czasem „działa”: wystarczy, że coś innego akurat przebuduje widget.

**Funkcja w `setState` musi być synchroniczna.** Jeśli przekażesz funkcję `async`, w trybie debug dostaniesz błąd `setState() callback argument returned a Future.` Najpierw zrób pracę asynchroniczną (np. `await` na danych), a potem w `setState` tylko przypisz wynik.

> **Pułapka:** Kod w `setState(() { ... })` nie musi zawierać całej logiki. Wystarczy, że zmiana pól nastąpi przed wywołaniem lub w nim. Częsty styl to `setState(() => _licznik++);` dla prostych przypisań i osobna metoda dla dłuższych obliczeń, po której wołasz `setState(() => _wynik = obliczony);`. Ważne, żeby `setState` w ogóle padło po każdej zmianie, którą ma zobaczyć użytkownik.

## 3. Cykl życia `State`

`State` ma kilka metod, które Flutter wywołuje w określonych momentach. Nadpisujesz tylko te, których potrzebujesz:

- **`initState()`** — raz, zaraz po utworzeniu `State`, przed pierwszym `build`. Miejsce na tworzenie zasobów: zegarów, kontrolerów, subskrypcji strumieni. Nie wolno tu jeszcze czytać z `context` danych przodków, takich jak `Theme.of(context)`: w trybie debug skończy się to błędem `dependOnInheritedWidgetOfExactType<…>() or dependOnInheritedElement() was called before …initState() completed.` Takie odczyty rób w `didChangeDependencies` albo w `build`.
- **`didChangeDependencies()`** — zaraz po `initState`, a potem za każdym razem, gdy zmieni się coś, od czego `build` zależy przez `context` (motyw, `MediaQuery`, język).
- **`build(context)`** — przy pierwszym wstawieniu i po każdym `setState`, `didUpdateWidget` i `didChangeDependencies`.
- **`didUpdateWidget(staryWidget)`** — gdy rodzic się przebudował i dał **nowy obiekt widgetu tego samego typu w tym samym miejscu**. `State` zostaje ten sam, a `widget` wskazuje już na nową konfigurację. Tu reagujesz na zmianę parametrów (np. restartujesz animację z nowym czasem trwania).
- **`dispose()`** — gdy widget znika z drzewa na stałe. Miejsce na zwolnienie wszystkiego, co utworzyłeś w `initState`.

```mermaid
stateDiagram-v2
    [*] --> initState: createState()
    initState --> didChangeDependencies
    didChangeDependencies --> build
    build --> Gotowy: klatka narysowana
    Gotowy --> build: setState()
    Gotowy --> didUpdateWidget: rodzic przebudowany<br>(nowy widget, ten sam State)
    Gotowy --> reassemble: hot reload
    reassemble --> build
    didUpdateWidget --> build
    Gotowy --> didChangeDependencies: zmiana Theme,<br>MediaQuery, Localizations…
    Gotowy --> dispose: widget znika z drzewa
    dispose --> [*]
```

Żeby to zobaczyć na żywo, zbudujesz stoper. Rodzic (`EkranCykluZycia`) trzyma dwa pola: czy stoper jest widoczny i o ile ma rosnąć co sekundę. Dziecko (`Stoper`) ma własny `Timer` i wypisuje przez `debugPrint` każde wywołanie metody cyklu życia.

Zacznij od rodzica. Nie ma w nim nic nowego poza tym, że jego `build` decyduje, czy `Stoper` w ogóle jest w drzewie (`if` w liście dzieci), i przekazuje mu parametr `krok`:

```dart nocheck
            if (_widoczny) Stoper(krok: _krok) else Text(l10n.stanCyklUkryty),
            FilledButton(
              onPressed: () => setState(() => _widoczny = !_widoczny),
              child: Text(_widoczny ? l10n.stanCyklUkryj : l10n.stanCyklPokaz),
            ),
            OutlinedButton(
              onPressed: () => setState(() => _krok = _krok == 1 ? 2 : 1),
              child: Text(l10n.stanCyklZmienKrok(_krok)),
            ),
```

Teraz dziecko. Zegar powstaje w `initState`, bo ma powstać dokładnie raz na życie tego `State`. Pole jest `late final`: przypisujemy je raz, ale dopiero w `initState`, nie przy deklaracji. Zwróć uwagę na `widget.krok` w zegarze: `State` czyta parametry przez getter `widget`, który po każdym `didUpdateWidget` wskazuje na nową konfigurację, więc zmiana kroku działa bez restartu zegara.

```dart nocheck
  int _sekundy = 0;
  late final Timer _zegar;

  @override
  void initState() {
    super.initState();
    debugPrint('initState');
    _zegar = Timer.periodic(const Duration(seconds: 1), (_) {
      setState(() => _sekundy += widget.krok);
    });
  }
```

`didUpdateWidget` dostaje stary widget, więc możesz porównać stare i nowe parametry. `dispose` zatrzymuje zegar. Kolejność wywołań `super` nie jest przypadkowa: w `initState` najpierw `super`, potem twój kod; w `dispose` najpierw twoje sprzątanie, na końcu `super.dispose()`.

```dart nocheck
  @override
  void didUpdateWidget(Stoper staryWidget) {
    super.didUpdateWidget(staryWidget);
    debugPrint('didUpdateWidget: krok ${staryWidget.krok} -> ${widget.krok}');
  }

  @override
  void dispose() {
    debugPrint('dispose');
    _zegar.cancel();
    super.dispose();
  }
```

<details><summary>Pełny plik: <code>lib/m1_4/cykl_zycia.dart</code> (99 linii)</summary>

```dart
// plik: lib/m1_4/cykl_zycia.dart
import 'dart:async';

import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranCykluZycia()));

/// Rodzic: decyduje, czy stoper jest w drzewie i z jakim krokiem.
class EkranCykluZycia extends StatefulWidget {
  const EkranCykluZycia({super.key});

  @override
  State<EkranCykluZycia> createState() => _EkranCykluZyciaState();
}

class _EkranCykluZyciaState extends State<EkranCykluZycia> {
  bool _widoczny = true;
  int _krok = 1;

  @override
  Widget build(BuildContext context) {
    final l10n = context.l10n;
    return Scaffold(
      appBar: AppBar(title: Text(l10n.stanCyklTytul)),
      body: Center(
        child: Column(
          mainAxisSize: MainAxisSize.min,
          spacing: 16,
          children: [
            if (_widoczny) Stoper(krok: _krok) else Text(l10n.stanCyklUkryty),
            FilledButton(
              onPressed: () => setState(() => _widoczny = !_widoczny),
              child: Text(_widoczny ? l10n.stanCyklUkryj : l10n.stanCyklPokaz),
            ),
            OutlinedButton(
              onPressed: () => setState(() => _krok = _krok == 1 ? 2 : 1),
              child: Text(l10n.stanCyklZmienKrok(_krok)),
            ),
          ],
        ),
      ),
    );
  }
}

/// Dziecko: liczy sekundy własnym zegarem (Timer).
class Stoper extends StatefulWidget {
  const Stoper({super.key, required this.krok});

  /// O ile rośnie licznik co sekundę.
  final int krok;

  @override
  State<Stoper> createState() => _StoperState();
}

class _StoperState extends State<Stoper> {
  int _sekundy = 0;
  late final Timer _zegar;

  @override
  void initState() {
    super.initState();
    debugPrint('initState');
    _zegar = Timer.periodic(const Duration(seconds: 1), (_) {
      setState(() => _sekundy += widget.krok);
    });
  }

  @override
  void didChangeDependencies() {
    super.didChangeDependencies();
    debugPrint('didChangeDependencies');
  }

  @override
  void didUpdateWidget(Stoper staryWidget) {
    super.didUpdateWidget(staryWidget);
    debugPrint('didUpdateWidget: krok ${staryWidget.krok} -> ${widget.krok}');
  }

  @override
  void dispose() {
    debugPrint('dispose');
    _zegar.cancel();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    debugPrint('build: $_sekundy');
    return Text(
      context.l10n.stanCyklSekundy(_sekundy),
      style: Theme.of(context).textTheme.displaySmall,
    );
  }
}
```

</details>

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "stanCyklTytul": "Cykl życia State",
  "@stanCyklTytul": {"description": "Tytuł ekranu z cyklem życia (moduł 1.4)"},
  "stanCyklSekundy": "{sekundy} s",
  "@stanCyklSekundy": {
    "description": "Wskazanie stopera w sekundach (moduł 1.4)",
    "placeholders": {"sekundy": {"type": "int"}}
  },
  "stanCyklUkryty": "Stoper jest ukryty",
  "@stanCyklUkryty": {"description": "Tekst w miejscu ukrytego stopera (moduł 1.4)"},
  "stanCyklPokaz": "Pokaż stoper",
  "@stanCyklPokaz": {"description": "Przycisk wstawiający stoper do drzewa (moduł 1.4)"},
  "stanCyklUkryj": "Ukryj stoper",
  "@stanCyklUkryj": {"description": "Przycisk usuwający stoper z drzewa (moduł 1.4)"},
  "stanCyklZmienKrok": "Zmień krok (teraz {krok})",
  "@stanCyklZmienKrok": {
    "description": "Przycisk zmieniający krok stopera (moduł 1.4)",
    "placeholders": {"krok": {"type": "int"}}
  },
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "stanCyklTytul": "State lifecycle",
  "stanCyklSekundy": "{sekundy} s",
  "stanCyklUkryty": "The stopwatch is hidden",
  "stanCyklPokaz": "Show stopwatch",
  "stanCyklUkryj": "Hide stopwatch",
  "stanCyklZmienKrok": "Change step (now {krok})",
```

Uruchom przykład na desktopie, gdzie wyjście `debugPrint` trafia prosto do terminala z `flutter run`:

```console
$ flutter run -d macos -t lib/m1_4/cykl_zycia.dart
```

Klikaj kolejno: odczekaj sekundę, „Zmień krok (teraz 1)”, odczekaj sekundę, „Ukryj stoper”, odczekaj, „Pokaż stoper”. W terminalu zobaczysz (każda linia z przedrostkiem `flutter: `, pominięty tu dla czytelności):

```text
initState
didChangeDependencies
build: 0
build: 1
didUpdateWidget: krok 1 -> 2
build: 1
build: 3
dispose
initState
didChangeDependencies
build: 0
```

### Jak to działa

- Pierwsze trzy linie to narodziny `State`: `initState`, `didChangeDependencies`, pierwszy `build`.
- `build: 1` po sekundzie to `setState` z zegara.
- Kliknięcie „Zmień krok” wywołuje `setState` w **rodzicu**. Jego `build` tworzy nowy obiekt `Stoper(krok: 2)`. Flutter widzi w tym samym miejscu widget tego samego typu, więc nie tworzy nowego `State`, tylko podmienia mu `widget` i woła `didUpdateWidget`, a potem `build`. Stan (`_sekundy == 1`) przetrwał, a od tej chwili licznik rośnie o 2 (`build: 3`).
- „Ukryj stoper” usuwa `Stoper` z listy dzieci, więc jego `State` dostaje `dispose`. Zegar jest anulowany, nic więcej się nie wypisuje.
- „Pokaż stoper” wstawia `Stoper` od nowa. To **nowy** `State`: znowu `initState`, licznik od zera. Stan nie „wraca”, bo stary obiekt został zniszczony.

`didChangeDependencies` zobaczysz też wtedy, gdy przełączysz motyw systemu z jasnego na ciemny: `build` stopera używa `Theme.of(context)`, więc zmiana motywu jest zmianą jego zależności.

> **Pułapka:** Zapomniany `_zegar.cancel()` w `dispose` nie zatrzymuje zegara. Po ukryciu stopera zegar tyka dalej i woła `setState` na zniszczonym obiekcie. W trybie debug kończy się to błędem, który dobrze opisuje przyczynę:
>
> ```text
> setState() called after dispose(): _StoperState#d8ade(lifecycle state: defunct, not mounted)
> This error happens if you call setState() on a State object for a widget that no longer appears in the widget tree (...)
> The preferred solution is to cancel the timer or stop listening to the animation in the dispose() callback. Another solution is to check the "mounted" property of this object before calling setState() to ensure the object is still in the tree.
> ```
>
> Sprawdzanie `mounted` przed `setState` jest dobrym zabezpieczeniem po `await` (np. gdy dane z sieci przyjdą po zamknięciu ekranu), ale przy zegarze właściwą naprawą jest `cancel()`: inaczej zegar żyje do końca programu i trzyma w pamięci martwy `State`.

## 4. Gdzie trzymać kontrolery i inne zasoby

`Timer` to przykład szerszej grupy obiektów, które **mają własny cykl życia** i trzeba je jawnie zamknąć: `TextEditingController` (pola tekstowe, [moduł 3.1](../03-formularze/01-formularze.md)), `ScrollController`, `FocusNode` ([moduł 3.2](../03-formularze/02-fokus-klawiatura.md)), `AnimationController`, `StreamSubscription`. Dla wszystkich obowiązuje ten sam wzór co w stoperze:

| Krok | Gdzie | Dlaczego |
|---|---|---|
| Utworzenie | pole `State` + `initState` (albo inicjalizator pola, jeśli nie potrzebuje `widget` ani `context`) | raz na życie `State` |
| Reakcja na nowe parametry | `didUpdateWidget` | `State` przeżywa zmianę widgetu |
| Zwolnienie | `dispose`, przed `super.dispose()` | inaczej wyciek pamięci i wywołania na martwym obiekcie |

Najczęstszy błąd początkujących to tworzenie kontrolera w `build`. `build` wywołuje się wiele razy (po każdym `setState`, zmianie motywu, rozmiaru okna), więc każde wywołanie tworzy nowy kontroler: tracisz wpisany tekst lub pozycję przewinięcia, a stare kontrolery nigdy nie są zwalniane. Zasada jest prosta: **`build` nie tworzy niczego, co trzeba zamknąć**.

## 5. Klucze: kiedy stan trafia do złego elementu

Wróć do zdania z poprzedniej sekcji: „Flutter widzi w tym samym miejscu widget tego samego typu, więc zachowuje `State`”. Dokładnie tak działa porównanie w frameworku (`Widget.canUpdate`):

```dart nocheck
oldWidget.runtimeType == newWidget.runtimeType && oldWidget.key == newWidget.key
```

Gdy klucza nie ma (`key == null` po obu stronach), liczą się tylko **typ i pozycja** na liście dzieci. Zwykle to dokładnie to, czego chcesz. Kłopot zaczyna się, gdy **zmieniasz kolejność** dzieci, które mają własny stan: Flutter nie wie, że „Zadanie 1” przeszło z pozycji 0 na pozycję 2. Widzi na pozycji 0 widget typu `Zadanie` i na pozycji 0 był `Zadanie`, więc zostawia tam stary `State` i tylko podmienia mu `widget`. Stan zostaje na pozycji, a nazwy się przesuwają.

Przykład pokazuje to obok siebie. Każde zadanie ma własny stan (`_zrobione`), a obie kolumny dostają tę samą listę numerów. Różnica jest w jednej linii. Lewa kolumna tworzy zadania bez klucza:

```dart nocheck
                      for (final numer in _kolejnosc) Zadanie(numer: numer),
```

Prawa nadaje każdemu zadaniu klucz zbudowany z jego numeru:

```dart nocheck
                      for (final numer in _kolejnosc)
                        Zadanie(key: ValueKey(numer), numer: numer),
```

Przycisk przenosi pierwsze zadanie na koniec, tworząc nową listę z reszty i pierwszego elementu:

```dart nocheck
  /// Pierwsze zadanie idzie na koniec: [1, 2, 3] -> [2, 3, 1].
  void _przesun() {
    setState(() {
      _kolejnosc = [..._kolejnosc.skip(1), _kolejnosc.first];
    });
  }
```

<details><summary>Pełny plik: <code>lib/m1_4/klucze.dart</code> (91 linii)</summary>

```dart
// plik: lib/m1_4/klucze.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranKluczy()));

class EkranKluczy extends StatefulWidget {
  const EkranKluczy({super.key});

  @override
  State<EkranKluczy> createState() => _EkranKluczyState();
}

class _EkranKluczyState extends State<EkranKluczy> {
  List<int> _kolejnosc = [1, 2, 3];

  /// Pierwsze zadanie idzie na koniec: [1, 2, 3] -> [2, 3, 1].
  void _przesun() {
    setState(() {
      _kolejnosc = [..._kolejnosc.skip(1), _kolejnosc.first];
    });
  }

  @override
  Widget build(BuildContext context) {
    final l10n = context.l10n;
    final naglowek = Theme.of(context).textTheme.titleMedium;
    return Scaffold(
      appBar: AppBar(title: Text(l10n.stanKluczeTytul)),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          children: [
            Row(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Expanded(
                  child: Column(
                    children: [
                      Text(l10n.stanKluczeBez, style: naglowek),
                      for (final numer in _kolejnosc) Zadanie(numer: numer),
                    ],
                  ),
                ),
                Expanded(
                  child: Column(
                    children: [
                      Text(l10n.stanKluczeZ, style: naglowek),
                      for (final numer in _kolejnosc)
                        Zadanie(key: ValueKey(numer), numer: numer),
                    ],
                  ),
                ),
              ],
            ),
            const SizedBox(height: 16),
            FilledButton.icon(
              onPressed: _przesun,
              icon: const Icon(Icons.low_priority),
              label: Text(l10n.stanKluczePrzesun),
            ),
          ],
        ),
      ),
    );
  }
}

/// Zadanie z własnym stanem: czy jest zrobione.
class Zadanie extends StatefulWidget {
  const Zadanie({super.key, required this.numer});

  final int numer;

  @override
  State<Zadanie> createState() => _ZadanieState();
}

class _ZadanieState extends State<Zadanie> {
  bool _zrobione = false;

  @override
  Widget build(BuildContext context) {
    return CheckboxListTile(
      title: Text(context.l10n.stanZadanie(widget.numer)),
      value: _zrobione,
      onChanged: (wartosc) => setState(() => _zrobione = wartosc!),
    );
  }
}
```

</details>

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "stanKluczeTytul": "Klucze",
  "@stanKluczeTytul": {"description": "Tytuł ekranu o kluczach (moduł 1.4)"},
  "stanKluczeBez": "Bez kluczy",
  "@stanKluczeBez": {"description": "Nagłówek kolumny zadań bez kluczy (moduł 1.4)"},
  "stanKluczeZ": "Z ValueKey",
  "@stanKluczeZ": {"description": "Nagłówek kolumny zadań z kluczami (moduł 1.4)"},
  "stanKluczePrzesun": "Pierwsze na koniec",
  "@stanKluczePrzesun": {"description": "Przycisk przenoszący pierwsze zadanie na koniec listy (moduł 1.4)"},
  "stanZadanie": "Zadanie {numer}",
  "@stanZadanie": {
    "description": "Nazwa zadania na liście (moduł 1.4)",
    "placeholders": {"numer": {"type": "int"}}
  },
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "stanKluczeTytul": "Keys",
  "stanKluczeBez": "Without keys",
  "stanKluczeZ": "With ValueKey",
  "stanKluczePrzesun": "First to the end",
  "stanZadanie": "Task {numer}",
```

Uruchom przykład i zaznacz „Zadanie 1” w obu kolumnach:

```console
$ flutter run -d chrome -t lib/m1_4/klucze.dart
```

![Przed zmianą kolejności: Zadanie 1 zaznaczone w obu kolumnach](img/m1_4_klucze_przed.png)

Obie kolumny wyglądają tak samo: zaznaczone jest pierwsze zadanie. (Szare tło pod prawym „Zadaniem 1” to tylko podświetlenie wiersza, nad którym stoi kursor myszy.) Teraz kliknij „Pierwsze na koniec”:

![Po zmianie kolejności: w lewej kolumnie zaznaczone jest Zadanie 2, w prawej Zadanie 1](img/m1_4_klucze_po.png)

Obie kolumny pokazują kolejność 2, 3, 1, ale zaznaczenie różni się. Po lewej zaznaczone jest **Zadanie 2**, którego nikt nie klikał: stan został na pierwszej pozycji. Po prawej zaznaczone jest **Zadanie 1**, teraz na końcu listy: stan poszedł za zadaniem.

### Jak to działa

Z kluczem porównanie `canUpdate` uwzględnia `ValueKey(1)`, `ValueKey(2)`, `ValueKey(3)`. Flutter dopasowuje stare i nowe dzieci po kluczach, a nie po pozycjach, więc element z `ValueKey(1)` (razem ze swoim `State`) przesuwa się na koniec. Bez klucza dopasowanie idzie po kolei: pozycja 0 do pozycji 0.

Kiedy więc klucz jest potrzebny? Gdy spełnione są **oba** warunki:

1. dzieci tego samego typu mogą zmieniać kolejność, być wstawiane w środek albo usuwane z dowolnego miejsca (sortowanie, filtrowanie, usuwanie z listy),
2. dzieci mają własny stan: `StatefulWidget`, pole tekstowe, animację, pozycję przewinięcia.

Jeśli cały stan trzymasz wyżej (np. rodzic ma `Set<int> zrobione` i przekazuje `zrobione: ...` do bezstanowego kafelka), klucze nie są potrzebne do poprawności, bo nie ma czego „zgubić”. Wartość klucza powinna pochodzić z danych i być stała dla danego elementu: identyfikator z bazy, numer, nazwa pliku. Klucze muszą być unikalne wśród rodzeństwa.

> **Pułapka:** `key: UniqueKey()` wpisany w `build` nie „naprawia” niczego. Każda przebudowa tworzy nowy, inny klucz, więc Flutter za każdym razem uznaje widget za nowy i tworzy mu nowy `State`. Efekt: zaznaczenie znika po każdym `setState` rodzica. Klucz ma być stały dla danego elementu danych, a nie dla danego wywołania `build`.

Oprócz `ValueKey` spotkasz `ObjectKey` (porównuje tożsamość obiektu zamiast `==`) i `GlobalKey` (unikalny w całej aplikacji, pozwala dostać się do `State` z zewnątrz; używa się go np. z `Form` w [module 3.1](../03-formularze/01-formularze.md)). Na tym etapie wystarczy ci `ValueKey` z identyfikatorem danych.

## 6. Hot reload zachowuje stan

W [module 0.2](../00-start/02-narzedzia-i-projekt.md) sprawdziłeś, że hot reload (`r`) zachowuje stan, a hot restart (`R`) go kasuje. Teraz wiesz, *gdzie* ten stan siedzi: w obiektach `State`. Hot reload wywołuje na każdym `State` metodę `reassemble()` i przebudowuje całe drzewo, ale **nie** tworzy nowych `State` i **nie** wywołuje ponownie `initState`. Na diagramie z sekcji 3 to strzałka „hot reload”.

Stoper pokazuje przy tym jeszcze jeden szczegół. Uruchom go na desktopie, poczekaj kilkanaście sekund, zmień w pliku `int _sekundy = 0;` na `int _sekundy = 100;` i naciśnij `r`. W terminalu:

```text
Performing hot reload...
flutter: didUpdateWidget: krok 1 -> 1
flutter: build: 17
Reloaded 5 of 1056 libraries in 1,155ms (compile: 492 ms, reload: 265 ms, reassemble: 182 ms).
```

Stoper liczy dalej od 17, nie od 100: inicjalizator pola wykonał się raz, przy tworzeniu `State`, i nikt go nie powtarza. Nowe jest `didUpdateWidget: krok 1 -> 1`: przebudował się też rodzic, a jego `build` utworzył nowy obiekt `Stoper` (z tym samym krokiem), więc `State` stopera dostał nową konfigurację. Dlatego kod w `didUpdateWidget` powinien porównywać stare i nowe wartości, a nie zakładać, że coś się zmieniło. Dopiero hot restart (`R`) tworzy wszystko od nowa:

```text
Performing hot restart...
Restarted application in 1,434ms.
flutter: initState
flutter: didChangeDependencies
flutter: build: 100
```

(Liczby bibliotek i czasy będą u ciebie inne.)

> **Pułapka:** Zmieniłeś wartość początkową pola, wartość w `initState` albo w `main()`, naciskasz `r` i „nic się nie zmieniło”. To nie błąd: hot reload z założenia nie wykonuje ponownie kodu, który już się wykonał. Takie zmiany wymagają hot restartu (`R`).

## Ćwiczenia

1. Dodaj do licznika przycisk „Wyzeruj” w pasku `AppBar` (`IconButton` z ikoną `Icons.restart_alt` w `actions`). Przycisk ma być wyłączony, gdy licznik wynosi 0. Pamiętaj o nowym kluczu ARB z prefiksem `stan`.

   <details><summary>Rozwiązanie referencyjne</summary>

   Wyłączony przycisk to `onPressed: null` (więcej w [module 1.5](05-interakcja.md)). Nowa metoda w `State`:

   ```dart nocheck
     void _wyzeruj() {
       setState(() => _licznik = 0);
     }
   ```

   i pasek:

   ```dart nocheck
         appBar: AppBar(
           title: Text(l10n.stanLicznikTytul),
           actions: [
             IconButton(
               onPressed: _licznik == 0 ? null : _wyzeruj,
               tooltip: l10n.stanCwiczenieWyzeruj,
               icon: const Icon(Icons.restart_alt),
             ),
           ],
         ),
   ```

   W ARB: `"stanCwiczenieWyzeruj": "Wyzeruj"` (z opisem w `app_pl.arb`) i `"stanCwiczenieWyzeruj": "Reset"` w `app_en.arb`. Warunek `_licznik == 0 ? null : _wyzeruj` jest liczony w `build`, więc przycisk sam staje się aktywny po pierwszym `setState` w `_zwieksz`.

   </details>

2. Ktoś „uprościł” stoper i zamiast `initState` napisał w polu:

   ```dart nocheck
   late final Timer _zegar = Timer.periodic(const Duration(seconds: 1), (_) {
     setState(() => _sekundy += widget.krok);
   });
   ```

   Kod się kompiluje (dzięki `late` inicjalizator może używać `widget` i `setState`). Co zobaczy użytkownik?

   <details><summary>Odpowiedź</summary>

   Stoper stoi na „0 s”. Inicjalizator pola `late` jest **leniwy**: wykonuje się przy pierwszym odczycie pola, a nie przy tworzeniu obiektu. Jedyny odczyt `_zegar` jest w `dispose` (`_zegar.cancel()`), więc zegar powstaje dopiero przy zamykaniu i od razu jest anulowany. Dlatego zasoby, które mają działać od początku, tworzy się jawnie w `initState`.

   </details>

3. W prawej kolumnie przykładu z kluczami zamień `ValueKey(numer)` na `const ValueKey('zadanie')`. Co się stanie?

   <details><summary>Odpowiedź</summary>

   Aplikacja nie zbuduje kolumny, a w konsoli pojawi się błąd zaczynający się od:

   ```text
   Duplicate keys found.
   If multiple keyed widgets exist as children of another widget,
   they must have unique keys.
   ```

   Klucz ma identyfikować element wśród rodzeństwa, więc musi być unikalny w obrębie jednego rodzica. W różnych rodzicach (lewa i prawa kolumna) te same klucze mogą się powtarzać.

   </details>

## Ściągawka

| Pojęcie / API | Co to jest | Zapamiętaj |
|---|---|---|
| `StatefulWidget` | niezmienna konfiguracja + `createState()` | parametry od rodzica są `final` |
| `State<T>` | obiekt żyjący przy elemencie w drzewie | tu są zmienne pola i `build` |
| `widget` (w `State`) | aktualna konfiguracja | po `didUpdateWidget` wskazuje na nowy obiekt |
| `setState(fn)` | wywołuje `fn` od razu + `markNeedsBuild()` | przebudowa w następnej klatce, `fn` nie może być `async` |
| `initState` | raz, przed pierwszym `build` | tworzenie zegarów, kontrolerów, subskrypcji |
| `didChangeDependencies` | po `initState` i przy zmianie `Theme`, `MediaQuery`, języka | rzadko potrzebne na początku |
| `didUpdateWidget(stary)` | rodzic dał nowy widget, `State` zostaje | porównaj `stary.x` z `widget.x` |
| `dispose` | widget na stałe znika z drzewa | `cancel()` / `dispose()` zasobów, potem `super.dispose()` |
| `mounted` | czy `State` jest jeszcze w drzewie | sprawdzaj przed `setState` po `await` |
| `Widget.canUpdate` | ten sam `runtimeType` i ten sam `key` | decyduje, czy `State` przechodzi na nowy widget |
| `ValueKey(id)` | klucz z wartości danych | gdy dzieci ze stanem zmieniają kolejność |
| `UniqueKey()` w `build` | nowy klucz przy każdej przebudowie | kasuje stan, prawie zawsze błąd |
| hot reload (`r`) | nowy kod, te same obiekty `State` | inicjalizatory i `initState` się nie powtarzają |
| hot restart (`R`) | aplikacja od nowa | potrzebny po zmianie wartości początkowych |

## Podsumowanie

1. `StatefulWidget` to dwie klasy: niezmienny widget z konfiguracją i `State`, który przeżywa kolejne przebudowy, bo żyje przy elemencie w drzewie.
2. `setState` wywołuje twoją funkcję synchronicznie i oznacza widget do przebudowy w następnej klatce. Zmiana pola bez `setState` nie odświeży ekranu.
3. Cykl życia: `initState` → `didChangeDependencies` → `build`, potem `build` po każdym `setState`, `didUpdateWidget` przy nowej konfiguracji od rodzica, `dispose` na końcu.
4. Zasoby z własnym cyklem życia (zegary, kontrolery, subskrypcje) tworzysz w `initState` i zwalniasz w `dispose`. `build` nie tworzy niczego, co trzeba zamknąć.
5. Bez klucza Flutter dopasowuje dzieci po typie i pozycji. Przy zmianie kolejności dzieci ze stanem stan zostaje na pozycji; `ValueKey` z identyfikatorem danych sprawia, że idzie za elementem.
6. Hot reload zachowuje obiekty `State` i nie powtarza `initState`; po zmianie wartości początkowych potrzebny jest hot restart.
