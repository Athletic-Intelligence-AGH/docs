---
title: Przydzielanie i priorytety
description: Jak przydzielamy issues i ustalamy priorytety.
draft: false
---

Każdy issue w pracy ma dokładnie jednego właściciela (Assignee). Jedna osoba odpowiada za doprowadzenie go do końca, nawet jeśli pomaga jej ktoś jeszcze.

## Triage

Nowe issues trafiają do kolumny **Backlog** na boardzie. Raz w tygodniu (np. 15 minut po spotkaniu zespołu) koordynator lub tech lead robi triage:

1. Czy issue jest zrozumiałe? Jeśli nie, etykieta `needs-info` i pytanie do autora.
2. Czy to duplikat? Zamykamy z linkiem do oryginalnego.
3. Typ, obszar i priorytet ustawione.
4. Jeśli jest za duży, dzielimy go.

## Priorytety

| Etykieta   | Znaczenie                                                   | Czas reakcji                             |
| ---------- | ----------------------------------------------------------- | ---------------------------------------- |
| `prio: P0` | Produkcja nie działa, utrata danych, blokada całego zespołu | Natychmiast, przerywamy bieżącą pracę    |
| `prio: P1` | Ważne dla bieżącego celu lub terminu                        | W bieżącym sprincie                      |
| `prio: P2` | Warto zrobić, nie blokuje niczego                           | Gdy jest miejsce, zwykle następny sprint |
| `prio: P3` | Pomysł / nice to have                                       | Backlog, przegląd raz na kwartał         |

## Kto bierze issue

- **Samodzielnie:** osoba z wolnymi mocami bierze issue z góry listy `Ready` i przypisuje je sobie. Nie ruszamy issues przypisanych komuś innemu bez rozmowy.
- **Przydział przez koordynatora:** dla issues wymagających konkretnej wiedzy lub gdy trzeba rozdzielić pracę przed deadline'em.
- **Limit WIP:** jedna osoba ma naraz maksymalnie 2 issues w `In progress`. Zaczęte i porzucone issues blokują innych.
- **`good first issue`:** nowe osoby zaczynają od takich, z jasnym zakresem i wskazaną osobą do pomocy.

## Estymaty i planowanie

Estymujemy w prostych rozmiarach (S = do pół dnia, M = 1–2 dni, L = 3 dni lub więcej). Issue większy niż L dzielimy. Estymata to narzędzie do planowania, nie obietnica, więc jeśli coś przerasta rozmiar, mówimy o tym na bieżąco w issue.

## Milestones i board

- **Milestone** = sprint, wydanie lub ważny termin. Issue należy do jednego milestone'a.
- **Board** (GitHub Projects) ma pola: Status, Priorytet, Rozmiar, Assignee, Milestone. Jeden board na zespół lub produkt, widoki: tablica Kanban, tabela backlogu, widok „mój sprint”.
