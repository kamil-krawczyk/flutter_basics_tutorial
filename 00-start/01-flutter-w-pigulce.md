---
id: "0.1"
title: "Flutter w pigułce"
difficulty: "beginner"
section: "00-start"
prerequisites:
  - "Od Darta do Fluttera"
---

# 0.1 Flutter w pigułce

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Od Darta do Fluttera](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/13-next/01-dart-to-flutter.md) (ostatni moduł tutorialu Darta)
- **Cele nauki:**
  1. Wiedzieć, z jakich warstw składa się Flutter (framework, silnik, embedder) i która z nich wykonuje twój kod na macOS, Linuksie i w przeglądarce
  2. Rozumieć, po co są trzy drzewa (widgetów, elementów, renderowania) i kiedy Flutter zachowuje stan, a kiedy go wyrzuca
  3. Umieć opisać drogę od `setState` do pikseli na ekranie, czyli przebieg jednej klatki
  4. Rozumieć, dlaczego jeden kod działa na desktopie i w przeglądarce oraz gdzie kończy się ta wspólność
  5. Wiedzieć, czym jest `package:material_ui`, a czym `package:flutter/widgets.dart`, i czym aplikacja Fluttera różni się od programu Darta z wiersza poleceń

---

W module [Od Darta do Fluttera](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/13-next/01-dart-to-flutter.md) poznałeś Fluttera od strony języka: widgety to niezmienne obiekty z `const` konstruktorami, `build()` zwraca drzewo jako jedno wyrażenie, a stan zmienia się przez `setState`. Tamten moduł kończył się zdaniem „Flutter porównuje stare i nowe drzewo i aktualizuje tylko to, co się zmieniło”. Ten moduł zaczyna się właśnie tam: *kto* porównuje, *z czym* i *co z tego wynika* dla twojego kodu.

Nie napiszesz tu jeszcze żadnej aplikacji (projekt utworzysz w [module 0.2](02-narzedzia-i-projekt.md)). Zbudujesz za to model w głowie, do którego będziesz wracać w każdym kolejnym module: gdy stan „znika” po przebudowie, gdy `Theme.of(context)` zwraca nie ten motyw, którego się spodziewasz, albo gdy zastanawiasz się, czy coś zadziała tak samo w Chrome i w oknie macOS.

Mapa pojęć, które pojawią się w tym module:

| Pojęcie | Jednym zdaniem | Gdzie dalej |
|---|---|---|
| framework | biblioteka w Darcie, którą importujesz: widgety, układ, gesty, animacje | cały tutorial |
| silnik (engine) | kod w C++, który rysuje piksele i uruchamia Darta | — |
| embedder | kod platformy: okno, zdarzenia myszy i klawiatury, pętla zdarzeń | katalogi `macos/`, `linux/`, `web/` w [0.2](02-narzedzia-i-projekt.md) |
| widget | niezmienny opis kawałka interfejsu | [1.1](../01-widgety/01-widgety-bezstanowe.md) |
| element | trwałe miejsce w drzewie; to on jest `BuildContext` i trzyma `State` | [1.4](../01-widgety/04-stan-widgetu.md) |
| obiekt renderowania | liczy rozmiar i pozycję, rysuje | [1.2](../01-widgety/02-layout.md) |
| klatka (frame) | jeden przebieg: build → layout → paint → piksele | ten moduł |
| `material_ui` | pakiet z komponentami Material Design 3 | [0.2](02-narzedzia-i-projekt.md), [2.1](../02-wyglad/01-motyw.md) |

## 1. Trzy warstwy: framework, silnik, embedder

Gdy piszesz `Text('Cześć')`, nie prosisz systemu operacyjnego o etykietę. Flutter nie używa natywnych kontrolek macOS ani GTK, a w przeglądarce nie tworzy elementów HTML dla każdego widgetu. Rysuje każdy piksel sam, a od platformy potrzebuje niewiele: powierzchni do rysowania, zdarzeń wejścia i kilku usług (schowek, tytuł karty, otwieranie adresów). Dlatego dzieli się na trzy warstwy o bardzo różnych zadaniach.

**Framework** to biblioteka w czystym Darcie, którą importujesz. Ma kilka pięter: `foundation` (narzędzia), `animation`, `painting`, `gestures`, `rendering` (układ i rysowanie), `widgets` (widgety bez określonego stylu), a nad nimi biblioteki stylu, np. Material. Cały twój kod i cały kod tego tutorialu żyje w tej warstwie. Możesz zajrzeć do jej źródeł: po instalacji z Homebrew leżą w `/opt/homebrew/share/flutter/packages/flutter/lib/src/`.

**Silnik** (engine) to kod w C++. Uruchamia Darta, zamienia polecenia rysowania z frameworka na piksele (na macOS przez Metal, renderer nazywa się Impeller), składa tekst w linie i obsługuje kanały komunikacji z platformą. Na webie rolę silnika pełni CanvasKit albo Skwasm: biblioteka graficzna Skia skompilowana do WebAssembly, która rysuje w elemencie `<canvas>`. Po `flutter build web` znajdziesz ją w katalogu `build/web/canvaskit/`.

**Embedder** to kod konkretnej platformy, który otwiera okno, przekazuje do silnika zdarzenia myszy i klawiatury oraz informuje o rozmiarze okna, języku systemu czy trybie ciemnym. Na macOS to aplikacja w Swifcie z katalogu `macos/`, na Linuksie program w C++ na GTK 3 z katalogu `linux/`, a na webie plik `web/index.html` ze skryptem startowym. Te katalogi wygeneruje ci `flutter create` w module 0.2. Na co dzień ich nie dotykasz.

| | macOS | Linux | web |
|---|---|---|---|
| Twój kod Darta w trybie debug | maszyna wirtualna z JIT | maszyna wirtualna z JIT | JavaScript z kompilatora deweloperskiego (DDC) |
| Twój kod w wersji release | kod maszynowy (AOT) | kod maszynowy (AOT) | JavaScript (`dart2js`) albo WebAssembly (`--wasm`) |
| Rysowanie | silnik C++ (Impeller na Metalu) | silnik C++ | CanvasKit / Skwasm w `<canvas>` |
| Okno i zdarzenia | `macos/Runner` (Swift) | `linux/runner` (C++, GTK 3) | `web/index.html` + przeglądarka |

> **Na webie:** w trybie debug twój kod nie działa w maszynie wirtualnej Darta, tylko jako JavaScript wygenerowany przez kompilator deweloperski DDC. Mimo to hot reload działa w przeglądarce tak samo jak na desktopie (sprawdzisz to w [module 0.2](02-narzedzia-i-projekt.md#9-hot-reload-i-hot-restart)). Różnica JIT/AOT z [tutorialu Darta](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/13-next/01-dart-to-flutter.md#hot-reload-jit-i-aot) dotyczy więc desktopu, a web ma własną parę: DDC w debug i `dart2js`/`dart2wasm` w release.

## 2. Deklaratywne UI: `build` jako funkcja stanu

W klasycznych bibliotekach okienkowych tworzysz kontrolki raz, a potem je modyfikujesz: „ustaw etykiecie tekst”, „ukryj przycisk”, „dodaj wiersz do listy”. Każda zmiana stanu programu wymaga pamiętania, które kontrolki trzeba poprawić. Wystarczy jedno zapomniane miejsce i ekran pokazuje co innego, niż mówi stan.

Flutter odwraca kolejność. Nie modyfikujesz interfejsu. Opisujesz, jak ma wyglądać **dla bieżącego stanu**, a framework sam ustala, co trzeba zmienić na ekranie. Metoda `build` jest właśnie takim opisem: dostaje stan (pola widgetu, pola `State`, dane odziedziczone z drzewa) i zwraca drzewo widgetów.

```dart nocheck
// Styl imperatywny (pseudokod innej biblioteki) — tak NIE piszesz we Flutterze
void poZalogowaniu(String imie) {
  etykieta.ustawTekst('Witaj, $imie');
  przyciskZaloguj.ukryj();
  przyciskWyloguj.pokaz();
}

// Styl deklaratywny — Flutter
@override
Widget build(BuildContext context) {
  return Column(
    children: [
      Text(zalogowany ? context.l10n.witaj(imie) : context.l10n.gosc),
      if (zalogowany)
        TextButton(onPressed: wyloguj, child: Text(context.l10n.wyloguj))
      else
        FilledButton(onPressed: zaloguj, child: Text(context.l10n.zaloguj)),
    ],
  );
}
```

W wersji deklaratywnej nie ma stanu „pośredniego”, w którym etykieta jest już zmieniona, a przycisk jeszcze nie. Każde wywołanie `build` daje spójny obraz. Ceną jest to, że `build` może być wołane bardzo często (nawet w każdej klatce animacji), więc musi być szybkie i bez skutków ubocznych: żadnych zapytań sieciowych, zapisów do pliku ani tworzenia kontrolerów. Takie rzeczy robisz w metodach cyklu życia `State` ([moduł 1.4](../01-widgety/04-stan-widgetu.md)) albo w reakcji na zdarzenia.

Nasuwa się pytanie: skoro przy każdej zmianie powstaje nowe drzewo widgetów, czy Flutter za każdym razem buduje cały ekran od zera? Nie, i odpowiedź prowadzi do trzech drzew.

## 3. Trzy drzewa: widgety, elementy, obiekty renderowania

Widget jest tylko **opisem**. Nie ma rozmiaru, nie wie, gdzie leży na ekranie, nie pamięta niczego między przebudowami. Ktoś musi trwać dłużej niż jedno wywołanie `build` i pamiętać, co jest na ekranie. Flutter rozdziela to na trzy rodzaje obiektów:

| Drzewo | Klasa bazowa | Żyje | Odpowiada za |
|---|---|---|---|
| widgetów | `Widget` | do następnego `build` | konfiguracja: „tu ma być wyśrodkowany tekst w stylu nagłówka” |
| elementów | `Element` | dopóki widget tego samego typu stoi w tym miejscu | tożsamość miejsca w drzewie, `State`, zależności (`Theme.of`), decyzja, co przebudować |
| renderowania | `RenderObject` | tak jak jego element | rozmiar, pozycja, rysowanie, trafienia myszą |

Weź fragment pierwszego ekranu, który napiszesz w module 0.2: `Center` z tekstem w środku. Tak wyglądają odpowiadające mu trzy drzewa:

```mermaid
flowchart LR
  subgraph W["Widgety: tworzone przy każdym build"]
    direction TB
    w1["Center"] --> w2["Text"]
    w2 -- "build()" --> w3["RichText"]
  end
  subgraph E["Elementy: trwałe, to one są BuildContext"]
    direction TB
    e1["SingleChildRenderObjectElement"] --> e2["StatelessElement"]
    e2 --> e3["MultiChildRenderObjectElement"]
  end
  subgraph R["Obiekty renderowania: układ i rysowanie"]
    direction TB
    r1["RenderPositionedBox"] --> r3["RenderParagraph"]
  end
  w1 -.-> e1
  w2 -.-> e2
  w3 -.-> e3
  e1 -.-> r1
  e3 -.-> r3
```

Zwróć uwagę na trzy rzeczy:

- **`Text` nie ma obiektu renderowania.** To `StatelessWidget`, który w swoim `build` zwraca `RichText`. Dopiero `RichText` tworzy `RenderParagraph`, który naprawdę składa i rysuje tekst. Większość widgetów, których używasz na co dzień (`Text`, `Scaffold`, `FilledButton`), to takie „składanki” z innych widgetów. Obiekty renderowania tworzą tylko widgety niskiego poziomu (`RenderObjectWidget`), takie jak `Center`, `Padding`, `RichText`, `Row`.
- **`Center` to `Align`** (dosłownie: `class Center extends Align`), a jego obiektem renderowania jest `RenderPositionedBox`. Nazwy w drzewie renderowania nie zawsze pokrywają się z nazwami widgetów.
- **Element jest `BuildContext`.** W źródłach Fluttera stoi `abstract class Element extends DiagnosticableTree implements BuildContext`. Parametr `context`, który dostajesz w `build`, to element twojego widgetu, czyli jego miejsce w drzewie. Dlatego `Theme.of(context)` działa: idzie od tego miejsca w górę drzewa elementów i szuka najbliższego motywu. Dwa widgety w różnych miejscach drzewa mogą dostać różne motywy, języki czy rozmiary ekranu.

### Jak to działa: kiedy element przeżywa przebudowę

Gdy `build` rodzica zwraca nowe widgety, element rodzica porównuje każde nowe dziecko ze starym widgetem na tej samej pozycji. Rozstrzyga o tym jedna krótka metoda z `framework.dart`:

```dart nocheck
static bool canUpdate(Widget oldWidget, Widget newWidget) {
  return oldWidget.runtimeType == newWidget.runtimeType && oldWidget.key == newWidget.key;
}
```

Możliwe są trzy wyniki:

1. **Ten sam obiekt widgetu** (`identical`, typowo dzięki `const`). Element nie robi nic: nie aktualizuje się i nie woła `build` swojego poddrzewa. To dlatego `const` przyspiesza przebudowę, o czym pisał moduł o Darcie.
2. **Inny obiekt, ale ten sam typ i klucz.** Element zostaje, dostaje nowy widget jako konfigurację i przebudowuje się. Jego `State` (dla `StatefulWidget`) przeżywa, a obiekt renderowania jest tylko aktualizowany (np. zmienia mu się kolor), a nie tworzony od nowa.
3. **Inny typ albo inny klucz.** Stary element razem z całym poddrzewem, stanem i obiektami renderowania jest wyrzucany, a na jego miejscu powstaje nowy.

Trzeci przypadek bywa zaskoczeniem. Jeśli opakujesz istniejący widget w `Padding`, to na tej pozycji zmienia się typ (było `Licznik`, jest `Padding`), więc stan licznika przepada, choć sam licznik „nie zmienił się”. Tak samo zmiana klucza celowo wymusza nowy stan. Klucze i to, kiedy są potrzebne, poznasz w [module 1.4](../01-widgety/04-stan-widgetu.md).

Tworzenie widgetów jest tanie (to małe, niezmienne obiekty). Drogie są elementy z ich stanem i obiekty renderowania z układem. Trzy drzewa pozwalają przy każdej przebudowie wyrzucać tanie rzeczy i zachowywać drogie.

## 4. Klatka: od `setState` do pikseli

Flutter nie przerysowuje ekranu bez powodu. Gdy nic się nie dzieje, nie powstają nowe klatki. Klatkę planuje zdarzenie: kliknięcie, tik animacji, odpowiedź z sieci, zmiana rozmiaru okna. Typowa droga wygląda tak:

```mermaid
flowchart TD
  A["Zdarzenie: klik, timer, dane z sieci, zmiana rozmiaru okna"] --> B["setState(): element oznaczony jako brudny"]
  B --> C["scheduleFrame(): prośba o klatkę"]
  C --> D["Sygnał vsync od systemu"]
  D --> E["Animacje: tickery dostają aktualny czas"]
  E --> F["Build: build() tylko brudnych elementów"]
  F --> G["Layout: obiekty renderowania liczą rozmiary i pozycje"]
  G --> H["Paint: polecenia rysowania trafiają do warstw"]
  H --> I["Composite: drzewo warstw idzie do silnika"]
  I --> J["Silnik zamienia warstwy na piksele"]
  J --> K["Bezczynność do następnego zdarzenia"]
  K -.-> A
```

Kilka szczegółów, które warto zapamiętać:

- **`setState` niczego nie rysuje.** Wykonuje przekazaną funkcję i oznacza element jako wymagający przebudowy (`markNeedsBuild`). Kilka wywołań `setState` przed następną klatką daje jedną przebudowę.
- **Build dotyczy tylko brudnych elementów** i ich dzieci, które nie przeszły testu `identical` z poprzedniej sekcji. Reszta drzewa nie jest nawet odwiedzana.
- **Layout to rozmowa rodzica z dziećmi:** rodzic przekazuje dziecku ograniczenia (minimalna i maksymalna szerokość i wysokość), dziecko wybiera rozmiar w tych granicach, a rodzic ustala jego pozycję. Ta zasada wyjaśnia większość zagadek z układem i ma własny [moduł 1.2](../01-widgety/02-layout.md).
- **Budżet czasu.** Przy odświeżaniu 60 Hz na całą klatkę jest ok. 16,7 ms, przy 120 Hz ok. 8,3 ms. Jeśli `build`, layout i rysowanie trwają dłużej, klatka się spóźnia i animacja „przycina”. To kolejny powód, by `build` był lekki.

W źródłach frameworka ta kolejność jest dosłownie zapisana w metodzie `drawFrame`: `WidgetsBinding` najpierw woła `buildOwner!.buildScope(rootElement!)` (build), a potem `RendererBinding` kolejno `flushLayout()`, `flushCompositingBits()`, `flushPaint()` i `compositeFrame()`.

## 5. Jeden kod na desktop i web

Skoro Flutter rysuje wszystko sam, ten sam kod daje ten sam obraz na macOS, Linuksie i w Chrome: te same czcionki z motywu, te same odstępy, te same animacje. Platforma dostarcza tylko powierzchnię i zdarzenia. To główny powód, dla którego ten tutorial może pokazywać jeden plik `lib/m1_1/powitanie.dart` uruchamiany przez `-d chrome` i `-d macos` bez żadnych `if`-ów.

Wspólność ma jednak granice, o których trzeba wiedzieć od początku:

- **Biblioteki Darta.** `dart:io` (pliki, procesy, gniazda) nie działa w przeglądarce, a biblioteki do współpracy z JavaScriptem (`dart:js_interop`, `package:web`) nie działają na desktopie. Kod, który ich potrzebuje, musisz od siebie oddzielić. Stała `kIsWeb` z `package:flutter/foundation.dart` mówi, czy kod skompilowano na web.
- **Wejście.** Mysz, kółko, klawiatura i skróty są na obu platformach, ale przeglądarka ma własne skróty (Ctrl/Cmd+S, Ctrl/Cmd+F), które mogą się zderzyć z twoimi ([moduł 3.2](../03-formularze/02-fokus-klawiatura.md)).
- **Rozmiar.** Okno desktopowe i karta przeglądarki mogą mieć dowolny rozmiar i zmieniać go w trakcie działania, więc układ musi być responsywny ([moduł 2.3](../02-wyglad/03-responsywnosc.md)).
- **Adresy URL.** Na webie użytkownik widzi pasek adresu i przycisk Wstecz, więc nawigacja powinna je obsługiwać ([moduł 4.2](../04-nawigacja/02-go-router.md)). Na desktopie adresów nie ma.
- **Usługi platformy.** Tytuł z `MaterialApp` staje się tytułem karty przeglądarki, ale tytuł okna desktopowego pochodzi z projektu natywnego (`macos/`, `linux/`). Więcej w module 0.2.

Różnice pokazujemy w ramkach `> **Na desktopie:**` i `> **Na webie:**`. Wszystko poza nimi działa tak samo.

## 6. `material_ui` i `widgets`

Framework Fluttera dostarcza widgety bez określonego wyglądu: `Text`, `Row`, `Column`, `Padding`, `Stack`, `GestureDetector`, `Navigator` i setki innych. Importujesz je z `package:flutter/widgets.dart`. Nie mają kolorów marki, cieni ani zaokrągleń. To materiał, z którego buduje się dowolny styl.

Komponenty w stylu Material Design 3 (`MaterialApp`, `Scaffold`, `AppBar`, `FilledButton`, `TextField`, `ThemeData`) są w osobnym pakiecie **`material_ui`**, wydawanym przez zespół Fluttera niezależnie od SDK:

```dart nocheck
import 'package:material_ui/material_ui.dart';
```

Ten import daje ci także wszystko z `package:flutter/widgets.dart`, bo `material_ui.dart` je eksportuje. W plikach z interfejsem wystarczy więc jeden import.

> **Pułapka:** w starszych materiałach (w dokumentacji sprzed Fluttera 3.47, w odpowiedziach na forach, w wielu pakietach) zobaczysz `import 'package:flutter/material.dart';`. Ten import nadal istnieje, ale jest oznaczony jako przestarzały. Analizator zgłosi go jako `'package:flutter/material.dart' is deprecated and shouldn't be used. Use package:material_ui/material_ui.dart instead.` W tym tutorialu nigdy go nie używamy. Jak przenieść stary kod, zobaczysz w [module 0.2](02-narzedzia-i-projekt.md#4-material_ui-zamiast-fluttermaterialdart).

Analogicznie styl iOS i macOS (`CupertinoButton` i inne) jest w osobnym pakiecie `cupertino_ui`. Ten tutorial używa Material 3 na wszystkich platformach, bo jego motyw łatwo dopasować do jasnego i ciemnego trybu systemu ([moduł 2.1](../02-wyglad/01-motyw.md)).

## 7. Czym aplikacja Fluttera różni się od programu Darta z wiersza poleceń

Z tutorialu Darta znasz programy, które startują w `main`, robią swoje i kończą się, gdy pętla zdarzeń nie ma już nic do zrobienia. Aplikacja Fluttera wygląda podobnie, ale zachowuje się inaczej:

- **`main` kończy się prawie od razu.** `runApp(...)` przyłącza widget do widoku, planuje pierwszą klatkę i wraca. Program nie kończy się, bo procesem zarządza embedder: okno jest otwarte, a pętla zdarzeń dostaje kolejne klatki i zdarzenia wejścia. Aplikacja kończy się, gdy użytkownik zamknie okno albo kartę.
- **Nie ma `stdin` ani konsoli dla użytkownika.** Wyjście `print`/`debugPrint` trafia do terminala, w którym uruchomiłeś `flutter run` (a na webie także do konsoli przeglądarki). To narzędzie dla ciebie, nie dla użytkownika. Wszystko, co ma zobaczyć użytkownik, musi być widgetem (i przetłumaczonym tekstem, o czym w module 0.2).
- **Polecenie `flutter` zamiast `dart`.** `flutter pub`, `flutter analyze`, `flutter test` robią to samo co ich odpowiedniki z `dart`, ale znają SDK Fluttera (pakiet `flutter` w `pubspec.yaml` to `sdk: flutter`, a nie pakiet z pub.dev). `dart format` i `dart fix` używasz bez zmian.
- **Asynchroniczność ma jeszcze jedno zadanie.** W programie CLI blokujące obliczenie tylko wydłuża czas działania. We Flutterze blokuje klatki, więc interfejs zamiera. Zasada z [modułu o izolatach](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/08-async/04-isolates.md) („ciężka praca poza głównym isolate'em”) staje się tu sprawą widoczną gołym okiem.
- **Dwie zasady tego tutorialu od pierwszego przykładu.** Żadnych tekstów na sztywno (wszystko przez pliki tłumaczeń) i żadnych kolorów ani stylów na sztywno (wszystko z motywu). W programie CLI to byłaby przesada. W aplikacji, która ma działać po polsku i angielsku, w jasnym i ciemnym trybie, dopisywanie tego po fakcie oznacza przejrzenie każdego pliku. Szkielet, który to zapewnia, zbudujesz w module 0.2.

## Ćwiczenia

### Ćwiczenie 1: Czy stan przetrwa? (Przewidź wynik)

`Licznik` to `StatefulWidget`, którego `State` pamięta liczbę kliknięć. Rodzic w jednym `build` zwraca wersję „przed”, a w następnym wersję „po”. W każdym z przypadków powiedz, czy `State` licznika przetrwa przebudowę.

```dart nocheck
// a) przed:
Center(child: Licznik())
// a) po (nowy obiekt, bez const):
Center(child: Licznik())

// b) przed:
const Center(child: Licznik())
// b) po:
const Center(child: Licznik(key: ValueKey(1)))

// c) przed:
const Center(child: Licznik(key: ValueKey(1)))
// c) po:
const Center(
  child: Padding(padding: EdgeInsets.zero, child: Licznik(key: ValueKey(1))),
)
```

<details>
<summary>Odpowiedź</summary>

- **a) Przetrwa.** To nowy obiekt widgetu, ale ten sam typ (`Licznik`) i ten sam klucz (`null`), więc `Widget.canUpdate` zwraca `true`. Element zostaje i dostaje nową konfigurację, a `State` jest ten sam.
- **b) Nie przetrwa.** Typ się zgadza, ale klucz zmienił się z `null` na `ValueKey(1)`. Element jest wyrzucany razem ze stanem i powstaje nowy.
- **c) Nie przetrwa,** choć klucz jest ten sam. Dzieckiem `Center` był `Licznik`, a teraz jest `Padding`, więc na tej pozycji zmienił się typ. Stary element licznika ginie razem z poddrzewem, a nowy `Licznik` wewnątrz `Padding` dostaje świeży `State`. Klucz porównuje się tylko z widgetem na tej samej pozycji u tego samego rodzica, a nie w całym drzewie. (Wyjątkiem jest `GlobalKey`, który potrafi przenieść element w inne miejsce. Zwykłe klucze tego nie robią.)

</details>

### Ćwiczenie 2: Kto za to odpowiada? (Dopasuj)

Do każdej czynności przypisz rodzaj obiektu: widget, element czy obiekt renderowania.

1. Pamięta, ile razy kliknięto licznik (przez swój `State`).
2. Oblicza, że tekst zajmuje 214 × 36 pikseli.
3. Mówi „tekst ma mieć styl `headlineMedium`”.
4. Jest przekazywany do `build` jako `context`.
5. Sprawdza, czy kursor myszy jest nad nim.
6. Powstaje od nowa przy każdym wywołaniu `build` rodzica (jeśli nie jest `const`).

<details>
<summary>Odpowiedź</summary>

1. **Element** (`StatefulElement` trzyma obiekt `State`).
2. **Obiekt renderowania** (`RenderParagraph` w fazie layoutu).
3. **Widget** (`Text` z parametrem `style`). To tylko opis.
4. **Element**, bo `Element implements BuildContext`.
5. **Obiekt renderowania**: test trafienia (*hit testing*) działa na drzewie renderowania, bo tylko ono zna rozmiary i pozycje.
6. **Widget.** Elementy i obiekty renderowania są w miarę możliwości zachowywane.

</details>

### Ćwiczenie 3: Dlaczego `main` się kończy? (Pytanie)

W programie Darta z wiersza poleceń po wyjściu z `main` i opróżnieniu pętli zdarzeń proces się kończy. W aplikacji Fluttera `main` to zwykle jedna linia: `void main() => runApp(const MojaAplikacja());`. Dlaczego okno nie zamyka się zaraz po jej wykonaniu i co sprawia, że później jeszcze cokolwiek się wykonuje?

<details>
<summary>Odpowiedź</summary>

`runApp` tylko przyłącza widget do widoku i planuje pierwszą klatkę, po czym wraca. Procesem nie zarządza jednak sam Dart, tylko embedder (aplikacja macOS, program GTK, strona w przeglądarce). Trzyma on otwarte okno i dostarcza do pętli zdarzeń Darta kolejne zdarzenia: sygnały vsync dla zaplanowanych klatek, ruchy myszy, naciśnięcia klawiszy, zmiany rozmiaru. Każde z nich może wywołać `setState`, a to zaplanować następną klatkę. Aplikacja kończy się, gdy embedder zamknie okno (albo przeglądarka kartę).

</details>

## Ściągawka

| Pojęcie | Zapamiętaj |
|---|---|
| framework / silnik / embedder | Dart (twój kod) / C++ albo CanvasKit/Skwasm (piksele) / kod platformy z `macos/`, `linux/`, `web/` (okno, zdarzenia) |
| `build` | opis UI dla bieżącego stanu; szybki, bez skutków ubocznych, wołany często |
| widget | niezmienna, tania konfiguracja; tworzony od nowa przy każdym `build` |
| element | trwałe miejsce w drzewie; jest `BuildContext`, trzyma `State` |
| obiekt renderowania | rozmiar, pozycja, rysowanie, trafienia myszą; tworzą go tylko `RenderObjectWidget`-y |
| `Widget.canUpdate` | ten sam `runtimeType` i `key` → element (i `State`) zostaje; inaczej nowy |
| `const` widget | ten sam obiekt → element nie przebudowuje poddrzewa |
| klatka | zdarzenie → `setState` → vsync → build → layout → paint → composite → piksele |
| budżet klatki | ok. 16,7 ms przy 60 Hz, ok. 8,3 ms przy 120 Hz |
| import | `package:material_ui/material_ui.dart` (zawiera też `widgets.dart`); nigdy `package:flutter/material.dart` |
| web vs desktop | ten sam obraz; różne: `dart:io`, skróty przeglądarki, URL, tytuł okna |

## Podsumowanie

1. Flutter składa się z frameworka w Darcie (twój kod), silnika, który rysuje piksele, i embeddera, który daje okno i zdarzenia. Na webie silnikiem jest Skia skompilowana do WebAssembly.
2. Interfejs opisujesz deklaratywnie: `build` zwraca drzewo widgetów dla bieżącego stanu, a framework sam ustala, co zmienić na ekranie.
3. Widgety są tanie i jednorazowe. Elementy są trwałe, trzymają `State` i są `BuildContext`. Obiekty renderowania liczą układ i rysują.
4. Element przeżywa przebudowę, gdy nowy widget na tej samej pozycji ma ten sam typ i klucz. Zmiana typu (np. przez opakowanie w `Padding`) albo klucza wyrzuca stan.
5. Klatka powstaje tylko na żądanie: `setState` oznacza element jako brudny, a w najbliższej klatce Flutter wykonuje build, layout, paint i przekazuje warstwy silnikowi.
6. Ten sam kod daje ten sam obraz na desktopie i w przeglądarce. Różnice dotyczą bibliotek Darta, wejścia, rozmiaru okna, adresów URL i usług platformy.
7. Komponenty Material importujesz z `package:material_ui/material_ui.dart`. Stary import `package:flutter/material.dart` jest przestarzały od Fluttera 3.47.
8. Aplikacja Fluttera nie kończy się po `main`: procesem zarządza embedder, a twój kod reaguje na zdarzenia i planuje klatki.
