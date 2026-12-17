---
name: przeglad-fix
description: "Poprawia: low…max sonnet|opus|haiku|fable|sesja [PR#|gałąź|plik] [--once]"
argument-hint: "[poziom] [model] [cel] [--once] [--bez-testow]"
---

# Przegląd z poprawkami (jedna runda)

Argumenty: `$ARGUMENTS`
- **poziom** i **model** przeglądu: patrz „Ustawienia”. Weryfikacja i poprawki idą na modelu sesji,
- **cel**: gałąź, numer PR albo ścieżka; bez celu bieżący diff. Poprawki idą do bieżącego checkoutu, więc cel inny
  niż bieżąca zmiana → zapytaj, zanim cokolwiek zmienisz,
- `--once`: ustawienia tylko na to wywołanie,
- `--bez-testow`: bez uruchamiania testów po poprawkach.

Wywołanie to zgoda na poprawki **błędów** wskazanych przez przegląd. Nie jest zgodą na zmianę zachowania widocznego dla
użytkownika, commit, push, PR, squash ani rebase.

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

1. **Start.** Przeczytaj instrukcje repo (`CLAUDE.md`, `AGENTS.md`, `CLAUDE.local.md`, jeśli są). `git status`: cudze,
   niezwiązane zmiany w plikach, które miałyby być poprawiane → pytaj, nie nadpisuj.
2. **Przegląd, zawsze w osobnym Agencie**: uruchom Agent (nowy, bez `isolation`, ten sam checkout) z `model: "<model>"`, gdy ustalono model inny niż `sesja`; bez modelu albo przy `sesja` bez parametru `model` (Agent działa na modelu sesji); z `effort: "<poziom>"`, gdy ustalono poziom, a bez poziomu bez `effort`. Prompt: bez opinii autora o kodzie i bez wcześniejszych zgłoszeń; wywołaj Skill `code-review` z `<poziom> <cel>` (bez poziomu sam `<cel>`) i zwróć **tekstem** najpierw przejrzane pliki, potem pełną listę zgłoszeń
   (plik:linia, opis, scenariusz awarii, werdykt, poziom); niczego nie poprawiaj, nie commituj, nie pisz do plików.
   Bez `--fix`, `--comment`, `--post`. Czekaj na wynik Agenta przed weryfikacją. Gdy checkout różni się od katalogu sesji, dopisz jego ścieżkę do argumentów Skilla z nakazem, by wszystkie polecenia git szły przez `git -C <checkout>` (`/code-review` w Agencie startuje w katalogu sesji; sama ścieżka w prompcie nie wystarcza). Agent sam dopisuje listę przejrzanych plików (zakres zależy od celu: gałąź lub zakres `git diff --name-only <zakres>` w checkoucie, PR `gh pr diff --name-only`, bieżący diff `git diff --name-only HEAD` plus nieśledzone; pusty zakres to przegląd czysty z pustą listą), nawet gdy Skill zwraca samą tablicę zgłoszeń; wynik bez niej, bez odczytanego diffu albo z błędem Agenta to przegląd NIEUDANY, nie czysty (nie traktuj go jako zero zgłoszeń). Przegląd NIEUDANY: stop przed weryfikacją i poprawkami, w odpowiedzi napisz, że przegląd się nie udał, i podaj powód (nie raportuj 0 poprawionych jak przy czystym). Agenta nie da się uruchomić → zgłoś błąd i zakończ; przeglądu nie robisz w sesji zamiast niego.
3. **Weryfikacja każdego zgłoszenia samodzielnie, w kodzie.** Prześledź wywołania, dane wejściowe i istniejące
   zabezpieczenia; werdykt przeglądu to wskazówka, nie dowód. Jedna klasa na zgłoszenie:

   | Klasa | Kiedy | Co robisz |
   |---|---|---|
   | **ważne** | potwierdzony błąd poprawności, bezpieczeństwa, utraty/zepsucia danych, awaria na realnej ścieżce, złamana zasada repo wywalająca CI | poprawiasz |
   | **do decyzji** | potwierdzone, ale naprawa zmienia zachowanie widoczne dla użytkownika, zakres, uprawnienia, schemat bazy albo wymaga wyboru kierunku | nie poprawiasz; do raportu z propozycją |
   | **drobne** | kosmetyka, nazewnictwo, wydajność bez skutku, opinia o architekturze, brak testu przypadku bez błędu | bez zmian |
   | **zastane** | problem w kodzie, którego przeglądany zakres nie zmienia i którego zmiana nie czyni ani osiągalnym, ani gorszym | bez zmian; w raporcie sama liczba |
   | **fałszywe** | scenariusz nie zachodzi albo jest obsłużony | bez zmian, z powodem |

   Zastane z konsekwencją dla bezpieczeństwa, utraty albo zepsucia danych lub pieniędzy to **do decyzji** (z dopiskiem „zastane”).

**Głębokość weryfikacji** (koszt, nie pomijanie):
- werdykt PLAUSIBLE albo brak werdyktu → pełne śledzenie w kodzie, jak wyżej,
- CONFIRMED, które wygląda na **ważne** → i tak czytasz to miejsce, żeby je poprawić; przed edycją sprawdź scenariusz
  i istniejące zabezpieczenia,
- CONFIRMED, które z samego opisu jest **drobne** albo **do decyzji** (kosmetyka, nazewnictwo, uproszczenie,
  zmiana zachowania lub zakresu) → klasyfikujesz z opisu, bez ponownego śledzenia kodu,
- wyjątek: bezpieczeństwo, autoryzacja, dane, pieniądze i migracje zawsze przechodzą pełną weryfikację.

4. **Poprawki ważnych.** Styl edytowanego pliku, zasady repo. Zmiana zachowania opisanego testem → popraw test;
   tania asercja na naprawiony błąd → dopisz. Po edycji kontrole, które repo ma tanie i lokalne (składnia, linter,
   typy dla zmienionych plików), a bez `--bez-testow` także szybkie testy obszaru zmian, jeśli repo je ma.
   Czerwone przez twoją poprawkę → napraw; nie da się → cofnij tę poprawkę i opisz w raporcie.
5. **Bez commita i pusha.** Zmiany zostają w working tree do przejrzenia (`git diff`).
6. **Raport**, krótko:
   - model i poziom przeglądu (zapamiętane teraz czy z ustawienia; model sesji, gdy nie podano modelu), cel,
   - poprawione (plik:linia, jedno zdanie co i dlaczego),
   - **do decyzji** (jedno zdanie + propozycja kierunku),
   - drobne, zastane i fałszywe: sama liczba i powody fałszywych,
   - wynik kontroli i testów albo że ich nie było,
   - że nic nie zostało zacommitowane ani wypchnięte. Po jednej rundzie mogą wyjść nowe błędy;
     do zbiegu użyj `/przeglad-petla`.
