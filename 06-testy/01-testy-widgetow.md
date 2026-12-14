---
id: "6.1"
title: "Testy widgetów"
difficulty: "intermediate"
section: "06-testy"
prerequisites:
  - "Stan widgetu: StatefulWidget, setState i klucze"
  - "Języki od pierwszego dnia"
  - "Fokus i klawiatura"
  - "Dane asynchroniczne: FutureBuilder i StreamBuilder"
---

# 6.1 Testy widgetów

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Stan widgetu: StatefulWidget, setState i klucze](../01-widgety/04-stan-widgetu.md), [Języki od pierwszego dnia](../02-wyglad/04-jezyki.md), [Fokus i klawiatura](../03-formularze/02-fokus-klawiatura.md), [Dane asynchroniczne: FutureBuilder i StreamBuilder](../05-async/01-dane-asynchroniczne.md); z serii Darta: [Testowanie z package:test](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/11-testing/01-testing.md)
- **Cele nauki:**
  1. Pisać testy widgetów: `testWidgets`, `pumpWidget`, findery i dopasowania
  2. Symulować użytkownika: `tap`, `enterText`, akcję klawiatury ekranowej i `sendKeyEvent`
  3. Rozumieć, kiedy wystarczy `pump`, a kiedy `pumpAndSettle` (i kiedy ten drugi nigdy się nie kończy)
  4. Ustawiać w teście język, jasność motywu, rozmiar okna i platformę, a zwłaszcza pamiętać, że test domyślnie mówi po angielsku
  5. Rozpoznawać typowe porażki: zegary zostawione po teście, pamięć podręczna zasobów między testami; uruchamiać testy w Chrome

---

Każdy przykład w tym tutorialu sprawdzaliśmy testami widgetów, choć dotąd ich nie pokazywaliśmy. Test widgetu buduje fragment interfejsu bez okna i bez przeglądarki, klika, wpisuje tekst i sprawdza, co jest na ekranie. Trwa ułamek sekundy, więc możesz uruchamiać takie testy po każdej zmianie.

Testy w Darcie znasz z serii Darta: `test`, `group`, `expect`, `setUp`, `addTearDown`. `flutter_test` dokłada do tego wszystko, czego trzeba do interfejsu: sztuczny ekran, sztuczny czas i narzędzia do szukania widgetów. W tym module napiszesz komplet testów dla małej listy zakupów, a po drodze trafisz na pułapkę, na którą wpada prawie każdy, kto robi aplikację w innym języku niż angielski.

## 1. Aplikacja do przetestowania

Lista zakupów ma pole tekstowe, przycisk „Dodaj” w polu, licznik produktów i listę z przyciskiem usuwania przy każdym produkcie. Enter w polu też dodaje produkt, a Esc czyści pole. W szerokim oknie (od 600 pikseli) obok listy pojawia się karta z podpowiedzią. Dopisz do `lib/l10n/app_pl.arb`:

```json
  "testyTytul": "Lista zakupów",
  "@testyTytul": {"description": "Tytuł przykładu do testów (moduł 6.1)"},
  "testyProdukt": "Produkt",
  "@testyProdukt": {"description": "Etykieta pola tekstowego (moduł 6.1)"},
  "testyDodaj": "Dodaj",
  "@testyDodaj": {"description": "Podpowiedź przycisku dodawania (moduł 6.1)"},
  "testyUsun": "Usuń: {produkt}",
  "@testyUsun": {"description": "Podpowiedź przycisku usuwania produktu (moduł 6.1)", "placeholders": {"produkt": {"type": "String"}}},
  "testyLiczba": "Produktów: {liczba}",
  "@testyLiczba": {"description": "Licznik produktów na liście (moduł 6.1)", "placeholders": {"liczba": {"type": "int"}}},
  "testyPodpowiedz": "Enter dodaje produkt, Esc czyści pole.",
  "@testyPodpowiedz": {"description": "Panel podpowiedzi widoczny w szerokim oknie (moduł 6.1)"},
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "testyTytul": "Shopping list",
  "testyProdukt": "Item",
  "testyDodaj": "Add",
  "testyUsun": "Remove: {produkt}",
  "testyLiczba": "Items: {liczba}",
  "testyPodpowiedz": "Enter adds an item, Esc clears the field.",
```

Wszystkie elementy kodu są ci znane z modułów 1.x–3.x. Dwa szczegóły są tu dla testów: pole ma klucz `ValueKey('pole-produktu')`, a przyciski mają podpowiedzi (`tooltip`), po których test je znajdzie. Fragment z polem:

```dart nocheck
          child: CallbackShortcuts(
            bindings: {
              const SingleActivator(LogicalKeyboardKey.escape): _pole.clear,
            },
            child: TextField(
              key: const ValueKey('pole-produktu'),
              controller: _pole,
              decoration: InputDecoration(
                labelText: context.l10n.testyProdukt,
                suffixIcon: IconButton(
                  tooltip: context.l10n.testyDodaj,
                  icon: const Icon(Icons.add),
                  onPressed: _dodaj,
                ),
              ),
              onSubmitted: (_) => _dodaj(),
            ),
          ),
```

<details><summary>Pełny plik: <code>lib/m6_1/lista_zakupow.dart</code> (102 linii)</summary>

```dart
// plik: lib/m6_1/lista_zakupow.dart
import 'package:flutter/services.dart';
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: ListaZakupow()));

class ListaZakupow extends StatefulWidget {
  const ListaZakupow({super.key});

  @override
  State<ListaZakupow> createState() => _ListaZakupowState();
}

class _ListaZakupowState extends State<ListaZakupow> {
  final _pole = TextEditingController();
  final _produkty = <String>[];

  @override
  void dispose() {
    _pole.dispose();
    super.dispose();
  }

  void _dodaj() {
    final produkt = _pole.text.trim();
    if (produkt.isEmpty) return;
    setState(() => _produkty.add(produkt));
    _pole.clear();
  }

  @override
  Widget build(BuildContext context) {
    final lista = Column(
      children: [
        Padding(
          padding: const EdgeInsets.all(16),
          child: CallbackShortcuts(
            bindings: {
              const SingleActivator(LogicalKeyboardKey.escape): _pole.clear,
            },
            child: TextField(
              key: const ValueKey('pole-produktu'),
              controller: _pole,
              decoration: InputDecoration(
                labelText: context.l10n.testyProdukt,
                suffixIcon: IconButton(
                  tooltip: context.l10n.testyDodaj,
                  icon: const Icon(Icons.add),
                  onPressed: _dodaj,
                ),
              ),
              onSubmitted: (_) => _dodaj(),
            ),
          ),
        ),
        Text(context.l10n.testyLiczba(_produkty.length)),
        Expanded(
          child: ListView(
            children: [
              for (final (indeks, produkt) in _produkty.indexed)
                ListTile(
                  title: Text(produkt),
                  trailing: IconButton(
                    tooltip: context.l10n.testyUsun(produkt),
                    icon: const Icon(Icons.delete_outline),
                    onPressed: () => setState(() => _produkty.removeAt(indeks)),
                  ),
                ),
            ],
          ),
        ),
      ],
    );
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.testyTytul)),
      body: LayoutBuilder(
        builder: (context, ograniczenia) {
          if (ograniczenia.maxWidth < 600) return lista;
          // Szeroko: obok listy panel z podpowiedzią.
          return Row(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              Expanded(child: lista),
              SizedBox(
                width: 240,
                child: Card(
                  margin: const EdgeInsets.all(16),
                  child: Padding(
                    padding: const EdgeInsets.all(16),
                    child: Text(context.l10n.testyPodpowiedz),
                  ),
                ),
              ),
            ],
          );
        },
      ),
    );
  }
}
```

</details>

```console
$ flutter run -d chrome -t lib/m6_1/lista_zakupow.dart
```

Po wpisaniu dwóch produktów w oknie o szerokości 900 pikseli:

![Lista zakupów: pole „Produkt” z przyciskiem plus, licznik „Produktów: 2”, produkty „Mleko” i „Chleb” z ikonami kosza, obok karta „Enter dodaje produkt, Esc czyści pole.”](img/m6_1_lista.png)

## 2. Pierwszy test

Testy leżą w katalogu `test/` i mają nazwy kończące się na `_test.dart`. Pakiet `flutter_test` jest już w `dev_dependencies`, bo dodaje go `flutter create`. Testy tego modułu trzymamy w `test/m6_1/`.

Test widgetu to wywołanie `testWidgets(opis, (tester) async { … })`. Obiekt `WidgetTester` buduje widgety, symuluje zdarzenia i daje dostęp do drzewa. Pierwszy test sprawdza pusty ekran:

```dart nocheck
  testWidgets('pokazuje pustą listę', (tester) async {
    poPolsku(tester);
    await tester.pumpWidget(const AplikacjaPrzykladu(ekran: ListaZakupow()));

    expect(find.text('Lista zakupów'), findsOneWidget);
    expect(find.text('Produktów: 0'), findsOneWidget);
    expect(find.byType(ListTile), findsNothing);
  });
```

Czytaj go tak:

- `tester.pumpWidget(widget)` ustawia widget jako korzeń aplikacji i rysuje jedną klatkę. Testujemy cały ekran w `AplikacjaPrzykladu`, bo ekran potrzebuje `MaterialApp`: motywu, lokalizacji, `Navigatora`.
- `find.text('…')` to **finder**: opis, jak znaleźć widgety w drzewie. Sam niczego nie szuka; szuka dopiero `expect`.
- `findsOneWidget`, `findsNothing`, `findsNWidgets(n)`, `findsAtLeastNWidgets(n)` to **dopasowania** (matchers) dla finderów.
- `poPolsku(tester)` ustawia język testu. Bez tej linii test nie przejdzie. Dlaczego, to temat następnej sekcji.

Uruchom testy:

```console
$ flutter test test/m6_1
```

## 3. Pułapka: test mówi po angielsku

Usuń z pierwszego testu linię `poPolsku(tester);` i uruchom go ponownie. Wynik (ścieżka do projektu skrócona do `/…/podstawy`):

```
00:00 +0: loading /…/podstawy/test/m6_1/lista_zakupow_test.dart
00:00 +0: pokazuje pustą listę
══╡ EXCEPTION CAUGHT BY FLUTTER TEST FRAMEWORK ╞════════════════════════════════════════════════════
The following TestFailure was thrown running a test:
Expected: exactly one matching candidate
  Actual: _TextWidgetFinder:<Found 0 widgets with text "Lista zakupów": []>
   Which: means none were found but one was expected

When the exception was thrown, this was the stack:
#4      main.<anonymous closure> (file:///…/podstawy/test/m6_1/lista_zakupow_test.dart:19:5)
<asynchronous suspension>
#5      testWidgets.<anonymous closure>.<anonymous closure> (package:flutter_test/src/widget_tester.dart:192:15)
<asynchronous suspension>
#6      TestWidgetsFlutterBinding._runTestBody (package:flutter_test/src/binding.dart:1968:5)
<asynchronous suspension>
<asynchronous suspension>
(elided one frame from package:stack_trace)

This was caught by the test expectation on the following line:
  file:///…/podstawy/test/m6_1/lista_zakupow_test.dart line 19
The test description was:
  pokazuje pustą listę
════════════════════════════════════════════════════════════════════════════════════════════════════
00:00 +0 -1: pokazuje pustą listę [E]
  Test failed. See exception logs above.
  The test description was: pokazuje pustą listę
  
00:00 +0 -1: Some tests failed.
```

Komunikat jest uczciwy, ale mylący: „Found 0 widgets with text "Lista zakupów"” sugeruje, że tytułu nie ma. Tytuł jest, tylko po angielsku: „Shopping list”.

> **Pułapka:** środowisko testów widgetów ma własną, sztuczną platformę, a jej język to **en-US**, niezależnie od języka twojego systemu. `AplikacjaPrzykladu` bez `--dart-define=JEZYK` nie wymusza języka (`locale: null`), więc idzie za „systemem”, czyli za testem, i wybiera angielski. Test sprawdzający polskie teksty musi ustawić język sam.

Język ustawiasz przez sztuczny `platformDispatcher` testu i od razu rejestrujesz sprzątanie, żeby następny test zaczynał od czystej sytuacji. Stąd funkcja pomocnicza na początku pliku testów:

```dart nocheck
/// Test widzi język en-US, dopóki go nie zmienimy.
void poPolsku(WidgetTester tester) {
  tester.platformDispatcher.localesTestValue = [const Locale('pl')];
  addTearDown(tester.platformDispatcher.clearLocalesTestValue);
}
```

`addTearDown` (znasz go z testów Darta) wykona `clearLocalesTestValue` po zakończeniu testu, także gdy test się nie powiedzie. Bez sprzątania ustawienie mogłoby przeciec do kolejnych testów w tym samym pliku.

Jest też druga strona tej pułapki: testy, które **nie** ustawiają języka, sprawdzają wersję angielską. To przydatne. Test w `klatki_test.dart` w następnej sekcji szuka „Add” i „Items: 0” i tym samym sprawdza, że angielskie tłumaczenia istnieją i są podpięte. Dobrze mieć w każdym module przynajmniej jeden test w każdym języku.

## 4. Użytkownik w teście: `tap`, `enterText`, klawisze

`WidgetTester` symuluje zdarzenia. Każda z tych metod jest asynchroniczna, więc zawsze stoi przed nią `await`:

```dart nocheck
    await tester.enterText(
      find.byKey(const ValueKey('pole-produktu')),
      'Mleko',
    );
    await tester.tap(find.byTooltip('Dodaj'));
    await tester.pump();

    expect(find.widgetWithText(ListTile, 'Mleko'), findsOneWidget);
    expect(find.text('Produktów: 1'), findsOneWidget);
    final pole = tester.widget<TextField>(find.byType(TextField));
    expect(pole.controller!.text, isEmpty);
```

- `enterText(finder, tekst)` daje polu fokus i wpisuje tekst, tak jakby przyszedł z klawiatury systemu.
- `tap(finder)` klika w środek znalezionego widgetu. Finder musi znaleźć dokładnie jeden widget, inaczej test się wywróci.
- Findery: `find.byKey` szuka po kluczu (najpewniejsze, nie zależy od języka), `find.byTooltip` po tekście podpowiedzi (dobre dla przycisków z ikoną), `find.byType` po typie widgetu, `find.widgetWithText(ListTile, 'Mleko')` po typie z tekstem w środku (tu: odróżnia produkt na liście od tekstu w polu).
- `tester.widget<T>(finder)` zwraca obiekt widgetu, więc możesz sprawdzić jego pola, np. kontroler.

Enter w polu tekstowym to nie zwykły klawisz, tylko **akcja** wysłana przez system wprowadzania tekstu. W teście symuluje ją `testTextInput.receiveAction`:

```dart nocheck
    await tester.enterText(find.byType(TextField), 'Chleb');
    await tester.testTextInput.receiveAction(TextInputAction.done);
    await tester.pump();
```

Skróty klawiszowe przechodzą natomiast przez system fokusu (moduł [3.2](../03-formularze/02-fokus-klawiatura.md)), więc symuluje je `sendKeyEvent`, który wysyła naciśnięcie i puszczenie klawisza:

```dart nocheck
  testWidgets('Esc czyści pole', (tester) async {
    await tester.pumpWidget(const AplikacjaPrzykladu(ekran: ListaZakupow()));
    expect(defaultTargetPlatform, isNot(TargetPlatform.android));

    await tester.enterText(find.byType(TextField), 'Masło');
    await tester.sendKeyEvent(LogicalKeyboardKey.escape);
    await tester.pump();

    expect(find.text('Masło'), findsNothing);
  }, variant: TargetPlatformVariant.desktop());
```

Ten test nie ustawia języka, bo nie sprawdza żadnego tekstu interfejsu. `variant` wyjaśnia sekcja 6. Czy test naprawdę sprawdza skrót? Kontrola: po zamianie w aplikacji `LogicalKeyboardKey.escape` na `LogicalKeyboardKey.f1` ten test pada. Taka próba („zepsuj kod, test musi paść”) to najprostszy sposób, żeby się upewnić, że test nie przechodzi przypadkiem.

## 5. Klatki i czas: `pump` kontra `pumpAndSettle`

W teście nic nie dzieje się samo. Czas jest sztuczny i stoi w miejscu, a nowa klatka powstaje tylko wtedy, gdy o nią poprosisz:

- `pump()` rysuje jedną klatkę. Widgety oznaczone przez `setState` jako „do przebudowy” przebudowują się.
- `pump(Duration)` najpierw przesuwa sztuczny zegar o podany czas (odpalając timery, które w nim wypadają), a potem rysuje klatkę.
- `pumpAndSettle()` pompuje klatki co 100 ms sztucznego czasu, dopóki są zaplanowane kolejne klatki, czyli dopóki trwa jakaś animacja (domyślny limit to 10 minut sztucznego czasu).

`klatki_test.dart` pokazuje oba przypadki:

```dart
// plik: test/m6_1/klatki_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:material_ui/material_ui.dart';
import 'package:podstawy/m6_1/lista_zakupow.dart';
import 'package:podstawy/wspolne/aplikacja.dart';

void main() {
  testWidgets('bez pump() zmiana stanu nie jest jeszcze widoczna', (
    tester,
  ) async {
    await tester.pumpWidget(const AplikacjaPrzykladu(ekran: ListaZakupow()));
    await tester.enterText(find.byType(TextField), 'Mleko');
    await tester.tap(find.byTooltip('Add'));

    expect(find.text('Items: 0'), findsOneWidget); // stara klatka

    await tester.pump();
    expect(find.text('Items: 1'), findsOneWidget); // nowa klatka
  });

  testWidgets('przy nieskończonej animacji pompuj konkretny czas', (
    tester,
  ) async {
    await tester.pumpWidget(
      const AplikacjaPrzykladu(
        ekran: Center(child: CircularProgressIndicator()),
      ),
    );

    await tester.pump(const Duration(seconds: 1));
    expect(find.byType(CircularProgressIndicator), findsOneWidget);
  });
}
```

W pierwszym teście kliknięcie wywołało `setState`, ale bez `pump` drzewo wciąż pokazuje starą klatkę: „Items: 0”. Dopiero `pump` przebudowuje ekran. Wniosek praktyczny: po każdej akcji, której skutek chcesz sprawdzić, stoi `pump()` albo `pumpAndSettle()`. `pump()` wystarcza, gdy zmiana nie jest animowana. `pumpAndSettle()` potrzebujesz, gdy jest animacja do końca: przejście między ekranami, otwarcie dialogu, pojawienie się `SnackBar`. Na przykład test dialogu z 4.1 po kliknięciu „Usuń” woła `pumpAndSettle()`, żeby dialog zdążył się pojawić.

Drugi test pokazuje granicę `pumpAndSettle`. `CircularProgressIndicator` bez wartości kręci się w nieskończoność, więc zawsze jest zaplanowana następna klatka. Ten test:

```dart nocheck
  testWidgets('kręcące się kółko', (tester) async {
    await tester.pumpWidget(
      const AplikacjaPrzykladu(
        ekran: Center(child: CircularProgressIndicator()),
      ),
    );
    await tester.pumpAndSettle();
  });
```

kończy się po dziesięciu minutach *sztucznego* czasu (w rzeczywistości po ułamku sekundy) porażką:

```
══╡ EXCEPTION CAUGHT BY FLUTTER TEST FRAMEWORK ╞════════════════════════════════════════════════════
The following assertion was thrown running a test:
pumpAndSettle timed out
```

Na ekranach z ładowaniem (jak w module 5.1, gdzie dane przychodzą po sekundzie) przesuwaj więc czas o konkretną wartość: `await tester.pump(const Duration(seconds: 1));`, a potem jeszcze `pump()`, żeby narysować klatkę z wynikiem.

## 6. Środowisko testu: motyw, rozmiar okna, platforma

Poza językiem sztuczna platforma testu ma inne ustawienia domyślne, które warto znać:

| Ustawienie | Wartość domyślna w teście | Jak zmienić |
|---|---|---|
| język | en-US | `tester.platformDispatcher.localesTestValue` |
| jasność systemu | jasny | `tester.platformDispatcher.platformBrightnessTestValue` |
| okno | 2400×1800 pikseli fizycznych przy `devicePixelRatio` 3,0, czyli 800×600 logicznych | `tester.view.physicalSize`, `tester.view.devicePixelRatio` |
| platforma (`defaultTargetPlatform`) | `TargetPlatform.android` | `variant: TargetPlatformVariant…` |

**Ciemny motyw.** `AplikacjaPrzykladu` bez `--dart-define=MOTYW` idzie za jasnością systemu (`ThemeMode.system`). Test ustawia ciemny system i sprawdza motyw, który dostał ekran:

```dart nocheck
    tester.platformDispatcher.platformBrightnessTestValue = Brightness.dark;
    addTearDown(tester.platformDispatcher.clearPlatformBrightnessTestValue);
    await tester.pumpWidget(const AplikacjaPrzykladu(ekran: ListaZakupow()));

    final motyw = Theme.of(tester.element(find.byType(ListaZakupow)));
    expect(motyw.brightness, Brightness.dark);
```

`tester.element(finder)` zwraca `BuildContext` znalezionego widgetu, więc możesz wywołać `Theme.of` dokładnie tam, gdzie wywołuje go ekran.

**Rozmiar okna.** Responsywny układ (moduł [2.3](../02-wyglad/03-responsywnosc.md)) testujesz, zmieniając rozmiar sztucznego okna. Najprościej ustawić `devicePixelRatio` na 1, wtedy piksele fizyczne to piksele logiczne. `tester.view.reset` przywraca wartości domyślne:

```dart nocheck
    void ustawOkno(WidgetTester tester, Size rozmiar) {
      tester.view.physicalSize = rozmiar;
      tester.view.devicePixelRatio = 1;
      addTearDown(tester.view.reset);
    }
```

Przy 400 pikselach szerokości karty z podpowiedzią nie ma, przy 1000 jest. Domyślne 800×600 to już „szeroko” dla naszego progu 600, więc pozostałe testy widzą kartę.

**Platforma.** W teście `defaultTargetPlatform` to `android`, nawet gdy uruchamiasz go na Macu. Dla kodu zależnego od platformy (np. Cmd na macOS, Ctrl gdzie indziej, jak w 3.2) podajesz `variant`. `TargetPlatformVariant.only(TargetPlatform.macOS)` uruchamia test raz, jako macOS, a `TargetPlatformVariant.desktop()` trzy razy: jako Linux, macOS i Windows. Wynik pokazuje każdy wariant osobno:

```
00:00 +5: … Esc czyści pole (variant: TargetPlatform.linux)
00:00 +6: … Esc czyści pole (variant: TargetPlatform.macOS)
00:01 +7: … Esc czyści pole (variant: TargetPlatform.windows)
```

Linijka `expect(defaultTargetPlatform, isNot(TargetPlatform.android))` w teście Esc tylko to potwierdza.

## 7. Porażki, które nie są błędem w aplikacji

Dwie porażki zdarzają się w testach ekranów z danymi asynchronicznymi, choć aplikacja działa poprawnie.

**Zegar zostawiony po teście.** Ekran z modułu 5.1 zaczyna wczytywanie od `Future.delayed(const Duration(seconds: 1))`. Test, który zbuduje ekran i skończy się bez przesunięcia czasu, zostawia ten zegar w kolejce. `testWidgets` sprawdza po każdym teście, czy nie zostały aktywne zegary, i zgłasza:

```
Pending timers:
Timer (duration: 0:00:01.000000, periodic: false), created:
...
══╡ EXCEPTION CAUGHT BY FLUTTER TEST FRAMEWORK ╞════════════════════════════════════════════════════
The following assertion was thrown running invariant verifications after a test:
A Timer is still pending even after the widget tree was disposed.
'package:flutter_test/src/binding.dart':
Failed assertion: line 2657 pos 12: '!timersPending'
```

Naprawa: przesuń czas do końca oczekiwania (`await tester.pump(const Duration(seconds: 1));`). To dobra kontrola: zostawiony zegar w teście często oznacza, że test nie sprawdza tego, co ekran pokazuje po wczytaniu.

**Pamięć podręczna `rootBundle` między testami.** `rootBundle.loadString` domyślnie zapamiętuje wczytany tekst (parametr `cache: true`) i przy kolejnym wywołaniu oddaje ten sam, już zakończony `Future`. Wszystkie testy z jednego pliku działają w tym samym procesie, więc drugi test dostaje `Future` zapamiętany jeszcze w pierwszym, w sztucznym czasie poprzedniego testu. Tak było z testami modułu 5.1: każdy przechodził uruchomiony osobno (`--name`), a w komplecie pierwszy przechodził, a kolejne nie, m.in. z `pumpAndSettle timed out`, bo dane nigdy nie dochodziły do ekranu. Naprawa to czyszczenie pamięci przed każdym testem:

```dart nocheck
  setUp(() {
    liczbaWczytan = 0;
    rootBundle.clear();
  });
```

Ogólna lekcja: test, który przechodzi sam, a pada w grupie, prawie zawsze dzieli z innymi testami jakiś stan (zmienną globalną, pamięć podręczną, ustawienie platformy bez `addTearDown`).

## 8. Testy w Chrome i co dalej

Domyślnie `flutter test` uruchamia testy w maszynie wirtualnej Darta na twoim komputerze, bez przeglądarki i bez okna. Kod aplikacji webowej działa jednak w przeglądarce, skompilowany do JavaScriptu albo WebAssembly, a tam niektóre rzeczy zachowują się inaczej (np. w wersji JavaScript `int` jest liczbą zmiennoprzecinkową JavaScriptu). Te same testy uruchomisz w Chrome:

```console
$ flutter test --platform chrome test/m6_1
```

Narzędzie samo znajduje Chrome, kompiluje testy na web i uruchamia je w przeglądarce bez okna. W wyniku przed listą testów pojawiają się komunikaty z konsoli przeglądarki (`[BROWSER CONSOLE] …`), a reszta wygląda tak samo. Wszystkie testy z tego modułu przechodzą w obu środowiskach.

<details><summary>Pełny plik: <code>test/m6_1/lista_zakupow_test.dart</code> (118 linii)</summary>

```dart
// plik: test/m6_1/lista_zakupow_test.dart
import 'package:flutter/foundation.dart';
import 'package:flutter/services.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:material_ui/material_ui.dart';
import 'package:podstawy/m6_1/lista_zakupow.dart';
import 'package:podstawy/wspolne/aplikacja.dart';

/// Test widzi język en-US, dopóki go nie zmienimy.
void poPolsku(WidgetTester tester) {
  tester.platformDispatcher.localesTestValue = [const Locale('pl')];
  addTearDown(tester.platformDispatcher.clearLocalesTestValue);
}

void main() {
  testWidgets('pokazuje pustą listę', (tester) async {
    poPolsku(tester);
    await tester.pumpWidget(const AplikacjaPrzykladu(ekran: ListaZakupow()));

    expect(find.text('Lista zakupów'), findsOneWidget);
    expect(find.text('Produktów: 0'), findsOneWidget);
    expect(find.byType(ListTile), findsNothing);
  });

  testWidgets('przycisk Dodaj dodaje produkt i czyści pole', (tester) async {
    poPolsku(tester);
    await tester.pumpWidget(const AplikacjaPrzykladu(ekran: ListaZakupow()));

    await tester.enterText(
      find.byKey(const ValueKey('pole-produktu')),
      'Mleko',
    );
    await tester.tap(find.byTooltip('Dodaj'));
    await tester.pump();

    expect(find.widgetWithText(ListTile, 'Mleko'), findsOneWidget);
    expect(find.text('Produktów: 1'), findsOneWidget);
    final pole = tester.widget<TextField>(find.byType(TextField));
    expect(pole.controller!.text, isEmpty);
  });

  testWidgets('Enter w polu też dodaje produkt', (tester) async {
    poPolsku(tester);
    await tester.pumpWidget(const AplikacjaPrzykladu(ekran: ListaZakupow()));

    await tester.enterText(find.byType(TextField), 'Chleb');
    await tester.testTextInput.receiveAction(TextInputAction.done);
    await tester.pump();

    expect(find.widgetWithText(ListTile, 'Chleb'), findsOneWidget);
  });

  testWidgets('usuwanie po podpowiedzi przycisku', (tester) async {
    poPolsku(tester);
    await tester.pumpWidget(const AplikacjaPrzykladu(ekran: ListaZakupow()));
    for (final produkt in ['Jajka', 'Ser']) {
      await tester.enterText(find.byType(TextField), produkt);
      await tester.tap(find.byTooltip('Dodaj'));
      await tester.pump();
    }

    await tester.tap(find.byTooltip('Usuń: Jajka'));
    await tester.pump();

    expect(find.text('Jajka'), findsNothing);
    expect(find.text('Ser'), findsOneWidget);
    expect(find.text('Produktów: 1'), findsOneWidget);
  });

  testWidgets('Esc czyści pole', (tester) async {
    await tester.pumpWidget(const AplikacjaPrzykladu(ekran: ListaZakupow()));
    expect(defaultTargetPlatform, isNot(TargetPlatform.android));

    await tester.enterText(find.byType(TextField), 'Masło');
    await tester.sendKeyEvent(LogicalKeyboardKey.escape);
    await tester.pump();

    expect(find.text('Masło'), findsNothing);
  }, variant: TargetPlatformVariant.desktop());

  testWidgets('ciemny motyw systemu daje ciemny motyw aplikacji', (
    tester,
  ) async {
    tester.platformDispatcher.platformBrightnessTestValue = Brightness.dark;
    addTearDown(tester.platformDispatcher.clearPlatformBrightnessTestValue);
    await tester.pumpWidget(const AplikacjaPrzykladu(ekran: ListaZakupow()));

    final motyw = Theme.of(tester.element(find.byType(ListaZakupow)));
    expect(motyw.brightness, Brightness.dark);
  });

  group('rozmiar okna', () {
    void ustawOkno(WidgetTester tester, Size rozmiar) {
      tester.view.physicalSize = rozmiar;
      tester.view.devicePixelRatio = 1;
      addTearDown(tester.view.reset);
    }

    testWidgets('wąskie okno: bez podpowiedzi', (tester) async {
      poPolsku(tester);
      ustawOkno(tester, const Size(400, 700));
      await tester.pumpWidget(const AplikacjaPrzykladu(ekran: ListaZakupow()));

      expect(find.byType(Card), findsNothing);
    });

    testWidgets('szerokie okno: podpowiedź obok listy', (tester) async {
      poPolsku(tester);
      ustawOkno(tester, const Size(1000, 700));
      await tester.pumpWidget(const AplikacjaPrzykladu(ekran: ListaZakupow()));

      expect(
        find.text('Enter dodaje produkt, Esc czyści pole.'),
        findsOneWidget,
      );
    });
  });
}
```

</details>

Testy widgetów sprawdzają logikę i strukturę interfejsu, ale nie wygląd co do piksela i nie całą aplikację z prawdziwym oknem. Do tego służą **testy złote** (golden: porównanie zrzutu z wzorcem) i **testy integracyjne** (aplikacja uruchomiona na prawdziwym urządzeniu docelowym, sterowana z testu). Oba rodzaje omawia tutorial o testowaniu w dalszej części serii.

## Ćwiczenia

1. Napisz test, który sprawdza, że kliknięcie „Add” przy pustym polu i przy polu z samymi spacjami nie dodaje produktu. Zapisz jako `test/m6_1/cwiczenie_test.dart`.

   <details><summary>Rozwiązanie referencyjne</summary>

   Test nie ustawia języka, więc szuka angielskich tekstów („Add”, „Items: 0”).

```dart
// plik: test/m6_1/cwiczenie_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:material_ui/material_ui.dart';
import 'package:podstawy/m6_1/lista_zakupow.dart';
import 'package:podstawy/wspolne/aplikacja.dart';

void main() {
  testWidgets('puste pole i same spacje niczego nie dodają', (tester) async {
    await tester.pumpWidget(const AplikacjaPrzykladu(ekran: ListaZakupow()));

    await tester.tap(find.byTooltip('Add'));
    await tester.pump();
    await tester.enterText(find.byType(TextField), '   ');
    await tester.tap(find.byTooltip('Add'));
    await tester.pump();

    expect(find.byType(ListTile), findsNothing);
    expect(find.text('Items: 0'), findsOneWidget);
  });
}
```

   </details>

2. Kolega napisał test ekranu z modułu 5.1: `pumpWidget`, potem `pumpAndSettle()`, potem `expect(find.text('Rysy'), findsOneWidget)`. Czy test zadziała? Ekran przez sekundę pokazuje `CircularProgressIndicator`.

   <details><summary>Odpowiedź</summary>

   Zadziała, ale nie dlatego, że `pumpAndSettle` czeka na dane. Kółko kręci się, więc `pumpAndSettle` pompuje klatki co 100 ms sztucznego czasu. Po sekundzie sztucznego czasu odpala się zegar z `Future.delayed`, dane trafiają do `FutureBuilder`, kółko znika z drzewa i animacji już nie ma. Wtedy `pumpAndSettle` się kończy. Gdyby dane nie przyszły nigdy (np. przez pamięć podręczną `rootBundle` z sekcji 7), kółko kręciłoby się bez końca i test skończyłby się błędem `pumpAndSettle timed out`. Czytelniej jest napisać wprost `pump(const Duration(seconds: 1))` i `pump()`.

   </details>

3. Test `szerokie okno: podpowiedź obok listy` ustawia `physicalSize` na 1000×700, ale zapomniano o `devicePixelRatio = 1`. Czy test przejdzie?

   <details><summary>Odpowiedź</summary>

   Nie. Domyślne `devicePixelRatio` w teście to 3,0, więc 1000 pikseli fizycznych to około 333 piksele logiczne. `LayoutBuilder` dostaje szerokość poniżej 600 i karty z podpowiedzią nie ma.

   </details>

## Ściągawka

| Pojęcie / API | Co robi | Uwagi |
|---|---|---|
| `testWidgets(opis, (tester) async {…})` | test widgetu w sztucznym środowisku | czas sztuczny, okno 800×600 |
| `tester.pumpWidget(w)` | buduje `w` jako korzeń, jedna klatka | ekran w `AplikacjaPrzykladu` |
| `find.text`, `byKey`, `byType`, `byTooltip`, `widgetWithText` | findery | `byKey` nie zależy od języka |
| `findsOneWidget`, `findsNothing`, `findsNWidgets(n)` | dopasowania dla finderów | |
| `tester.tap`, `enterText`, `sendKeyEvent` | zdarzenia użytkownika | zawsze `await` |
| `tester.testTextInput.receiveAction(TextInputAction.done)` | Enter z klawiatury systemu | wywołuje `onSubmitted` |
| `pump()` / `pump(Duration)` | jedna klatka / przesunięcie czasu i klatka | po `setState` |
| `pumpAndSettle()` | klatki do końca animacji | nieskończona animacja: `pumpAndSettle timed out` |
| `platformDispatcher.localesTestValue` | język testu | domyślnie en-US; sprzątaj `addTearDown` |
| `platformDispatcher.platformBrightnessTestValue` | jasność systemu | `clearPlatformBrightnessTestValue` |
| `tester.view.physicalSize`, `devicePixelRatio` | rozmiar okna | `addTearDown(tester.view.reset)` |
| `variant: TargetPlatformVariant.desktop()` | test jako Linux, macOS, Windows | domyślnie `android` |
| `rootBundle.clear()` w `setUp` | czyści pamięć zasobów między testami | gdy test przechodzi sam, a w grupie pada |
| `flutter test --platform chrome` | testy w przeglądarce | ten sam kod testów |

## Podsumowanie

1. Test widgetu buduje interfejs w sztucznym środowisku, symuluje użytkownika i sprawdza drzewo widgetów przez findery i dopasowania.
2. Środowisko testu mówi po angielsku (en-US). Test polskich tekstów ustawia `localesTestValue` i sprząta po sobie `addTearDown`. Testy bez ustawienia języka sprawdzają tłumaczenia angielskie.
3. Czas w teście stoi. `pump` rysuje klatkę, `pump(Duration)` przesuwa zegar, `pumpAndSettle` czeka na koniec animacji, ale nie doczeka końca nieskończonej.
4. Jasność, rozmiar okna i platformę ustawiasz jawnie. Domyślne `devicePixelRatio` 3,0 i platforma `android` potrafią zaskoczyć.
5. Porażki „bez błędu w aplikacji” mają zwykle wspólną przyczynę: stan, który przeżył test (zegar, pamięć podręczna, ustawienie bez sprzątania).
6. `flutter test --platform chrome` uruchamia te same testy w przeglądarce. Wygląd co do piksela i całą aplikację sprawdzają testy złote i integracyjne, w osobnym tutorialu.
