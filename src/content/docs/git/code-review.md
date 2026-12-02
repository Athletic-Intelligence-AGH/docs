---
title: Code review
description: Zasady prowadzenia code review.
draft: false
---

Review ma dwa cele: wyłapać problemy przed merge i rozprzestrzeniać wiedzę o kodzie w zespole. Reviewer pierwszy raz odpowiada na PR w ciągu **1 dnia roboczego**. Jeśli nie da rady, mówi to wprost i wskazuje kogoś innego.

## Na co patrzy reviewer (w tej kolejności)

1. **Cel i zakres:** czy PR robi to, co jest w issue, i nic ponadto?
2. **Poprawność:** logika, przypadki brzegowe, obsługa błędów.
3. **Bezpieczeństwo i dane:** sekrety, walidacja wejścia, uprawnienia, migracje.
4. **Testy:** czy zmiana jest sensownie pokryta i czy testy sprawdzają zachowanie, nie implementację.
5. **Czytelność i utrzymanie:** nazwy, struktura, komentarze tam, gdzie kod nie mówi sam za siebie.
6. **Styl:** tym zajmuje się formatter i linter, nie człowiek.

## Jak komentujemy

- Komentarz dotyczy kodu, nie osoby. „Ta funkcja robi dwie rzeczy”, a nie „Zrobiłeś to źle”.
- Oznaczamy wagę komentarza prefiksem:
  - `blocker:` musi być poprawione przed merge,
  - `sugestia:` warto rozważyć, decyzja należy do autora,
  - `nit:` drobiazg, można zignorować,
  - `pytanie:` chcę zrozumieć, niekoniecznie zmieniamy.
- Zawsze podajemy powód i, jeśli to możliwe, konkretną propozycję (GitHub ma bloki `suggestion`).
- Warto napisać też, co jest dobre. Review nie jest tylko listą usterek.

## Wynik review

| Decyzja         | Kiedy                                                                    |
| --------------- | ------------------------------------------------------------------------ |
| Approve         | Brak blockerów. Pozostałe uwagi można załatwić po merge lub opcjonalnie. |
| Request changes | Są blockery, które trzeba poprawić.                                      |
| Comment         | Pytania lub uwagi bez decyzji.                                           |

## Spory

Jeśli po dwóch rundach komentarzy nie ma zgody, przenosimy rozmowę na krótki call lub czat, a ustalenie zapisujemy w PR. Jeśli dalej nie ma zgody, decyduje maintainer lub tech lead. Rozstrzygnięcie dotyczy kodu, nie jest wygraną żadnej ze stron.

:::note[Review to praca]
Review cudzego PR to pełnoprawna praca, a nie dodatek po godzinach. W planowaniu zakładamy na to czas.
:::

## Zanim klikniesz Approve

- [ ] Rozumiem, co ten PR robi i po co
- [ ] Sprawdziłem/am poprawność, bezpieczeństwo i testy
- [ ] Wszystkie moje blockery zostały załatwione
- [ ] Jestem gotów/gotowa odpowiadać za tę zmianę po merge
