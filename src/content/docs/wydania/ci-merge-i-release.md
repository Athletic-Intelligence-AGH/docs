---
title: CI, merge i release
description: Jak działa CI, merge do main i wydania.
draft: false
---

## CI (GitHub Actions)

Każdy PR uruchamia automatyczne sprawdzenia. Merge jest zablokowany, dopóki wymagane checki nie przejdą.

| Check                      | Cel                                                               |
| -------------------------- | ----------------------------------------------------------------- |
| Lint + format              | Jednolity styl bez dyskusji w review                              |
| Build                      | Projekt się kompiluje                                             |
| Testy                      | Jednostkowe, a tam gdzie jest sens, integracyjne                  |
| Skan zależności / sekretów | Znane podatności, wyciek kluczy (np. Dependabot, secret scanning) |
| Walidacja tytułu PR        | Zgodność z Conventional Commits                                   |

Padł test niezwiązany z PR (flaky)? Zgłaszamy issue z etykietą `flaky-test`, nie omijamy checka.

## Merge

- Domyślnie **squash and merge**: jeden PR = jeden commit na `main`, z tytułem PR jako wiadomością. Historia pozostaje liniowa i czytelna.
- Merge klika **autor** po zatwierdzeniu i zielonym CI (autor najlepiej wie, czy jest gotowy), chyba że zespół ustali inaczej.
- Przed merge branch musi być aktualny względem `main` (opcja „Require branches to be up to date”).
- Po merge branch jest usuwany automatycznie.

## Wydania (releases)

- Wersjonujemy według **SemVer**: `MAJOR.MINOR.PATCH` (zmiana łamiąca / nowa funkcja / poprawka). Wersje nieprodukcyjne mogą mieć sufiks `-rc.1`.
- Release robimy z `main` przez **tag** `vX.Y.Z` i GitHub Release. Changelog generujemy z Conventional Commits (np. release-please lub release notes generowane przez GitHub).
- Przed każdym wydaniem: CI zielone na `main`, lista zmian przejrzana, plan wycofania znany (jak wrócić do poprzedniej wersji).
- **Hotfix:** branch `fix/...` z ostatniego tagu lub `main`, skrócona ścieżka review (1 osoba), tag z podbitym PATCH. Po wszystkim zapisujemy krótkie podsumowanie przyczyny w issue.

:::caution[Jeśli coś pęknie na main]
Najpierw przywracamy działanie (revert PR), dopiero potem szukamy przyczyny. Revert to normalna, a nie wstydliwa operacja.
:::

## Zanim zrobisz release

- [ ] CI na `main` jest zielone
- [ ] Changelog przejrzany, wersja zgodna z SemVer
- [ ] Wiadomo, jak wycofać wydanie
- [ ] Zainteresowane osoby zostały poinformowane

## Jak to robimy w tym repozytorium

Repozytorium dokumentacji używa tego samego modelu. Workflow `ci.yml` na każdym PR do `main` uruchamia lint, `astro check`, build i sprawdzenie linków wewnętrznych. Wydanie to tag `vX.Y.Z` (workflow `release.yml`): lint, check i build, obraz z plikami statycznymi w GHCR (`ghcr.io/athletic-intelligence-agh/docs`), GitHub Release z automatycznymi notatkami i wdrożenie na VPS komendą `deploy-docs vX.Y.Z`. Tag `vX.Y.Z-rc.N` to dry-run: bez wypychania obrazu i bez wdrożenia. Szczegóły wdrożenia, w tym rollback (`sudo deploy-docs <poprzednia wersja>`), opisuje `deploy/README.md`.

```sh title="Terminal"
git checkout main && git pull
git tag vX.Y.Z
git push origin vX.Y.Z
```
