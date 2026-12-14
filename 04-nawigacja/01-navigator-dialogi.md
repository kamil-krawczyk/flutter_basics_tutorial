---
id: "4.1"
title: "Navigator i dialogi"
difficulty: "intermediate"
section: "04-nawigacja"
prerequisites:
  - "Stan widgetu: StatefulWidget, setState i klucze"
  - "Interakcja: przyciski, gesty i mysz"
  - "Języki od pierwszego dnia"
---

# 4.1 Navigator i dialogi

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Stan widgetu: StatefulWidget, setState i klucze](../01-widgety/04-stan-widgetu.md), [Interakcja: przyciski, gesty i mysz](../01-widgety/05-interakcja.md), [Języki od pierwszego dnia](../02-wyglad/04-jezyki.md)
- **Cele nauki:**
  1. Rozumieć `Navigator` jako stos tras i przechodzić między ekranami przez `push` i `pop`
  2. Przekazywać dane do nowego ekranu przez konstruktor i odbierać wynik z `pop`
  3. Bezpiecznie używać `BuildContext` po `await` (`context.mounted`)
  4. Pokazywać `AlertDialog` przez `showDialog`, arkusz dolny przez `showModalBottomSheet` i komunikaty przez `SnackBar`
  5. Wiedzieć, czego imperatywny `Navigator` nie daje na webie i dlaczego następny moduł sięga po `go_router`

---

Dotąd każdy przykład miał jeden ekran. Prawdziwa aplikacja ma ich wiele: lista i szczegóły, ustawienia, okno potwierdzenia. Flutter nie ma osobnego pojęcia „okna” czy „strony” w aplikacji. Ekrany, dialogi i arkusze to **trasy** (routes), które `Navigator` układa jedna na drugiej.

W tym module zbudujesz listę zadań, z której przechodzi się do szczegółów i wraca z wynikiem, a potem ekran dokumentu z dialogiem potwierdzenia, arkuszem dolnym i komunikatami `SnackBar`. Na końcu zobaczysz, czego ten sposób nawigacji nie daje w przeglądarce.

## 1. Stos tras: `push` i `pop`

`MaterialApp` z szablonu (`AplikacjaPrzykladu`) tworzy w środku `Navigator`. Ekran podany jako `home` jest pierwszą trasą na jego stosie. Od tej chwili:

- `Navigator.of(context).push(trasa)` kładzie nową trasę na wierzch stosu. Widać tylko trasę z wierzchu, ale te pod nią nadal istnieją i trzymają swój stan.
- `Navigator.of(context).pop(wynik)` zdejmuje trasę z wierzchu i pokazuje tę pod spodem.

`push` zwraca `Future`, który kończy się dopiero wtedy, gdy ktoś zdejmie tę trasę ze stosu. Wartość podana w `pop` staje się wynikiem tego `Future`. Dzięki temu ekran, który otworzył inny ekran, może poczekać na jego odpowiedź jak na zwykłą operację asynchroniczną:

```mermaid
sequenceDiagram
    participant L as ListaZadan
    participant N as Navigator (stos tras)
    participant S as SzczegolyZadania
    Note over N: stos: Lista
    L->>N: push(MaterialPageRoute)
    N->>S: buduje nowy ekran
    Note over N: stos: Lista, Szczegóły (na wierzchu)
    Note over L: await czeka na wynik
    S->>N: pop(true)
    Note over N: stos: Lista
    N-->>L: Future kończy się wartością true
    L->>L: context.mounted? SnackBar
```

Teksty przykładów z tego modułu. Dopisz do `lib/l10n/app_pl.arb`:

```json
  "nawigacjaListaTytul": "Zadania",
  "@nawigacjaListaTytul": {"description": "Tytuł listy zadań (moduł 4.1)"},
  "nawigacjaZadanie": "Zadanie {numer}",
  "@nawigacjaZadanie": {"description": "Nazwa zadania na liście i w szczegółach (moduł 4.1)", "placeholders": {"numer": {"type": "int"}}},
  "nawigacjaOznaczZrobione": "Oznacz jako zrobione",
  "@nawigacjaOznaczZrobione": {"description": "Przycisk na ekranie szczegółów, zwraca wynik przez pop (moduł 4.1)"},
  "nawigacjaZrobione": "Zadanie {numer} zrobione",
  "@nawigacjaZrobione": {"description": "SnackBar po powrocie z wynikiem true (moduł 4.1)", "placeholders": {"numer": {"type": "int"}}},
  "nawigacjaBezZmian": "Wróciłeś bez zmian",
  "@nawigacjaBezZmian": {"description": "SnackBar po powrocie strzałką, bez wyniku (moduł 4.1)"},
  "nawigacjaDokument": "Dokument",
  "@nawigacjaDokument": {"description": "Tytuł ekranu z dialogami (moduł 4.1)"},
  "nawigacjaUsun": "Usuń",
  "@nawigacjaUsun": {"description": "Przycisk usuwania i akcja w dialogu (moduł 4.1)"},
  "nawigacjaAnuluj": "Anuluj",
  "@nawigacjaAnuluj": {"description": "Akcja anulowania w dialogu (moduł 4.1)"},
  "nawigacjaUsunPytanie": "Usunąć dokument?",
  "@nawigacjaUsunPytanie": {"description": "Tytuł dialogu potwierdzenia (moduł 4.1)"},
  "nawigacjaUsunOstrzezenie": "Tej operacji nie można cofnąć.",
  "@nawigacjaUsunOstrzezenie": {"description": "Treść dialogu potwierdzenia (moduł 4.1)"},
  "nawigacjaUsuniety": "Dokument usunięty",
  "@nawigacjaUsuniety": {"description": "SnackBar po potwierdzeniu usunięcia (moduł 4.1)"},
  "nawigacjaUdostepnij": "Udostępnij",
  "@nawigacjaUdostepnij": {"description": "Przycisk otwierający arkusz dolny (moduł 4.1)"},
  "nawigacjaKopiujLink": "Kopiuj link",
  "@nawigacjaKopiujLink": {"description": "Pozycja arkusza dolnego (moduł 4.1)"},
  "nawigacjaWyslijEmail": "Wyślij e-mailem",
  "@nawigacjaWyslijEmail": {"description": "Pozycja arkusza dolnego (moduł 4.1)"},
  "nawigacjaSkopiowano": "Link skopiowany",
  "@nawigacjaSkopiowano": {"description": "SnackBar po wyborze z arkusza (moduł 4.1)"},
  "nawigacjaWyslano": "Wiadomość przygotowana",
  "@nawigacjaWyslano": {"description": "SnackBar po wyborze z arkusza (moduł 4.1)"},
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "nawigacjaListaTytul": "Tasks",
  "nawigacjaZadanie": "Task {numer}",
  "nawigacjaOznaczZrobione": "Mark as done",
  "nawigacjaZrobione": "Task {numer} done",
  "nawigacjaBezZmian": "Back without changes",
  "nawigacjaDokument": "Document",
  "nawigacjaUsun": "Delete",
  "nawigacjaAnuluj": "Cancel",
  "nawigacjaUsunPytanie": "Delete the document?",
  "nawigacjaUsunOstrzezenie": "This cannot be undone.",
  "nawigacjaUsuniety": "Document deleted",
  "nawigacjaUdostepnij": "Share",
  "nawigacjaKopiujLink": "Copy link",
  "nawigacjaWyslijEmail": "Send by email",
  "nawigacjaSkopiowano": "Link copied",
  "nawigacjaWyslano": "Message prepared",
```

Pamiętaj o `flutter pub get` po zmianie plików ARB (moduł [2.4](../02-wyglad/04-jezyki.md)).

Pierwszy przykład ma dwa ekrany. `ListaZadan` pokazuje pięć zadań. Dotknięcie zadania kładzie na stos `SzczegolyZadania` z numerem zadania. Ekran szczegółów ma jeden przycisk, który zdejmuje go ze stosu z wynikiem `true`. Lista czeka na ten wynik i pokazuje odpowiedni komunikat:

```dart
// plik: lib/m4_1/lista_zadan.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: ListaZadan()));

/// Pierwszy ekran: lista zadań. Dotknięcie otwiera szczegóły.
class ListaZadan extends StatelessWidget {
  const ListaZadan({super.key});

  Future<void> _otworz(BuildContext context, int numer) async {
    // push zwraca Future, który skończy się dopiero po pop() na nowym ekranie.
    final zrobione = await Navigator.of(context).push<bool>(
      MaterialPageRoute(builder: (context) => SzczegolyZadania(numer: numer)),
    );
    // Między push a tym miejscem minął dowolnie długi czas.
    if (!context.mounted) return;
    final komunikat = zrobione == true
        ? context.l10n.nawigacjaZrobione(numer)
        : context.l10n.nawigacjaBezZmian;
    ScaffoldMessenger.of(context)
        .showSnackBar(SnackBar(content: Text(komunikat)));
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.nawigacjaListaTytul)),
      body: ListView(
        children: [
          for (var numer = 1; numer <= 5; numer++)
            ListTile(
              leading: const Icon(Icons.task_alt),
              title: Text(context.l10n.nawigacjaZadanie(numer)),
              trailing: const Icon(Icons.chevron_right),
              onTap: () => _otworz(context, numer),
            ),
        ],
      ),
    );
  }
}

/// Drugi ekran: dostaje numer w konstruktorze, oddaje wynik przez pop.
class SzczegolyZadania extends StatelessWidget {
  const SzczegolyZadania({super.key, required this.numer});

  final int numer;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.nawigacjaZadanie(numer))),
      body: Center(
        child: FilledButton.icon(
          onPressed: () => Navigator.of(context).pop(true),
          icon: const Icon(Icons.check),
          label: Text(context.l10n.nawigacjaOznaczZrobione),
        ),
      ),
    );
  }
}
```

```console
$ flutter run -d chrome -t lib/m4_1/lista_zadan.dart
$ flutter run -d macos -t lib/m4_1/lista_zadan.dart
```

Po dotknięciu „Zadanie 3” na stos trafiają szczegóły. `AppBar` sam dodał strzałkę powrotu:

![Ekran „Zadanie 3” ze strzałką powrotu w pasku aplikacji i przyciskiem „Oznacz jako zrobione”](img/m4_1_szczegoly.png)

Po naciśnięciu „Oznacz jako zrobione” szczegóły znikają, a lista pokazuje na dole komunikat z wynikiem:

![Lista pięciu zadań z komunikatem „Zadanie 3 zrobione” na dole](img/m4_1_snackbar.png)

### Jak to działa

- **Dane do nowego ekranu przechodzą przez konstruktor.** `SzczegolyZadania(numer: numer)` to zwykły widget z polem `final`. Nie ma tu żadnego specjalnego mechanizmu: trasa dostaje `builder`, który tworzy widget ekranu, a ty przekazujesz mu, co trzeba.
- **`MaterialPageRoute`** to trasa pełnoekranowa z przejściem w stylu Material (animacja wejścia i wyjścia zależy od platformy). `builder` dostaje nowy `context`, który leży już wewnątrz nowej trasy.
- **Strzałka powrotu.** `AppBar` sprawdza, czy trasa, w której stoi, może zostać zdjęta ze stosu. Jeśli tak, wstawia `BackButton`, który woła `Navigator.maybePop`. Pierwsza trasa (lista) strzałki nie ma, bo pod nią nic nie leży.
- **Wynik ma typ.** `push<bool>` mówi, że trasa odda `bool`. Typ `Future` to jednak `Future<bool?>`, bo trasę można zamknąć bez wyniku. Strzałka powrotu robi właśnie `pop()` bez argumentu, więc `zrobione` jest wtedy `null` i lista pokazuje „Wróciłeś bez zmian”. Dlatego kod porównuje `zrobione == true`, a nie traktuje wyniku jako pewnego `bool`.
- **Lista leży pod spodem.** Gdy widzisz szczegóły, `ListaZadan` nadal jest w drzewie, tylko poza ekranem (test widgetu znajduje ją z `skipOffstage: false`). Stan ekranów pod spodem przetrwa powrót.

> **Pułapka:** po `await` kontekst może już nie żyć. Między `push` a powrotem użytkownik mógł zrobić cokolwiek, w tym zamknąć ekran, z którego wyszło wywołanie. Element, do którego należy `context`, mógł zostać usunięty z drzewa, a wtedy `ScaffoldMessenger.of(context)` szuka przodków w drzewie, którego już nie ma. Analizator to wyłapuje. Bez linii `if (!context.mounted) return;` w `_otworz` `flutter analyze` zgłasza trzy miejsca:
>
> ```
>    info • Don't use 'BuildContext's across async gaps. Try rewriting the code to not use the 'BuildContext', or guard the use with a 'mounted' check • lib/m4_1/lista_zadan.dart:19:11 • use_build_context_synchronously
>    info • Don't use 'BuildContext's across async gaps. Try rewriting the code to not use the 'BuildContext', or guard the use with a 'mounted' check • lib/m4_1/lista_zadan.dart:20:11 • use_build_context_synchronously
>    info • Don't use 'BuildContext's across async gaps. Try rewriting the code to not use the 'BuildContext', or guard the use with a 'mounted' check • lib/m4_1/lista_zadan.dart:21:26 • use_build_context_synchronously
> ```
>
> Reguła `use_build_context_synchronously` jest w zestawie `flutter_lints`, więc działa w każdym projekcie z `flutter create`. Naprawa to zawsze ten sam wzorzec: po każdym `await`, a przed pierwszym użyciem `context`, sprawdź `context.mounted` (w `State` możesz też użyć pola `mounted`).

## 2. Dialog: `showDialog` i `AlertDialog`

Dialog to też trasa. `showDialog` tworzy `DialogRoute` i kładzie ją na stos tego samego `Navigatora` co ekrany (dokładniej: na stos głównego `Navigatora` aplikacji). Pod dialogiem widać przyciemniony ekran, a `showDialog` zwraca `Future` z wynikiem, tak samo jak `push`. Zamykasz go tak samo: `Navigator.of(context).pop(wynik)`.

`AlertDialog` to gotowy układ dialogu Material 3: tytuł, treść i rząd przycisków akcji. Przyciski akcji to zwykle `TextButton`. Przykład pyta o potwierdzenie usunięcia:

```dart nocheck
  Future<void> _usun(BuildContext context) async {
    final potwierdzone = await showDialog<bool>(
      context: context,
      builder: (context) => AlertDialog(
        title: Text(context.l10n.nawigacjaUsunPytanie),
        content: Text(context.l10n.nawigacjaUsunOstrzezenie),
        actions: [
          TextButton(
            onPressed: () => Navigator.of(context).pop(false),
            child: Text(context.l10n.nawigacjaAnuluj),
          ),
          TextButton(
            onPressed: () => Navigator.of(context).pop(true),
            child: Text(context.l10n.nawigacjaUsun),
          ),
        ],
      ),
    );
    if (!context.mounted) return;
    if (potwierdzone == true) _pokaz(context, context.l10n.nawigacjaUsuniety);
  }
```

Zwróć uwagę na dwa różne `context`. Parametr metody `_usun` należy do ekranu. `context` w `builder` dialogu należy do nowej trasy. W przyciskach używasz tego drugiego: `Navigator.of(context).pop` zdejmuje wtedy trasę dialogu, czyli tę z wierzchu.

Dialog można zamknąć bez wybierania przycisku. Kliknięcie w przyciemnione tło (`barrierDismissible` ma domyślnie wartość `true`) i klawisz Esc też zdejmują trasę, ale bez wyniku, więc `potwierdzone` jest `null`. Kod traktuje to jak „Anuluj”. Esc jest ważny na desktopie i w przeglądarce, gdzie użytkownik ma klawiaturę i spodziewa się, że Esc zamknie okienko.

![Dialog „Usunąć dokument?” z treścią „Tej operacji nie można cofnąć.” i przyciskami „Anuluj” i „Usuń” na przyciemnionym ekranie](img/m4_1_dialog.png)

Na zrzucie widać, że ekran pod dialogiem jest przyciemniony, a dialog ma kolory z motywu (tło `surfaceContainerHigh`, przyciski w kolorze `primary`). Niczego nie ustawialiśmy ręcznie.

## 3. Arkusz dolny i `SnackBar`

**Arkusz dolny** (`showModalBottomSheet`) wysuwa się od dołu ekranu i przykrywa jego część. Działa jak dialog: to trasa z wynikiem, zamyka ją `pop`, kliknięcie obok albo Esc. Przykład pozwala wybrać sposób udostępnienia, a wynik to wartość wyliczenia `Udostepnianie`:

```dart nocheck
  Future<void> _udostepnij(BuildContext context) async {
    final wybor = await showModalBottomSheet<Udostepnianie>(
      context: context,
      builder: (context) => Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          ListTile(
            leading: const Icon(Icons.link),
            title: Text(context.l10n.nawigacjaKopiujLink),
            onTap: () => Navigator.of(context).pop(Udostepnianie.link),
          ),
          ListTile(
            leading: const Icon(Icons.mail_outline),
            title: Text(context.l10n.nawigacjaWyslijEmail),
            onTap: () => Navigator.of(context).pop(Udostepnianie.eMail),
          ),
        ],
      ),
    );
    if (!context.mounted || wybor == null) return;
    _pokaz(context, switch (wybor) {
      Udostepnianie.link => context.l10n.nawigacjaSkopiowano,
      Udostepnianie.eMail => context.l10n.nawigacjaWyslano,
    });
  }
```

`mainAxisSize: MainAxisSize.min` sprawia, że arkusz jest tak wysoki jak jego zawartość. Bez tego `Column` zajęłaby całą dostępną wysokość arkusza. `switch` jako wyrażenie zamienia wybór na tekst komunikatu i jest wyczerpujący: gdy dopiszesz do wyliczenia nową wartość, kompilator każe ją tu obsłużyć.

**`SnackBar`** to krótki komunikat na dole ekranu, który sam znika po kilku sekundach. Nie jest trasą. Pokazuje go `ScaffoldMessenger`, który `MaterialApp` wstawia nad wszystkimi ekranami:

```dart nocheck
  void _pokaz(BuildContext context, String tekst) {
    ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text(tekst)));
  }
```

Ponieważ `ScaffoldMessenger` stoi nad `Navigatorem`, komunikat przeżywa zmianę ekranu. W pierwszym przykładzie lista pokazała komunikat zaraz po zdjęciu szczegółów i był widoczny na liście.

<details><summary>Pełny plik: <code>lib/m4_1/dialogi.dart</code> (89 linii)</summary>

```dart
// plik: lib/m4_1/dialogi.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranDokumentu()));

/// Sposoby udostępnienia, które zwraca arkusz dolny.
enum Udostepnianie { link, eMail }

class EkranDokumentu extends StatelessWidget {
  const EkranDokumentu({super.key});

  void _pokaz(BuildContext context, String tekst) {
    ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text(tekst)));
  }

  Future<void> _usun(BuildContext context) async {
    final potwierdzone = await showDialog<bool>(
      context: context,
      builder: (context) => AlertDialog(
        title: Text(context.l10n.nawigacjaUsunPytanie),
        content: Text(context.l10n.nawigacjaUsunOstrzezenie),
        actions: [
          TextButton(
            onPressed: () => Navigator.of(context).pop(false),
            child: Text(context.l10n.nawigacjaAnuluj),
          ),
          TextButton(
            onPressed: () => Navigator.of(context).pop(true),
            child: Text(context.l10n.nawigacjaUsun),
          ),
        ],
      ),
    );
    if (!context.mounted) return;
    if (potwierdzone == true) _pokaz(context, context.l10n.nawigacjaUsuniety);
  }

  Future<void> _udostepnij(BuildContext context) async {
    final wybor = await showModalBottomSheet<Udostepnianie>(
      context: context,
      builder: (context) => Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          ListTile(
            leading: const Icon(Icons.link),
            title: Text(context.l10n.nawigacjaKopiujLink),
            onTap: () => Navigator.of(context).pop(Udostepnianie.link),
          ),
          ListTile(
            leading: const Icon(Icons.mail_outline),
            title: Text(context.l10n.nawigacjaWyslijEmail),
            onTap: () => Navigator.of(context).pop(Udostepnianie.eMail),
          ),
        ],
      ),
    );
    if (!context.mounted || wybor == null) return;
    _pokaz(context, switch (wybor) {
      Udostepnianie.link => context.l10n.nawigacjaSkopiowano,
      Udostepnianie.eMail => context.l10n.nawigacjaWyslano,
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.nawigacjaDokument)),
      body: Center(
        child: Wrap(
          spacing: 16,
          children: [
            OutlinedButton.icon(
              onPressed: () => _udostepnij(context),
              icon: const Icon(Icons.share),
              label: Text(context.l10n.nawigacjaUdostepnij),
            ),
            FilledButton.icon(
              onPressed: () => _usun(context),
              icon: const Icon(Icons.delete_outline),
              label: Text(context.l10n.nawigacjaUsun),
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
$ flutter run -d chrome -t lib/m4_1/dialogi.dart
```

W oknie o szerokości 900 pikseli arkusz nie zajmuje całej szerokości:

![Arkusz dolny z pozycjami „Kopiuj link” i „Wyślij e-mailem”, wyśrodkowany i węższy niż okno](img/m4_1_arkusz.png)

> **Na desktopie:** arkusz dolny to wzorzec z telefonów, gdzie kciuk jest na dole ekranu. Material 3 ogranicza jego szerokość do 640 pikseli (domyślne `BottomSheetThemeData.constraints` to `BoxConstraints(maxWidth: 640)`), więc w szerokim oknie nie rozlewa się na cały ekran, ale nadal wysuwa się od dolnej krawędzi, daleko od kursora. Na desktopie i w przeglądarce naturalniejsze są dialog albo menu przy przycisku (`MenuAnchor`, temat tutorialu o aplikacjach desktopowych). Arkusz zostaw tam, gdzie interfejs ma wyglądać tak samo jak w wersji mobilnej.

## 4. Czego `Navigator.push` nie daje na webie

Zbuduj pierwszy przykład na web i otwórz go w przeglądarce. Po dotknięciu „Zadanie 3” ekran się zmienia, ale adres w pasku przeglądarki zostaje taki sam: `http://localhost:…/`. Przycisk Wstecz przeglądarki działa, bo Flutter przechwytuje go i zdejmuje trasę ze stosu (lista pokazuje wtedy „Wróciłeś bez zmian”, jak po strzałce w `AppBar`). Adres jednak nadal się nie zmienia.

To ma trzy konsekwencje:

- nie da się wysłać komuś linku do „Zadania 3”, bo takiego adresu nie ma;
- odświeżenie strony uruchamia aplikację od nowa, czyli od listy;
- przeglądarka nie pokazuje w historii poszczególnych ekranów.

`push` jest **imperatywny**: mówisz „połóż ten widget na stos”. Router nie wie, że ten ekran to „zadanie numer 3”, więc nie ma z czego zbudować adresu. Na desktopie to zwykle nie przeszkadza, bo okno nie ma paska adresu. W aplikacji webowej użytkownik oczekuje adresów, więc trasy trzeba opisać **deklaratywnie**: „adres `/zadania/3` to ekran szczegółów zadania 3”. To robi pakiet `go_router` w [module 4.2](02-go-router.md). Dialogi, arkusze i `SnackBar` z tego modułu zostają bez zmian: nie mają własnych adresów i nadal pokazujesz je tak samo.

## Ćwiczenia

1. Na ekranie szczegółów użytkownik nie naciska „Oznacz jako zrobione”, tylko strzałkę w `AppBar`. Co dostanie `_otworz` jako `zrobione` i co pokaże lista?

   <details><summary>Odpowiedź</summary>

   `null`. Strzałka woła `pop` bez wyniku, a `push<bool>` zwraca `Future<bool?>`. Warunek `zrobione == true` jest fałszywy, więc lista pokazuje „Wróciłeś bez zmian”.

   </details>

2. Napisz funkcję `potwierdz(context, pytanie: …, akcja: …)`, która pokazuje dialog z przyciskami „Anuluj” i podaną akcją i zwraca `Future<bool>` (nie `bool?`): Esc i kliknięcie obok mają znaczyć „nie”. Użyj jej w prostym ekranie z jednym przyciskiem. Zapisz jako `lib/m4_1/cwiczenie_1.dart`.

   <details><summary>Rozwiązanie referencyjne</summary>

   Wystarczą klucze z tego modułu. `?? false` zamienia „zamknięto bez wyniku” na „nie”, więc wołający nie musi pamiętać o `null`.

```dart
// plik: lib/m4_1/cwiczenie_1.dart
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

void main() => runApp(const AplikacjaPrzykladu(ekran: EkranPotwierdzenia()));

/// Pyta o potwierdzenie. Esc i kliknięcie obok dialogu znaczą „nie”.
Future<bool> potwierdz(
  BuildContext context, {
  required String pytanie,
  required String akcja,
}) async {
  final wynik = await showDialog<bool>(
    context: context,
    builder: (context) => AlertDialog(
      title: Text(pytanie),
      actions: [
        TextButton(
          onPressed: () => Navigator.of(context).pop(false),
          child: Text(context.l10n.nawigacjaAnuluj),
        ),
        TextButton(
          onPressed: () => Navigator.of(context).pop(true),
          child: Text(akcja),
        ),
      ],
    ),
  );
  return wynik ?? false;
}

class EkranPotwierdzenia extends StatelessWidget {
  const EkranPotwierdzenia({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: FilledButton(
          onPressed: () async {
            final tak = await potwierdz(
              context,
              pytanie: context.l10n.nawigacjaUsunPytanie,
              akcja: context.l10n.nawigacjaUsun,
            );
            if (tak && context.mounted) {
              ScaffoldMessenger.of(context).showSnackBar(
                SnackBar(content: Text(context.l10n.nawigacjaUsuniety)),
              );
            }
          },
          child: Text(context.l10n.nawigacjaUsun),
        ),
      ),
    );
  }
}
```

   </details>

3. W `dialogi.dart` metoda `_pokaz` używa `context` bez sprawdzania `context.mounted`. Dlaczego analizator jej nie zgłasza i czy to błąd?

   <details><summary>Odpowiedź</summary>

   `_pokaz` nie ma w środku żadnego `await`, więc `context` jest używany synchronicznie, w tej samej chwili, w której metodę wywołano. Sprawdzenie należy do miejsc, które wołają `_pokaz` po `await`: `_usun` i `_udostepnij` robią to linijkę wcześniej. To nie jest błąd.

   </details>

## Ściągawka

| Pojęcie / API | Co robi | Uwagi |
|---|---|---|
| `Navigator` | stos tras; widać trasę z wierzchu | `MaterialApp` tworzy go sam, `home` to pierwsza trasa |
| `Navigator.of(context).push<T>(trasa)` | kładzie trasę na stos | zwraca `Future<T?>` z wynikiem `pop` |
| `MaterialPageRoute(builder: …)` | trasa pełnoekranowa z przejściem Material | dane przez konstruktor widgetu |
| `Navigator.of(context).pop(wynik)` | zdejmuje trasę z wierzchu | bez argumentu: wynik `null` |
| strzałka w `AppBar` | `BackButton`, gdy trasę można zdjąć | robi `pop` bez wyniku |
| `context.mounted` | czy element kontekstu nadal jest w drzewie | sprawdzaj po każdym `await` |
| `showDialog<T>` + `AlertDialog` | dialog jako trasa z wynikiem | Esc i kliknięcie w tło: `null` |
| `showModalBottomSheet<T>` | arkusz od dołu, trasa z wynikiem | M3: najwyżej 640 px szerokości |
| `ScaffoldMessenger.of(context).showSnackBar` | krótki komunikat na dole | stoi nad `Navigatorem`, przeżywa zmianę ekranu |
| imperatywny `push` na webie | adres się nie zmienia | adresy URL: `go_router` (4.2) |

## Podsumowanie

1. `Navigator` trzyma stos tras. `push` kładzie trasę na wierzch, `pop` ją zdejmuje, a trasy pod spodem zachowują stan.
2. Dane do nowego ekranu przekazujesz konstruktorem, a wynik odbierasz z `Future`, który zwraca `push`. Wynik może być `null`, gdy użytkownik wrócił strzałką.
3. Po `await` kontekst mógł zniknąć z drzewa. Sprawdzaj `context.mounted`; reguła `use_build_context_synchronously` przypomni ci o tym.
4. Dialogi i arkusze dolne też są trasami z wynikiem. Esc i kliknięcie obok zamykają je bez wyniku.
5. `SnackBar` pokazuje `ScaffoldMessenger` z `MaterialApp`, więc komunikat przeżywa zmianę ekranu.
6. Na webie `push` nie zmienia adresu: nie ma linków do ekranów, a odświeżenie wraca do startu. Adresy daje deklaratywny router z modułu 4.2.
