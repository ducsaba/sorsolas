# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Projekt leírás

Egyetlen önálló HTML fájlból álló sorsoló webalkalmazás — nincs build lépés, nincs függőség.

**Megnyitás:** `index.html` közvetlenül böngészőben megnyitható.

## Architektúra

Minden logika és stílus egyetlen fájlban van (`index.html`):

- **HTML** — kártya elrendezés, két számbeviteli mező (tartomány max, kihúzandó darabszám), gomb, eredményterület
- **CSS** — glassmorphism kártya, gradiens háttér, `.ball` animáció (`pop` keyframe, `animationDelay` JS-ből állítva)
- **JS** — `draw()` függvény: validáció → Fisher-Yates shuffle → golyók DOM-ba renderelése

## Főbb működési szabályok

- A számok tartománya mindig **1-től X-ig** tart (nem konfigurálható az alsó határ)
- Maximum **200 szám** húzható egyszerre
- A golyók mérete automatikusan csökken: ≤10 → 58px, ≤30 → 46px, egyébként → 36px
- A `COLORS` tömb 8 gradienst tartalmaz, amelyek körkörösen ismétlődnek a golyókon
