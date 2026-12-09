---
name: przeglad
description: Jednorazowy przegląd kodu jak /code-review, ale z wyborem modelu, na którym działa przegląd (wybór zapamiętany jako domyślny). Tylko zgłasza błędy, niczego nie zmienia. Używaj, gdy ktoś prosi o „przegląd na opusie”, „code review innym modelem”, „/przeglad”.
argument-hint: "[low|medium|high|xhigh|max] [sonnet|opus|haiku|fable|sesja] [cel: PR#|gałąź|ścieżka] [--once] [--comment]"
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
2. **Brak modelu albo model tej samej rodziny co model sesji** (nazwa modelu z promptu systemowego, np. „Opus 5.5” → `opus`)
   → wywołaj Skill `code-review` z argumentami `<poziom> <cel> <przekazane flagi>` **bezpośrednio, bez Agenta** (Agent tylko
   dublowałby sesję) i oddaj wynik. Obowiązuje wtedy effort sesji (poziom nie ustawia go bez Agenta).
3. **Inny model** → uruchom Agent z `model: "<model>"` i, gdy ustalono poziom, `effort: "<poziom>"` (bez `isolation`, ten sam checkout). Prompt: wywołaj Skill
   `code-review` z tymi argumentami i zwróć **tekstem** pełną listę zgłoszeń (plik:linia, opis, scenariusz awarii,
   werdykt, poziom); niczego nie poprawiaj, nie commituj, nie pisz do plików. Jeśli przekazano `--comment`, subagent
   publikuje komentarze sam, bo to część przeglądu.
4. Odpowiedź: model i poziom przeglądu (albo że poszedł bez Agenta, na effortcie sesji), cel, zgłoszenia od najpoważniejszego (plik:linia, opis, scenariusz).
   Zgłoszeń z subagenta nie weryfikujesz i nie przerabiasz, to surowy wynik przeglądu wskazanego modelu.
   Jeśli użytkownik chce poprawek, wskaż `/przeglad-fix`.
