---
title: Branche i commity
description: Nazewnictwo branchy i Conventional Commits.
draft: false
---

Używamy **trunk-based development z krótkimi branchami**: jeden główny branch `main`, a każda zmiana powstaje na własnym branchu, który żyje najwyżej kilka dni. Długo żyjące branche (`develop`, `staging` itp.) dodajemy tylko, gdy projekt naprawdę tego wymaga (np. oddzielne środowisko, które musi się różnić od produkcji).

## Nazewnictwo branchy

Format: `<typ>/<numer-issue>-<krótki-opis>`, małymi literami, słowa połączone myślnikami.

```text
feat/123-filtr-druzyn
fix/145-crash-przy-pustym-meczu
chore/150-upgrade-node-22
docs/160-opis-workflow
refactor/171-wydzielenie-parsera
```

## Commity: Conventional Commits

Format: `typ(zakres): krótki opis w trybie rozkazującym`. Dzięki temu historia jest czytelna, a changelog i wersjonowanie można generować automatycznie.

```text
feat(matches): add team filter to match list
fix(parser): handle empty event arrays
chore(deps): bump vite to 6.1
docs: describe PR review rules
```

| Typ        | Użycie                                 |
| ---------- | -------------------------------------- |
| `feat`     | Nowa funkcja                           |
| `fix`      | Poprawka błędu                         |
| `refactor` | Zmiana struktury bez zmiany zachowania |
| `docs`     | Tylko dokumentacja                     |
| `test`     | Testy                                  |
| `chore`    | Zależności, konfiguracja, porządki     |
| `ci`       | Pipeline CI/CD                         |

Zasady: pierwsza linia do ok. 72 znaków, w treści commita piszemy _dlaczego_, nie _co_ (to widać w diffie). Zmiana łącząca wstecz ma `!` po typie (`feat(api)!: ...`) i opis w stopce `BREAKING CHANGE:`.

## Codzienna praca

```sh title="Terminal"
git switch main && git pull               # zawsze zaczynamy od świeżego main
git switch -c feat/123-filtr-druzyn       # nowy branch z issue
# ... praca, małe commity ...
git fetch origin && git rebase origin/main  # aktualizacja brancha przed PR
git push -u origin feat/123-filtr-druzyn
```

### Rebase czy merge z `main`?

Na własnym branchu używamy `rebase` (liniowa historia), ale tylko dopóki nikt inny z niego nie korzysta. Po tym, jak PR ma review, nie przepisujemy historii: dokładamy nowe commity, a po push używamy `--force-with-lease`, nigdy `--force`, jeśli rebase był konieczny.

## Czego nie robimy

:::danger[Sekrety w repozytorium]
Nie commitujemy sekretów (klucze, `.env`, tokeny). Jeśli się zdarzy: klucz uznajemy za wyciekły i rotujemy go, samo usunięcie commita nie wystarczy.
:::

- Nie pushujemy do `main` i nie robimy `force push` na wspólnych branchach.
- Nie commitujemy dużych plików binarnych i danych (używamy Git LFS lub zewnętrznego storage'u).
- Nie mieszamy w jednym commicie niezwiązanych zmian (np. refactoru i nowej funkcji).
