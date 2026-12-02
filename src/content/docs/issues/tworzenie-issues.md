---
title: Tworzenie issues
description: Szablony, etykiety i kryteria akceptacji.
draft: false
---

Dobry issue pozwala komuś, kto nie był przy rozmowie, zrozumieć problem i wiedzieć, kiedy robota jest skończona. Jeśli tego nie spełnia, wraca do autora zgłoszenia.

## Zasady

- **Jeden issue = jedna rzecz.** Jeśli w opisie pojawia się „i jeszcze”, rozbij go na dwa.
- **Tytuł mówi, co ma być zrobione**, w trybie rozkazującym lub jako opis efektu: „Dodaj filtr po drużynie na liście meczów”, a nie „Filtry”.
- **Opis odpowiada na trzy pytania:** co, dlaczego, jak poznamy, że gotowe.
- **Kryteria akceptacji** to lista sprawdzalnych punktów (`- [ ]`), nie opis intencji.
- **Przed założeniem szukamy duplikatu.** Jeśli istnieje, dopisujemy się do niego.
- **Rozmiar:** issue, który nie zmieści się w ok. 1–3 dni pracy jednej osoby, jest za duży. Dzielimy go na podzadania albo robimy epic z mniejszymi issues.

## Typy issues i szablony

Szablony trzymamy w repo w `.github/ISSUE_TEMPLATE/`, żeby formularz wymuszał wypełnienie ważnych pól.

| Typ              | Kiedy                                                               | Obowiązkowe pola                                                                            |
| ---------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Feature          | Nowa funkcja lub zmiana zachowania                                  | Kontekst/cel, zakres, kryteria akceptacji                                                   |
| Bug              | Coś działa inaczej niż powinno                                      | Kroki do odtworzenia, oczekiwane vs faktyczne zachowanie, środowisko, logi lub zrzut ekranu |
| Task / chore     | Prace techniczne bez zmiany dla użytkownika (refactor, upgrade, CI) | Cel, zakres, kryteria                                                                       |
| Spike / research | Badanie, zanim zdecydujemy, co robić                                | Pytanie do rozstrzygnięcia, limit czasu, oczekiwany wynik (decyzja, notatka)                |

### Przykładowy szablon feature

```md
## Kontekst

Dlaczego to jest potrzebne i dla kogo.

## Zakres

Co wchodzi. Co celowo NIE wchodzi.

## Kryteria akceptacji

- [ ] ...
- [ ] ...

## Uwagi techniczne (opcjonalnie)

Linki, makiety, zależności od innych issues.
```

## Etykiety (labels)

Mały, stały zestaw, ten sam w każdym repo. Każdy issue ma co najmniej jedną etykietę typu i jedną priorytetu.

| Grupa             | Przykłady                                                      |
| ----------------- | -------------------------------------------------------------- |
| Typ               | `type: feature`, `type: bug`, `type: chore`, `type: spike`     |
| Priorytet         | `prio: P0`, `prio: P1`, `prio: P2`, `prio: P3`                 |
| Obszar            | `area: frontend`, `area: backend`, `area: data`, `area: infra` |
| Status pomocniczy | `blocked`, `needs-info`, `good first issue`                    |
