---
title: Cykl życia issue
description: Statusy i przejścia issue od utworzenia do zamknięcia.
draft: false
---

Status issue pokazuje, gdzie jest praca. Dzięki temu nie musimy o to pytać na spotkaniach. Status zmienia się automatycznie, jeśli to możliwe (GitHub Projects potrafi to robić po otwarciu i zmergowaniu PR), a ręcznie tam, gdzie nie.

## Statusy

| Status      | Co oznacza                                            | Kto przesuwa                             |
| ----------- | ----------------------------------------------------- | ---------------------------------------- |
| Backlog     | Zgłoszone, jeszcze po triage lub czeka na priorytet   | Autor zgłoszenia                         |
| Ready       | Po triage, zrozumiałe, gotowe do wzięcia              | Koordynator / tech lead                  |
| In progress | Ktoś nad tym pracuje, jest assignee i (zwykle) branch | Assignee                                 |
| In review   | Otwarty PR gotowy do review                           | Automatycznie po otwarciu PR (nie-draft) |
| Done        | PR zmergowany, kryteria akceptacji spełnione          | Automatycznie po merge                   |

## Zasady pracy z issue

- **Zaczynasz pracę:** przypisz się, przesuń do `In progress`, utwórz branch z numerem issue (np. `feat/123-filtr-druzyn`).
- **Linkuj PR do issue** słowem kluczowym w opisie PR: `Closes #123` (lub `Fixes #123`). Po merge GitHub sam zamknie issue.
- **Jeśli PR tylko częściowo rozwiązuje issue**, piszemy `Refs #123` i issue zostaje otwarty.
- **Pytania i decyzje** zapisujemy w komentarzach issue, nie na czacie. Dzięki temu następna osoba widzi historię.
- **Zmiana zakresu w trakcie:** dopisujemy do issue, co się zmieniło i dlaczego. Jeśli zakres rośnie znacząco, wydzielamy nowy issue.
- **Blokery:** jeśli coś blokuje pracę dłużej niż pół dnia, dodajemy etykietę `blocked`, komentarz z opisem i oznaczamy osobę, która może pomóc.
- **Brak postępu:** issue w `In progress` bez aktywności przez 5 dni roboczych wraca do rozmowy na najbliższym spotkaniu. Albo je odblokowujemy, albo zwalniamy assignee.
- **Zamykanie bez realizacji:** dopuszczalne (`won't fix`, duplikat, nieaktualne), ale zawsze z komentarzem, dlaczego.

## Subissues i epiki

Większą funkcję tworzymy jako epic z listą subissues (GitHub obsługuje sub-issues, można też użyć checklisty `- [ ] #124`). Epic zamyka się, gdy wszystkie subissues są zamknięte.
