# Decyzje i sprawy otwarte

Tutaj trafiają decyzje zespołu i sprawy do rozstrzygnięcia, w tym sekcja „Do ustalenia w zespole” z dokumentu „Workflow deweloperski zespołu: issues, Git, GitHub i Pull Requesty”. Ten plik nie jest publikowany w dokumentacji (poza `src/content/docs`).

## Do ustalenia w zespole

Poniższe punkty zależą od potrzeb zespołu i najlepiej zdecydować je raz, a potem wpisać do dokumentacji workflow. Przy każdym podano, co obecnie przyjmuje to repozytorium.

- [ ] **Branch środowiska testowego.** Czy potrzebny jest oddzielny branch dla środowiska testowego (`staging`), czy wystarczy `main` + feature flagi? Obecnie: tylko `main` (trunk-based development), wydania przez tag `vX.Y.Z`.
- [ ] **Liczba approvali.** Ilu approvali wymagamy domyślnie (1 czy 2) i dla jakich ścieżek 2? Obecnie: minimum 1, a przy zmianach wrażliwych (bezpieczeństwo, migracje danych, publiczne API) 2 osoby albo właściciel kodu z `CODEOWNERS`.
- [ ] **Narzędzie do board'u.** GitHub Projects, Jira czy Linear? Obecnie: GitHub Projects.
- [ ] **Język issues i PR.** Polski czy angielski (zwłaszcza przy współpracy z osobami spoza PL)? Obecnie: issues, opisy PR i komentarze po polsku; kod, nazwy branchy, commity i dokumentacja techniczna w repo po angielsku.
- [ ] **Długość sprintu.** 1 czy 2 tygodnie, czy praca w trybie ciągłym (Kanban)?

## Otwarte decyzje z budowy dokumentacji

- [ ] **Logo.** Obecnie placeholder „AI” w `src/assets/logo.svg`. Docelowe logo dostarcza zespół.
- [ ] **Hosting / VPS.** Gdzie i jak hostujemy zbudowaną stronę (VPS, GitHub Pages, inne). Obecnie: VPS, wdrożenie opisane w `deploy/README.md`.
- [ ] **Domena i DNS.** Konfiguracja `docs.aisports.pl` (rekordy DNS, certyfikat).
- [ ] **Właściciele CODEOWNERS.** Kto jest właścicielem poszczególnych obszarów repozytoriów. Obecnie `.github/CODEOWNERS` wskazuje zespół `@Athletic-Intelligence-AGH/maintainers` dla wszystkich ścieżek.
