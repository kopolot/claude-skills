# moje-skille

Marketplace pluginów Claude Code z moimi skillami.

| Plugin | Polecenie | Co robi |
|---|---|---|
| `przeglad-petla` | `/przeglad-petla [poziom] [model] [gałąź\|SHA..gałąź] [delta] [--once] [--max-rund=N] [--bez-testow]` | `/code-review` w pętli z weryfikacją zgłoszeń i poprawkami, aż runda nie da nowego ważnego zgłoszenia |
| `przeglad` | `/przeglad [poziom] [model] [cel] [--once]` | jednorazowy `/code-review` z wyborem modelu przeglądu, tylko zgłasza |
| `przeglad` | `/przeglad-fix [poziom] [model] [cel] [--once] [--bez-testow]` | jeden przegląd z wyborem modelu i od razu poprawki ważnych (bez commita) |
| `workflow` | `/planhigh [zadanie]` | planowanie w Plan Mode z Opus High; po zatwierdzeniu planu kończy turę, wdrożenie po `/wdroz` albo „działaj”; tylko ręcznie |
| `workflow` | `/wdroz [plik planu]` | wdraża zatwierdzony plan; w Orce z gałęzi domyślnej zakłada worktree z agentem Sonnet; tylko ręcznie |

Orkiestra (`orkiestra`) mieszka teraz w osobnym, prywatnym repo: <https://github.com/kopolot/orkiestra>.

## Instalacja na komputerze

W Claude Code:

```
/plugin marketplace add kopolot/claude-skills
/plugin install przeglad-petla@moje-skille
/plugin install przeglad@moje-skille
/plugin install workflow@moje-skille
```

Repo jest publiczne, więc instalacja nie wymaga logowania do GitHuba.
Aktualizacja po zmianach w repo: `/plugin marketplace update moje-skille`.

Bez pluginów (krótsza nazwa, bez aktualizacji przez `/plugin`):

```bash
git clone git@github.com:kopolot/claude-skills.git ~/src/claude-skills
ln -s ~/src/claude-skills/plugins/przeglad-petla/skills/przeglad-petla ~/.claude/skills/przeglad-petla
```

## Orca w ręcznym flow

`/planhigh` (albo zwykły Plan Mode) → `/wdroz` → `/przeglad-petla`.

| Krok | Co się dzieje w Orce |
|---|---|
| `/wdroz` na gałęzi domyślnej | nowy worktree pod bieżącym, nazwa z tytułu planu, agent Claude Sonnet (medium) z planem, status `in-progress` |
| `/wdroz` na innej gałęzi (w worktree lub nie) | status `in-progress`, praca w tej sesji; automatyczna nazwa zmienia się na tytuł planu |
| start `/przeglad-petla` poza gałęzią domyślną | `in-review` |
| koniec pętli | `completed`, gdy zbiegła, nic nie jest „do decyzji” i testy nie są czerwone; inaczej `in-review`; oznaczenie jako nieprzeczytane |

Bez Orki wszystko działa jak dotąd. Worktree usuwasz sam, w Orce.

## Nakładka projektu

Skill jest ogólny. Zasady konkretnego repo (worktree, blokady, gdzie trzymać notatki z przeglądów, testy, tematy
zamknięte) opisujesz w `.claude/przeglad-petla.local.md` (osobiste, dopisz do `.git/info/exclude`)
albo `.claude/przeglad-petla.md` (wspólne, w repo). Przykład: `plugins/przeglad-petla/nakladka-przyklad.md`.

## Poziom i model przeglądu

Działa tak samo w `/przeglad`, `/przeglad-fix` i `/przeglad-petla` (jedno wspólne ustawienie). Argumenty są pozycyjne,
bez `--`:

```text
/przeglad high opus            # poziom high, model opus (oba zapisują się jako domyślne)
/przeglad low sonnet --once    # tylko ten raz, nic się nie zapisuje
/przeglad-petla medium feat/x delta --max-rund=3
/przeglad-petla abc1234..feat/x          # tylko zmiany od abc1234
```

- **poziom** `low|medium|high|xhigh` to zakres `/code-review` i jednocześnie reasoning effort agenta przeglądu.
  Zapisuje się w `~/.claude/przeglad-petla/poziom`. `max` jest tylko na jedno uruchomienie (nie zapisuje się), `ultra` jest odrzucany.
- **model** `opus|sonnet|haiku|fable` uruchamia sam przegląd na wskazanym modelu; zapisuje się w
  `~/.claude/przeglad-petla/model`. `sesja` kasuje zapamiętany wybór (Agent przeglądu wraca na model bieżącej sesji).
  Weryfikacja zgłoszeń i poprawki zawsze idą na modelu sesji.
- **`--once`** działa tylko na bieżące wywołanie (w pętli: na wszystkie jej rundy) i niczego nie zapisuje ani nie kasuje.
  `sesja --once` pomija zapisany model tylko teraz. Nie jest przekazywane do `/code-review`.
- **`delta`** (tylko pętla): pełny przegląd tylko w pierwszej rundzie, kolejne to tani agent (Sonnet, effort medium),
  który sprawdza zmiany od poprzedniej rundy i to, czy poprawki domykają zgłoszenia.
- **`SHA..gałąź`** (tylko pętla) zawęża przegląd do zmian od tego commita.
- Stara składnia (`--model=X`, `--effort=…`, `--rundy=…`, `--od=…`) nadal jest rozumiana, bo woła ją Orkiestra;
  `--effort`, `--poziom=sesja`, `--model-delty`, `--effort-delty` i `--max-findings` są ignorowane.

Przegląd zawsze idzie w nowym Agencie (bez `isolation`, ten sam checkout), który woła `/code-review` i zwraca zgłoszenia tekstem; w pętli
każda pełna runda to osobny Agent bez kontekstu poprzednich. Bez zapisanego modelu albo przy `sesja` Agent działa na modelu sesji,
bez poziomu bez `effort`. Gdy Agenta nie da się uruchomić, skill zgłasza błąd i nie robi przeglądu w sesji.

W `/przeglad-fix` i `/przeglad-petla` zgłoszenia o kodzie, którego zmiana nie dotyka i nie pogarsza („zastane”), idą tylko do
notatki (wyjątek: bezpieczeństwo, dane, pieniądze, wtedy „do decyzji”). Zgłoszenia CONFIRMED, które z opisu są drobne albo „do decyzji”, są
klasyfikowane bez ponownego śledzenia kodu. Pełna weryfikacja zostaje dla PLAUSIBLE, dla ważnych (i tak się je czyta
przed poprawką) oraz zawsze dla bezpieczeństwa, autoryzacji, danych, pieniędzy i migracji.

Typowy schemat: standardowe review korzysta z zapisanego **Opus Medium**, a wyjątkowy przegląd wykonujesz
przez `/przeglad high --once`. Kolejne zwykłe review nadal użyje Medium.

## Pomysł na przyszłość: opcjonalny router `auto` (NIEZAIMPLEMENTOWANY)

Koncepcja do przetestowania na rzeczywistych PR-ach, **nie istnieje jeszcze jako polecenie w skillach**.
Nie mylić z wbudowanym Claude Code Auto Mode odpowiedzialnym za uprawnienia.

Potencjalna składnia:
```text
/przeglad auto
/przeglad-fix auto
/przeglad-petla auto --max-rund=3
```

Założenia:
- Zachować **Opus Medium jako standard**; router jest wyłącznie opcją uruchamianą jawnie.
- Bez osobnego agenta AI do klasyfikacji: na początek proste, tanie reguły na podstawie faktycznego diffu,
  zmienionych ścieżek i kontekstu zadania (nie same nazwy plików).
- **High** sugerować lub wybierać przy ryzyku: autoryzacja, uprawnienia, płatności, migracje,
  transakcje, concurrency, krytyczne operacje na danych i integracje.
- **Medium** dla typowych zmian i w sytuacjach bez rozpoznanego wysokiego ryzyka.
- Jawny wybór modelu/poziomu ma pierwszeństwo przed routerem; automatyczny wybór nie zmienia zapisanych preferencji.
- Router może nie rozpoznać ryzyka w pozornie zwykłym pliku — nie stanowi gwarancji bezpieczeństwa.
- Przed wdrożeniem: próbny tryb pokazujący wybrany poziom i powody, bez uruchamiania `/code-review`,
  aby zweryfikować decyzje i rzeczywiste zużycie limitów.

## Globalna konfiguracja Claude Code (opcjonalna)

Repo zawiera także prywatny w zastosowaniu, ale publicznie wersjonowany zestaw ustawień globalnych:
- `config/CLAUDE.md` — workflow `opusplan`: Opus High planuje, Sonnet High implementuje, Opus Medium robi standardowe review na żądanie, a Opus High — review krytyczne. Haiku Explore zbiera fakty z codebase.
- `config/agents/Explore.md` — read-only Explore na modelu Haiku.
- `config/statusline-command.sh` — statusline: użytkownik@host, czas, katalog, gałąź git, model, effort oraz zużycie kontekstu `[ctx N%]` i limitów `[5h N%]` / `[7d N%]` (kolory: cyjan <50%, żółty ≥50%, czerwony ≥80%). Limity 5h/7d pojawiają się tylko dla subskrybentów Claude.ai, po pierwszej odpowiedzi API.
- `install.sh` — instalator symlinków do `~/.claude/`, z backupem istniejących plików. Przy pierwszej konfiguracji ustawia też preferencje review na Opus Medium, jeśli jeszcze ich nie ma.

Instalacja na Linuxie:

```bash
git clone https://github.com/kopolot/claude-skills.git ~/src/claude-skills
cd ~/src/claude-skills
bash install.sh
```

Jeżeli repo jest już sklonowane, wykonaj `git pull` i `bash install.sh`.

Instalator tworzy linki:
- `~/.claude/CLAUDE.md` -> `config/CLAUDE.md`
- `~/.claude/agents/Explore.md` -> `config/agents/Explore.md`
- `~/.claude/statusline-command.sh` -> `config/statusline-command.sh`

Zastane pliki/linki są przenoszone do katalogu `~/.claude/backups/claude-skills-...` przed instalacją. Do `~/.claude/settings.json` instalator dopisuje tylko brakujący wpis `statusLine` (z kopią zapasową; istniejącego wpisu nie zmienia, wymaga `jq`) i poza tym nie modyfikuje `settings.json`, nie zmienia effort głównej sesji, `opusplan` ani konfiguracji marketplace. Ustawia tylko brakujące pliki preferencji review (`model` = `opus`, `poziom` = `medium`); istniejące wybory pozostawia bez zmian. Uruchom go po przejrzeniu zawartości `config/` — globalne instrukcje mogą zastąpić wcześniejsze lokalne ustawienia `CLAUDE.md`.

Dla krytycznego review użyj np. `/przeglad high opus --once` lub `/przeglad-petla high opus --once`. **Uwaga:** bez `--once` jawne `high` zapisuje się na przyszłość; `--once` daje jednorazowe High bez zmiany domyślnego Medium.

**Marketplace pozostaje niezależny:** nadal instaluj i aktualizuj skille przez `/plugin`, jak opisano wyżej. `bash install.sh` dotyczy tylko globalnych instrukcji i agenta, nie pluginów.

**Bezpieczeństwo:** nie dodawaj do repo sekretów, tokenów ani historii z `~/.claude/`; repo jest publiczne.
