---
title: Konfiguracja GitHub
description: Branch protection, CODEOWNERS i automatyzacje.
draft: false
---

Zasady z tego dokumentu łatwiej utrzymać, gdy wymusza je GitHub, a nie pamięć ludzi. Poniżej minimalna konfiguracja każdego nowego repo (Settings w repo lub ruleset na poziomie organizacji).

## Ochrona brancha `main` (Rulesets / Branch protection)

- [ ] Wymagany Pull Request przed merge (brak bezpośredniego pushu)
- [ ] Min. 1 approval; unieważnianie approvali po nowych commitach
- [ ] Wymagane checki statusu (lint, build, testy) i aktualny branch
- [ ] Wymagane rozwiązanie wszystkich komentarzy przed merge
- [ ] Blokada force push i usuwania `main`
- [ ] Dozwolony tylko squash merge (reszta wyłączona w ustawieniach repo)
- [ ] Automatyczne usuwanie branchy po merge

## Pliki w repozytorium

| Plik                               | Do czego                                                             |
| ---------------------------------- | -------------------------------------------------------------------- |
| `README.md`                        | Co to jest, jak uruchomić lokalnie, jak uruchomić testy              |
| `CONTRIBUTING.md`                  | Skrót tego dokumentu: branche, commity, PR, link do pełnego workflow |
| `.github/ISSUE_TEMPLATE/`          | Szablony: feature, bug, task, spike (+ `config.yml` z linkami)       |
| `.github/pull_request_template.md` | Szablon opisu PR z checklistą autora                                 |
| `.github/CODEOWNERS`               | Kto automatycznie jest reviewerem dla danych ścieżek                 |
| `.github/workflows/`               | CI (Actions)                                                         |
| `.github/dependabot.yml`           | Automatyczne aktualizacje zależności                                 |
| `.gitignore`, `.editorconfig`      | Higiena repo, jednolity format plików                                |

### Przykład CODEOWNERS

```text title=".github/CODEOWNERS"
# domyślnie zespół odpowiada za wszystko
*               @org/team-core
/frontend/      @org/team-frontend
/data-pipeline/ @org/team-data
/.github/       @org/maintainers
```

## Uprawnienia

- Zasada najmniejszych uprawnień: członkowie zespołu `Write`, maintainerzy `Maintain` lub `Admin`, osoby z zewnątrz `Read`.
- Dostęp dajemy przez **zespoły** (GitHub Teams), nie pojedyncze osoby.
- Sekrety trzymamy w GitHub Secrets (repo lub środowisko), nigdy w kodzie.

## Automatyzacje, które warto włączyć

- Dodawanie nowych issues i PR do board'u (GitHub Projects workflow).
- Przesuwanie statusu przy otwarciu PR i po merge.
- Etykietowanie PR według zmienionych ścieżek (`actions/labeler`).
- Oznaczanie nieaktywnych issues (stale bot), z ostrożnym progiem, żeby nie zamykać ważnych rzeczy.
- Dependabot i secret scanning z powiadomieniami do maintainerów.

## Do ustalenia w zespole

Poniższe punkty zależą od potrzeb zespołu i najlepiej zdecydować je raz, a potem wpisać do dokumentacji:

- [ ] Czy potrzebny jest oddzielny branch dla środowiska testowego (`staging`), czy wystarczy `main` + feature flagi?
- [ ] Ilu approvali wymagamy domyślnie (1 czy 2) i dla jakich ścieżek 2?
- [ ] Jedno narzędzie do board'u: GitHub Projects, Jira czy Linear?
- [ ] Język issues i PR: polski czy angielski (zwłaszcza przy współpracy z osobami spoza PL)?
- [ ] Długość sprintu (1 czy 2 tygodnie) lub praca w trybie ciągłym (Kanban)?
