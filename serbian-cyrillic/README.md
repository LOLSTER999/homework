# Азбука — Learn Serbian Cyrillic

A small, fun app for beginners learning to read the **Serbian Cyrillic alphabet**.
It's a single web page with no account, no ads and no build step. Once you've opened
it, it works **offline**.

## What's inside

- **12 short lessons** that teach the 30 letters in five groups, from easiest to hardest:
  1. *Old Friends* (А Е К М О Т Ј): they look and sound like English
  2. *Tricksters* (В Н Р С Х У): they look familiar but sound different
  3. *New Shapes* (Б Г Д З И Л П)
  4. *Hissers & Buzzers* (Ф Ц Ч Ш Ж)
  5. *Serbian Specials* (Ђ Ћ Џ Љ Њ)

  After each group comes a reading lesson with real words. At the end there's a
  phrases lesson (Здраво!, Хвала!, Лаку ноћ!…) and a final boss.
- **Six question types**: letter → sound, sound → letter, read a word and pick its meaning,
  pick the right Latin spelling, spell a word with letter tiles, and type what you read.
  A missed question comes back at the end of the lesson.
- **Games**: ⚡ Speed Round (60 s, combo multiplier), 🃏 Memory Match (letters or
  words ↔ pictures), 🧩 Word Builder (3 lives), and 🔁 Quick Review, which focuses on
  the letters you miss most.
- **📰 Читај (Read) tab**: real Serbian to read in Cyrillic, with tap-a-word lookups
  (sound + meaning), Latin and English toggles, a word list, and XP for every text.
  - Five children's poems by Jovan Jovanović Zmaj and an excerpt from Branislav Nušić's
    *Autobiography*, word for word from Serbian Wikisource (public domain)
  - Short easy-Serbian versions of real RTS news stories (2 Dec 2026), each linking to
    the original article. RTS articles are copyrighted, so the app retells the facts
    in its own simple words instead of copying them.
  - A few easy warm-up texts written for the app
- **Азбука chart**: all 30 letters, colored by how well you know them, with sound hints,
  memory tips and example words.
- XP, levels, a daily goal, a day streak, stars and confetti.
- Over 150 everyday words, all in standard Serbian (ekavian) spelling: хлеб, млеко,
  дете, кафа, шаргарепа…
- If your phone has a Serbian text-to-speech voice, 🔊 buttons appear. Without one,
  everything else still works.

Your progress is saved on the device (`localStorage`).

## Putting it on your phone

The app has to be served over **HTTPS** once so the phone can install it and cache it
for offline use. Any static host works: GitHub Pages, Netlify Drop, Cloudflare Pages,
and so on. Upload the contents of this folder, open the URL on your phone, then:

- **iPhone (Safari):** Share → *Add to Home Screen*
- **Android (Chrome):** ⋮ menu → *Install app* / *Add to Home screen*

From then on, open it from the home-screen icon. No internet needed.

**Android shortcut without hosting:** copy `index.html` to the phone and open it in
Chrome. Everything is in that one file, so it runs fully offline. You won't get the
home-screen icon this way.

## Files

```
index.html              the whole app (HTML + CSS + JS, self-contained)
sw.js                   service worker: caches the app for offline use
manifest.webmanifest    install metadata (name, icons, colors)
icon.svg, icon-*.png    app icons
apple-touch-icon.png    iOS home-screen icon
```

To add words, append `['кирилица', 'English', '🙂']` to `WORD_DATA` in `index.html`.
The app works out which lesson a word belongs to from the letters it uses. If you
change any file, bump `CACHE` in `sw.js` so installed copies pick up the update.
