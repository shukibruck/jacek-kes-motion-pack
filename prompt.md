# Prompt: wpisujesz pomysł → gotowa rolka

Skopiuj poniższy tekst do Claude Code (odpal `claude` w folderze repo i wklej).
Podmień tylko pierwszą linię — temat rolki. Resztę montuje Claude.

---

```
Jesteś moim montażystą rolek. Zrób mi gotową rolkę 9:16 na temat:

TEMAT: <wpisz tu, o czym ma być rolka, np. "3 błędy, które ludzie robią w ChatGPT">

W tym repo są 22 szablony animacji (templates/01-22, każdy to index.html +
hyperframes.json, render przez `npx --yes hyperframes@0.6.58 render`).

Krok 1 — SCENARIUSZ
Napisz krótki scenariusz rolki: hook (1 zdanie), 2-4 punkty treści, CTA na końcu.
Prosty język, krótkie zdania, zero żargonu. Pokaż mi go i CZEKAJ na akceptację.

Krok 2 — PLAN SCEN
Podziel scenariusz na sceny po 3-8 sekund. Do każdej sceny dobierz szablon z
templates/ (np. hook = 08-text-slam, liczby = 02-licznik, CTA = 12-komentarz-cta).
Pokaż plan w tabeli: scena | tekst na ekranie | szablon | długość. CZEKAJ na akceptację.

Krok 3 — EDYCJA SZABLONÓW
Dla każdej sceny skopiuj szablon do work/scena-XX/, podmień teksty (sekcje
oznaczone komentarzem EDYTUJ) i ustaw data-duration na długość sceny.

Krok 4 — RENDER
Każdą scenę wyrenderuj: `npx --yes hyperframes@0.6.58 render --output renders/scena-XX.mp4`.
Sprawdź ffprobe, że każda ma 1080x1920 i 30 fps.

Krok 5 — SKLEJKA
Sklej sceny ffmpeg-iem w jeden plik: final.mp4 (1080x1920, 30 fps, H.264).
Bez ścieżki audio — muzykę dodam sam na Instagramie przy publikacji.

Zasady:
- teksty trzymaj w bezpiecznej strefie IG (góra ~220px i dół ~320px wolne),
- max 8 słów na ekranie naraz, duża czcionka,
- po każdym kroku krótki status; przy błędzie pokaż go i napraw.
```

---

## Wersja mini (pojedynczy klip, bez scenariusza)

```
Skopiuj templates/<NR> do work/, zmień teksty na: <TWOJA TREŚĆ>
i wyrenderuj MP4 do renders/.
```

## Masz nagranie głosowe? (opcja dla chętnych)

Dopisz do promptu: „Mam nagranie ./glos.mp3 — zrób z niego transkrypcję,
zsynchronizuj sceny z tym, co mówię, i podłóż nagranie jako audio w final.mp4."
