---
id: "3.2"
title: "Fokus i klawiatura"
difficulty: "intermediate"
section: "03-formularze"
prerequisites:
  - "Formularze: pola, walidacja i kontrolki wyboru"
---

# 3.2 Fokus i klawiatura

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Formularze: pola, walidacja i kontrolki wyboru](01-formularze.md)
- **Cele nauki:**
  1. Rozumieć, czym jest fokus, i przenosić go z kodu przez `FocusNode`
  2. Ustawiać fokus na starcie (`autofocus`) i obsługiwać Enter w polach (`textInputAction`, `onSubmitted`)
  3. Sterować kolejnością klawisza Tab: `FocusTraversalGroup`, `OrderedTraversalPolicy`, `NumericFocusOrder`
  4. Dodawać proste skróty klawiszowe (`CallbackShortcuts` + `SingleActivator`) z Cmd na macOS i Ctrl na pozostałych systemach
  5. Wiedzieć, co dzieje się ze skrótem, którego aplikacja nie obsłużyła, zwłaszcza w przeglądarce

---

Użytkownik desktopu i przeglądarki ma klawiaturę i oczekuje, że będzie mógł z niej korzystać: Tab przechodzi do następnego pola, Enter wysyła formularz, Cmd+S (albo Ctrl+S) zapisuje. Formularz z [3.1](01-formularze.md) działa myszą, ale z klawiatury jest dopiero „prawie” wygodny.

W tym module zbudujesz trzy ekrany. Logowanie, w którym kursor od razu stoi w pierwszym polu, Enter przechodzi dalej i wysyła. Formularz adresu w dwóch kolumnach, na którym zobaczysz, dlaczego Tab potrafi skakać zygzakiem i jak to naprawić. I notatkę ze skrótem zapisu, który działa poprawnie na macOS, na Linuksie i w przeglądarce.

## 1. Fokus i `FocusNode`

W każdej chwili co najwyżej jeden widget w aplikacji ma **fokus**: to on dostaje zdarzenia klawiatury. Pole tekstowe z fokusem pokazuje kursor i przyjmuje litery, przycisk z fokusem reaguje na Enter i spację.

Flutter trzyma fokus w osobnym drzewie obiektów **`FocusNode`**, które równolegle do drzewa widgetów tworzą widgety `Focus` (a `TextField`, przyciski i inne kontrolki tworzą je w środku same). Gdy chcesz sterować fokusem pola z kodu, dajesz mu własny `FocusNode`, tak jak własny kontroler tekstu. I tak jak kontroler, węzeł fokusu tworzysz w `initState`, a zwalniasz w `dispose`.

Najważniejsze operacje:

| Operacja | Co robi |
|---|---|
| `wezel.requestFocus()` | przenosi fokus do tego węzła |
| `wezel.hasFocus` | czy węzeł (albo któryś z jego potomków) ma fokus |
| `wezel.unfocus()` | zdejmuje fokus z węzła (sekcja 4 pokaże, dokąd on wtedy idzie) |
| `wezel.nextFocus()` | przenosi fokus do następnego węzła w kolejności Tab |
| `autofocus: true` | widget prosi o fokus, gdy pojawi się na ekranie, jeśli nic innego go jeszcze nie ma |

## 2. Logowanie: `autofocus`, Enter i fokus z kodu

Ekran logowania ma dwa pola i przycisk. Chcemy, żeby:

1. po otwarciu ekranu kursor stał w polu „Login”, bez klikania;
2. Enter w polu „Login” przenosił do pola „Hasło”;
3. Enter w polu „Hasło” logował;
4. próba zalogowania z pustym polem przenosiła fokus do tego pola.

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "fokusLogowanieTytul": "Logowanie",
  "@fokusLogowanieTytul": {"description": "Tytuł ekranu logowania (moduł 3.2)"},
  "fokusLogin": "Login",
  "@fokusLogin": {"description": "Etykieta pola z loginem"},
  "fokusHaslo": "Hasło",
  "@fokusHaslo": {"description": "Etykieta pola z hasłem"},
  "fokusZaloguj": "Zaloguj",
  "@fokusZaloguj": {"description": "Przycisk logowania"},
  "fokusBrakDanych": "Uzupełnij login i hasło.",
  "@fokusBrakDanych": {"description": "Komunikat, gdy brakuje loginu albo hasła"},
  "fokusZalogowano": "Zalogowano jako {login}.",
  "@fokusZalogowano": {
    "description": "Potwierdzenie logowania",
    "placeholders": {"login": {"type": "String"}}
  },
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "fokusLogowanieTytul": "Sign in",
  "fokusLogin": "Username",
  "fokusHaslo": "Password",
  "fokusZaloguj": "Sign in",
  "fokusBrakDanych": "Enter your username and password.",
  "fokusZalogowano": "Signed in as {login}.",
```

Stan ekranu ma dwa kontrolery i dwa węzły fokusu, wszystkie tworzone w `initState` i zwalniane w `dispose`:

```dart nocheck
  // Węzły fokusu: pozwalają przenieść fokus do pola z kodu.
  late final FocusNode _loginFokus;
  late final FocusNode _hasloFokus;
```

Punkty 1 i 2 załatwiają parametry pola. `autofocus: true` daje fokus na starcie. `textInputAction: TextInputAction.next` mówi, że Enter w tym polu oznacza „dalej”. Nie musisz do tego pisać żadnego kodu: gdy pole nie ma `onEditingComplete`, Flutter dla akcji `next` sam przenosi fokus do następnego pola (`nextFocus()`), a dla `done` zdejmuje fokus z pola. Potem woła `onSubmitted`, jeśli je podałeś.

```dart nocheck
              TextField(
                controller: _login,
                focusNode: _loginFokus,
                autofocus: true, // fokus od razu po otwarciu ekranu
                textInputAction: TextInputAction.next, // Enter: następne pole
```

Pole hasła ma akcję `done` i `onSubmitted`, które loguje (punkt 3):

```dart nocheck
              TextField(
                controller: _haslo,
                focusNode: _hasloFokus,
                obscureText: true,
                textInputAction: TextInputAction.done,
                onSubmitted: (_) => _zaloguj(), // Enter: wyślij
```

Punkt 4 to właśnie miejsce na własne węzły fokusu. `_zaloguj` sprawdza pola i przenosi fokus do pierwszego pustego, zanim pokaże komunikat. Użytkownik może od razu pisać, bez sięgania po mysz:

```dart nocheck
  void _zaloguj() {
    final l10n = context.l10n;
    final login = _login.text.trim();
    // Fokus wraca do pierwszego pustego pola.
    if (login.isEmpty) {
      _loginFokus.requestFocus();
    } else if (_haslo.text.isEmpty) {
      _hasloFokus.requestFocus();
    }
    setState(() {
      _komunikat = login.isEmpty || _haslo.text.isEmpty
          ? l10n.fokusBrakDanych
          : l10n.fokusZalogowano(login);
    });
  }
```

<details><summary>Pełny plik: <code>lib/m3_2/logowanie.dart</code> (@@LINIE lib/m3_2/logowanie.dart@@ linii)</summary>

```dart
// plik: lib/m3_2/logowanie.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranLogowania()));

class EkranLogowania extends StatefulWidget {
  const EkranLogowania({super.key});

  @override
  State<EkranLogowania> createState() => _EkranLogowaniaState();
}

class _EkranLogowaniaState extends State<EkranLogowania> {
  late final TextEditingController _login;
  late final TextEditingController _haslo;
  // Węzły fokusu: pozwalają przenieść fokus do pola z kodu.
  late final FocusNode _loginFokus;
  late final FocusNode _hasloFokus;
  String? _komunikat;

  @override
  void initState() {
    super.initState();
    _login = TextEditingController();
    _haslo = TextEditingController();
    _loginFokus = FocusNode();
    _hasloFokus = FocusNode();
  }

  @override
  void dispose() {
    _login.dispose();
    _haslo.dispose();
    _loginFokus.dispose();
    _hasloFokus.dispose();
    super.dispose();
  }

  void _zaloguj() {
    final l10n = context.l10n;
    final login = _login.text.trim();
    // Fokus wraca do pierwszego pustego pola.
    if (login.isEmpty) {
      _loginFokus.requestFocus();
    } else if (_haslo.text.isEmpty) {
      _hasloFokus.requestFocus();
    }
    setState(() {
      _komunikat = login.isEmpty || _haslo.text.isEmpty
          ? l10n.fokusBrakDanych
          : l10n.fokusZalogowano(login);
    });
  }

  @override
  Widget build(BuildContext context) {
    final l10n = context.l10n;
    return Scaffold(
      appBar: AppBar(title: Text(l10n.fokusLogowanieTytul)),
      body: Center(
        child: ConstrainedBox(
          constraints: const BoxConstraints(maxWidth: 400),
          child: ListView(
            shrinkWrap: true,
            padding: const EdgeInsets.all(24),
            children: [
              TextField(
                controller: _login,
                focusNode: _loginFokus,
                autofocus: true, // fokus od razu po otwarciu ekranu
                textInputAction: TextInputAction.next, // Enter: następne pole
                decoration: InputDecoration(
                  labelText: l10n.fokusLogin,
                  border: const OutlineInputBorder(),
                ),
              ),
              const SizedBox(height: 16),
              TextField(
                controller: _haslo,
                focusNode: _hasloFokus,
                obscureText: true,
                textInputAction: TextInputAction.done,
                onSubmitted: (_) => _zaloguj(), // Enter: wyślij
                decoration: InputDecoration(
                  labelText: l10n.fokusHaslo,
                  border: const OutlineInputBorder(),
                ),
              ),
              const SizedBox(height: 16),
              FilledButton(onPressed: _zaloguj, child: Text(l10n.fokusZaloguj)),
              if (_komunikat case final komunikat?) ...[
                const SizedBox(height: 16),
                Text(komunikat, style: Theme.of(context).textTheme.titleMedium),
              ],
            ],
          ),
        ),
      ),
    );
  }
}
```

</details>

```console
$ flutter run -d chrome -t lib/m3_2/logowanie.dart
```

Sprawdź to samą klawiaturą: wpisz login, Enter, hasło, a potem Tab. Fokus przechodzi na przycisk „Zaloguj”, który jest teraz wyraźnie jaśniejszy niż zwykle. To podświetlenie fokusu z motywu Material, a nie najechanie myszą:

![Logowanie: pola wypełnione, przycisk Zaloguj podświetlony, bo ma fokus](img/m3_2_fokus_przycisk.png)

Enter na przycisku z fokusem działa jak kliknięcie:

![Logowanie po naciśnięciu Enter na przycisku: komunikat „Zalogowano jako ola.”](img/m3_2_zalogowano.png)

### Jak to działa

- Enter w polu tekstowym nie dociera do pola jako zwykły klawisz: system (albo na webie przeglądarka) zgłasza **akcję** pola, tę, którą podałeś w `textInputAction`. Na telefonach ta sama wartość wybiera też napis na klawiszu Enter klawiatury ekranowej („Dalej”, „Gotowe”).
- Przycisk z fokusem reaguje na Enter i spację, bo przyciski Material zawierają `InkWell`, który obsługuje akcję aktywacji (zob. [1.5](../01-widgety/05-interakcja.md): `GestureDetector` tego nie robi).
- Podświetlenie fokusu zależy od trybu podświetlania w `FocusManager`. Ostatnia interakcja myszą albo klawiaturą przełącza go na tryb „tradycyjny”, w którym kontrolki rysują fokus. Dotyk przełącza na tryb „dotykowy”, w którym podświetlenia nie ma. Na desktopie i w przeglądarce z myszą widzisz więc fokus zawsze, gdy jakaś kontrolka go ma.

> **Na desktopie:** fokus i Tab to nie dodatek. Część użytkowników w ogóle nie używa myszy albo woli klawiaturę, bo jest szybsza. Każda akcja dostępna myszą powinna być osiągalna klawiaturą.

## 3. Kolejność klawisza Tab

Domyślnie Tab przechodzi przez kontrolki **w kolejności czytania**: wierszami, od góry do dołu, w wierszu od lewej do prawej (w językach pisanych od prawej: od prawej). Zwykle o to chodzi. Kłopot zaczyna się przy kolumnach.

Formularz adresu ma dwie kolumny: dane osoby po lewej, adres po prawej. Pola stoją na tych samych wysokościach, więc dla Fluttera tworzą trzy wiersze, a Tab skacze zygzakiem: Imię, Ulica, Nazwisko, Kod pocztowy, Telefon, Miasto. Ktoś, kto wypełnia formularz klawiaturą, chce raczej przejść całą lewą kolumnę, a potem prawą.

Rozwiązanie to **`FocusTraversalGroup`**: widget, który zamyka swoje poddrzewo w grupę. Tab najpierw obchodzi całą grupę, a dopiero potem przechodzi do następnej. Każdą kolumnę owijamy w osobną grupę. Żeby zobaczyć różnicę w działającej aplikacji, ekran ma przełącznik, który włącza i wyłącza grupy.

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "fokusKolejnoscTytul": "Kolejność fokusu",
  "@fokusKolejnoscTytul": {"description": "Tytuł ekranu z kolejnością przechodzenia klawiszem Tab"},
  "fokusKolumnami": "Tab przechodzi kolumnami",
  "@fokusKolumnami": {"description": "Przełącznik: grupowanie pól w kolumny"},
  "fokusImie": "Imię",
  "@fokusImie": {"description": "Pole adresu: imię"},
  "fokusNazwisko": "Nazwisko",
  "@fokusNazwisko": {"description": "Pole adresu: nazwisko"},
  "fokusTelefon": "Telefon",
  "@fokusTelefon": {"description": "Pole adresu: telefon"},
  "fokusUlica": "Ulica i numer",
  "@fokusUlica": {"description": "Pole adresu: ulica"},
  "fokusKodPocztowy": "Kod pocztowy",
  "@fokusKodPocztowy": {"description": "Pole adresu: kod pocztowy"},
  "fokusMiasto": "Miasto",
  "@fokusMiasto": {"description": "Pole adresu: miasto"},
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "fokusKolejnoscTytul": "Focus order",
  "fokusKolumnami": "Tab moves by columns",
  "fokusImie": "First name",
  "fokusNazwisko": "Last name",
  "fokusTelefon": "Phone",
  "fokusUlica": "Street address",
  "fokusKodPocztowy": "Postal code",
  "fokusMiasto": "City",
```

Kolumna to osobny widget, który dostaje listę etykiet i informację, czy ma być grupą. Najważniejsza jest ostatnia linia jego `build`:

```dart nocheck
    return grupa ? FocusTraversalGroup(child: pola) : pola;
```

<details><summary>Pełny plik: <code>lib/m3_2/kolejnosc.dart</code> (@@LINIE lib/m3_2/kolejnosc.dart@@ linii)</summary>

```dart
// plik: lib/m3_2/kolejnosc.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranKolejnosci()));

class EkranKolejnosci extends StatefulWidget {
  const EkranKolejnosci({super.key});

  @override
  State<EkranKolejnosci> createState() => _EkranKolejnosciState();
}

class _EkranKolejnosciState extends State<EkranKolejnosci> {
  bool _kolumnami = false;

  @override
  Widget build(BuildContext context) {
    final l10n = context.l10n;
    return Scaffold(
      appBar: AppBar(title: Text(l10n.fokusKolejnoscTytul)),
      body: ListView(
        padding: const EdgeInsets.all(24),
        children: [
          SwitchListTile(
            title: Text(l10n.fokusKolumnami),
            value: _kolumnami,
            onChanged: (wartosc) => setState(() => _kolumnami = wartosc),
          ),
          const SizedBox(height: 16),
          Row(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              Expanded(
                child: Kolumna(
                  grupa: _kolumnami,
                  etykiety: [
                    l10n.fokusImie,
                    l10n.fokusNazwisko,
                    l10n.fokusTelefon,
                  ],
                ),
              ),
              const SizedBox(width: 16),
              Expanded(
                child: Kolumna(
                  grupa: _kolumnami,
                  etykiety: [
                    l10n.fokusUlica,
                    l10n.fokusKodPocztowy,
                    l10n.fokusMiasto,
                  ],
                ),
              ),
            ],
          ),
        ],
      ),
    );
  }
}

/// Kolumna pól; z [grupa] równym true Tab obchodzi ją całą, zanim wyjdzie.
class Kolumna extends StatelessWidget {
  const Kolumna({super.key, required this.grupa, required this.etykiety});

  final bool grupa;
  final List<String> etykiety;

  @override
  Widget build(BuildContext context) {
    final pola = Column(
      children: [
        for (final etykieta in etykiety)
          Padding(
            padding: const EdgeInsets.only(bottom: 16),
            child: TextField(
              decoration: InputDecoration(
                labelText: etykieta,
                border: const OutlineInputBorder(),
              ),
            ),
          ),
      ],
    );
    return grupa ? FocusTraversalGroup(child: pola) : pola;
  }
}
```

</details>

Kolejność po kliknięciu w „Imię” i pięciu naciśnięciach Tab (sprawdzona testem):

| Przełącznik | Kolejność |
|---|---|
| wyłączony (domyślna kolejność czytania) | Imię → Ulica i numer → Nazwisko → Kod pocztowy → Telefon → Miasto |
| włączony (`FocusTraversalGroup` na kolumnę) | Imię → Nazwisko → Telefon → Ulica i numer → Kod pocztowy → Miasto |

> **Pułapka:** wpisz coś w „Imię” i przełącz przełącznik. Tekst zniknie. Owinięcie kolumny w `FocusTraversalGroup` zmienia typ widgetu w tym miejscu drzewa (`Column` zamiast `FocusTraversalGroup` albo odwrotnie), więc Flutter tworzy nowe elementy i nowy stan, łącznie z wewnętrznymi kontrolerami pól. To ta sama zasada co przy kluczach w [1.4](../01-widgety/04-stan-widgetu.md). W prawdziwym formularzu grupy się nie przełącza, a tekst trzyma się we własnych kontrolerach w stanie ekranu (jak w [3.1](01-formularze.md)), które takie przebudowy przeżywają.

### Kolejność jawna: `OrderedTraversalPolicy`

Grupa zmienia też sposób liczenia kolejności wewnątrz siebie, przez parametr `policy`. Domyślna polityka to `ReadingOrderTraversalPolicy` (kolejność czytania). Gdy kolejność ma być zupełnie inna niż układ na ekranie, użyj `OrderedTraversalPolicy` i oznacz kontrolki widgetem `FocusTraversalOrder` z `NumericFocusOrder(liczba)`: Tab idzie wtedy od najmniejszej liczby. Ćwiczenie 2 pokazuje to w praktyce. Używaj tego oszczędnie: kolejność niezgodna z tym, co widać, myli użytkownika bardziej niż zygzak.

## 4. Skróty klawiszowe: `CallbackShortcuts`

Ostatni ekran to notatka z przyciskiem „Zapisz” i skrótem do zapisu. Na macOS zapis to Cmd+S, na Linuksie i Windows Ctrl+S. Do tego Esc ma zdejmować fokus z pola notatki.

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "fokusSkrotyTytul": "Notatka",
  "@fokusSkrotyTytul": {"description": "Tytuł ekranu ze skrótami klawiszowymi"},
  "fokusNotatka": "Treść notatki",
  "@fokusNotatka": {"description": "Etykieta wielowierszowego pola notatki"},
  "fokusZapisz": "Zapisz",
  "@fokusZapisz": {"description": "Przycisk zapisu notatki"},
  "fokusNiezapisana": "Notatka nie była jeszcze zapisana.",
  "@fokusNiezapisana": {"description": "Stan przed pierwszym zapisem"},
  "fokusZapisano": "{liczba, plural, one{Zapisano {liczba} raz.} few{Zapisano {liczba} razy.} many{Zapisano {liczba} razy.} other{Zapisano {liczba} razy.}}",
  "@fokusZapisano": {
    "description": "Ile razy zapisano notatkę",
    "placeholders": {"liczba": {"type": "int"}}
  },
  "fokusPodpowiedzMac": "Skróty: ⌘S zapisuje, Esc zdejmuje fokus z pola.",
  "@fokusPodpowiedzMac": {"description": "Podpowiedź o skrótach na macOS"},
  "fokusPodpowiedzInne": "Skróty: Ctrl+S zapisuje, Esc zdejmuje fokus z pola.",
  "@fokusPodpowiedzInne": {"description": "Podpowiedź o skrótach na Linuksie i innych systemach"},
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "fokusSkrotyTytul": "Note",
  "fokusNotatka": "Note text",
  "fokusZapisz": "Save",
  "fokusNiezapisana": "The note has not been saved yet.",
  "fokusZapisano": "{liczba, plural, one{Saved once.} other{Saved {liczba} times.}}",
  "fokusPodpowiedzMac": "Shortcuts: ⌘S saves, Esc leaves the field.",
  "fokusPodpowiedzInne": "Shortcuts: Ctrl+S saves, Esc leaves the field.",
```

`fokusZapisano` to liczba mnoga z [2.4](../02-wyglad/04-jezyki.md): „1 raz”, ale „2 razy” i „5 razy”. Polski `few` i `many` mają tu ten sam tekst, ale wpisujemy oba, żeby nie polegać na `other`.

### `CallbackShortcuts` i `SingleActivator`

`CallbackShortcuts` dostaje mapę: kombinacja klawiszy → funkcja bez argumentów. Kombinację opisuje `SingleActivator`: klawisz główny (np. `LogicalKeyboardKey.keyS`) i flagi modyfikatorów `control`, `shift`, `alt`, `meta` (`meta` to Cmd na Macu i klawisz Super/Windows na innych klawiaturach).

Flagi działają dokładnie: `true` znaczy „ten modyfikator musi być wciśnięty”, a `false` (domyślnie) „nie może być wciśnięty”. Dlatego platformę wybieramy przy budowaniu kombinacji. Funkcja `naMacu` sprawdza `defaultTargetPlatform` z `package:flutter/foundation.dart`:

```dart nocheck
/// Na macOS skróty używają Cmd (meta), na Linuksie i Windows Ctrl (control).
/// Na webie defaultTargetPlatform odpowiada systemowi przeglądarki.
bool get naMacu => defaultTargetPlatform == TargetPlatform.macOS;
```

```dart nocheck
      bindings: {
        SingleActivator(
          LogicalKeyboardKey.keyS,
          meta: naMacu,
          control: !naMacu,
        ): _zapisz,
        const SingleActivator(LogicalKeyboardKey.escape): _ekran.requestFocus,
      },
```

> **Pułapka:** kusi napisać jedną kombinację „dla wszystkich”: `SingleActivator(LogicalKeyboardKey.keyS, control: true, meta: true)`. Taki skrót nie zadziała nigdzie, bo wymaga wciśnięcia Ctrl **i** Cmd naraz (test: ani Ctrl+S, ani Cmd+S go nie wyzwala, Ctrl+Cmd+S tak). Druga pokusa, dwa wpisy w mapie (z `control: true` i z `meta: true`), działa, ale na Linuksie i Windows zajmuje też Super+S, a na Macu Ctrl+S, czyli kombinacje, których użytkownik tych systemów nie oczekuje.

### Skróty działają tylko z fokusem w środku

Zdarzenie klawisza trafia najpierw do węzła, który ma fokus, a potem idzie w górę drzewa, przez kolejnych przodków. Każdy `Shortcuts` (i `CallbackShortcuts`) po drodze może je obsłużyć. Jeśli nikt go nie obsłuży, Flutter zgłasza silnikowi, że zdarzenie jest nieobsłużone, i wtedy dostaje je system albo przeglądarka.

```mermaid
flowchart BT
    pole["TextField<br/>(tu jest fokus)"] --> focus["Focus(autofocus)<br/>węzeł _ekran"]
    focus --> skroty["CallbackShortcuts<br/>Cmd/Ctrl+S, Esc"]
    skroty --> scope["FocusScope trasy"]
    scope --> app["domyślne skróty aplikacji<br/>(WidgetsApp)"]
    app --> silnik["nieobsłużone: wraca do systemu<br/>albo przeglądarki"]
```

Z tego wynikają dwie pułapki, na które trafiliśmy przy pisaniu przykładu.

**Bez fokusu w poddrzewie skrót milczy.** Zaraz po otwarciu ekranu nic nie ma fokusu (poza zakresem fokusu trasy, który stoi *nad* `CallbackShortcuts`). Cmd+S nie przechodzi wtedy przez nasz widget. Dlatego pod `CallbackShortcuts` stoi `Focus` z `autofocus: true`: od startu fokus jest w środku.

**`unfocus()` wyprowadza fokus poza skróty.** Pierwsza wersja obsługi Esc wołała `FocusManager.instance.primaryFocus?.unfocus()`. Pole traciło fokus, ale domyślnie `unfocus()` oddaje go najbliższemu zakresowi fokusu (`FocusScopeNode`), czyli zakresowi trasy, nad `CallbackShortcuts`. Po Esc Cmd+S przestawał działać. Poprawka: Esc przenosi fokus do naszego węzła `_ekran`, który jest pod skrótami:

```dart nocheck
  // Fokus całego ekranu: tu wraca fokus po Esc, więc skróty nadal działają.
  late final FocusNode _ekran;
```

```dart nocheck
      child: Focus(
        focusNode: _ekran,
        autofocus: true,
```

<details><summary>Pełny plik: <code>lib/m3_2/skroty.dart</code> (@@LINIE lib/m3_2/skroty.dart@@ linii)</summary>

```dart
// plik: lib/m3_2/skroty.dart
import 'package:flutter/foundation.dart';
import 'package:flutter/services.dart';
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranNotatki()));

/// Na macOS skróty używają Cmd (meta), na Linuksie i Windows Ctrl (control).
/// Na webie defaultTargetPlatform odpowiada systemowi przeglądarki.
bool get naMacu => defaultTargetPlatform == TargetPlatform.macOS;

class EkranNotatki extends StatefulWidget {
  const EkranNotatki({super.key});

  @override
  State<EkranNotatki> createState() => _EkranNotatkiState();
}

class _EkranNotatkiState extends State<EkranNotatki> {
  int _zapisy = 0;
  // Fokus całego ekranu: tu wraca fokus po Esc, więc skróty nadal działają.
  late final FocusNode _ekran;

  @override
  void initState() {
    super.initState();
    _ekran = FocusNode();
  }

  @override
  void dispose() {
    _ekran.dispose();
    super.dispose();
  }

  void _zapisz() => setState(() => _zapisy++);

  @override
  Widget build(BuildContext context) {
    final l10n = context.l10n;
    return CallbackShortcuts(
      bindings: {
        SingleActivator(
          LogicalKeyboardKey.keyS,
          meta: naMacu,
          control: !naMacu,
        ): _zapisz,
        const SingleActivator(LogicalKeyboardKey.escape): _ekran.requestFocus,
      },
      // Skróty działają tylko, gdy fokus jest gdzieś w tym poddrzewie.
      child: Focus(
        focusNode: _ekran,
        autofocus: true,
        child: Scaffold(
          appBar: AppBar(title: Text(l10n.fokusSkrotyTytul)),
          body: Padding(
            padding: const EdgeInsets.all(24),
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.stretch,
              children: [
                Text(
                  naMacu ? l10n.fokusPodpowiedzMac : l10n.fokusPodpowiedzInne,
                ),
                const SizedBox(height: 16),
                Expanded(
                  child: TextField(
                    maxLines: null,
                    expands: true,
                    textAlignVertical: TextAlignVertical.top,
                    decoration: InputDecoration(
                      labelText: l10n.fokusNotatka,
                      alignLabelWithHint: true,
                      border: const OutlineInputBorder(),
                    ),
                  ),
                ),
                const SizedBox(height: 16),
                Row(
                  children: [
                    Expanded(
                      child: Text(
                        _zapisy == 0
                            ? l10n.fokusNiezapisana
                            : l10n.fokusZapisano(_zapisy),
                      ),
                    ),
                    FilledButton(
                      onPressed: _zapisz,
                      child: Text(l10n.fokusZapisz),
                    ),
                  ],
                ),
              ],
            ),
          ),
        ),
      ),
    );
  }
}
```

</details>

```console
$ flutter run -d macos -t lib/m3_2/skroty.dart
$ flutter run -d chrome -t lib/m3_2/skroty.dart
```

Wynik w Chrome na Macu po wpisaniu „abc” i trzech naciśnięciach Cmd+S (raz przed kliknięciem w pole, raz w polu, raz po Esc). Litera „s” nie trafiła do notatki, bo zdarzenie obsłużył skrót:

![Notatka w Chrome: tekst „abc”, podpowiedź o ⌘S i komunikat „Zapisano 3 razy.”](img/m3_2_skroty.png)

### Jak to działa: platforma na webie

Na desktopie `defaultTargetPlatform` to po prostu system, na którym działa aplikacja. Na webie Flutter zgaduje system z przeglądarki: silnik webowy patrzy na `navigator.platform`, a wartość zaczynająca się od `Mac` daje `TargetPlatform.macOS` (chyba że urządzenie ma ekran dotykowy z więcej niż dwoma punktami dotyku: wtedy to iPad udający Maca i wychodzi `iOS`). Dzięki temu ten sam zbudowany plik `main.dart.js` w Chrome na Macu używa Cmd+S, a w Chrome na Linuksie Ctrl+S. Gdy systemu nie da się rozpoznać, Flutter przyjmuje `android`, więc nasz kod wybierze Ctrl.

W testach widgetów `defaultTargetPlatform` to domyślnie `android`. Żeby sprawdzić wersję dla Maca, test podaje `variant: TargetPlatformVariant.only(TargetPlatform.macOS)` (szczegóły w [6.1](../06-testy/01-testy-widgetow.md)).

> **Na webie:** przeglądarka ma własne skróty, np. Cmd+S/Ctrl+S to „Zapisz stronę”. Gdy Flutter obsłuży zdarzenie klawisza, silnik webowy woła na nim `preventDefault()` i przeglądarka nie wykonuje swojej akcji. Sprawdziliśmy to w Chrome na Macu: zdarzenie Cmd+S ma po obsłużeniu `defaultPrevented == true`, a Ctrl+S (którego nasza aplikacja na Macu nie obsługuje) ma `false` i wraca do przeglądarki. Wniosek: skrót „zabiera” przeglądarce kombinację tylko wtedy, gdy twój kod go obsłuży, czyli tylko gdy fokus jest pod `CallbackShortcuts`. W przeciwnym razie kombinację dostaje przeglądarka i wykonuje swoją akcję. Nie każdą kombinację da się jednak przejąć: według dokumentacji MDN o Keyboard API klawisze i kombinacje takie jak Escape, Alt+Tab czy Ctrl+N są zwykle przechwytywane przez przeglądarkę albo system, zanim dotrą do strony. Nie opieraj ważnych funkcji aplikacji webowej na skrótach, którymi przeglądarka zarządza kartami i oknami.

Pełny system skrótów (`Shortcuts`, `Actions`, `Intent`), menu z podpisami skrótów i skróty globalne to temat tutorialu o aplikacjach desktopowych. `CallbackShortcuts` wystarcza do kilku skrótów na jednym ekranie.

## Ćwiczenia

1. W ekranie notatki zastąpiono `Focus(focusNode: _ekran, autofocus: true, child: …)` samym `Scaffold`. Użytkownik otwiera ekran i od razu naciska Cmd+S w Chrome na Macu. Co się stanie?

   <details><summary>Odpowiedź</summary>

   Notatka się nie zapisze, a Cmd+S dostanie przeglądarka i wykona swoją akcję (w Chrome: zapis strony). Bez `Focus` w poddrzewie fokus na starcie stoi nad `CallbackShortcuts`, więc zdarzenie nie przechodzi przez nasze skróty. Flutter zgłasza je jako nieobsłużone, silnik nie woła `preventDefault()` i przeglądarka wykonuje swoją domyślną akcję. Na desktopie skrót po prostu nic by nie zrobił.

   </details>

2. Ułóż w jednym wierszu trzy pola: Telefon, Nazwisko, Imię (w tej kolejności od lewej), ale tak, żeby Tab przechodził Imię → Nazwisko → Telefon. Użyj `OrderedTraversalPolicy` i `NumericFocusOrder`.

   <details><summary>Rozwiązanie referencyjne</summary>

   Grupa z `policy: OrderedTraversalPolicy()` obejmuje cały wiersz, a każde pole dostaje `FocusTraversalOrder` z numerem. Teksty to klucze z sekcji 3, więc nie trzeba nowych wpisów w ARB.

```dart
// plik: lib/m3_2/cwiczenie_1.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranKolejnosciJawnej()));

class EkranKolejnosciJawnej extends StatelessWidget {
  const EkranKolejnosciJawnej({super.key});

  @override
  Widget build(BuildContext context) {
    final l10n = context.l10n;
    // Na ekranie: Telefon, Nazwisko, Imię. Tab: Imię, Nazwisko, Telefon.
    final pola = [
      (3.0, l10n.fokusTelefon),
      (2.0, l10n.fokusNazwisko),
      (1.0, l10n.fokusImie),
    ];
    return Scaffold(
      appBar: AppBar(title: Text(l10n.fokusKolejnoscTytul)),
      body: Padding(
        padding: const EdgeInsets.all(24),
        child: FocusTraversalGroup(
          policy: OrderedTraversalPolicy(),
          child: Row(
            children: [
              for (final (kolejnosc, etykieta) in pola)
                Expanded(
                  child: Padding(
                    padding: const EdgeInsets.all(8),
                    child: FocusTraversalOrder(
                      order: NumericFocusOrder(kolejnosc),
                      child: TextField(
                        decoration: InputDecoration(
                          labelText: etykieta,
                          border: const OutlineInputBorder(),
                        ),
                      ),
                    ),
                  ),
                ),
            ],
          ),
        ),
      ),
    );
  }
}
```

   </details>

3. Chcesz dodać skrót Cmd+Shift+S („Zapisz jako”) na macOS i Ctrl+Shift+S gdzie indziej. Czy istniejący skrót Cmd+S zadziała, gdy użytkownik naciśnie Cmd+Shift+S?

   <details><summary>Odpowiedź</summary>

   Nie. `SingleActivator` sprawdza każdy modyfikator dokładnie: `shift: false` (domyślnie) znaczy, że Shift nie może być wciśnięty. Cmd+Shift+S nie pasuje więc do Cmd+S i potrzebuje własnego wpisu `SingleActivator(LogicalKeyboardKey.keyS, meta: naMacu, control: !naMacu, shift: true)`. Dzięki temu oba skróty mogą istnieć obok siebie.

   </details>

## Ściągawka

| Pojęcie / API | Co robi | Uwagi |
|---|---|---|
| `FocusNode` | węzeł fokusu pola, sterowany z kodu | `initState` → `dispose` |
| `requestFocus()`, `nextFocus()`, `unfocus()` | przenieś fokus / do następnego / zdejmij | `unfocus()` oddaje fokus zakresowi powyżej |
| `autofocus: true` | fokus po pojawieniu się na ekranie | jeden na ekran |
| `textInputAction: TextInputAction.next` | Enter przechodzi do następnego pola | bez `onEditingComplete` Flutter robi to sam |
| `textInputAction: TextInputAction.done` + `onSubmitted` | Enter wysyła | pole traci fokus, potem `onSubmitted` |
| kolejność czytania (`ReadingOrderTraversalPolicy`) | domyślna kolejność Tab | wierszami; kolumny dają zygzak |
| `FocusTraversalGroup` | Tab obchodzi grupę w całości | zmiana typu rodzica = nowy stan pól |
| `OrderedTraversalPolicy` + `FocusTraversalOrder(order: NumericFocusOrder(n))` | jawna kolejność | oszczędnie |
| `CallbackShortcuts(bindings: {…})` | kombinacja → funkcja | działa, gdy fokus jest w poddrzewie |
| `SingleActivator(klawisz, meta:, control:, shift:, alt:)` | opis kombinacji | modyfikatory dokładnie: `false` = nie może być wciśnięty |
| `defaultTargetPlatform == TargetPlatform.macOS` | Cmd na Macu, Ctrl gdzie indziej | na webie: system przeglądarki |
| obsłużony skrót na webie | `preventDefault()`, przeglądarka nie reaguje | nieobsłużony wraca do przeglądarki |

## Podsumowanie

1. Fokus mówi, który widget dostaje klawiaturę. Własny `FocusNode` pozwala przenieść fokus z kodu, np. do pierwszego pustego pola po nieudanym wysłaniu.
2. `autofocus` ustawia kursor na starcie, a `textInputAction` decyduje o Enterze: `next` przechodzi dalej bez dodatkowego kodu, `done` z `onSubmitted` wysyła formularz.
3. Tab domyślnie idzie w kolejności czytania. Kolumny owijaj w `FocusTraversalGroup`, a kolejność zupełnie jawną daje `OrderedTraversalPolicy` z `NumericFocusOrder`.
4. `CallbackShortcuts` z `SingleActivator` wystarcza do prostych skrótów. Platformę wybierasz przez `defaultTargetPlatform`: `meta` na macOS, `control` gdzie indziej; nigdy oba naraz w jednym aktywatorze.
5. Skrót działa tylko wtedy, gdy fokus jest pod `CallbackShortcuts`. Zadbaj o `Focus` z `autofocus` na starcie i nie zdejmuj fokusu przez `unfocus()`, tylko przenoś go do węzła pod skrótami.
6. Na webie obsłużony skrót blokuje akcję przeglądarki (`preventDefault()`), a nieobsłużony do niej wraca. Kombinacji, którymi przeglądarka zarządza kartami i oknami, nie przejmiesz.
