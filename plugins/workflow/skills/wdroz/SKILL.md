---
name: wdroz
description: "Wdrożenie zatwierdzonego planu, w Orce w worktree."
disable-model-invocation: true
---

Wdrażasz zatwierdzony plan. Z gałęzi domyślnej w Orce: nowy worktree z własnym agentem. Na innej gałęzi: tutaj, ze
statusem na tablicy Orki. Decyduje gałąź, nie to, czy katalog jest worktree.

Argument (opcjonalnie ścieżka planu): $ARGUMENTS

## 1. Plan

Argument, inaczej plik planu z tej rozmowy (ścieżka z Plan Mode), inaczej najnowszy `~/.claude/plans/*.md`
(wtedy sprawdź, że dotyczy tego repo, i napisz, który wziąłeś). Brak planu albo plan z innego repo → stop i pytaj.

## 2. Orca

Każde wywołanie `orca` przez `timeout` (`set` i `current`: 10 s, `create`: 120 s) i z `--json`.
`timeout 10 orca worktree current --json` bez `"ok": true` (brak Orki, katalog spoza Orki) → napisz jedną linią,
że idziesz bez Orki, i wdróż plan tutaj.

## 3. Gdzie wdrażać

Gałąź domyślna: `git symbolic-ref --short refs/remotes/origin/HEAD` bez `origin/`, bez tego `main` albo `master`.

### Jesteś na gałęzi domyślnej → nowy worktree

1. `git status --porcelain` niepusty → nowy worktree nie dostanie tych zmian. Wymień je i zapytaj, co z nimi.
2. Tytuł: pierwszy nagłówek `#` planu. Gałąź: `feat/<slug>` albo `fix/<slug>` (według treści planu), slug ASCII
   do 40 znaków. Gałąź już istnieje → dodaj `-2`, `-3`… (Orca wyjęłaby starą).
3. Utwórz:

   ```bash
   timeout 120 orca worktree create --name "<slug>" \
     --branch "<typ>/<slug>" --base-branch "<gałąź domyślna>" --parent-worktree current \
     --agent claude --model sonnet --effort medium --activate --json \
     --prompt "Wdróż zatwierdzony plan z <bezwzględna ścieżka planu>. Na końcu uruchom testy i weryfikację z planu. Nie commituj i nie wypychaj bez mojego polecenia; na koniec podsumuj i zaproponuj /przeglad-petla."
   ```

   Bez `--repo`: Orca bierze repo z bieżącego katalogu (`--repo path:<linked worktree>` wywraca start agenta).
4. Ścieżkę weź z `result.worktree.path` i ustaw:
   `timeout 10 orca worktree set --worktree "path:<ścieżka>" --display-name "<tytuł, do 80 znaków>" --workspace-status in-progress --comment "plan: <ścieżka planu>" --json`
5. Raport: nazwa, gałąź, ścieżka worktree. **Koniec tury: w tej sesji niczego nie implementujesz.**

Błąd `agent_session_operation_unknown` → powtórz raz dokładnie to samo polecenie z `--retry-launch <operationId>`
z błędu (nigdy jako świeże uruchomienie). Dalej nieudany albo inny błąd `create` → sprawdź `git worktree list`, czy coś jednak powstało, pokaż błąd i zapytaj, czy wdrażać tutaj.
Nie ponawiaj w ciemno.

### Jesteś na innej gałęzi → tutaj

1. `timeout 10 orca worktree set --worktree current --workspace-status in-progress --json`.
   Gdy `displayName` z `worktree current` jest automatyczne (równe nazwie gałęzi albo katalogu), dodaj
   `--display-name "<tytuł planu, do 80 znaków>"`. Własnej nazwy użytkownika nie nadpisujesz.
2. Wdróż plan w tej sesji.

Błąd `worktree set` to jedna linia ostrzeżenia, praca idzie dalej.
