# Wariant: wszystko w przeglądarce (claude.ai/code)

Nie chcesz instalować nic na komputerze? Claude Code działa też w przeglądarce.
Edytujesz szablony i składasz rolkę bez terminala.

## Czego potrzebujesz

1. Konto **Claude z planem Pro** (claude.ai)
2. Darmowe konto **GitHub** (github.com) — tam "mieszka" twoja kopia paczki

## Krok po kroku

### 1. Zrób swoją kopię paczki (raz, 30 sekund)
- wejdź na `github.com/shukibruck/jacek-kes-motion-pack`
- kliknij przycisk **Fork** (prawy górny róg) → **Create fork**
- gotowe, masz własną kopię paczki na swoim koncie

### 2. Podepnij ją do Claude
- wejdź na **claude.ai/code**
- połącz konto GitHub (Claude poprosi raz o dostęp)
- wybierz swoje repo **jacek-kes-motion-pack**

### 3. Mów, co chcesz
Wklej prompt z [`prompt.md`](prompt.md) i podmień temat, np.:

```
TEMAT: 3 błędy, które ludzie robią w ChatGPT
```

Claude napisze scenariusz, dobierze szablony i podmieni w nich teksty.
Zmiany zapisuje prosto do twojego repo.

### 4. Odbierz wynik
- **Podgląd animacji:** każdy zmieniony szablon możesz otworzyć w przeglądarce
  (pobierz plik `index.html` z repo albo użyj github.io) i kliknąć — animacja gra.
- **Render MP4 w chmurze:** poproś Claude'a, żeby spróbował
  `npx --yes hyperframes@0.6.58 render`. Jeśli środowisko chmurowe nie ma
  wszystkich narzędzi, Claude ci to powie — wtedy użyj planu B niżej.

## Plan B (działa zawsze, zero instalacji)

1. Pobierz z repo zmieniony `index.html` (przycisk Download)
2. Otwórz go w Chrome na pełnym ekranie
3. Kliknij w okno — animacja gra
4. **Nagraj ekran** (Windows: `Win+Alt+R`, mac: `Cmd+Shift+5`)
5. Przytnij nagranie w telefonie/IG — masz klip do rolki

---

Najpłynniej i tak działa wariant lokalny z [README](README.md) — jedna instalacja
Node.js i render robi się jedną komendą u ciebie.
