# moje-skille

Marketplace pluginów Claude Code z moimi skillami.

| Plugin | Polecenie | Co robi |
|---|---|---|
| `przeglad-petla` | `/przeglad-petla [low\|medium\|high\|xhigh\|max] [gałąź] [--model=sonnet\|opus\|haiku\|fable\|sesja] [--poziom=sesja] [--effort=low\|medium\|high\|xhigh\|max\|sesja] [--once] [--max-rund=N] [--rundy=delta\|pelne] [--model-delty=…] [--effort-delty=…] [--max-findings=N] [--od=SHA] [--bez-testow]` | `/code-review` w pętli z weryfikacją zgłoszeń i poprawkami, aż runda nie da nowego ważnego zgłoszenia |
| `przeglad` | `/przeglad [poziom] [cel] [--model=...] [--effort=...] [--once]` | jednorazowy `/code-review` z wyborem modelu przeglądu, tylko zgłasza |
| `przeglad` | `/przeglad-fix [poziom] [cel] [--model=...] [--effort=...] [--once] [--bez-testow]` | jeden przegląd z wyborem modelu i od razu poprawki ważnych (bez commita) |
| `workflow` | `/planhigh [zadanie]` | planowanie w Plan Mode z Opus High; po zatwierdzeniu planu kończy turę, wdrożenie po „działaj” na modelu sesji; tylko ręcznie |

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

## Nakładka projektu

Skill jest ogólny. Zasady konkretnego repo (worktree, blokady, gdzie trzymać notatki z przeglądów, testy, tematy
zamknięte) opisujesz w `.claude/przeglad-petla.local.md` (osobiste, dopisz do `.git/info/exclude`)
albo `.claude/przeglad-petla.md` (wspólne, w repo). Przykład: `plugins/przeglad-petla/nakladka-przyklad.md`.

## Model i poziom do przeglądu

Działa tak samo w `/przeglad`, `/przeglad-fix` i `/przeglad-petla` (jedno wspólne ustawienie).

`--model=opus` (albo `sonnet`, `haiku`, `fable`) uruchamia sam przegląd na wskazanym modelu, a wybór zapisuje się
w `~/.claude/przeglad-petla/model` i obowiązuje domyślnie w kolejnych uruchomieniach, w każdym repo.
`--model=sesja` kasuje zapamiętany wybór (przegląd wraca na model bieżącej sesji). Weryfikacja zgłoszeń i poprawki
zawsze idą na modelu sesji.

Poziom działa tak samo: podany `low|medium|high|xhigh` zapisuje się w `~/.claude/przeglad-petla/poziom` i obowiązuje
domyślnie. Bez zapisanego poziomu `/code-review` bierze ostatnio użyty. `max` jest tylko na jedno uruchomienie
(nie zapisuje się), `--poziom=sesja` kasuje zapamiętany poziom.

`poziom` to zakres `/code-review` (ile zgłoszeń i finderów), a `effort` to reasoning effort agenta przeglądu
(`effort` narzędzia Agent). Ustawiasz go `--effort=low|medium|high|xhigh` (zapisuje się w
`~/.claude/przeglad-petla/effort`), `max` tylko jednorazowo, `--effort=sesja` kasuje zapamiętany wybór. Bez tego
agent przeglądu dziedziczyłby effort sesji (np. `high` z `settings.json`). Czy findery code-review dziedziczą effort
agenta, nie zostało zweryfikowane.

Gdy model przeglądu jest tej samej rodziny co model sesji (np. `opus` w sesji na Opusie, w tym w trybie planowania
`opusplan`), skille wołają `/code-review` bezpośrednio, bez pośredniego Agenta; wtedy obowiązuje effort sesji
i `--effort` jest pomijany.

`/przeglad-petla --rundy=delta` robi pełny przegląd tylko w pierwszej rundzie. Kolejne rundy to tani agent (domyślnie
Sonnet, effort medium), który sprawdza zmiany od poprzedniej rundy, powiązany kod i to, czy poprawki domykają zgłoszenia.
Domyślnie (`--rundy=pelne`) każda runda to pełny `/code-review`. `--od=<SHA>` zawęża przegląd do zmian od tego commita.

W `/przeglad-fix` i `/przeglad-petla` zgłoszenia CONFIRMED, które z opisu są drobne albo „do decyzji”, są
klasyfikowane bez ponownego śledzenia kodu. Pełna weryfikacja zostaje dla PLAUSIBLE, dla ważnych (i tak się je czyta
przed poprawką) oraz zawsze dla bezpieczeństwa, autoryzacji, danych, pieniędzy i migracji.


## Jednorazowy model i poziom: `--once`

Wszystkie trzy skille obsługują `--once`. Flaga działa **tylko podczas bieżącego wywołania** i nie zmienia
zapisanych wyborów w `~/.claude/przeglad-petla/model`, `~/.claude/przeglad-petla/poziom` i `~/.claude/przeglad-petla/effort`.

```text
/przeglad high --once
/przeglad-fix high --once
/przeglad-petla high --once
/przeglad medium --model=sonnet --once
```

- Bez `--once` zachowane jest dotychczasowe działanie: jawny model i poziom (poza `max`) zapisują się jako domyślne.
- `--once` bez argumentów modelu i poziomu po prostu korzysta z istniejących preferencji.
- `--model=sesja --once` i `--poziom=sesja --once` ignorują zapisane wybory tylko na tę jedną komendę — bez ich kasowania.
- Dla `/przeglad-petla` wybór jednorazowy obowiązuje **we wszystkich rundach** uruchomionej pętli.
- `max` pozostaje zawsze jednorazowy; `ultra` jest odrzucany. `--once` nie jest przekazywane do `/code-review`.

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

Zastane pliki/linki są przenoszone do katalogu `~/.claude/backups/claude-skills-...` przed instalacją. Do `~/.claude/settings.json` instalator dopisuje tylko brakujący wpis `statusLine` (z kopią zapasową; istniejącego wpisu nie zmienia, wymaga `jq`) i poza tym nie modyfikuje `settings.json`, nie zmienia effort głównej sesji, `opusplan` ani konfiguracji marketplace. Ustawia tylko brakujące pliki preferencji review (`model` = `opus`, `poziom` i `effort` = `medium`); istniejące wybory pozostawia bez zmian. Uruchom go po przejrzeniu zawartości `config/` — globalne instrukcje mogą zastąpić wcześniejsze lokalne ustawienia `CLAUDE.md`.

Dla krytycznego review użyj np. `/przeglad high --model=opus --effort=high --once` lub `/przeglad-petla high --model=opus --effort=high --once`. **Uwaga:** bez `--once` jawne `high` (poziom i effort) zapisuje się na przyszłość; `--once` daje jednorazowe High bez zmiany domyślnego Medium.

**Marketplace pozostaje niezależny:** nadal instaluj i aktualizuj skille przez `/plugin`, jak opisano wyżej. `bash install.sh` dotyczy tylko globalnych instrukcji i agenta, nie pluginów.

**Bezpieczeństwo:** nie dodawaj do repo sekretów, tokenów ani historii z `~/.claude/`; repo jest publiczne.
