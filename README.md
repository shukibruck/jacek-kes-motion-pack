# jacek-kes-motion-pack

**22 gotowe szablony animacji pod rolki (9:16), które renderujesz do MP4 jedną komendą.**
Zero Premiere. Zero CapCut. Zero After Effects. Tylko HTML + [Claude Code](https://claude.com/claude-code) + darmowy silnik [hyperframes](https://github.com/heygen-com/hyperframes).

Każdy szablon to jeden plik `index.html` — otwierasz w przeglądarce i widzisz animację na żywo. Potem mówisz Claude'owi, co zmienić (teksty, kolory, tempo), i renderujesz gotowy klip 1080×1920.

---

## Wymagania (raz, na start)

1. **Node.js 20+** — [nodejs.org](https://nodejs.org) (instalator, dalej-dalej-dalej)
2. **Claude Code** — [instrukcja instalacji](https://docs.claude.com/en/docs/claude-code/overview). Potrzebny plan Claude Pro albo klucz API. Działa w terminalu, jako aplikacja desktop i w przeglądarce (claude.ai/code).

Nic więcej nie instalujesz. Silnik renderujący pobiera się sam przy pierwszej komendzie.

> **Nie znasz terminala?** Przejdź od razu do [`instrukcja-latwa.md`](instrukcja-latwa.md) — wszystko przez czat z Claude'em.

## Szybki start (3 kroki)

```bash
# 1. pobierz paczkę
git clone https://github.com/shukibruck/jacek-kes-motion-pack
cd jacek-kes-motion-pack

# 2. wejdź w wybrany szablon i zobacz go w przeglądarce
cd templates/01-imessage
start index.html        # Windows (mac: open index.html) — KLIKNIJ w okno, żeby odtworzyć

# 3. wyrenderuj MP4
npx --yes hyperframes@0.6.58 render --output renders/klip.mp4
```

Gotowe. `renders/klip.mp4` to klip 1080×1920, 30 fps — wrzucasz do CapCuta/InShota/edytora IG jak zwykły materiał, albo używasz jako gotową rolkę.

## Edycja z Claude Code (tu się dzieje magia)

W folderze repo odpal `claude` i mów po ludzku:

```
zmień tekst w szablonie 01 na rozmowę o mojej ofercie i ustaw kolor dymków na zielony
```

```
zrób mi 30-sekundową rolkę o 3 błędach w ChatGPT z szablonów 08, 02 i 12
```

Pełny prompt-przepis (wpisujesz temat → Claude pisze scenariusz, dobiera sceny i renderuje film) jest w [`prompt.md`](prompt.md).

## Szablony (22)

| # | Szablon | Do czego |
|---|---|---|
| 01 | `01-imessage` | scenka rozmowy iMessage — hook narracyjny |
| 02 | `02-licznik` | wielki licznik (obserwujący, sekundy, kasa) — dowód |
| 03 | `03-mapa` | trasa rysująca się na mapie — "dojazd", lokalność |
| 04 | `04-follow-card` | karta profilu + klikający się „Obserwuj" — CTA |
| 05 | `05-kalkulator` | kalkulator iOS liczący wynik — payoff liczbowy |
| 06 | `06-waveform` | pulsujący waveform audio — pod voiceover |
| 07 | `07-karaoke` | napisy karaoke słowo po słowie |
| 08 | `08-text-slam` | słowa wpadające z przytupem — hook tekstowy |
| 09 | `09-powiadomienia` | stos powiadomień iOS — social proof |
| 10 | `10-serce-lajki` | serce + bijący licznik lajków |
| 11 | `11-ankieta` | ankieta story z liczącymi się procentami |
| 12 | `12-komentarz-cta` | dymek komentarza wpisujący słowo-klucz |
| 13 | `13-licznik-kasy` | licznik pieniędzy — wynik klienta |
| 14 | `14-kroki` | checklist 3 kroków odhaczanych po kolei |
| 15 | `15-before-after` | przejście przed/po — porównanie |
| 16 | `16-terminal` | terminal wpisujący komendę — tech proof |
| 17 | `17-dynamic-island` | Dynamic Island rozwijająca się w odtwarzacz |
| 18 | `18-face-id` | skan Face ID → odblokowane |
| 19 | `19-ekran-blokady` | lock screen z wpadającym powiadomieniem |
| 20 | `20-karta-platnosc` | karta obraca się 3D → płatność ✓ |
| 21 | `21-qr` | kod QR składający się z klocków |
| 22 | `22-polaczenie` | przychodzące połączenie |

Każdy folder = samodzielny szablon: `index.html` (animacja) + `hyperframes.json` (config renderu). W każdym pliku sekcje do edycji są oznaczone komentarzem `EDYTUJ`.

## Bonus: katalog silnika (78+ bloków)

Hyperframes ma własny katalog gotowych bloków — napisy, przejścia shaderowe, VFX 3D, mapy, wykresy:
**[hyperframes.heygen.com/catalog](https://hyperframes.heygen.com/catalog)** · instalacja: `npx hyperframes add <nazwa>`

Razem z tą paczką = ponad 100 animacji.

## FAQ

**Nie umiem programować.** Nie musisz. Otwierasz `index.html` w przeglądarce, a zmiany robi za ciebie Claude Code — mówisz mu po polsku, co chcesz.

**Nie znam terminala.** Jest na to osobna, łopatologiczna instrukcja: [`instrukcja-latwa.md`](instrukcja-latwa.md) — aplikacja Claude na komputerze (czat zamiast czarnego okienka) + plan B z nagraniem ekranu.

**Render się wywala.** Najczęściej: za stary Node (sprawdź `node -v`, ma być 20+). Druga opcja: odpal `claude` i wklej mu błąd — naprawi.

**Czy mogę tego używać komercyjnie?** Tak, licencja MIT. Miło, jak podlinkujesz [@jacek.kes.ai](https://instagram.com/jacek.kes.ai), ale nie musisz.

---

zbudowane przez [jacek kes / ai](https://jacekes.com) · więcej Claude Code po polsku: [@jacek.kes.ai](https://instagram.com/jacek.kes.ai)
