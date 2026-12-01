# Kids Learning App

A treasure-hunt learning app for kids, in English, Bangla and Arabic.

## Ages

- **Ages 3–5 (Little Learners):** ABC and phonics, colours, numbers 1–10, shapes — 8 islands
- **Ages 6–8 (Young Explorers):** reading stories, addition/subtraction, multiplication tables, simple science — 6 islands

Plus a Songs & Rhymes island, with sing-along songs in English, Bangla and Arabic.

## How it works

Kids travel along a winding treasure map, Candy Crush style. Finish one island to unlock the next. Finishing an island earns a star badge and 10 gems in My Treasure Chest. Progress is saved on the device (localStorage), so a reload restores the map.

## Languages — app language vs learning language

There are two separate settings, and they must not be confused:

- **App / UI language:** English or বাংলা only, always left-to-right. All navigation, buttons, instructions, map labels, quiz prompts, rewards and settings stay in this language.
- **Learning language:** English, বাংলা or العربية. Only the lesson card is in the learning language. Arabic is a learning subject, not the app language.

When learning Arabic, the Arabic content appears right-to-left inside its own card, with a helper line underneath in the app language (Bangla or English) — assisted Arabic learning.

## Correct Bangla

- অ-তে অজগর / আ-তে আম — আম starts with আ, not অ.
- Bangla audio/text pattern is "X-তে Y" (e.g. ক-তে কলা), not "দিয়ে".
- Letters that cannot start a Bangla word (ঙ, ঞ, ণ, ড়, ঢ়, য়) are taught as inside the word, e.g. ব্যাঙে ঙ আছে!

Arabic letters are verified (ا-أسد … ي-يد; ل-ليمون, not لبن), as are English A–Z, numbers 1–10 and 10 colours in all three languages, and every maths sum.

## Audio — browser speech, no audio files

This edition has **no MP3 files**. All speech uses the browser's built-in Web Speech API (`speechSynthesis`):

- English → `en-US`, Bangla → `bn-BD` (with `bn-IN` fallback), Arabic → `ar-SA`
- Rate ~0.85, pitch ~1.1 — enthusiastic but slower, friendly teacher pace
- A female voice is preferred when the browser offers one; otherwise the default voice for that language is used
- The Listen button speaks only a short intro; tapping a card speaks only that card, cancelling any speech already playing; speech stops on leaving a lesson or switching language
- Letter cards speak the full sentence, e.g. "B is for Ball!", Bangla "X-তে Y", Arabic "الباء للبطة!"

**Trade-off, honestly:** browser speech voice quality varies by device and browser, and will not sound exactly like a recorded voice. It makes the app fully self-contained in one HTML file, so it can be hosted anywhere — including this repo and Cloudflare Pages — with no audio files to ship.

## Run it

Open `index.html` in a browser, or deploy this repo to Cloudflare Pages (production branch `main`). No build step, no server, no account needed.
