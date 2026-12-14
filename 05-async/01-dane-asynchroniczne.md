---
id: "5.1"
title: "Dane asynchroniczne: FutureBuilder i StreamBuilder"
difficulty: "intermediate"
section: "05-async"
prerequisites:
  - "Stan widgetu: StatefulWidget, setState i klucze"
  - "Zasoby: obrazy, fonty i ikony"
  - "Języki od pierwszego dnia"
---

# 5.1 Dane asynchroniczne: FutureBuilder i StreamBuilder

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Stan widgetu: StatefulWidget, setState i klucze](../01-widgety/04-stan-widgetu.md), [Zasoby: obrazy, fonty i ikony](../02-wyglad/02-zasoby.md), [Języki od pierwszego dnia](../02-wyglad/04-jezyki.md); z serii Darta: [Event loop, Future i async/await](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/08-async/01-async-await.md) i [Strumienie (Stream) i async*](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/08-async/02-streams.md)
- **Cele nauki:**
  1. Pokazywać wynik `Future` w interfejsie przez `FutureBuilder` i obsłużyć trzy sytuacje: czekanie, błąd, dane
  2. Rozumieć `AsyncSnapshot` i `ConnectionState`, także to, co snapshot pamięta w czasie ponownego czekania
  3. Unikać tworzenia `Future` w `build` i wiedzieć, jak to wykryć
  4. Dodać ponowienie po błędzie przez `setState` z nowym `Future`
  5. Pokazywać kolejne wartości strumienia przez `StreamBuilder`

---

Dane rzadko są gotowe od razu. Plik trzeba wczytać, serwer musi odpowiedzieć, obliczenie trwa. W Darcie taka wartość to `Future` albo `Stream`. Metoda `build` jest jednak synchroniczna: musi zwrócić widget teraz, a nie „za sekundę”. Potrzebny jest więc widget, który pokaże coś w czasie czekania i przebuduje się, gdy wynik przyjdzie.

Zbudujesz ekran z listą najwyższych szczytów Polski. Dane leżą w pliku JSON w zasobach aplikacji, a sztuczne opóźnienie udaje sieć, więc przykład działa bez internetu. Ekran pokaże wskaźnik ładowania, potem listę, a po zasymulowanej awarii komunikat z przyciskiem ponowienia. Po drodze zobaczysz błąd, który sprawia, że aplikacja pobiera dane przy każdym kliknięciu, i jak go wykryć licznikiem wywołań.

## 1. Źródło danych: zasób JSON z opóźnieniem

Dane to plik `assets/m5_1/szczyty.json` w korzeniu projektu (obok `lib/`):

```json
[
  {"nazwa": "Rysy", "wysokosc": 2499},
  {"nazwa": "Babia Góra", "wysokosc": 1725},
  {"nazwa": "Śnieżka", "wysokosc": 1603},
  {"nazwa": "Tarnica", "wysokosc": 1346},
  {"nazwa": "Turbacz", "wysokosc": 1310},
  {"nazwa": "Radziejowa", "wysokosc": 1266},
  {"nazwa": "Skrzyczne", "wysokosc": 1257}
]
```

Jak w module [2.2](../02-wyglad/02-zasoby.md), zasób trzeba wymienić w `pubspec.yaml` w sekcji `flutter:`:

```diff
 flutter:
   uses-material-design: true
   generate: true
+  assets:
+    - assets/m5_1/
```

(Jeśli masz już sekcję `assets:` z modułu 2.2, dopisz tylko linię `- assets/m5_1/`.)

Funkcja `wczytajSzczyty` udaje pobieranie z sieci: czeka sekundę, opcjonalnie rzuca wyjątek (do ćwiczenia obsługi błędów), czyta plik przez `rootBundle.loadString` i zamienia JSON na listę obiektów `Szczyt`. Licznik `liczbaWczytan` i `debugPrint` są tu tylko po to, żeby w sekcji 3 było widać, ile razy funkcję wywołano:

```dart
// plik: lib/m5_1/szczyty.dart
import 'dart:convert';

import 'package:flutter/foundation.dart';
import 'package:flutter/services.dart';

/// Jeden szczyt z pliku assets/m5_1/szczyty.json.
class Szczyt {
  const Szczyt({required this.nazwa, required this.wysokosc});

  final String nazwa;
  final int wysokosc;
}

/// Błąd „sieci” do ćwiczenia obsługi błędów.
class BrakPolaczenia implements Exception {
  const BrakPolaczenia();
}

/// Ile razy wywołano wczytajSzczyty(). Tylko do demonstracji pułapki.
var liczbaWczytan = 0;

/// Udaje pobieranie z sieci: czeka sekundę, potem czyta plik z assetów.
Future<List<Szczyt>> wczytajSzczyty({bool awaria = false}) async {
  liczbaWczytan++;
  debugPrint('wczytajSzczyty: wywołanie nr $liczbaWczytan');
  await Future<void>.delayed(const Duration(seconds: 1));
  if (awaria) throw const BrakPolaczenia();
  final tekst = await rootBundle.loadString('assets/m5_1/szczyty.json');
  return [
    for (final element in jsonDecode(tekst) as List<Object?>)
      if (element case {'nazwa': String nazwa, 'wysokosc': int wysokosc})
        Szczyt(nazwa: nazwa, wysokosc: wysokosc),
  ];
}

/// Strumień: te same dane, ale przychodzą po jednym co pół sekundy.
Stream<List<Szczyt>> szczytyPoKolei() async* {
  final wszystkie = await wczytajSzczyty();
  for (var ile = 1; ile <= wszystkie.length; ile++) {
    await Future<void>.delayed(const Duration(milliseconds: 500));
    yield wszystkie.sublist(0, ile);
  }
}
```

Zamiana JSON na obiekty używa wzorca mapy z serii Darta: `if (element case {'nazwa': String nazwa, 'wysokosc': int wysokosc})` sprawdza typy pól i od razu je wiąże. Element z brakującym albo źle typowanym polem jest pomijany, a nie wywraca aplikacji. Funkcja `szczytyPoKolei` przyda się w sekcji 5: to te same dane jako strumień, który oddaje coraz dłuższą listę co pół sekundy.

Oba ekrany tego modułu pokazują dane tymi samymi dwoma widgetami: listą i widokiem błędu z przyciskiem ponowienia. Nazwy szczytów to nazwy własne prosto z danych, więc nie idą przez ARB, ale jednostka wysokości już tak:

```dart
// plik: lib/m5_1/widoki.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';
import 'szczyty.dart';

/// Lista szczytów: nazwa i wysokość.
class ListaSzczytow extends StatelessWidget {
  const ListaSzczytow({super.key, required this.szczyty});

  final List<Szczyt> szczyty;

  @override
  Widget build(BuildContext context) {
    return ListView(
      children: [
        for (final szczyt in szczyty)
          ListTile(
            leading: const Icon(Icons.landscape),
            title: Text(szczyt.nazwa),
            trailing: Text(context.l10n.daneWysokosc(szczyt.wysokosc)),
          ),
      ],
    );
  }
}

/// Komunikat o błędzie z przyciskiem ponowienia.
class WidokBledu extends StatelessWidget {
  const WidokBledu({super.key, required this.onPonow});

  final VoidCallback onPonow;

  @override
  Widget build(BuildContext context) {
    final schemat = Theme.of(context).colorScheme;
    return Center(
      child: Column(
        mainAxisSize: MainAxisSize.min,
        spacing: 16,
        children: [
          Icon(Icons.cloud_off, color: schemat.error),
          Text(context.l10n.daneBlad),
          FilledButton(onPressed: onPonow, child: Text(context.l10n.danePonow)),
        ],
      ),
    );
  }
}
```

Teksty modułu. Dopisz do `lib/l10n/app_pl.arb`:

```json
  "daneTytul": "Szczyty Polski",
  "@daneTytul": {"description": "Tytuł ekranów z danymi asynchronicznymi (moduł 5.1)"},
  "daneWysokosc": "{metry} m n.p.m.",
  "@daneWysokosc": {"description": "Wysokość szczytu (moduł 5.1)", "placeholders": {"metry": {"type": "int"}}},
  "daneBlad": "Nie udało się wczytać danych.",
  "@daneBlad": {"description": "Komunikat błędu wczytywania (moduł 5.1)"},
  "danePonow": "Wczytaj ponownie",
  "@danePonow": {"description": "Przycisk ponowienia i podpowiedź ikony odświeżania (moduł 5.1)"},
  "daneSymulujAwarie": "Symuluj awarię sieci",
  "@daneSymulujAwarie": {"description": "Przełącznik: następne wczytanie skończy się błędem (moduł 5.1)"},
  "daneKlikniecia": "Kliknięcia: {liczba}",
  "@daneKlikniecia": {"description": "Licznik w antyprzykładzie (moduł 5.1)", "placeholders": {"liczba": {"type": "int"}}},
  "daneKliknij": "Kliknij",
  "@daneKliknij": {"description": "Przycisk wywołujący setState w antyprzykładzie (moduł 5.1)"},
  "daneStanBrak": "Brak strumienia",
  "@daneStanBrak": {"description": "ConnectionState.none (moduł 5.1)"},
  "daneStanCzekanie": "Czekam na pierwsze dane…",
  "@daneStanCzekanie": {"description": "ConnectionState.waiting (moduł 5.1)"},
  "daneStanAktywny": "Dane napływają…",
  "@daneStanAktywny": {"description": "ConnectionState.active (moduł 5.1)"},
  "daneStanZamkniety": "Strumień zakończony",
  "@daneStanZamkniety": {"description": "ConnectionState.done (moduł 5.1)"},
  "daneNaLiscie": "Szczytów na liście: {liczba}",
  "@daneNaLiscie": {"description": "Liczba elementów odebranych ze strumienia (moduł 5.1)", "placeholders": {"liczba": {"type": "int"}}},
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "daneTytul": "Polish peaks",
  "daneWysokosc": "{metry} m a.s.l.",
  "daneBlad": "Could not load the data.",
  "danePonow": "Reload",
  "daneSymulujAwarie": "Simulate a network failure",
  "daneKlikniecia": "Clicks: {liczba}",
  "daneKliknij": "Click",
  "daneStanBrak": "No stream",
  "daneStanCzekanie": "Waiting for the first data…",
  "daneStanAktywny": "Data is arriving…",
  "daneStanZamkniety": "Stream finished",
  "daneNaLiscie": "Peaks on the list: {liczba}",
```

Po zmianie `pubspec.yaml` i plików ARB uruchom `flutter pub get`.

## 2. `FutureBuilder`: czekanie, błąd, dane

`FutureBuilder` dostaje `future` i funkcję `builder`. Subskrybuje `Future`, a `builder` woła od razu i potem przy każdej zmianie, za każdym razem z aktualną **migawką** (`AsyncSnapshot`). Migawka mówi, w jakim stanie jest połączenie z `Future`, i niesie dane albo błąd:

| Pole migawki | Znaczenie |
|---|---|
| `connectionState` | `none` (brak `Future`), `waiting` (czeka), `done` (zakończony); `active` dotyczy tylko strumieni |
| `hasData`, `data`, `requireData` | wynik; `requireData` rzuca wyjątek, gdy danych nie ma |
| `hasError`, `error`, `stackTrace` | błąd, którym zakończył się `Future` |

Przejścia między stanami wyglądają tak:

```mermaid
stateDiagram-v2
    direction LR
    [*] --> none: future == null
    [*] --> waiting: future != null
    none --> waiting: nowy future
    waiting --> done_dane: Future kończy się wartością
    waiting --> done_blad: Future kończy się błędem
    done_dane --> waiting: setState z nowym future
    done_blad --> waiting: setState z nowym future
    done_dane: done + hasData
    done_blad: done + hasError
```

Najważniejsza decyzja to **gdzie powstaje `Future`**. `FutureBuilder` nie wywołuje funkcji pobierającej. Dostaje gotowy obiekt `Future` i zaczyna od nowa tylko wtedy, gdy dostanie *inny* obiekt niż przy poprzednim `build`. Dlatego `Future` tworzysz raz, w `initState`, i trzymasz w polu stanu. `build` może być wołany dowolnie często i za każdym razem przekazuje ten sam obiekt:

```dart
// plik: lib/m5_1/future_builder.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';
import 'szczyty.dart';
import 'widoki.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranSzczytow()));

class EkranSzczytow extends StatefulWidget {
  const EkranSzczytow({super.key});

  @override
  State<EkranSzczytow> createState() => _EkranSzczytowState();
}

class _EkranSzczytowState extends State<EkranSzczytow> {
  var _awaria = false;

  // Future powstaje raz, w initState, i żyje w stanie.
  late Future<List<Szczyt>> _szczyty;

  @override
  void initState() {
    super.initState();
    _szczyty = wczytajSzczyty();
  }

  void _wczytajPonownie() {
    // Nawiasy klamrowe, nie strzałka: setState nie może dostać Future.
    setState(() {
      _szczyty = wczytajSzczyty(awaria: _awaria);
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text(context.l10n.daneTytul),
        actions: [
          IconButton(
            tooltip: context.l10n.danePonow,
            icon: const Icon(Icons.refresh),
            onPressed: _wczytajPonownie,
          ),
        ],
      ),
      body: Column(
        children: [
          SwitchListTile(
            title: Text(context.l10n.daneSymulujAwarie),
            value: _awaria,
            onChanged: (wartosc) => setState(() => _awaria = wartosc),
          ),
          Expanded(
            child: FutureBuilder(
              future: _szczyty,
              builder: (context, snapshot) {
                // Najpierw stan połączenia, potem błąd i dane.
                if (snapshot.connectionState != ConnectionState.done) {
                  return const Center(child: CircularProgressIndicator());
                }
                if (snapshot.hasError) {
                  return WidokBledu(onPonow: _wczytajPonownie);
                }
                return ListaSzczytow(szczyty: snapshot.requireData);
              },
            ),
          ),
        ],
      ),
    );
  }
}
```

```console
$ flutter run -d chrome -t lib/m5_1/future_builder.dart
$ flutter run -d macos -t lib/m5_1/future_builder.dart
```

Przez pierwszą sekundę widać kręcące się kółko, potem listę:

![Ekran „Szczyty Polski”: przełącznik „Symuluj awarię sieci” i lista siedmiu szczytów z wysokościami, od Rysów (2499 m n.p.m.)](img/m5_1_dane.png)

Po włączeniu przełącznika i kliknięciu ikony odświeżania w `AppBar` następne wczytanie kończy się wyjątkiem i `FutureBuilder` pokazuje widok błędu:

![Ten sam ekran z włączonym przełącznikiem: ikona chmury, komunikat „Nie udało się wczytać danych.” i przycisk „Wczytaj ponownie”](img/m5_1_blad.png)

### Jak to działa

- **Przełącznik nie wczytuje danych ponownie.** `onChanged` woła `setState`, więc `build` biegnie jeszcze raz, ale `FutureBuilder` dostaje ten sam obiekt `_szczyty` i nic nie zaczyna od nowa. Test widgetu potwierdza: po przełączeniu `liczbaWczytan` nadal wynosi 1.
- **Ponowienie to nowy `Future` w `setState`.** `_wczytajPonownie` przypisuje do `_szczyty` nowy obiekt. Przy najbliższym `build` `FutureBuilder` widzi inny `Future`, porzuca stary i wraca do `waiting`.
- **Kolejność warunków w `builder` ma znaczenie.** Gdy `FutureBuilder` dostaje nowy `Future`, migawka przechodzi w `waiting`, ale **zachowuje dane albo błąd z poprzedniego `Future`** (źródło: `_snapshot.inState(ConnectionState.waiting)` w `widgets/async.dart`). Test z kopii roboczej sprawdza to wprost: po błędzie i podaniu nowego `Future` migawka ma `connectionState == waiting` i jednocześnie `hasError == true`. Gdyby `builder` sprawdzał najpierw `hasError`, po kliknięciu „Wczytaj ponownie” użytkownik nadal widziałby komunikat o błędzie zamiast wskaźnika ładowania. Dlatego najpierw `connectionState`, potem błąd i dane. (W ćwiczeniu 2 wykorzystasz to zachowanie celowo.)
- **Błąd nie wycieka do konsoli.** `FutureBuilder` łapie błąd `Future` i oddaje go w migawce. Nie pokazujemy użytkownikowi `snapshot.error.toString()`, bo to tekst dla programisty i po angielsku. Użytkownik dostaje przetłumaczony komunikat.

> **Pułapka:** `setState(() => _szczyty = wczytajSzczyty(awaria: _awaria));` wygląda jak skrót tego samego, ale funkcja strzałkowa *zwraca* wartość przypisania, czyli `Future`. `setState` sprawdza w trybie debug, czy funkcja nie zwróciła `Future`, i po kliknięciu „Wczytaj ponownie” zgłasza (liczba po `#` będzie u ciebie inna):
>
> ```
> setState() callback argument returned a Future.
> The setState() method on _EkranSzczytowState#5dfe6 was called with a closure or method that returned
> a Future. Maybe it is marked as "async".
> Instead of performing asynchronous work inside a call to setState(), first execute the work (without
> updating the widget state), and then synchronously update the state inside a call to setState().
> ```
>
> Analizator tego nie zgłasza (`flutter analyze` mówi „No issues found!”), błąd wychodzi dopiero przy uruchomieniu. Dlatego `_wczytajPonownie` używa nawiasów klamrowych: blok `{ _szczyty = …; }` niczego nie zwraca.

## 3. Pułapka: `Future` tworzony w `build`

Najczęstszy błąd z `FutureBuilder` wygląda niewinnie: wywołanie funkcji pobierającej wprost w parametrze `future`. Ten antyprzykład ma licznik kliknięć. Kliknięcie robi tylko `setState`, nic więcej:

```dart
// plik: lib/m5_1/future_w_build.dart
// ❌ Antyprzykład: Future tworzony w build().
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';
import 'szczyty.dart';
import 'widoki.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: FutureWBuild()));

class FutureWBuild extends StatefulWidget {
  const FutureWBuild({super.key});

  @override
  State<FutureWBuild> createState() => _FutureWBuildState();
}

class _FutureWBuildState extends State<FutureWBuild> {
  var _klikniecia = 0;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.daneTytul)),
      body: Column(
        children: [
          ListTile(
            title: Text(context.l10n.daneKlikniecia(_klikniecia)),
            trailing: FilledButton(
              onPressed: () => setState(() => _klikniecia++),
              child: Text(context.l10n.daneKliknij),
            ),
          ),
          Expanded(
            child: FutureBuilder(
              future: wczytajSzczyty(), // ❌ nowy Future przy każdym build()
              builder: (context, snapshot) {
                if (snapshot.connectionState != ConnectionState.done) {
                  return const Center(child: CircularProgressIndicator());
                }
                return ListaSzczytow(szczyty: snapshot.data ?? []);
              },
            ),
          ),
        ],
      ),
    );
  }
}
```

```console
$ flutter run -d chrome -t lib/m5_1/future_w_build.dart
```

Każde kliknięcie przebudowuje ekran, `build` woła `wczytajSzczyty()`, powstaje nowy `Future`, a `FutureBuilder` widzi inny obiekt i zaczyna od nowa. Lista znika, przez sekundę kręci się kółko, a dane wczytują się ponownie. Po starcie i trzech kliknięciach konsola pokazuje cztery wywołania:

```
wczytajSzczyty: wywołanie nr 1
wczytajSzczyty: wywołanie nr 2
wczytajSzczyty: wywołanie nr 3
wczytajSzczyty: wywołanie nr 4
```

Test widgetu z kopii roboczej sprawdza to samo licznikiem: po trzech kliknięciach `liczbaWczytan` wynosi 4, a po każdym kliknięciu na ekranie jest `CircularProgressIndicator`. Przy prawdziwej sieci każda przebudowa to nowe żądanie do serwera.

`build` biegnie częściej, niż się wydaje: po każdym `setState` w tym stanie, po zmianie zależności (motyw, język, rozmiar okna, jeśli ekran go czyta), gdy przebuduje się rodzic, po hot reload. Kod w `build` ma tylko opisywać interfejs. Wszystko, co ma efekty uboczne albo kosztuje (żądania, odczyt plików, tworzenie kontrolerów), należy do `initState` albo do obsługi zdarzeń.

Jak to wykryć we własnej aplikacji? Tak jak tutaj: licznik albo `debugPrint` w funkcji pobierającej. Jeśli liczba wywołań rośnie przy klikaniu w coś, co z danymi nie ma nic wspólnego, `Future` powstaje w `build`.

## 4. `StreamBuilder`: wiele wartości w czasie

`Future` daje jedną wartość. `Stream` daje ich wiele: kolejne wiadomości, pomiary, postęp. `StreamBuilder` działa jak `FutureBuilder`, ale przebudowuje się po każdym zdarzeniu strumienia, a `connectionState` ma cztery wartości:

- `none`: brak strumienia (`stream: null`);
- `waiting`: subskrypcja założona, nie przyszła jeszcze żadna wartość;
- `active`: przyszła co najmniej jedna wartość, strumień nadal trwa;
- `done`: strumień się zamknął; `data` to ostatnia wartość.

Zasada „twórz raz” obowiązuje tak samo: nowy obiekt `Stream` w `build` oznacza nową subskrypcję i start od zera. Przykład pokazuje stan połączenia i liczbę odebranych szczytów, a pasek postępu znika, gdy strumień się zamknie:

```dart
// plik: lib/m5_1/stream_builder.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';
import 'szczyty.dart';
import 'widoki.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranStrumienia()));

class EkranStrumienia extends StatefulWidget {
  const EkranStrumienia({super.key});

  @override
  State<EkranStrumienia> createState() => _EkranStrumieniaState();
}

class _EkranStrumieniaState extends State<EkranStrumienia> {
  // Tak jak Future: strumień tworzymy raz, nie w build().
  late final Stream<List<Szczyt>> _strumien = szczytyPoKolei();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.daneTytul)),
      body: StreamBuilder(
        stream: _strumien,
        builder: (context, snapshot) {
          final stan = switch (snapshot.connectionState) {
            ConnectionState.none => context.l10n.daneStanBrak,
            ConnectionState.waiting => context.l10n.daneStanCzekanie,
            ConnectionState.active => context.l10n.daneStanAktywny,
            ConnectionState.done => context.l10n.daneStanZamkniety,
          };
          return Column(
            children: [
              ListTile(
                title: Text(stan),
                subtitle: Text(
                  context.l10n.daneNaLiscie(snapshot.data?.length ?? 0),
                ),
              ),
              if (snapshot.connectionState != ConnectionState.done)
                const LinearProgressIndicator(),
              Expanded(child: ListaSzczytow(szczyty: snapshot.data ?? [])),
            ],
          );
        },
      ),
    );
  }
}
```

Pole `late final … = szczytyPoKolei()` inicjalizuje się leniwie przy pierwszym odczycie, czyli w pierwszym `build`, i potem już się nie zmienia. To skrót tego samego, co `initState` w poprzednim przykładzie. `switch` po `ConnectionState` jest wyczerpujący, więc kompilator pilnuje, żeby każdy stan miał tekst.

```console
$ flutter run -d chrome -t lib/m5_1/stream_builder.dart --dart-define=JEZYK=en --dart-define=MOTYW=ciemny
```

W trakcie odbierania danych, po angielsku i w ciemnym motywie (żaden tekst ani kolor nie jest wpisany na sztywno):

![Ekran „Polish peaks” w ciemnym motywie: „Data is arriving…”, „Peaks on the list: 3”, pasek postępu i trzy pierwsze szczyty](img/m5_1_strumien_en_ciemny.png)

## 5. Dlaczego to się nie skaluje

`FutureBuilder` i `StreamBuilder` wystarczają, gdy dane należą do jednego ekranu. W większej aplikacji szybko pojawiają się pytania, na które same nie odpowiadają:

- **Współdzielenie.** Dwa ekrany potrzebują tej samej listy. Każdy z własnym `Future` w `initState` pobierze ją osobno. Trzymanie `Future` wyżej w drzewie i przekazywanie go w dół przez konstruktory szybko robi się uciążliwe.
- **Odświeżanie i unieważnianie.** Po dodaniu szczytu na jednym ekranie lista na innym powinna się odświeżyć. Kto ma wywołać `setState` z nowym `Future`?
- **Pamięć podręczna.** Powrót na ekran tworzy nowy stan, a więc nowe pobranie, nawet jeśli dane sprzed chwili są aktualne.
- **Testy.** `wczytajSzczyty` jest funkcją globalną; żeby w teście podać inne dane, trzeba by zmieniać kod ekranu.

Te problemy rozwiązuje zarządzanie stanem. Kolejny tutorial serii buduje je na Riverpodzie: dane asynchroniczne stają się dostawcami (providers), które buforują wynik, dzielą go między ekranami, odświeżają się na żądanie i dają się podmienić w testach. Wzorzec „czekanie, błąd, dane” z tego modułu zostaje, zmienia się tylko to, kto trzyma `Future` (moduł [1.3 tutorialu o Riverpodzie](https://github.com/kamil-krawczyk/flutter_riverpod_tutorial/blob/main/01-podstawy/03-async-notifier.md)).

## Ćwiczenia

1. Ktoś „uprościł” `EkranStrumienia`, przenosząc `szczytyPoKolei()` z pola do parametru `stream:` w `build`. Ekran ma tylko `AppBar` i `StreamBuilder`, nie ma żadnego `setState`. Czy coś się zepsuje?

   <details><summary>Odpowiedź</summary>

   Na razie zwykle nie, ale tylko przypadkiem. Bez `setState` `build` biegnie rzadko. Wystarczy jednak przebudowa z innego powodu: zmiana języka systemu (ekran zależy od niego przez `context.l10n`), hot reload, przebudowa rodzica. Wtedy `build` utworzy nowy strumień, `StreamBuilder` porzuci stary, wróci do `waiting` i zacznie od pustej listy, a `wczytajSzczyty` wykona się ponownie. Strumień, jak `Future`, tworzy się raz.

   </details>

2. Zmień ekran z sekcji 2 tak, żeby po kliknięciu „Wczytaj ponownie” lista **zostawała** na ekranie, a nad nią pojawiał się `LinearProgressIndicator`. Kółko ma być widoczne tylko przy pierwszym wczytaniu, a widok błędu jak dotąd po nieudanej próbie. Zapisz jako `lib/m5_1/cwiczenie_1.dart` z klasą `EkranOdswiezania`.

   <details><summary>Rozwiązanie referencyjne</summary>

   Wystarczy zmienić `builder`. W czasie ponownego czekania migawka trzyma stare dane (sekcja 2), więc `hasData` sprawdzane *przed* stanem połączenia pozwala pokazać starą listę z paskiem. Po błędzie migawka nie ma danych (`AsyncSnapshot.withError` ich nie przenosi), więc kolejne wczytanie po błędzie pokaże kółko.

```dart
// plik: lib/m5_1/cwiczenie_1.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';
import 'szczyty.dart';
import 'widoki.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranOdswiezania()));

class EkranOdswiezania extends StatefulWidget {
  const EkranOdswiezania({super.key});

  @override
  State<EkranOdswiezania> createState() => _EkranOdswiezaniaState();
}

class _EkranOdswiezaniaState extends State<EkranOdswiezania> {
  var _awaria = false;

  // Future powstaje raz, w initState, i żyje w stanie.
  late Future<List<Szczyt>> _szczyty;

  @override
  void initState() {
    super.initState();
    _szczyty = wczytajSzczyty();
  }

  void _wczytajPonownie() {
    // Nawiasy klamrowe, nie strzałka: setState nie może dostać Future.
    setState(() {
      _szczyty = wczytajSzczyty(awaria: _awaria);
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text(context.l10n.daneTytul),
        actions: [
          IconButton(
            tooltip: context.l10n.danePonow,
            icon: const Icon(Icons.refresh),
            onPressed: _wczytajPonownie,
          ),
        ],
      ),
      body: Column(
        children: [
          SwitchListTile(
            title: Text(context.l10n.daneSymulujAwarie),
            value: _awaria,
            onChanged: (wartosc) => setState(() => _awaria = wartosc),
          ),
          Expanded(
            child: FutureBuilder(
              future: _szczyty,
              builder: (context, snapshot) {
                final wczytuje =
                    snapshot.connectionState != ConnectionState.done;
                // W czasie ponownego wczytywania snapshot trzyma stare dane.
                if (snapshot.hasData) {
                  return Column(
                    children: [
                      if (wczytuje) const LinearProgressIndicator(),
                      Expanded(
                        child: ListaSzczytow(szczyty: snapshot.requireData),
                      ),
                    ],
                  );
                }
                if (wczytuje) {
                  return const Center(child: CircularProgressIndicator());
                }
                if (snapshot.hasError) {
                  return WidokBledu(onPonow: _wczytajPonownie);
                }
                return const SizedBox.shrink();
              },
            ),
          ),
        ],
      ),
    );
  }
}
```

   </details>

3. W `szczyty.dart` element JSON `{"nazwa": "Giewont", "wysokosc": "1894"}` (wysokość jako napis) trafia do pliku. Co pokaże lista?

   <details><summary>Odpowiedź</summary>

   Lista go pominie. Wzorzec `{'nazwa': String nazwa, 'wysokosc': int wysokosc}` wymaga, żeby `wysokosc` była typu `int`, a `"1894"` to `String`. Warunek `if (element case …)` jest fałszywy i element nie trafia do wyniku. Pozostałe szczyty wyświetlą się normalnie, bez wyjątku.

   </details>

## Ściągawka

| Pojęcie / API | Co robi | Uwagi |
|---|---|---|
| `FutureBuilder(future:, builder:)` | buduje interfejs z migawki `Future` | `Future` z pola stanu, nie z `build` |
| `StreamBuilder(stream:, builder:)` | przebudowa po każdym zdarzeniu strumienia | strumień też tworzysz raz |
| `AsyncSnapshot` | `connectionState`, `data`, `error` | `requireData` rzuca, gdy brak danych |
| `ConnectionState.none/waiting/active/done` | etap połączenia | `active` tylko dla strumieni |
| nowy `Future` w `setState` | ponowienie / odświeżenie | blok `{ … }`, nie strzałka (`setState` nie może dostać `Future`) |
| migawka w `waiting` po zmianie `Future` | trzyma stare dane albo błąd | sprawdzaj najpierw `connectionState` |
| `Future` w `build` | nowe pobranie przy każdej przebudowie | wykryjesz licznikiem / `debugPrint` |
| `rootBundle.loadString('assets/…')` | czyta zasób jako tekst | zasób wymieniony w `pubspec.yaml` |
| `if (x case {'k': String v})` | bezpieczne rozpakowanie JSON | złe elementy są pomijane |

## Podsumowanie

1. `build` jest synchroniczny, więc dane asynchroniczne pokazujesz przez `FutureBuilder` (jedna wartość) albo `StreamBuilder` (wiele wartości), które przebudowują się, gdy wynik przyjdzie.
2. `builder` dostaje `AsyncSnapshot`. Obsłuż czekanie, błąd i dane, a błąd pokaż użytkownikowi jako przetłumaczony komunikat, nie `toString()`.
3. `Future` i `Stream` tworzysz raz (w `initState` albo w polu `late final`) i trzymasz w stanie. Utworzone w `build` oznaczają nowe pobieranie przy każdej przebudowie.
4. Ponowienie to `setState` z nowym `Future`, w bloku z klamrami. Po zmianie `Future` migawka jest w `waiting`, ale pamięta stare dane albo błąd, więc najpierw sprawdzaj `connectionState`.
5. Gdy dane mają być współdzielone, odświeżane i buforowane, budowniczowie przestają wystarczać. To zadanie dla zarządzania stanem w kolejnym tutorialu.
