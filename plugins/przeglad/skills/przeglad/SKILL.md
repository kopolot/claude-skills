---
name: przeglad
description: "Zgłasza: low…max sonnet|opus|haiku|fable|sesja [PR#|gałąź|plik] [--once] [--comment]"
argument-hint: "[poziom] [model] [cel] [--once] [--comment]"
---

# Przegląd z wyborem modelu

Argumenty: `$ARGUMENTS`
- **poziom** i **model** przeglądu: patrz „Ustawienia”,
- **cel**: numer PR, gałąź albo ścieżka; bez celu bieżący diff,
- `--once`: ustawienia tylko na to wywołanie,
- `--comment` i `--max-findings <n>` przekazujesz do `/code-review` bez zmian, ale same z siebie ich nie dodajesz:
  `--comment` publikuje komentarze w PR, więc tylko na wyraźne życzenie. Bez `--fix` (od tego jest `/przeglad-fix`).

## Ustawienia (poziom i model)

Wspólne dla `przeglad`, `przeglad-fix` i `przeglad-petla`, osobiste, we wszystkich repo. Pliki: `~/.claude/przeglad-petla/poziom`
(`low|medium|high|xhigh`) i `~/.claude/przeglad-petla/model` (`sonnet|opus|haiku|fable`). Brak pliku = poziom ostatnio
użyty w `/code-review` i model sesji. Dotyczą tylko przeglądu; weryfikacja i poprawki idą na modelu sesji.

| Argument | Znaczenie |
|---|---|
| `low\|medium\|high\|xhigh` | poziom `/code-review`; ten sam poziom jest `effort` agenta przeglądu (osobnego effortu nie ma) |
| `max` | jak wyżej, ale tylko teraz i **nigdy nie zapisywany** |
| `sonnet\|opus\|haiku\|fable` | model przeglądu |
| `sesja` | model sesji: kasuje zapisany model (z `--once` tylko go pomija) |
| `ultra` | odrzucasz (chmura, płatny, uruchamia go tylko człowiek) |

- Jawny poziom albo model jest **zapisywany jako domyślny** (`mkdir -p ~/.claude/przeglad-petla && printf '%s\n' X > <plik>`),
  chyba że `max` albo `--once`. Napisz jednym zdaniem, co zapisano.
- `--once`: wartości obowiązują tylko to wywołanie (w pętli: wszystkie jej rundy), nic się nie zapisuje ani nie kasuje.
  Nie przekazuj `--once` do `/code-review`.
- Bez argumentu: `cat` pliku; pusty albo spoza listy = jak brak pliku (napisz o tym).
- Nieznany token → stop, wypisz dozwolone, nic nie zapisuj. Najpierw zweryfikuj wszystkie argumenty, potem zapisuj.
- Zgodność ze starą składnią (m.in. z Orkiestry): `--model=X` = `X`, `--model=sesja` = `sesja`; `--effort=…`, `--poziom=sesja`
  i `--rundy=pelne` ignoruj (napisz jedną linią w raporcie).

## Działanie

1. Ustal poziom i model przeglądu (wyżej).
2. **Zawsze w osobnym Agencie**: uruchom Agent (nowy, bez `isolation`, ten sam checkout) z `model: "<model>"`, gdy ustalono model inny niż `sesja`; bez modelu albo przy `sesja` bez parametru `model` (Agent działa na modelu sesji); z `effort: "<poziom>"`, gdy ustalono poziom, a bez poziomu bez `effort`. Prompt: bez opinii autora o kodzie i bez wcześniejszych zgłoszeń; wywołaj Skill
   `code-review` z argumentami `<poziom> <cel> <przekazane flagi>` i zwróć **tekstem** najpierw przejrzane pliki, potem pełną listę zgłoszeń (plik:linia, opis, scenariusz awarii,
   werdykt, poziom); niczego nie poprawiaj, nie commituj, nie pisz do plików. Jeśli przekazano `--comment`, Agent
   publikuje komentarze sam, bo to część przeglądu. Czekaj na wynik Agenta przed odpowiedzią. Gdy checkout różni się od katalogu sesji, dopisz jego ścieżkę do argumentów Skilla z nakazem, by wszystkie polecenia git szły przez `git -C <checkout>` (`/code-review` w Agencie startuje w katalogu sesji; sama ścieżka w prompcie nie wystarcza). Agent sam dopisuje listę przejrzanych plików (zakres zależy od celu: gałąź lub zakres `git diff --name-only <zakres>` w checkoucie, PR `gh pr diff --name-only`, bieżący diff `git diff --name-only HEAD` plus nieśledzone; pusty zakres to przegląd czysty z pustą listą), nawet gdy Skill zwraca samą tablicę zgłoszeń; wynik bez niej, bez odczytanego diffu albo z błędem Agenta to przegląd NIEUDANY, nie czysty (nie traktuj go jako zero zgłoszeń). Przegląd NIEUDANY: zakończ z komunikatem o nieudanym przeglądzie i powodem, bez zestawienia zgłoszeń (nie raportuj go jako czystego). Agenta nie da się uruchomić → zgłoś błąd i zakończ; przeglądu nie robisz w sesji zamiast niego.
3. Odpowiedź: model i poziom przeglądu (model sesji, gdy nie podano modelu), cel, zgłoszenia od najpoważniejszego (plik:linia, opis, scenariusz).
   Zgłoszeń z Agenta nie weryfikujesz i nie przerabiasz, to surowy wynik przeglądu.
   Jeśli użytkownik chce poprawek, wskaż `/przeglad-fix`.
