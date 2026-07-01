# Łatwa instrukcja: rolka z Claude'em, bez terminala

Dla osób, które nie znają "czarnego okienka". Wszystko klikasz albo piszesz
w czacie z Claude'em — on robi resztę na twoim komputerze.

## Instalujesz raz (10 minut)

1. **Aplikacja Claude na komputer** → [claude.ai/download](https://claude.ai/download)
   (Windows albo Mac). Zaloguj się swoim kontem Claude (plan Pro).
2. **Node.js** → [nodejs.org](https://nodejs.org) → zielony przycisk → instalator →
   dalej, dalej, dalej. To silnik, który Claude użyje do renderowania filmów.
   Nie musisz go nigdy dotykać.

## Pobierasz paczkę (1 minuta)

1. Wejdź na **github.com/shukibruck/jacek-kes-motion-pack**
2. Zielony przycisk **Code** → **Download ZIP**
3. Rozpakuj ZIP np. na Pulpit → masz folder `jacek-kes-motion-pack`

## Robisz rolkę (czat, nie kod)

1. Otwórz aplikację Claude i **wskaż folder `jacek-kes-motion-pack` jako miejsce pracy**
   (tryb pracy na plikach / Cowork)
2. Otwórz w folderze plik `prompt.md`, skopiuj prompt, wklej do czatu
   i dopisz temat, np.:

   > TEMAT: 3 błędy, które ludzie robią w ChatGPT

3. Claude:
   - napisze scenariusz → **akceptujesz albo poprawiasz** (normalnie, w czacie),
   - dobierze szablony i podmieni w nich teksty,
   - sam wyrenderuje sceny i sklei film.
4. Gotowy plik **`final.mp4`** znajdziesz w folderze paczki.
   Wrzucasz na IG i dodajesz muzykę przy publikacji.

## Chcesz tylko jeden klip, nie całą rolkę?

Napisz w czacie po prostu:

> Weź szablon 02-licznik, zmień liczbę na 50 000, etykietę na "wyświetleń"
> i wyrenderuj mi MP4.

## Coś nie działa?

Wklej komunikat błędu do czatu z Claude'em — naprawi. Serio, to cała instrukcja
debugowania.

## Plan B (zero renderowania)

Każdy szablon to plik `index.html`. Otwórz go w Chrome, kliknij w okno
(animacja gra) i nagraj ekran: Windows `Win+Alt+R`, Mac `Cmd+Shift+5`.
Przycinasz nagranie i masz klip.
