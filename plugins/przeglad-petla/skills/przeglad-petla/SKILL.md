---
name: przeglad-petla
description: "Pętla: low…max sonnet|opus|haiku|fable|sesja [gałąź] [delta] [--once] [--max-rund=N]"
argument-hint: "[poziom] [model] [cel] [delta] [--once] [--max-rund=N] [--bez-testow]"
---

# Pętla code-review do czystej rundy

Argumenty: `$ARGUMENTS`
- **poziom** i **model** przeglądu: patrz „Ustawienia”. Bez poziomu i bez zapisanego pliku `/code-review` bierze ostatnio
  użyty. Weryfikacja zgłoszeń i poprawki zawsze idą na modelu sesji,
- **gałąź**: domyślnie bieżąca; gałąź domyślna repo (`main`/`master`) → zapytaj o gałąź,
- **`SHA..gałąź`** zamiast gałęzi: przeglądasz tylko zmiany od tego commita (np. gałąź założona z innej niż domyślna).
  Pełne rundy wołają `/code-review` z tym zakresem; zgłoszenia o kodzie spoza zakresu nie są ważne. SHA musi być
  przodkiem gałęzi (`git merge-base --is-ancestor <SHA> <gałąź>`), inaczej stop,
- **`delta`**: rundy 2+ to tani przegląd samych zmian od poprzedniej rundy (patrz „Rundy delta”); bez tego każda runda jest pełna,
- `--once`: ustawienia tylko na to wywołanie (we wszystkich jego rundach),
- `--max-rund=N`: limit rund, domyślnie 5,
- `--bez-testow`: bez testów na końcu.

Wywołanie pętli to zgoda na poprawki **błędów** wskazanych przez przegląd. Nie jest zgodą na zmianę tego, co użytkownik
może zrobić, ani na push, PR, zmianę stanu PR, squash czy rebase.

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
- Zgodność ze starą składnią (m.in. z Orkiestry): `--model=X` = `X`, `--model=sesja` = `sesja`, `--rundy=delta` = `delta`,
  `--od=<SHA>` = cel `<SHA>..<gałąź>`; `--effort=…`, `--poziom=sesja`, `--rundy=pelne`, `--model-delty`, `--effort-delty`
  i `--max-findings` ignoruj (napisz jedną linią w raporcie).

## 0. Przygotowanie (raz)

1. **Zasady projektu.** Przeczytaj instrukcje repo (`CLAUDE.md`, `AGENTS.md`, `CLAUDE.local.md`, `CONTRIBUTING`, jeśli są)
   i **nakładkę** pętli: pierwszy istniejący plik z listy, w katalogu głównego checkoutu
   (`dirname "$(git rev-parse --path-format=absolute --git-common-dir)"`):
   `.claude/przeglad-petla.local.md` (osobista; wyłącz z gita przez `.git/info/exclude`),
   `.claude/przeglad-petla.md` (wspólna dla zespołu).
   Nakładka ma pierwszeństwo przed domyślnymi z tego pliku. Może określać: izolację (worktree, blokady),
   gdzie leżą notatki z przeglądów i rejestr odrzuconych, format commita, kontrole po poprawce, testy na końcu,
   tematy zamknięte, których nie traktujesz jako ważne, i co zapisać po zakończeniu.
2. **Rejestr odrzuconych.** Wczytaj wcześniejsze notatki z przeglądów tej gałęzi (miejsce z nakładki, domyślnie
   `<git-common-dir>/przeglad-petla/<gałąź z „/” zamienionym na „-”>/`). Zgłoszenia ocenione tam jako drobne, fałszywe
   albo „zostaje” nie wracają jako nowe.
3. **Izolacja.** Według nakładki. Bez nakładki: pracujesz w bieżącym checkoucie, jeśli jest na tej gałęzi;
   inaczej zakładasz worktree obok repo (`git worktree add ../<repo>-wt/<krótka-nazwa> <gałąź>`). Nie przełączasz gałęzi
   w checkoucie, w którym ktoś pracuje. Gdy działa Orca (`orca worktree current --json` daje `"ok": true`), zamiast
   `git worktree add` użyj `orca worktree create --name <krótka-nazwa> --branch <gałąź>
   --parent-worktree current --setup skip --json` (bez `--agent`; ścieżka w `result.worktree.path`), żeby worktree był
   widoczny w Orce; nieudane → `git worktree add`.
4. `git status` czysty; zmiany, których nie zrobiłeś → stop i pytaj.
5. Sprawdź od razu, że możesz pisać do miejsca notatek. Zapis zablokowany → zbierasz treść i oddajesz ją w raporcie,
   blokady nie obchodzisz.
6. **Status w Orce.** Gdy działa Orca, gałąź przeglądu nie jest domyślna i nie jesteś workerem Orkiestry:
   `timeout 10 orca worktree set --worktree path:<checkout przeglądu> --workspace-status in-review --json`.
   Błąd Orki to jedna linia w raporcie, nic więcej.

## 1. Runda (powtarzaj)

**a) Przegląd.** `SHA=$(git rev-parse --short HEAD)`. W rundzie 2+ przy `delta` zamiast reszty tego punktu
obowiązują „Rundy delta”. W pozostałych (pełnych): argumenty przeglądu to `<poziom> <cel>`, gdzie cel to `<gałąź>` albo zakres `<SHA>..<gałąź>` (poziom z „Poziomu przeglądu”), a gdy poziomu
nie ma, sam `<cel>`: `/code-review` weźmie wtedy ostatnio użyty poziom. Bez `--fix`, `--comment`, `--post`.
- **Każda pełna runda to nowy Agent, bez kontekstu poprzednich rund**: uruchom Agent (nowy, bez `isolation`, ten sam checkout) z `model: "<model>"`, gdy ustalono model inny niż `sesja`; bez modelu albo przy `sesja` bez parametru `model` (Agent działa na modelu sesji); z `effort: "<poziom>"`, gdy ustalono poziom, a bez poziomu bez `effort`. Prompt podaje checkout i argumenty przeglądu `<...>` jako jedyny kontekst o kodzie: bez opinii autora o kodzie i bez wcześniejszych zgłoszeń. Agent wywołuje Skill `code-review` z tymi argumentami i zwraca **tekstem** najpierw przejrzane pliki, potem pełną listę
  zgłoszeń (plik:linia, opis, scenariusz awarii, werdykt, poziom `level`), niczego nie poprawia, nie commituje
  i nie pisze do plików. Czekaj na wynik Agenta (powiadomienie o zakończeniu) przed weryfikacją; zgłoszeń nie zgadujesz. Gdy checkout różni się od katalogu sesji, dopisz jego ścieżkę do argumentów Skilla z nakazem, by wszystkie polecenia git szły przez `git -C <checkout>` (`/code-review` w Agencie startuje w katalogu sesji; sama ścieżka w prompcie nie wystarcza). Agent sam dopisuje listę przejrzanych plików (np. z `git diff --name-only`), nawet gdy Skill zwraca samą tablicę zgłoszeń; wynik bez niej, bez odczytanego diffu albo z błędem Agenta to przegląd NIEUDANY, nie czysty (nie traktuj go jako zero zgłoszeń). Weryfikacja i poprawki dalej robisz sam, na modelu sesji. Agenta nie da się uruchomić → zgłoś błąd; przeglądu nie robisz w sesji zamiast niego. Runda 1: zakończ. Runda 2+: nieudany przegląd to pętla, która nie zbiegła, więc idź do kroku 2 (por. „c) Stop”).
- Poziom faktycznie użyty w rundzie odczytaj z wyniku przeglądu (pole `level` zgłoszeń) i użyj go w notatce i raporcie.
  Wszystkie rundy idą na tym samym poziomie; gdy poziomu nie podano, a pierwsza runda go ujawniła, kolejne wołaj
  już z nim wprost (Agent nie musi znać ostatnio użytego poziomu sesji).

### Rundy delta

Runda 2+ przy `delta` nie woła `/code-review`. Uruchom Agent (nowy, bez kontekstu poprzednich rund) z
`model: "sonnet"` i `effort: "medium"` (stałe), bez `isolation`. Gdy Agenta nie da się uruchomić → błąd, bez rundy w sesji (runda 2+: pętla nie zbiegła, krok 2). Gdy checkout różni się od katalogu sesji, dopisz jego ścieżkę do argumentów Skilla z nakazem, by wszystkie polecenia git szły przez `git -C <checkout>` (`/code-review` w Agencie startuje w katalogu sesji; sama ścieżka w prompcie nie wystarcza). Agent sam dopisuje listę przejrzanych plików (np. z `git diff --name-only`), nawet gdy Skill zwraca samą tablicę zgłoszeń; wynik bez niej, bez odczytanego diffu albo z błędem Agenta to przegląd NIEUDANY, nie czysty (nie traktuj go jako zero zgłoszeń). 
W prompcie podaj:
- ścieżkę checkoutu, w którym pracujesz, i zakres: `git -C <checkout> diff <SHA poprzedniej rundy>..<SHA tej rundy>`
  (pierwszy to commit przejrzany w poprzedniej rundzie, więc diff to jej poprawki; nie `HEAD`, bo sesja może stać gdzie indziej),
- zgłoszenia ważne z poprzedniej notatki: sprawdź, czy każde jest naprawdę domknięte,
- kod powiązany: miejsca, które wołają zmienione funkcje, i funkcje, które zmieniony kod woła; szukaj regresji,
- zasady repo i nakładki, które dotyczą zmienionych plików,
- wynik **tekstem**: najpierw przejrzane pliki, potem lista zgłoszeń (plik:linia, opis, scenariusz awarii, werdykt CONFIRMED/PLAUSIBLE); niczego nie
  poprawia, nie commituje i nie pisze do plików.

Weryfikacja, klasy, stop i poprawki (b–e) są takie same jak po pełnym przeglądzie.

**b) Weryfikacja każdego zgłoszenia samodzielnie, w kodzie tego commita.** Prześledź wywołania, dane wejściowe
i istniejące zabezpieczenia; werdykt przeglądu (CONFIRMED/PLAUSIBLE) to wskazówka, nie dowód. Jedna klasa na zgłoszenie:

| Klasa | Kiedy | Co robisz |
|---|---|---|
| **ważne** | potwierdzony błąd poprawności, bezpieczeństwa, utraty albo zepsucia danych, pieniędzy, awaria na realnej ścieżce, złamanie zasady repo, która wywali CI | poprawiasz w tej rundzie |
| **do decyzji** | potwierdzone, ale naprawa zmienia zachowanie widoczne dla użytkownika, zakres zadania, uprawnienia, schemat bazy albo wymaga wyboru kierunku | **nie poprawiasz**; do raportu |
| **drobne** | prawda, ale kosmetyka, nazewnictwo, wydajność bez realnego skutku, opinia o architekturze, brak testu przypadku bez błędu | bez zmian (wyjątek: 1–2 linie w pliku i tak zmienianym w tej rundzie) |
| **zastane** | problem w kodzie, którego przeglądany zakres nie zmienia i którego zmiana nie czyni ani osiągalnym, ani gorszym (działa tak samo na gałęzi bazowej) | bez zmian, tylko w notatce; nie idzie do `do_decyzji` ani do raportu (wyjątek niżej) |
| **fałszywe** | scenariusz nie zachodzi albo jest już obsłużony | bez zmian, z krótkim powodem |

Zastane z konsekwencją dla bezpieczeństwa, utraty albo zepsucia danych lub pieniędzy nie są „zastane”: to **do decyzji**
(jedno zdanie z dopiskiem „zastane”). Wątpliwość, czy zmiana pogarsza dany przypadek: klasyfikuj jak zwykle, nie jako zastane.

Najpierw odsiej zgłoszenia z rejestru odrzuconych, tematów zamkniętych i wcześniej ocenione jako zastane (niżej), potem weryfikuj resztę.

**Głębokość weryfikacji** (koszt, nie pomijanie):
- werdykt PLAUSIBLE albo brak werdyktu → pełne śledzenie w kodzie, jak wyżej,
- CONFIRMED, które wygląda na **ważne** → i tak czytasz to miejsce, żeby je poprawić; przed edycją sprawdź scenariusz
  i istniejące zabezpieczenia,
- CONFIRMED, które z samego opisu jest **drobne** albo **do decyzji** (kosmetyka, nazewnictwo, uproszczenie,
  zmiana zachowania lub zakresu) → klasyfikujesz z opisu, bez ponownego śledzenia kodu,
- wyjątek: bezpieczeństwo, autoryzacja, dane, pieniądze i migracje zawsze przechodzą pełną weryfikację.

Tematy zamknięte z nakładki, z pamięci i z decyzji zapisanych w repo albo notatkach nie są ważne. Zgłoszenie z rejestru
odrzuconych (także jako zastane) jest nowe tylko wtedy, gdy przegląd pokazuje konkretny scenariusz awarii, którego poprzednia ocena nie objęła.

**c) Stop.**
- Zero nowych **ważnych** w przeglądzie udanym (z listą przejrzanych plików) → koniec pętli, krok 2.
- Przegląd nieudany (błąd Agenta, brak diffu albo listy plików) → pętla nie zbiegła: krok 2 (blokady, testy, raport); status zostaje in-review; w raporcie, że przegląd się nie udał.
- Osiągnięty `--max-rund` → koniec; w raporcie, że pętla nie zbiegła, i co zostało.
- To samo zgłoszenie wraca jako ważne po dwóch poprawkach → stop i opisz, czemu poprawka nie domyka sprawy.

**d) Poprawki ważnych.** Styl edytowanego pliku, zasady repo. Zmiana zachowania opisanego testem → popraw test
w tej samej rundzie; tania asercja na naprawiony błąd → dopisz. Po edycji kontrole z nakładki, a bez niej to, co repo
ma tanie i lokalne (składnia, linter, typy dla zmienionych plików).

**e) Commit.** `git status` (cudzy plik → stop), potem `git commit -- <twoje pliki>`, w formacie commitów repo
(nakładka, instrukcje repo, `git log`). Treść: po co (jakie błędy z przeglądu usuwa) i lista zmian.
Bez stopek narzędzi i bez `Co-Authored-By` agenta, jeśli repo tego zabrania. Bez push.

**f) Notatka rundy** w miejscu notatek: plik `code-review-<poziom>-<RRRR-MM-DD>-<SHA>.md` z nagłówkiem (gałąź, checkout,
commit z poprawkami, model przeglądu, `rodzaj rundy: pełna` albo `delta od <SHA>`) i tabelą `# | Zgłoszenie | Weryfikacja | Decyzja` dla wszystkich zgłoszeń. Bez danych osobowych
i sekretów. `<poziom>` w nazwie to poziom pętli, także w rundzie delta.

Wróć do a) na nowym HEAD.

## 2. Zakończenie

1. Testy według nakładki, tylko gdy w pętli był commit i nie podano `--bez-testow`. Bez nakładki: testy obszaru
   zmienionych plików, jeśli repo ma szybkie i bezpieczne lokalne uruchomienie; inaczej pomiń i napisz to.
   Czerwone przez poprawki z pętli → napraw, commit i jeszcze jedna runda przeglądu (przy `delta` runda delta).
2. Zapisy po zakończeniu z nakładki (decyzje, stan tematu).
3. Zwolnij blokady, które wziąłeś (tylko własne).
4. Status w Orce (warunki jak w 0.6): pętla zbiegła, nic nie zostało „do decyzji” i testy nie są czerwone →
   `--workspace-status completed`, inaczej zostaje `in-review`; w obu przypadkach dodaj `--unread`.
5. Raport, krótko:
   - poziom i model przeglądu (oraz czy zapamiętano je właśnie teraz, czy wzięto z ustawienia; model sesji, gdy nie podano modelu), liczba rund,
     SHA i rodzaj każdej (pełna albo delta), czy pętla zbiegła,
   - commity z poprawkami, jednym zdaniem każdy,
   - **do decyzji**: każda pozycja jednym zdaniem z propozycją kierunku,
   - drobne i zastane: sama liczba każdej klasy; treść zostaje w notatkach,
   - wynik testów albo że ich nie było,
   - ustawiony status w Orce (jeśli był),
   - ścieżki notatek, zwolnione blokady, i że nic nie zostało wypchnięte.
