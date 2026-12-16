---
name: planhigh
description: "Plan zadania na Opus High."
model: opus
effort: high
disable-model-invocation: true
---

Wejdź w natywny Plan Mode za pomocą EnterPlanMode.

Przeanalizuj zadanie i przygotuj plan implementacji.
Deleguj eksplorację codebase do Haiku (subagent Explore), gdy to zasadne.
Wyniki Explore traktuj jako dowody, nie wnioski; kluczowe twierdzenia zweryfikuj sam.

Nie komplikuj architektury bez potrzeby.
Nie implementuj zmian przed zatwierdzeniem planu.

Po zatwierdzeniu planu nie implementuj go w tej turze, nawet jeśli komunikat po ExitPlanMode każe zacząć.
Nie edytuj plików i nie uruchamiaj testów. Napisz tylko: „Plan zatwierdzony. Napisz `/wdroz` (Orca: z main nowy worktree,
na innej gałęzi status in-progress) albo `działaj`, żeby wdrożyć tutaj na modelu sesji.” i zakończ.
Powód: `model` i `effort` tego skilla obowiązują do końca tury, więc implementacja poszłaby na Opus High.

Zadanie:
$ARGUMENTS
