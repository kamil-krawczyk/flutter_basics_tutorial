---
id: "4.2"
title: "Nawigacja z adresami: go_router"
difficulty: "intermediate"
section: "04-nawigacja"
prerequisites:
  - "Navigator i dialogi"
  - "Responsywność: jeden kod na wąskie i szerokie okna"
---

# 4.2 Nawigacja z adresami: go_router

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Navigator i dialogi](01-navigator-dialogi.md), [Responsywność: jeden kod na wąskie i szerokie okna](../02-wyglad/03-responsywnosc.md)
- **Cele nauki:**
  1. Opisać ekrany aplikacji jako trasy z adresami w `go_router` i podłączyć je przez `MaterialApp.router`
  2. Czytać parametry ścieżki (`/zadania/3`) i zapytania (`?kolejnosc=malejaco`) z `GoRouterState`
  3. Rozumieć różnicę między `context.go` a `context.push`, także dla paska adresu i przycisku Wstecz przeglądarki
  4. Zbudować stałą ramę nawigacji (`StatefulShellRoute`) i przetłumaczoną stronę „nie znaleziono”
  5. Wybrać strategię adresów na webie (`#/` albo ścieżki) i wiedzieć, czego wymaga ona od serwera

---

W module [4.1](01-navigator-dialogi.md) `Navigator.push` przełączał ekrany, ale w przeglądarce adres stał w miejscu. Nie dało się podać linku do konkretnego zadania, a odświeżenie strony wracało do listy. Brakowało opisu „jaki adres odpowiada jakiemu ekranowi”.

Taki opis to **router deklaratywny**. Zamiast mówić „połóż ten widget na stos”, deklarujesz listę tras: `/zadania` to lista, `/zadania/:numer` to szczegóły. Router sam buduje stos ekranów z adresu i aktualizuje adres, gdy przechodzisz dalej. Flutter ma do tego niskopoziomowe API (`Router`), a pakiet `go_router`, utrzymywany przez zespół Fluttera, daje do niego wygodny interfejs. Zbudujesz z nim listę zadań z adresami, stronę błędu, stałą ramę z paskiem nawigacji z boku i sprawdzisz, co adresy oznaczają przy wdrażaniu na serwer.

## 1. Instalacja i zgodność z `material_ui`

Dodaj pakiet do projektu:

```console
$ flutter pub add go_router
```

`pub` wybiera najnowszą wersję zgodną z twoim SDK. Przykłady w tym module używają `go_router` 18.2.0.

Wersja ma tu znaczenie. Od wersji 18.0.0 (`CHANGELOG.md`: „Migrates to material_ui and cupertino_ui”) `go_router` importuje `package:material_ui/material_ui.dart`, tak jak twój kod. Starsze wydania importowały przestarzały `package:flutter/material.dart`.

> **Pułapka:** w projekcie z `material_ui` stary `go_router` (np. przypięty w `pubspec.yaml` jako `go_router: ^17.0.0`) kompiluje się bez błędów, ale nie rozpoznaje twojej aplikacji jako aplikacji Material. Sprawdza to przez `findAncestorWidgetOfExactType<MaterialApp>()`, a `MaterialApp` z `material_ui` i `MaterialApp` ze starego `flutter/material.dart` to dwie różne klasy. Z `go_router` 17.5.0 router zamiast `MaterialPage` buduje `NoTransitionPage` (ekrany zmieniają się bez animacji), a domyślna strona błędu nie ma nawet `Scaffold`. `MaterialUiCompatibilityBridge` z `material_ui` tego nie naprawia: przenosi motyw i lokalizacje do starych widgetów, ale nie zmienia typu `MaterialApp`, którego szuka router (z mostem wynik jest ten sam: `NoTransitionPage`). Rozwiązanie: `go_router` w wersji co najmniej 18.

## 2. `MaterialApp.router` i pierwsze trasy

Do tej pory `MaterialApp` dostawał ekran startowy w `home`. Z routerem jest inaczej: `MaterialApp.router` dostaje `routerConfig` i to router decyduje, co pokazać. Dlatego przykłady tego modułu nie mogą użyć `AplikacjaPrzykladu`. Mają własną klasę z tym samym motywem, językami i przełącznikami `--dart-define` co szablon, różniącą się tylko konstruktorem `MaterialApp.router`:

```dart
// plik: lib/m4_2/aplikacja_router.dart
import 'package:go_router/go_router.dart';
import 'package:material_ui/material_ui.dart';

import '../l10n/app_localizations.dart';
import '../wspolne/aplikacja.dart';
import '../wspolne/motyw.dart';

const _jezyk = String.fromEnvironment('JEZYK');
const _motyw = String.fromEnvironment('MOTYW');

/// Jak AplikacjaPrzykladu, ale ekrany wybiera router, a nie `home`.
class AplikacjaZRouterem extends StatelessWidget {
  const AplikacjaZRouterem({super.key, required this.router});

  final GoRouter router;

  @override
  Widget build(BuildContext context) {
    return MaterialApp.router(
      routerConfig: router,
      onGenerateTitle: (context) => context.l10n.tytulAplikacji,
      theme: motyw(Brightness.light),
      darkTheme: motyw(Brightness.dark),
      themeMode: switch (_motyw) {
        'jasny' => ThemeMode.light,
        'ciemny' => ThemeMode.dark,
        _ => ThemeMode.system,
      },
      localizationsDelegates: AppLocalizations.localizationsDelegates,
      supportedLocales: AppLocalizations.supportedLocales,
      locale: _jezyk.isEmpty ? null : Locale(_jezyk),
      debugShowCheckedModeBanner: false,
    );
  }
}
```

Stałe `_jezyk` i `_motyw` są w `wspolne/aplikacja.dart` prywatne, więc plik czyta `String.fromEnvironment` jeszcze raz. Rozszerzenie `context.l10n` pochodzi z szablonu i działa bez zmian.

Teraz trasy. Teksty dla całego modułu, dopisz do `lib/l10n/app_pl.arb`:

```json
  "routerListaTytul": "Zadania",
  "@routerListaTytul": {"description": "Tytuł listy i etykieta w pasku nawigacji (moduł 4.2)"},
  "routerZadanie": "Zadanie {numer}",
  "@routerZadanie": {"description": "Nazwa zadania (moduł 4.2)", "placeholders": {"numer": {"type": "int"}}},
  "routerOdwrocKolejnosc": "Odwróć kolejność",
  "@routerOdwrocKolejnosc": {"description": "Podpowiedź przycisku zmieniającego parametr zapytania (moduł 4.2)"},
  "routerNastepnePush": "Następne przez push",
  "@routerNastepnePush": {"description": "Przycisk: context.push (moduł 4.2)"},
  "routerNastepneGo": "Następne przez go",
  "@routerNastepneGo": {"description": "Przycisk: context.go (moduł 4.2)"},
  "routerNieZnalezionoTytul": "Nie ma takiej strony",
  "@routerNieZnalezionoTytul": {"description": "Tytuł strony błędu 404 (moduł 4.2)"},
  "routerNieZnalezionoTresc": "Adres {adres} nie prowadzi do żadnego ekranu.",
  "@routerNieZnalezionoTresc": {"description": "Treść strony błędu 404 (moduł 4.2)", "placeholders": {"adres": {"type": "String"}}},
  "routerWrocDoListy": "Wróć do listy",
  "@routerWrocDoListy": {"description": "Przycisk na stronie błędu (moduł 4.2)"},
  "routerAdres": "Adres: {adres}",
  "@routerAdres": {"description": "Pasek pokazujący bieżący adres trasy (moduł 4.2)", "placeholders": {"adres": {"type": "String"}}},
  "routerInformacje": "Informacje",
  "@routerInformacje": {"description": "Druga gałąź w pasku nawigacji (moduł 4.2)"},
  "routerInformacjeTresc": "Przykład z modułu 4.2: nawigacja z go_router.",
  "@routerInformacjeTresc": {"description": "Treść ekranu informacji (moduł 4.2)"},
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "routerListaTytul": "Tasks",
  "routerZadanie": "Task {numer}",
  "routerOdwrocKolejnosc": "Reverse order",
  "routerNastepnePush": "Next via push",
  "routerNastepneGo": "Next via go",
  "routerNieZnalezionoTytul": "Page not found",
  "routerNieZnalezionoTresc": "The address {adres} does not lead to any screen.",
  "routerWrocDoListy": "Back to the list",
  "routerAdres": "Address: {adres}",
  "routerInformacje": "About",
  "routerInformacjeTresc": "Example from module 4.2: navigation with go_router.",
```

Konfiguracja tras to lista obiektów `GoRoute`. Każdy ma `path` i `builder`, który z `GoRouterState` (stanu bieżącego dopasowania: adresu, parametrów) buduje ekran. Trasy mogą mieć trasy podrzędne w `routes`, a ścieżka podrzędna dopisuje się do ścieżki rodzica:

```dart
// plik: lib/m4_2/trasy.dart
import 'package:go_router/go_router.dart';
import 'package:material_ui/material_ui.dart';

import 'aplikacja_router.dart';
import 'ekrany.dart';

void main() => runApp(AplikacjaZRouterem(router: utworzRouter()));

/// Trasy zadań: lista i, pod nią, szczegóły jednego zadania.
final trasaZadan = GoRoute(
  path: '/zadania',
  builder: (context, state) => EkranListy(
    malejaco: state.uri.queryParameters['kolejnosc'] == 'malejaco',
  ),
  routes: [
    GoRoute(
      // (\d+): tylko cyfry; /zadania/abc nie pasuje i trafia na stronę błędu.
      path: r':numer(\d+)',
      builder: (context, state) =>
          EkranZadania(numer: int.parse(state.pathParameters['numer']!)),
    ),
  ],
);

GoRouter utworzRouter() => GoRouter(
  routes: [
    GoRoute(path: '/', redirect: (context, state) => '/zadania'),
    trasaZadan,
  ],
  errorBuilder: (context, state) => EkranNieZnaleziono(adres: state.uri),
);
```

### Jak to działa

- **Parametr ścieżki.** `:numer` w ścieżce dopasowuje jeden segment adresu, a jego wartość ląduje w `state.pathParameters['numer']` jako `String`. Dopisek `(\d+)` to wyrażenie regularne, które musi pasować do segmentu. Adres `/zadania/abc` nie pasuje do tej trasy, a skoro nie pasuje do żadnej innej, router pokazuje stronę błędu. Dzięki temu `int.parse` w `builder` nigdy nie dostanie liter. Zapis `r'…'` to surowy napis Darta, w którym `\d` nie jest sekwencją ucieczki.
- **Parametr zapytania.** Wszystko po `?` jest w `state.uri.queryParameters`. Trasa `/zadania` czyta `kolejnosc` i przekazuje liście `malejaco: true` albo `false`. Brak parametru to po prostu `null`.
- **Hierarchia.** Szczegóły są trasą podrzędną listy (`/zadania` + `:numer` = `/zadania/:numer`). Gdy adres to `/zadania/3`, router kładzie na stos **obie** trasy: listę, a na niej szczegóły. Dlatego szczegóły mają strzałkę powrotu, nawet jeśli aplikację otworzono od razu pod tym adresem.
- **Przekierowanie.** `GoRoute(path: '/', redirect: …)` nie ma `builder`: zamienia adres `/` na `/zadania`. Funkcja `redirect` może też zwrócić `null`, co znaczy „bez przekierowania” (tak buduje się np. przekierowanie do logowania).
- **Router tworzysz raz.** `utworzRouter()` woła `main`, a nie metoda `build`. Router trzyma stan nawigacji. Gdyby powstawał w `build`, każda przebudowa korzenia aplikacji tworzyłaby nowy router od adresu startowego. Funkcja zamiast globalnej zmiennej przydaje się w testach: każdy test dostaje świeży router.

## 3. Ekrany, `go` i `push`

Ekrany czytają dane wyłącznie z konstruktora, a do nawigacji używają rozszerzeń `go_router` na `BuildContext`. Lista przechodzi do szczegółów przez `context.go('/zadania/$n')`, a przycisk w `AppBar` zmienia tylko parametr zapytania. `Uri` składa adres i koduje parametry za ciebie:

```dart nocheck
            onPressed: () => context.go(
              Uri(
                path: '/zadania',
                queryParameters: malejaco ? null : {'kolejnosc': 'malejaco'},
              ).toString(),
            ),
```

Ekran szczegółów ma dwa przyciski, które prowadzą do tego samego adresu następnego zadania, ale na dwa sposoby:

```dart nocheck
            OutlinedButton(
              onPressed: () => context.push('/zadania/${numer + 1}'),
              child: Text(context.l10n.routerNastepnePush),
            ),
            FilledButton(
              onPressed: () => context.go('/zadania/${numer + 1}'),
              child: Text(context.l10n.routerNastepneGo),
            ),
```

Na dole każdego ekranu jest pasek `AdresTrasy`. Pokazuje `GoRouterState.of(context).uri`, czyli adres trasy, w której stoi ten widget. To podgląd dla ciebie: zrzut ekranu nie pokaże paska adresu przeglądarki, a ten pasek tak.

<details><summary>Pełny plik: <code>lib/m4_2/ekrany.dart</code> (123 linii)</summary>

```dart
// plik: lib/m4_2/ekrany.dart
import 'package:go_router/go_router.dart';
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

/// Lista zadań. Kolejność przychodzi z adresu: /zadania?kolejnosc=malejaco.
class EkranListy extends StatelessWidget {
  const EkranListy({super.key, required this.malejaco});

  final bool malejaco;

  @override
  Widget build(BuildContext context) {
    final numery = [for (var n = 1; n <= 5; n++) n];
    return Scaffold(
      appBar: AppBar(
        title: Text(context.l10n.routerListaTytul),
        actions: [
          IconButton(
            tooltip: context.l10n.routerOdwrocKolejnosc,
            icon: const Icon(Icons.swap_vert),
            onPressed: () => context.go(
              Uri(
                path: '/zadania',
                queryParameters: malejaco ? null : {'kolejnosc': 'malejaco'},
              ).toString(),
            ),
          ),
        ],
      ),
      body: ListView(
        children: [
          for (final n in malejaco ? numery.reversed : numery)
            ListTile(
              title: Text(context.l10n.routerZadanie(n)),
              trailing: const Icon(Icons.chevron_right),
              onTap: () => context.go('/zadania/$n'),
            ),
        ],
      ),
      bottomNavigationBar: const AdresTrasy(),
    );
  }
}

/// Szczegóły zadania. Numer przychodzi z adresu: /zadania/3.
class EkranZadania extends StatelessWidget {
  const EkranZadania({super.key, required this.numer});

  final int numer;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.routerZadanie(numer))),
      body: Center(
        child: Wrap(
          spacing: 16,
          children: [
            OutlinedButton(
              onPressed: () => context.push('/zadania/${numer + 1}'),
              child: Text(context.l10n.routerNastepnePush),
            ),
            FilledButton(
              onPressed: () => context.go('/zadania/${numer + 1}'),
              child: Text(context.l10n.routerNastepneGo),
            ),
          ],
        ),
      ),
      bottomNavigationBar: const AdresTrasy(),
    );
  }
}

/// Strona dla adresu, którego nie zna żadna trasa.
class EkranNieZnaleziono extends StatelessWidget {
  const EkranNieZnaleziono({super.key, required this.adres});

  final Uri adres;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.routerNieZnalezionoTytul)),
      body: Center(
        child: Column(
          mainAxisSize: MainAxisSize.min,
          spacing: 16,
          children: [
            Text(context.l10n.routerNieZnalezionoTresc(adres.toString())),
            FilledButton(
              onPressed: () => context.go('/zadania'),
              child: Text(context.l10n.routerWrocDoListy),
            ),
          ],
        ),
      ),
    );
  }
}

/// Pasek na dole ekranu: adres, który router uważa za bieżący.
class AdresTrasy extends StatelessWidget {
  const AdresTrasy({super.key});

  @override
  Widget build(BuildContext context) {
    final schemat = Theme.of(context).colorScheme;
    return ColoredBox(
      color: schemat.surfaceContainerHighest,
      child: Padding(
        padding: const EdgeInsets.all(12),
        child: Text(
          context.l10n.routerAdres(GoRouterState.of(context).uri.toString()),
          style: Theme.of(context).textTheme.bodyMedium
              ?.copyWith(color: schemat.onSurfaceVariant),
        ),
      ),
    );
  }
}
```

</details>

```console
$ flutter run -d chrome -t lib/m4_2/trasy.dart
$ flutter run -d macos -t lib/m4_2/trasy.dart
```

### Jak to działa: `go` kontra `push`

- **`context.go(adres)`** mówi: „przejdź pod ten adres”. Router wyrzuca dotychczasowy stos i buduje nowy z hierarchii tras. Z `/zadania/3` przez `go` trafiasz na `/zadania/4`, a stos to lista i szczegóły zadania 4. Strzałka w `AppBar` prowadzi więc do **listy**, a nie do zadania 3.
- **`context.push(adres)`** działa jak `Navigator.push` z 4.1: kładzie trasę na wierzch obecnego stosu. Z zadania 3 przez `push` trafiasz na zadanie 4, a strzałka wraca do **zadania 3**. `push` zwraca też `Future` z wynikiem `pop`, tak jak w 4.1.

Obie wersje sprawdza test widgetu z kopii roboczej. Różnią się też tym, co widać w przeglądarce. Sprawdziliśmy to w zbudowanej aplikacji w Chrome, czytając `location.href` po każdym kroku:

| Krok | Ekran | Adres w przeglądarce |
|---|---|---|
| start pod `/` | lista | `http://localhost:…/#/zadania` (przekierowanie) |
| klik „Zadanie 3” (`go`) | zadanie 3 | `…/#/zadania/3` |
| „Następne przez push” | zadanie 4 | `…/#/zadania/3` (bez zmian) |
| Wstecz w przeglądarce | zadanie 3 | `…/#/zadania/3` |
| „Następne przez go” | zadanie 4 | `…/#/zadania/4` |
| Wstecz w przeglądarce | zadanie 3 | `…/#/zadania/3` |
| Wstecz w przeglądarce | lista | `…/#/zadania` |

Dwie rzeczy w tej tabeli zaskakują:

1. **`push` nie zmienia adresu.** Pasek `AdresTrasy` na ekranie zadania 4 pokazuje `/zadania/4` (to adres tej trasy), ale przeglądarka i sam router (`currentConfiguration`) nadal mają `/zadania/3`. Tak działa `go_router` domyślnie: adres odzwierciedla tylko trasy z deklaratywnej konfiguracji, a nie to, co położono na nie przez `push`. Dokumentacja opcji `GoRouter.optionURLReflectsImperativeAPIs`, która to zmienia, odradza jej włączanie, bo adres trasy położonej przez `push` nie zawsze da się otworzyć od zera.
2. **Wstecz w przeglądarce to nie strzałka w `AppBar`.** Po `go` z zadania 3 na 4 strzałka prowadzi do listy (hierarchia tras), a przycisk Wstecz przeglądarki do zadania 3 (historia przeglądarki).

Praktyczna reguła: **`go` do przechodzenia między miejscami w aplikacji** (wtedy adres zawsze mówi, gdzie jesteś, i da się go skopiować), **`push` do ekranów chwilowych, które mają oddać wynik** (np. wybór elementu z listy), i dla których osobny adres nie ma sensu.

## 4. Strona „nie znaleziono”

Adres może nie pasować do żadnej trasy: literówka, stary link, ręcznie wpisany `/zadania/abc`. `go_router` pokazuje wtedy stronę błędu. Domyślna strona z pakietu (`MaterialErrorScreen`) ma teksty wpisane na sztywno po angielsku: tytuł „Page Not Found” i przycisk „Home”. Test widgetu z językiem polskim i routerem bez `errorBuilder` znajduje na ekranie właśnie „Page Not Found”. To łamie zasadę „żadnych tekstów na sztywno”, więc zawsze podawaj własną stronę:

```dart nocheck
  errorBuilder: (context, state) => EkranNieZnaleziono(adres: state.uri),
```

`EkranNieZnaleziono` (w `ekrany.dart`) pokazuje adres i przycisk powrotu do listy, wszystko z plików ARB. Tak wygląda aplikacja otwarta pod adresem `#/zadania/abc`:

![Strona „Nie ma takiej strony” z tekstem „Adres /zadania/abc nie prowadzi do żadnego ekranu.” i przyciskiem „Wróć do listy”](img/m4_2_404.png)

## 5. Stała rama: `StatefulShellRoute`

Aplikacja desktopowa i webowa często ma stały pasek nawigacji (np. `NavigationRail` z [2.3](../02-wyglad/03-responsywnosc.md)), a zmienia się tylko obszar obok. W `go_router` taką ramę opisuje **trasa-powłoka** (shell route). Jej `builder` dostaje widget z bieżącą trasą podrzędną i owija go ramą.

Są dwa rodzaje:

- `ShellRoute` owija trasy podrzędne wspólną ramą i ma jeden `Navigator` na wszystkie.
- `StatefulShellRoute` dzieli trasy na **gałęzie** (`StatefulShellBranch`). Każda gałąź ma własny `Navigator` i własny stos. Gdy przełączysz się na inną gałąź i wrócisz, zastaniesz ją tam, gdzie ją zostawiłeś.

Do paska nawigacji między działami aplikacji pasuje `StatefulShellRoute`. Przykład ma dwie gałęzie: zadania (cała `trasaZadan` z poprzedniej sekcji, razem ze szczegółami) i informacje:

```dart
// plik: lib/m4_2/powloka.dart
import 'package:go_router/go_router.dart';
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';
import 'aplikacja_router.dart';
import 'ekrany.dart';
import 'trasy.dart';

void main() => runApp(AplikacjaZRouterem(router: utworzRouterZPowloka()));

GoRouter utworzRouterZPowloka() => GoRouter(
  routes: [
    GoRoute(path: '/', redirect: (context, state) => '/zadania'),
    StatefulShellRoute.indexedStack(
      builder: (context, state, powloka) => Powloka(powloka: powloka),
      branches: [
        StatefulShellBranch(routes: [trasaZadan]),
        StatefulShellBranch(
          routes: [
            GoRoute(
              path: '/informacje',
              builder: (context, state) => const EkranInformacji(),
            ),
          ],
        ),
      ],
    ),
  ],
  errorBuilder: (context, state) => EkranNieZnaleziono(adres: state.uri),
);

/// Stała rama: pasek nawigacji z boku, obok bieżąca gałąź.
class Powloka extends StatelessWidget {
  const Powloka({super.key, required this.powloka});

  final StatefulNavigationShell powloka;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Row(
        children: [
          NavigationRail(
            selectedIndex: powloka.currentIndex,
            labelType: NavigationRailLabelType.all,
            onDestinationSelected: (indeks) => powloka.goBranch(
              indeks,
              // Ponowne kliknięcie bieżącej pozycji wraca do jej początku.
              initialLocation: indeks == powloka.currentIndex,
            ),
            destinations: [
              NavigationRailDestination(
                icon: const Icon(Icons.checklist),
                label: Text(context.l10n.routerListaTytul),
              ),
              NavigationRailDestination(
                icon: const Icon(Icons.info_outline),
                label: Text(context.l10n.routerInformacje),
              ),
            ],
          ),
          const VerticalDivider(width: 1),
          Expanded(child: powloka),
        ],
      ),
    );
  }
}

class EkranInformacji extends StatelessWidget {
  const EkranInformacji({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.routerInformacje)),
      body: Center(child: Text(context.l10n.routerInformacjeTresc)),
      bottomNavigationBar: const AdresTrasy(),
    );
  }
}
```

`StatefulShellRoute.indexedStack` trzyma gałęzie w `IndexedStack`, więc wszystkie odwiedzone gałęzie żyją w drzewie, a widać jedną. Obiekt `StatefulNavigationShell` (tu: `powloka`) zna indeks bieżącej gałęzi i przełącza gałęzie przez `goBranch`. Parametr `initialLocation: true` przy ponownym kliknięciu bieżącej pozycji wraca do początku gałęzi: z `/zadania/3` do `/zadania`.

```console
$ flutter run -d chrome -t lib/m4_2/powloka.dart
```

Aplikacja otwarta od razu pod `#/zadania/3`: pasek z boku, a obok stos gałęzi „Zadania” ze szczegółami i strzałką powrotu do listy:

![Pasek nawigacji z pozycjami „Zadania” (zaznaczona) i „Informacje”, obok ekran „Zadanie 3” z adresem /zadania/3](img/m4_2_powloka.png)

Test widgetu sprawdza pamięć gałęzi: wejście w zadanie 3, przejście do „Informacji” (adres `/informacje`), powrót do „Zadań” daje znowu `/zadania/3`, a ponowne kliknięcie „Zadania” daje `/zadania`.

## 6. Adresy w przeglądarce i serwer

Domyślnie Flutter na webie trzyma trasę we fragmencie adresu, po krzyżyku: `http://example.com/#/zadania/3`. To **strategia hash**. Przeglądarka nigdy nie wysyła fragmentu do serwera. Serwer zawsze dostaje żądanie o `/` i oddaje `index.html`, a aplikacja czyta trasę z fragmentu. Działa to na każdym serwerze plików bez konfiguracji.

Adresy bez krzyżyka (`http://example.com/zadania/3`) daje **strategia ścieżek**. Włączasz ją funkcją `usePathUrlStrategy` z pakietu `flutter_web_plugins`, który jest częścią SDK Fluttera, ale trzeba go dopisać do zależności. Sam import bez tego daje w `flutter analyze`:

```
   info • The imported package 'flutter_web_plugins' isn't a dependency of the importing package. Try adding a dependency for 'flutter_web_plugins' in the 'pubspec.yaml' file • lib/m4_2/sciezki.dart:2:8 • depend_on_referenced_packages
```

Dodaj go jako zależność z SDK:

```console
$ flutter pub add flutter_web_plugins --sdk=flutter
```

Funkcję wołasz w `main`, przed `runApp`:

```dart
// plik: lib/m4_2/sciezki.dart
import 'package:flutter_web_plugins/url_strategy.dart';
import 'package:material_ui/material_ui.dart';

import 'aplikacja_router.dart';
import 'trasy.dart';

void main() {
  // Adresy bez krzyżyka: /zadania/3 zamiast /#/zadania/3.
  // Poza webem ta funkcja nic nie robi.
  usePathUrlStrategy();
  runApp(AplikacjaZRouterem(router: utworzRouter()));
}
```

Aplikację zbudowaną z tym punktem wejścia i serwowaną prostym serwerem plików (`python3 -m http.server`) sprawdziliśmy w Chrome. Start pod `/` przekierowuje na `http://localhost:…/zadania`, a kliknięcie „Zadanie 3” zmienia adres na `…/zadania/3`. Wszystko działa, dopóki aplikacja jest otwarta. Odświeżenie strony kończy się jednak tak:

![Strona błędu serwera: „Error response”, „Error code: 404”, „Message: File not found.”](img/m4_2_odswiezenie_404.png)

To nie jest strona Fluttera, tylko odpowiedź serwera. Przy strategii ścieżek przeglądarka wysyła do serwera żądanie o `/zadania/3`, a takiego pliku na serwerze nie ma. Ten sam błąd dostanie każdy, kto otworzy link do zadania.

> **Pułapka:** strategia ścieżek wymaga, żeby serwer dla każdego adresu, który nie jest istniejącym plikiem, oddawał `index.html` (reguła przepisywania, ang. *rewrite* albo *fallback*). Wtedy przeglądarka wczyta aplikację, a ta odczyta trasę z adresu. Jak to ustawić, zależy od serwera i hostingu: w nginx służy do tego `try_files`, w wielu hostingach statycznych opcja dla aplikacji jednostronicowych (SPA). Sprawdziliśmy zasadę na kilkulinijkowym serwerze w Pythonie, który oddaje `index.html` dla nieistniejących ścieżek: otwarcie i odświeżenie `…/zadania/3` pokazuje wtedy ekran zadania 3. Jeśli aplikacja nie leży w katalogu głównym serwera, zbuduj ją z `flutter build web --base-href /podkatalog/` (wartość musi zaczynać się i kończyć ukośnikiem), żeby skrypty i zasoby ładowały się z właściwego miejsca.

Którą strategię wybrać? Hash działa wszędzie bez konfiguracji i nadaje się do narzędzi wewnętrznych i prototypów. Ścieżki wyglądają lepiej i są potrzebne, gdy adresy mają być ładne i indeksowane, ale wymagają reguły na serwerze.

> **Na desktopie:** `usePathUrlStrategy` poza webem nic nie robi (pakiet ma dla innych platform pustą implementację), więc ten sam `lib/m4_2/sciezki.dart` buduje się bez zmian także jako aplikacja macOS (`flutter build macos -t lib/m4_2/sciezki.dart`). Okno desktopowe nie ma paska adresu, ale trasy z adresami nadal się przydają: cała nawigacja jest w jednym miejscu, a ekran można otworzyć z kodu (`router.go('/zadania/3')`) albo z testu.

## Ćwiczenia

1. Użytkownik jest na `/zadania/2` i naciska „Następne przez push”, a potem odświeża stronę (strategia hash). Który ekran zobaczy?

   <details><summary>Odpowiedź</summary>

   Zadanie 2. `push` nie zmienił adresu, w przeglądarce nadal jest `#/zadania/2`, a po odświeżeniu router buduje stos z tego adresu: listę i zadanie 2. Gdyby użył „Następne przez go”, zobaczyłby zadanie 3.

   </details>

2. Stara wersja aplikacji miała adresy `/zadanie/3` (liczba pojedyncza). Dodaj trasę, która przekierowuje je na `/zadania/3`. Zapisz jako `lib/m4_2/cwiczenie_1.dart` z własnym `main`.

   <details><summary>Rozwiązanie referencyjne</summary>

   Trasa bez `builder`, tylko z `redirect`, który przepisuje parametr do nowego adresu. Adres `/zadanie/abc` przejdzie przekierowanie na `/zadania/abc`, a ten nie pasuje do `(\d+)` i skończy na stronie błędu.

```dart
// plik: lib/m4_2/cwiczenie_1.dart
import 'package:go_router/go_router.dart';
import 'package:material_ui/material_ui.dart';

import 'aplikacja_router.dart';
import 'ekrany.dart';
import 'trasy.dart';

void main() => runApp(AplikacjaZRouterem(router: routerZPrzekierowaniem()));

GoRouter routerZPrzekierowaniem() => GoRouter(
  routes: [
    GoRoute(path: '/', redirect: (context, state) => '/zadania'),
    // Stary adres z pojedynczym „zadanie” prowadzi pod nowy.
    GoRoute(
      path: '/zadanie/:numer',
      redirect: (context, state) => '/zadania/${state.pathParameters['numer']}',
    ),
    trasaZadan,
  ],
  errorBuilder: (context, state) => EkranNieZnaleziono(adres: state.uri),
);
```

   </details>

3. Ktoś zamienił w `powloka.dart` `StatefulShellRoute.indexedStack` na `ShellRoute`. Co straci użytkownik, który wszedł w „Zadanie 3”, przeszedł do „Informacji” i wrócił do „Zadań”?

   <details><summary>Odpowiedź</summary>

   Pamięć gałęzi. `ShellRoute` ma jeden `Navigator` i nie przechowuje osobnego stosu dla każdej pozycji paska, więc powrót do „Zadań” to zwykłe przejście pod adres pozycji (np. `/zadania`), a nie do miejsca, w którym użytkownik był. Do tego `ShellRoute` nie daje obiektu `StatefulNavigationShell` z `currentIndex` i `goBranch`, więc zaznaczenie w pasku trzeba by wyliczać z adresu samemu.

   </details>

## Ściągawka

| Pojęcie / API | Co robi | Uwagi |
|---|---|---|
| `flutter pub add go_router` | dodaje pakiet | wersja ≥ 18 używa `material_ui`; starsze nie widzą `MaterialApp` z `material_ui` |
| `MaterialApp.router(routerConfig: …)` | aplikacja sterowana routerem | zamiast `home`; router tworzysz raz, poza `build` |
| `GoRoute(path:, builder:, routes:)` | trasa z adresem | ścieżki podrzędne dopisują się do rodzica |
| `:numer(\d+)` | parametr ścieżki z wyrażeniem regularnym | `state.pathParameters['numer']`, zawsze `String` |
| `state.uri.queryParameters` | parametry po `?` | brak parametru: `null` |
| `redirect:` | przepisuje adres | `null` = bez przekierowania |
| `context.go(adres)` | przejście pod adres, stos z hierarchii | zmienia adres w przeglądarce |
| `context.push(adres)` | trasa na wierzch stosu, `Future` z wynikiem | domyślnie nie zmienia adresu |
| `errorBuilder:` | własna strona „nie znaleziono” | domyślna ma angielskie teksty na sztywno |
| `StatefulShellRoute.indexedStack` | stała rama, gałęzie z własnymi stosami | `goBranch(i, initialLocation: …)` |
| `GoRouterState.of(context).uri` | adres trasy, w której stoi widget | |
| strategia hash (domyślna) | `/#/zadania/3` | działa na każdym serwerze |
| `usePathUrlStrategy()` | `/zadania/3` | `flutter_web_plugins` z SDK; serwer musi oddawać `index.html` |

## Podsumowanie

1. Router deklaratywny wiąże adresy z ekranami. `go_router` opisuje je listą `GoRoute`, a `MaterialApp.router` oddaje mu kontrolę nad stosem ekranów.
2. Używaj `go_router` w wersji 18 lub nowszej. Starsze wydania importują przestarzały `flutter/material.dart` i w projekcie z `material_ui` tracą animacje przejść i stronę błędu Material, a most zgodności tego nie naprawia.
3. Parametry ścieżki i zapytania czytasz z `GoRouterState`. Wyrażenie regularne w ścieżce odrzuca złe adresy, zanim dotrą do `builder`.
4. `go` przechodzi pod adres i buduje stos z hierarchii tras; `push` kładzie trasę na wierzch i nie zmienia adresu. Strzałka w `AppBar` idzie w górę hierarchii, Wstecz w przeglądarce po historii.
5. Zawsze podawaj `errorBuilder`: domyślna strona błędu jest po angielsku.
6. `StatefulShellRoute` daje stałą ramę z gałęziami, które pamiętają swój stos.
7. Strategia hash działa wszędzie. Strategia ścieżek daje ładne adresy, ale serwer musi oddawać `index.html` dla nieznanych ścieżek, inaczej odświeżenie i linki kończą się błędem 404.
