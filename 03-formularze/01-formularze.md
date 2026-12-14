---
id: "3.1"
title: "Formularze: pola, walidacja i kontrolki wyboru"
difficulty: "intermediate"
section: "03-formularze"
prerequisites:
  - "Stan widgetu"
  - "Interakcja: przyciski, mysz i gesty"
  - "Języki od pierwszego dnia"
---

# 3.1 Formularze: pola, walidacja i kontrolki wyboru

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Stan widgetu](../01-widgety/04-stan-widgetu.md), [Interakcja: przyciski, mysz i gesty](../01-widgety/05-interakcja.md), [Języki od pierwszego dnia](../02-wyglad/04-jezyki.md)
- **Cele nauki:**
  1. Czytać i zmieniać tekst pola przez `TextEditingController`, który tworzysz w `initState` i zwalniasz w `dispose`
  2. Opisywać pole przez `InputDecoration`: etykieta, podpowiedź, tekst pomocniczy i błąd, wszystkie przetłumaczone
  3. Walidować formularz przez `Form`, `TextFormField` i `validator`, z komunikatami z plików ARB
  4. Dobierać `autovalidateMode` tak, żeby błędy nie atakowały użytkownika przed czasem
  5. Używać kontrolek wyboru: `Checkbox`, `Switch` (w wersjach `ListTile`) i `DropdownMenu`

---

Prawie każda aplikacja w końcu prosi użytkownika o dane: imię, adres e-mail, ustawienia. Pole tekstowe samo w sobie jest proste, ale formularz to coś więcej: trzeba odczytać wpisany tekst, sprawdzić go, pokazać błąd we właściwym momencie i we właściwym języku, a na końcu zebrać wszystkie wartości.

Zaczniemy od jednego pola, które na bieżąco wita wpisane imię. Potem zbudujesz formularz rejestracji z dwoma polami tekstowymi, listą rozwijaną, przełącznikiem i polem wyboru. Formularz pokaże błędy dopiero po próbie wysłania, a gdy użytkownik zacznie je poprawiać, będą znikać na bieżąco.

## 1. Pole tekstowe i jego kontroler

`TextField` to pole, w które użytkownik wpisuje tekst. Sam tekst nie jest jednak polem widgetu, które możesz po prostu odczytać. Pole przechowuje go w obiekcie **`TextEditingController`**. Kontroler zna aktualny tekst (`text`), zaznaczenie i pozycję kursora, a do tego powiadamia słuchaczy o każdej zmianie (to `ChangeNotifier`, a więc też `Listenable`). Jeśli przekażesz własny kontroler, możesz z kodu czytać tekst, ustawiać go i czyścić.

Kontroler żyje dłużej niż jedno wywołanie `build`, więc trzymasz go w obiekcie `State`. Tworzysz go raz w `initState` i zwalniasz w `dispose`, tak jak inne zasoby z [1.4](../01-widgety/04-stan-widgetu.md).

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "formularzPoleTytul": "Pole tekstowe",
  "@formularzPoleTytul": {"description": "Tytuł ekranu z jednym polem tekstowym (moduł 3.1)"},
  "formularzImieEtykieta": "Imię",
  "@formularzImieEtykieta": {"description": "Etykieta pola z imieniem"},
  "formularzImiePodpowiedz": "np. Ola",
  "@formularzImiePodpowiedz": {"description": "Podpowiedź w pustym polu z imieniem"},
  "formularzPowitanie": "Cześć, {imie}!",
  "@formularzPowitanie": {
    "description": "Powitanie aktualizowane w trakcie pisania",
    "placeholders": {"imie": {"type": "String"}}
  },
  "formularzWpiszImie": "Wpisz imię, a cię przywitam.",
  "@formularzWpiszImie": {"description": "Tekst, gdy pole imienia jest puste"},
  "formularzWyczysc": "Wyczyść",
  "@formularzWyczysc": {"description": "Przycisk czyszczący pole tekstowe"},
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "formularzPoleTytul": "Text field",
  "formularzImieEtykieta": "First name",
  "formularzImiePodpowiedz": "e.g. Ola",
  "formularzPowitanie": "Hello, {imie}!",
  "formularzWpiszImie": "Type your name and I'll greet you.",
  "formularzWyczysc": "Clear",
```

Kontroler powstaje w `initState`, a `dispose` go zwalnia. Pole `late final` mówi, że zmienna zostanie ustawiona dokładnie raz, zanim ktoś ją odczyta:

```dart nocheck
  // Kontroler żyje tak długo jak State: tworzymy go raz, zwalniamy w dispose.
  late final TextEditingController _imie;

  @override
  void initState() {
    super.initState();
    _imie = TextEditingController();
  }

  @override
  void dispose() {
    _imie.dispose();
    super.dispose();
  }
```

Wygląd pola opisuje `InputDecoration`. `labelText` to etykieta: w pustym polu stoi w środku, a gdy pole ma fokus albo tekst, przesuwa się na ramkę. `hintText` to podpowiedź widoczna w pustym polu z fokusem. `OutlineInputBorder` rysuje ramkę wokół pola. Obie wartości tekstowe idą przez `l10n`, jak każdy tekst widoczny dla użytkownika:

```dart nocheck
            TextField(
              controller: _imie,
              decoration: InputDecoration(
                labelText: l10n.formularzImieEtykieta,
                hintText: l10n.formularzImiePodpowiedz,
                border: const OutlineInputBorder(),
              ),
            ),
```

Pod polem chcemy powitania, które zmienia się z każdą literą. Zamiast wołać `setState` przy każdej zmianie, używamy **`ListenableBuilder`**: nasłuchuje kontrolera i przebudowuje tylko swoje poddrzewo, gdy kontroler zgłosi zmianę. Przycisk „Wyczyść” jest wyłączony (`onPressed: null`, jak w [1.5](../01-widgety/05-interakcja.md)), gdy pole jest puste, a włączony woła `_imie.clear`:

```dart nocheck
            ListenableBuilder(
              listenable: _imie,
              builder: (context, _) {
                final imie = _imie.text.trim();
                return Row(
                  children: [
                    Expanded(
                      child: Text(
                        imie.isEmpty
                            ? l10n.formularzWpiszImie
                            : l10n.formularzPowitanie(imie),
                        style: Theme.of(context).textTheme.titleLarge,
                      ),
                    ),
                    TextButton(
                      onPressed: _imie.text.isEmpty ? null : _imie.clear,
                      child: Text(l10n.formularzWyczysc),
                    ),
                  ],
                );
              },
            ),
```

<details><summary>Pełny plik: <code>lib/m3_1/pole_tekstowe.dart</code> (@@LINIE lib/m3_1/pole_tekstowe.dart@@ linii)</summary>

```dart
// plik: lib/m3_1/pole_tekstowe.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranPola()));

class EkranPola extends StatefulWidget {
  const EkranPola({super.key});

  @override
  State<EkranPola> createState() => _EkranPolaState();
}

class _EkranPolaState extends State<EkranPola> {
  // Kontroler żyje tak długo jak State: tworzymy go raz, zwalniamy w dispose.
  late final TextEditingController _imie;

  @override
  void initState() {
    super.initState();
    _imie = TextEditingController();
  }

  @override
  void dispose() {
    _imie.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final l10n = context.l10n;
    return Scaffold(
      appBar: AppBar(title: Text(l10n.formularzPoleTytul)),
      body: Padding(
        padding: const EdgeInsets.all(24),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            TextField(
              controller: _imie,
              decoration: InputDecoration(
                labelText: l10n.formularzImieEtykieta,
                hintText: l10n.formularzImiePodpowiedz,
                border: const OutlineInputBorder(),
              ),
            ),
            const SizedBox(height: 16),
            // Przebudowuje się przy każdej zmianie tekstu w kontrolerze.
            ListenableBuilder(
              listenable: _imie,
              builder: (context, _) {
                final imie = _imie.text.trim();
                return Row(
                  children: [
                    Expanded(
                      child: Text(
                        imie.isEmpty
                            ? l10n.formularzWpiszImie
                            : l10n.formularzPowitanie(imie),
                        style: Theme.of(context).textTheme.titleLarge,
                      ),
                    ),
                    TextButton(
                      onPressed: _imie.text.isEmpty ? null : _imie.clear,
                      child: Text(l10n.formularzWyczysc),
                    ),
                  ],
                );
              },
            ),
          ],
        ),
      ),
    );
  }
}
```

</details>

```console
$ flutter run -d chrome -t lib/m3_1/pole_tekstowe.dart
```

### Jak to działa

- `TextField` bez własnego kontrolera też działa: tworzy wtedy kontroler wewnętrzny, w swoim stanie. Nie masz jednak do niego dostępu, więc nie odczytasz tekstu przy wysyłaniu ani go nie wyczyścisz. Własny kontroler jest potrzebny, gdy tekst ma wyjść poza pole.
- `_imie.clear()` zmienia tekst kontrolera, kontroler powiadamia słuchaczy, a słuchaczami są i pole (pokazuje pusty tekst), i `ListenableBuilder` (przebudowuje powitanie). Dane płyną w obie strony przez jeden obiekt.
- `dispose()` zwalnia listę słuchaczy kontrolera. Kontroler, którego nie zwolnisz, to wyciek pamięci. Kontrolera nie twórz w `build`: każda przebudowa dawałaby nowy, pusty kontroler i pole traciłoby tekst.

## 2. Formularz z walidacją: `Form` i `TextFormField`

Pojedyncze pole sprawdzisz ręcznie w `onPressed`. Przy kilku polach lepiej, żeby każde pole samo wiedziało, kiedy jest poprawne, a formularz umiał zapytać wszystkie naraz. Do tego służą:

- **`Form`**: widget grupujący pola. Jego stan (`FormState`) ma metodę `validate()`, która sprawdza wszystkie pola w poddrzewie i zwraca `true`, gdy żadne nie ma błędu.
- **`TextFormField`**: `TextField` z parametrem `validator`. To funkcja, która dostaje tekst pola i zwraca `null`, gdy tekst jest poprawny, albo komunikat błędu. Komunikat pojawia się pod polem.
- **`GlobalKey<FormState>`**: klucz, przez który z metody `_wyslij` sięgasz do stanu formularza (`_formularz.currentState!`).

Komunikaty błędów to teksty dla użytkownika, więc też idą przez ARB. Dopisz do `lib/l10n/app_pl.arb`:

```json
  "formularzRejestracjaTytul": "Rejestracja",
  "@formularzRejestracjaTytul": {"description": "Tytuł ekranu z formularzem rejestracji"},
  "formularzEmailEtykieta": "Adres e-mail",
  "@formularzEmailEtykieta": {"description": "Etykieta pola z adresem e-mail"},
  "formularzEmailPomoc": "Nie wysyłamy reklam.",
  "@formularzEmailPomoc": {"description": "Tekst pomocniczy pod polem e-mail"},
  "formularzBladWymagane": "To pole jest wymagane.",
  "@formularzBladWymagane": {"description": "Błąd walidacji: puste pole"},
  "formularzBladEmail": "To nie wygląda na adres e-mail.",
  "@formularzBladEmail": {"description": "Błąd walidacji: niepoprawny e-mail"},
  "formularzPoziomEtykieta": "Doświadczenie",
  "@formularzPoziomEtykieta": {"description": "Etykieta listy rozwijanej z poziomem doświadczenia"},
  "formularzPoziomPoczatkujacy": "Początkujący",
  "@formularzPoziomPoczatkujacy": {"description": "Poziom doświadczenia: początkujący"},
  "formularzPoziomSredni": "Średniozaawansowany",
  "@formularzPoziomSredni": {"description": "Poziom doświadczenia: średniozaawansowany"},
  "formularzPoziomZaawansowany": "Zaawansowany",
  "@formularzPoziomZaawansowany": {"description": "Poziom doświadczenia: zaawansowany"},
  "formularzNewsletter": "Chcę dostawać newsletter",
  "@formularzNewsletter": {"description": "Przełącznik zgody na newsletter"},
  "formularzRegulamin": "Akceptuję regulamin",
  "@formularzRegulamin": {"description": "Pole wyboru akceptacji regulaminu"},
  "formularzWyslij": "Załóż konto",
  "@formularzWyslij": {"description": "Przycisk wysyłający formularz rejestracji"},
  "formularzWyslano": "Założono konto: {imie} ({email}).",
  "@formularzWyslano": {
    "description": "Potwierdzenie po poprawnym wysłaniu formularza",
    "placeholders": {"imie": {"type": "String"}, "email": {"type": "String"}}
  },
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "formularzRejestracjaTytul": "Sign up",
  "formularzEmailEtykieta": "Email address",
  "formularzEmailPomoc": "We don't send ads.",
  "formularzBladWymagane": "This field is required.",
  "formularzBladEmail": "That doesn't look like an email address.",
  "formularzPoziomEtykieta": "Experience",
  "formularzPoziomPoczatkujacy": "Beginner",
  "formularzPoziomSredni": "Intermediate",
  "formularzPoziomZaawansowany": "Advanced",
  "formularzNewsletter": "I want the newsletter",
  "formularzRegulamin": "I accept the terms",
  "formularzWyslij": "Create account",
  "formularzWyslano": "Account created: {imie} ({email}).",
```

Potwierdzenie brzmi „Założono konto: Ola”, a nie „Konto dla Oli”: imienia w parametrze nie odmienisz (zob. [2.4](../02-wyglad/04-jezyki.md)).

Stan ekranu rejestracji trzyma klucz formularza, dwa kontrolery i wartości kontrolek wyboru. `_wynik` to potwierdzenie pokazywane po udanym wysłaniu:

```dart nocheck
  final _formularz = GlobalKey<FormState>();
  late final TextEditingController _imie;
  late final TextEditingController _email;
  Poziom _poziom = Poziom.poczatkujacy;
  bool _newsletter = false;
  bool _regulamin = false;
  String? _wynik; // potwierdzenie po udanym wysłaniu
```

Walidatory są zwykłymi funkcjami w `build`, więc mają dostęp do `l10n`. Pole imienia wymaga niepustego tekstu, pole e-mail sprawdza najpierw pustość, a potem obecność `@` (celowo prosto: prawdziwą weryfikacją adresu jest wysłanie na niego wiadomości). `helperText` to tekst pomocniczy pod polem; gdy pojawi się błąd, zajmuje jego miejsce:

```dart nocheck
                TextFormField(
                  controller: _email,
                  keyboardType: TextInputType.emailAddress,
                  decoration: InputDecoration(
                    labelText: l10n.formularzEmailEtykieta,
                    helperText: l10n.formularzEmailPomoc,
                    border: const OutlineInputBorder(),
                  ),
                  validator: (tekst) {
                    final email = tekst?.trim() ?? '';
                    if (email.isEmpty) return l10n.formularzBladWymagane;
                    if (!email.contains('@')) return l10n.formularzBladEmail;
                    return null;
                  },
                ),
```

`keyboardType` podpowiada systemowi rodzaj klawiatury ekranowej. Na desktopie z fizyczną klawiaturą nic nie zmienia, ale nic nie kosztuje.

Wysłanie to jedno wywołanie `validate()`. Gdy któreś pole ma błąd, metoda zwraca `false`, a pola same pokazują komunikaty. Gdy wszystko jest poprawne, odczytujemy wartości z kontrolerów:

```dart nocheck
  void _wyslij() {
    // validate() uruchamia validator każdego pola i pokazuje błędy.
    if (!_formularz.currentState!.validate()) {
      setState(() => _wynik = null);
      return;
    }
    setState(() {
      _wynik = context.l10n.formularzWyslano(
        _imie.text.trim(),
        _email.text.trim(),
      );
    });
  }
```

## 3. Kiedy pokazywać błędy: `autovalidateMode`

Bez dodatkowych ustawień `Form` sprawdza pola tylko w `validate()`. To bezpieczne, ale niewygodne: użytkownik poprawia pole, a czerwony komunikat wisi dalej, dopóki znowu nie kliknie przycisku. Parametr `autovalidateMode` (w `Form` dla wszystkich pól albo w pojedynczym polu) mówi, kiedy walidować automatycznie.

Żeby wybrać dobrze, sprawdziliśmy testem każdy tryb na formularzu z dwoma pustymi, wymaganymi polami A i B. Kroki: start, wpisanie litery w A, wyczyszczenie A, kliknięcie w B. W komórkach: które błędy są widoczne.

| Tryb (`Form`) | Start | Po wpisaniu w A | Po wyczyszczeniu A | Po przejściu do B |
|---|---|---|---|---|
| `disabled` (domyślny) | brak | brak | brak | brak |
| `always` | A, B | B | A, B | A, B |
| `onUserInteraction` | brak | **B** | A, B | A, B |
| `onUnfocus` | brak | brak | brak | A |
| `onUserInteractionIfError` | brak | brak | brak | brak |

> **Pułapka:** `onUserInteraction` ustawione na całym `Form` waliduje **wszystkie** pola po pierwszej zmianie w **dowolnym** z nich. Użytkownik wpisuje pierwszą literę imienia, a pod polem e-mail, którego jeszcze nie dotknął, pojawia się „To pole jest wymagane”. Jeśli chcesz tego trybu, ustaw go na pojedynczych polach, nie na formularzu.

Ostatni tryb, **`onUserInteractionIfError`**, nie zaczyna walidacji sam. Gdy jednak formularz ma już błędy (bo `validate()` je pokazało), każda zmiana w polu waliduje formularz ponownie. To dokładnie zachowanie, którego chcemy: błędy pojawiają się dopiero po próbie wysłania, a potem znikają w trakcie poprawiania.

```dart nocheck
          child: Form(
            key: _formularz,
            // Błędy pokazuje dopiero validate(); potem znikają w trakcie
            // poprawiania, bez czekania na kolejne kliknięcie.
            autovalidateMode: AutovalidateMode.onUserInteractionIfError,
```

Tak wygląda formularz po kliknięciu „Załóż konto” z pustym imieniem i adresem „ola”. Komunikaty błędów zastąpiły tekst pomocniczy, a ramki i etykiety pól z błędem mają kolor `error` z motywu:

![Formularz rejestracji z błędami pod polami Imię i Adres e-mail](img/m3_1_bledy.png)

Gdy teraz wpiszesz imię, błąd pod nim zniknie od razu, a błąd adresu zostanie, dopóki adres nie będzie zawierał `@`.

## 4. Kontrolki wyboru

### `Checkbox` i `Switch` w wersji `ListTile`

Same `Checkbox` i `Switch` to małe kontrolki bez podpisu. W formularzu prawie zawsze chcesz podpisu, który też reaguje na kliknięcie, więc używasz wersji `CheckboxListTile` i `SwitchListTile`: to wiersz listy z tytułem i kontrolką, klikalny w całości. Obie działają tak samo: `value` to aktualna wartość z twojego stanu, a `onChanged` dostaje nową, którą zapisujesz przez `setState`. Kontrolka nie przechowuje wartości sama. Gdybyś nie wywołał `setState`, kliknięcie nic by nie zmieniło.

Akceptacja regulaminu nie ma walidatora. Zamiast tego przycisk wysyłania jest wyłączony, dopóki pole nie jest zaznaczone. To prostsze dla użytkownika niż komunikat błędu po kliknięciu:

```dart nocheck
                CheckboxListTile(
                  title: Text(l10n.formularzRegulamin),
                  value: _regulamin,
                  controlAffinity: ListTileControlAffinity.leading,
                  onChanged: (wartosc) =>
                      setState(() => _regulamin = wartosc ?? false),
                ),
                const SizedBox(height: 16),
                FilledButton(
                  // Bez akceptacji regulaminu przycisk jest wyłączony.
                  onPressed: _regulamin ? _wyslij : null,
                  child: Text(l10n.formularzWyslij),
                ),
```

`onChanged` w `Checkbox` dostaje `bool?`, bo pole wyboru może mieć trzeci stan (`tristate: true`, wartość `null`). Stąd `wartosc ?? false`. `controlAffinity: ListTileControlAffinity.leading` stawia kwadrat przed tekstem, jak w typowym formularzu.

### `DropdownMenu`

`DropdownMenu<T>` to lista rozwijana Material 3. Pozycje podajesz jako `DropdownMenuEntry` z wartością (`value`, tu wartość enuma `Poziom`) i tekstem (`label`, przetłumaczony). `initialSelection` ustawia wartość początkową, a `onSelected` dostaje wybraną wartość (albo `null`, gdy wybór został wyczyszczony).

Dwa parametry są tu ważne dla wyglądu i zachowania:

- `expandedInsets: EdgeInsets.zero` rozciąga pole na szerokość rodzica. Bez tego (i bez `width`) `DropdownMenu` ma szerokość najdłuższej pozycji plus ikony, czyli wyglądałby inaczej niż pola tekstowe nad nim.
- `selectOnly: true` robi z pola zwykłą listę wyboru: tekst jest tylko do odczytu. Domyślnie `DropdownMenu` to pole tekstowe z podpowiedziami, w które na desktopie można pisać, żeby wyszukać pozycję.

```dart nocheck
                DropdownMenu<Poziom>(
                  initialSelection: _poziom,
                  label: Text(l10n.formularzPoziomEtykieta),
                  expandedInsets: EdgeInsets.zero, // cała szerokość
                  selectOnly: true, // tylko wybór, bez wpisywania
                  onSelected: (poziom) {
                    if (poziom != null) setState(() => _poziom = poziom);
                  },
```

Ten sam formularz w wersji angielskiej i ciemnej, z otwartą listą: wszystkie teksty i kolory pochodzą z plików ARB i motywu, więc nie trzeba niczego zmieniać w kodzie.

![Formularz po angielsku w ciemnym motywie z rozwiniętą listą Experience](img/m3_1_lista_en_ciemny.png)

`DropdownMenu` nie ma walidatora, bo nie jest polem formularza. Jeśli wybór ma być wymagany (np. bez wartości początkowej), użyj `DropdownMenuFormField` z `material_ui`: przyjmuje te same parametry co `DropdownMenu` oraz `validator` i `autovalidateMode`, i bierze udział w `validate()` formularza.

<details><summary>Pełny plik: <code>lib/m3_1/rejestracja.dart</code> (@@LINIE lib/m3_1/rejestracja.dart@@ linii)</summary>

```dart
// plik: lib/m3_1/rejestracja.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranRejestracji()));

enum Poziom { poczatkujacy, sredni, zaawansowany }

class EkranRejestracji extends StatefulWidget {
  const EkranRejestracji({super.key});

  @override
  State<EkranRejestracji> createState() => _EkranRejestracjiState();
}

class _EkranRejestracjiState extends State<EkranRejestracji> {
  final _formularz = GlobalKey<FormState>();
  late final TextEditingController _imie;
  late final TextEditingController _email;
  Poziom _poziom = Poziom.poczatkujacy;
  bool _newsletter = false;
  bool _regulamin = false;
  String? _wynik; // potwierdzenie po udanym wysłaniu

  @override
  void initState() {
    super.initState();
    _imie = TextEditingController();
    _email = TextEditingController();
  }

  @override
  void dispose() {
    _imie.dispose();
    _email.dispose();
    super.dispose();
  }

  void _wyslij() {
    // validate() uruchamia validator każdego pola i pokazuje błędy.
    if (!_formularz.currentState!.validate()) {
      setState(() => _wynik = null);
      return;
    }
    setState(() {
      _wynik = context.l10n.formularzWyslano(
        _imie.text.trim(),
        _email.text.trim(),
      );
    });
  }

  @override
  Widget build(BuildContext context) {
    final l10n = context.l10n;
    return Scaffold(
      appBar: AppBar(title: Text(l10n.formularzRejestracjaTytul)),
      body: Center(
        child: ConstrainedBox(
          constraints: const BoxConstraints(maxWidth: 480),
          child: Form(
            key: _formularz,
            // Błędy pokazuje dopiero validate(); potem znikają w trakcie
            // poprawiania, bez czekania na kolejne kliknięcie.
            autovalidateMode: AutovalidateMode.onUserInteractionIfError,
            child: ListView(
              padding: const EdgeInsets.all(24),
              children: [
                TextFormField(
                  controller: _imie,
                  decoration: InputDecoration(
                    labelText: l10n.formularzImieEtykieta,
                    border: const OutlineInputBorder(),
                  ),
                  validator: (tekst) => (tekst == null || tekst.trim().isEmpty)
                      ? l10n.formularzBladWymagane
                      : null,
                ),
                const SizedBox(height: 16),
                TextFormField(
                  controller: _email,
                  keyboardType: TextInputType.emailAddress,
                  decoration: InputDecoration(
                    labelText: l10n.formularzEmailEtykieta,
                    helperText: l10n.formularzEmailPomoc,
                    border: const OutlineInputBorder(),
                  ),
                  validator: (tekst) {
                    final email = tekst?.trim() ?? '';
                    if (email.isEmpty) return l10n.formularzBladWymagane;
                    if (!email.contains('@')) return l10n.formularzBladEmail;
                    return null;
                  },
                ),
                const SizedBox(height: 16),
                DropdownMenu<Poziom>(
                  initialSelection: _poziom,
                  label: Text(l10n.formularzPoziomEtykieta),
                  expandedInsets: EdgeInsets.zero, // cała szerokość
                  selectOnly: true, // tylko wybór, bez wpisywania
                  onSelected: (poziom) {
                    if (poziom != null) setState(() => _poziom = poziom);
                  },
                  dropdownMenuEntries: [
                    DropdownMenuEntry(
                      value: Poziom.poczatkujacy,
                      label: l10n.formularzPoziomPoczatkujacy,
                    ),
                    DropdownMenuEntry(
                      value: Poziom.sredni,
                      label: l10n.formularzPoziomSredni,
                    ),
                    DropdownMenuEntry(
                      value: Poziom.zaawansowany,
                      label: l10n.formularzPoziomZaawansowany,
                    ),
                  ],
                ),
                const SizedBox(height: 8),
                SwitchListTile(
                  title: Text(l10n.formularzNewsletter),
                  value: _newsletter,
                  onChanged: (wartosc) => setState(() => _newsletter = wartosc),
                ),
                CheckboxListTile(
                  title: Text(l10n.formularzRegulamin),
                  value: _regulamin,
                  controlAffinity: ListTileControlAffinity.leading,
                  onChanged: (wartosc) =>
                      setState(() => _regulamin = wartosc ?? false),
                ),
                const SizedBox(height: 16),
                FilledButton(
                  // Bez akceptacji regulaminu przycisk jest wyłączony.
                  onPressed: _regulamin ? _wyslij : null,
                  child: Text(l10n.formularzWyslij),
                ),
                if (_wynik case final wynik?) ...[
                  const SizedBox(height: 16),
                  Text(wynik, style: Theme.of(context).textTheme.titleMedium),
                ],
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
$ flutter run -d macos -t lib/m3_1/rejestracja.dart
$ flutter run -d chrome -t lib/m3_1/rejestracja.dart --dart-define=JEZYK=en --dart-define=MOTYW=ciemny
```

> **Na webie:** Flutter rysuje pole tekstowe sam, ale tekst trafia najpierw do niewidocznego elementu HTML (`<input>` albo `<textarea>`), który silnik webowy tworzy dla pola z fokusem. Samo wpisywanie obsługuje więc przeglądarka. Dla twojego kodu nic się nie zmienia: kontroler i walidacja działają tak samo jak na desktopie.

## Ćwiczenia

1. Napisz widget `PoleHasla` (plik `lib/m3_1/cwiczenie_1.dart`): `TextFormField` z ukrytym tekstem, który odrzuca hasła krótsze niż 8 znaków. Komunikat ma poprawnie odmieniać liczbę: „co najmniej 8 znaków”, ale „co najmniej 2 znaki” i „co najmniej 1 znak”, gdybyś zmienił minimum.

   <details><summary>Rozwiązanie referencyjne</summary>

   Dopisz do `lib/l10n/app_pl.arb`:

   ```json
     "formularzHasloEtykieta": "Hasło",
     "@formularzHasloEtykieta": {"description": "Etykieta pola z hasłem (ćwiczenie z modułu 3.1)"},
     "formularzBladHaslo": "{liczba, plural, one{Hasło musi mieć co najmniej {liczba} znak.} few{Hasło musi mieć co najmniej {liczba} znaki.} many{Hasło musi mieć co najmniej {liczba} znaków.} other{Hasło musi mieć co najmniej {liczba} znaku.}}",
     "@formularzBladHaslo": {
       "description": "Błąd walidacji: za krótkie hasło",
       "placeholders": {"liczba": {"type": "int"}}
     }
   ```

   Dopisz do `lib/l10n/app_en.arb`:

   ```json
     "formularzHasloEtykieta": "Password",
     "formularzBladHaslo": "{liczba, plural, one{Password must be at least {liczba} character long.} other{Password must be at least {liczba} characters long.}}"
   ```

   Widget przyjmuje kontroler z zewnątrz, bo kontroler należy do stanu formularza, a nie do pola. `obscureText: true` zamienia znaki na kropki.

```dart
// plik: lib/m3_1/cwiczenie_1.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

/// Minimalna długość hasła.
const minDlugoscHasla = 8;

/// Pole hasła do wstawienia w formularzu rejestracji.
class PoleHasla extends StatelessWidget {
  const PoleHasla({super.key, required this.kontroler});

  final TextEditingController kontroler;

  @override
  Widget build(BuildContext context) {
    final l10n = context.l10n;
    return TextFormField(
      controller: kontroler,
      obscureText: true, // kropki zamiast znaków
      decoration: InputDecoration(
        labelText: l10n.formularzHasloEtykieta,
        border: const OutlineInputBorder(),
      ),
      validator: (tekst) => (tekst ?? '').length < minDlugoscHasla
          ? l10n.formularzBladHaslo(minDlugoscHasla)
          : null,
    );
  }
}
```

   </details>

2. Zmieniasz w rejestracji `autovalidateMode` formularza na `AutovalidateMode.onUserInteraction`. Użytkownik otwiera ekran i wpisuje pierwszą literę imienia. Co zobaczy?

   <details><summary>Odpowiedź</summary>

   Pod polem e-mail pojawi się „To pole jest wymagane.”, choć użytkownik go jeszcze nie dotknął. Tryb ustawiony na `Form` waliduje wszystkie pola po pierwszej zmianie w dowolnym z nich (tabela w sekcji 3). Pole imienia błędu nie pokaże, bo ma już literę.

   </details>

3. Ktoś przeniósł `_imie = TextEditingController();` z `initState` do początku `build` (i zmienił `late final` na zwykłe pole). Co się stanie, gdy użytkownik wpisze literę?

   <details><summary>Odpowiedź</summary>

   W `pole_tekstowe.dart` wpisanie litery przebudowuje tylko `ListenableBuilder`, więc na pierwszy rzut oka nic się nie stanie. Ale każde inne wywołanie `build` tego stanu (np. po `setState` albo po zmianie języka, od którego `build` zależy przez `context.l10n`) utworzy nowy, pusty kontroler i pole straci tekst. Do tego stare kontrolery nigdy nie są zwalniane. Kontroler należy tworzyć raz, w `initState`.

   </details>

## Ściągawka

| Pojęcie / API | Co robi | Uwagi |
|---|---|---|
| `TextEditingController` | tekst, zaznaczenie, powiadomienia o zmianach | `initState` → `dispose`; nigdy w `build` |
| `controller.text`, `.clear()` | odczyt i zmiana tekstu z kodu | zmiana powiadamia pole i słuchaczy |
| `ListenableBuilder(listenable: k, builder: …)` | przebudowa przy zmianie kontrolera | bez `setState` na cały ekran |
| `InputDecoration` | `labelText`, `hintText`, `helperText`, `errorText`, `border` | wszystkie teksty z `l10n` |
| `Form` + `GlobalKey<FormState>` | grupa pól; `currentState!.validate()` | `true`, gdy brak błędów |
| `TextFormField(validator: …)` | `null` = poprawne, tekst = błąd | komunikat z `l10n` |
| `AutovalidateMode.onUserInteractionIfError` | waliduje dopiero, gdy są błędy | błędy po wysłaniu, znikają przy poprawianiu |
| `AutovalidateMode.onUserInteraction` na `Form` | waliduje wszystkie pola po pierwszej zmianie | błędy w nietkniętych polach |
| `AutovalidateMode.onUnfocus` | waliduje pole po opuszczeniu | |
| `CheckboxListTile`, `SwitchListTile` | kontrolka z podpisem, `value` + `onChanged` | wartość trzymasz w stanie |
| `DropdownMenu<T>` + `DropdownMenuEntry` | lista rozwijana M3 | `expandedInsets: EdgeInsets.zero`, `selectOnly: true` |
| `DropdownMenuFormField<T>` | `DropdownMenu` z `validator` | gdy wybór jest wymagany |
| `onPressed: _zgoda ? _wyslij : null` | przycisk aktywny po spełnieniu warunku | zamiast walidatora pola wyboru |

## Podsumowanie

1. Tekst pola mieszka w `TextEditingController`. Tworzysz go w `initState`, zwalniasz w `dispose` i przez niego czytasz, ustawiasz i czyścisz tekst.
2. `InputDecoration` opisuje pole: etykieta, podpowiedź, tekst pomocniczy, błąd. Wszystkie te teksty idą przez pliki ARB.
3. `Form` z `TextFormField` i `validator` sprawdza wszystkie pola jednym `validate()`. Walidator zwraca `null` albo przetłumaczony komunikat.
4. `autovalidateMode` decyduje, kiedy pojawiają się błędy. `onUserInteractionIfError` na formularzu daje błędy po próbie wysłania i natychmiastowe znikanie przy poprawianiu; `onUserInteraction` na formularzu atakuje nietknięte pola.
5. `CheckboxListTile`, `SwitchListTile` i `DropdownMenu` nie trzymają wartości same: pokazują to, co dostały w `value`/`initialSelection`, a zmianę zapisujesz w stanie przez `setState`.
6. `DropdownMenu` potrzebuje `expandedInsets`, żeby mieć szerokość innych pól, i `selectOnly`, żeby być zwykłą listą wyboru. Gdy wybór ma być walidowany, użyj `DropdownMenuFormField`.
