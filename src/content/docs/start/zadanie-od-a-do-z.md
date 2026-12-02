---
title: Zadanie od A do Z
description: Przykładowe zadanie przeprowadzone przez cały workflow, od issue do merge.
draft: false
---

Ściągawka pokazująca, jak jedno zadanie przechodzi przez cały workflow. Szczegóły każdego kroku opisują pozostałe strony dokumentacji.

## Dziewięć kroków

1. **Zgłoszenie:** ktokolwiek zakłada issue z szablonu (typ, kontekst, kryteria akceptacji). Status: Backlog.
2. **Triage:** koordynator uzupełnia typ, obszar, priorytet i rozmiar. Jeśli jest jasne, status: Ready.
3. **Start:** osoba biorąca zadanie przypisuje się, status: In progress, tworzy branch `feat/123-opis`.
4. **Praca:** małe commity w formacie Conventional Commits, regularny rebase na `main`, wcześnie otwarty draft PR, jeśli potrzebny feedback.
5. **PR:** po zielonym CI i samodzielnym przeglądzie diffu zmiana na „Ready for review”, opis z `Closes #123`, oznaczeni reviewerzy. Status: In review.
6. **Review:** reviewer odpowiada w ciągu 1 dnia roboczego, komentarze z prefiksami, decyzja Approve lub Request changes.
7. **Poprawki:** autor odpowiada na każdy komentarz, dokłada commity, prosi o ponowny przegląd.
8. **Merge:** zatwierdzenie + zielone CI + aktualny branch, squash and merge, branch usuwany automatycznie.
9. **Zamknięcie:** issue zamyka się samo, status: Done. Jeśli zmiana jest widoczna dla użytkownika, wchodzi do changelogu przy najbliższym release.

## Szybkie checklisty

### Zanim otworzysz PR

- [ ] Jest issue i jest podlinkowany
- [ ] Branch ma właściwy format nazwy i jest zrebase'owany na `main`
- [ ] Lokalnie przechodzą lint, build i testy
- [ ] Przejrzałem/am swój diff jak cudzy PR
- [ ] Opis mówi co, dlaczego i jak sprawdzić

### Zanim klikniesz Approve

- [ ] Rozumiem, co ten PR robi i po co
- [ ] Sprawdziłem/am poprawność, bezpieczeństwo i testy
- [ ] Wszystkie moje blockery zostały załatwione
- [ ] Jestem gotów/gotowa odpowiadać za tę zmianę po merge

### Zanim zrobisz release

- [ ] CI na `main` jest zielone
- [ ] Changelog przejrzany, wersja zgodna z SemVer
- [ ] Wiadomo, jak wycofać wydanie
- [ ] Zainteresowane osoby zostały poinformowane
