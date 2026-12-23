# Tinan leNa'vi

**Learn Na'vi, the language Paul Frommer created for the *Avatar* films, one short session at a time.**

**[▶ Open the app](https://merry-goblin.github.io/tinan-lenavi/)** · free · no account · works on your phone · English and French · [Version française](README.fr.md)

<p align="center">
  <img src="docs/screenshots/home.png" width="200" alt="Home screen: today's session and course progress">
  <img src="docs/screenshots/feedback.png" width="200" alt="After a mistake: the expected answer and why">
  <img src="docs/screenshots/error-log.png" width="200" alt="Error log: each kind of mistake, until it is mastered">
  <img src="docs/screenshots/sheets.png" width="200" alt="Grammar and vocabulary sheets, with their sources">
</p>

## What it does

Tinan follows a course of 17 chapters in 72 short lessons of 8 words at most, from the sounds of the language to holding a conversation. It has 94 grammar rules, 272 words and 944 exercises.

- **Learn.** Before practising, go through a lesson in sets of four words: discover each word, recognise it, pick it out, then type it. Then each rule, with its examples and one exercise. The words then join your daily reviews.
- **Daily session.** Flashcards, multiple choice, typed answers, forms to build and labels to place, with spaced review so words come back just before you forget them. **Free review**, at any time, brings back what you have not seen for the longest.
- **Vocabulary review.** Type the words you have learned: 12 words in a few minutes, every word in one go or several, or a challenge that ends at the first mistake, with your record.
- **It tracks your mistakes.** A wrong answer is never just "wrong". Tinan tells you what was expected and why, then files the mistake under one of 71 error patterns: lenition forgotten, infix in the wrong place, missing case ending… The pattern stays in your **error log** until you get it right three times in a row.
- **Free practice.** Pick chapters or lessons, an exercise type or a grammar topic (cases, infixes, lenition, numbers in base 8…).
- **Sheets and lexicon.** Every rule and word you have studied, with tables and examples.
- **Chapter tests** to pass each chapter, whenever you like, covering every word and rule of the chapter (mostly written), and **export** of your sheets and progress as Markdown.
- **Listen.** A link opens the word in the [Reykunyu](https://reykunyu.lu/) dictionary, which has recordings for many words, voiced by Plumps and tsyili.

## The course

| | Chapter | | Chapter |
| --- | --- | --- | --- |
| 1 | Sounds and greetings | 10 | Conversation |
| 2 | Introducing yourself | 11 | Want, can, must |
| 3 | Nouns: number and lenition | 12 | Complex sentences |
| 4 | Verbs: tense and aspect | 13 | Numbers in base 8 |
| 5 | Who does what: cases | 14 | Adverbs and negation |
| 6 | Describing: adjectives | 15 | Participles and the gerund |
| 7 | Where: adpositions | 16 | Honorific and colloquial registers |
| 8 | Asking questions | 17 | Talking about Na'vi, dialogues |
| 9 | Answering: fì-, tsa-, fra-, kaw- | | |

The whole course, interface and lessons, is available in English and French.

Each chapter also has its own page, readable without the app, with its rules, examples, words and a few exercises: [the course](https://merry-goblin.github.io/tinan-lenavi/en/) ([en français](https://merry-goblin.github.io/tinan-lenavi/fr/)) and [the lexicon](https://merry-goblin.github.io/tinan-lenavi/en/lexicon/) ([lexique](https://merry-goblin.github.io/tinan-lenavi/fr/lexique/)).

How much of Na'vi does that cover? About 8% of the official vocabulary (7.9%) and a little over half of the grammar in the reference grammar (56%), as measured on 30 November 2026. That is enough to build real sentences, but it is a starting point. See [COUVERTURE.md](COUVERTURE.md) (in French) for the details.

## Going further

Tinan is for practice: the sheets explain each rule, but they are not a full course. For complete lessons and people to talk with, see [LearnNavi](https://learnnavi.org/), with its forum and resources.

## Every rule is sourced

Na'vi has a careful community and an official source, so Tinan does not make anything up. Each rule lists its sources, each with a link. The main references are:

- [Horen Lì'fyayä leNa'vi](https://files.learnnavi.org/docs/horen-lenavi.pdf), the reference grammar;
- the [Concise Na'vi Dictionary](https://files.learnnavi.org/dicts/NaviPlainDictionary.pdf) from LearnNavi;
- [Na'viteri](https://naviteri.org/), Paul Frommer's blog.

Also used: *[Na'vi in a Nutshell](https://files.learnnavi.org/docs/Navi_in_a_Nutshell.pdf)*, Wikipedia and Wikibooks. Derived forms were checked with the [Reykunyu](https://reykunyu.lu/) conjugator.

The content was prepared with the help of Claude (Anthropic's AI), which was never used as a source.

## Thanks

Thanks to Talisì for a detailed review of all fourteen original lessons. Many of the corrections in the app come from that review.

## Found a mistake?

Please tell me. The **Report** button on any exercise or sheet opens a pre-filled [issue](https://github.com/merry-goblin/tinan-lenavi/issues) on this repository (you need a GitHub account, and the issue is public). Corrections from experienced speakers are very welcome.

## Your progress stays with you

Your progress is saved in your browser, on the device you use, and is never sent anywhere. It is not shared between devices, and it disappears if you clear the site's data. You can also erase it from Settings.

The fonts ship with the page. The only call to another site is [Umami](https://umami.is/), which counts visits. Umami was chosen because it respects your privacy: no cookies, no personal data collected, no tracking from one site to another, and the data is anonymized.

## Licences

This repository holds two kinds of work, each under its own licence.

| What | Licence | File |
| --- | --- | --- |
| **The code**: the HTML structure, CSS styles and JavaScript in `index.html` | MIT | [`LICENSE`](LICENSE) |
| **The learning content**: lessons, rules and their explanations, tables and examples, word meanings, exercises, their distractors and messages, error patterns. In `index.html`, it is the `window.__CONTENU` data block | CC BY-SA 4.0 | [`LICENSE-CONTENT`](LICENSE-CONTENT) |

To reuse the content:
- credit *Tinan leNa'vi*, by merry-goblin, linking to https://github.com/merry-goblin/tinan-lenavi;
- say what you changed;
- share the result under the same licence, CC BY-SA 4.0.

The code can be reused freely, keeping the MIT licence notice.

These licences do not cover:
- **the Na'vi language itself**: they cover how Tinan explains and practises it, not its words or its grammar;
- **the sources cited**, which keep their own terms. The Horen (William S. Annis, editor) is under CC BY-SA 4.0, which is one reason that licence was chosen for the content;
- **the fonts** Inter, Space Grotesk and Literata, in the `fonts` folder, under the SIL Open Font License 1.1 (`fonts/OFL-*.txt`).

## Not official

Tinan is a personal, non-commercial fan project. It is not affiliated with or endorsed by Disney, 20th Century Studios, Lightstorm Entertainment, Paul Frommer or LearnNavi. *Avatar* and related names belong to their owners.

## For maintenance

`index.html` is generated and is not edited by hand. It is the Tinan app preceded by its content (the `window.__CONTENU` block), with the sharing tags added at build time. The link preview image (`og-image.png`) and the screenshots in `docs/screenshots` are regenerated by a separate script. The course pages (`en/`, `fr/`, `pages.css`) and `sitemap.xml` are generated with `index.html`. The same code also runs inside Claude, where it uses the artifact's database. On its own, it uses the embedded content and keeps progress in the browser's `localStorage`, under `tinan/<path>` keys.

## Links

- [![Tinan leNa'vi | AlternativeTo](https://alternativeto.net/static/badges/badge-compact-color.svg)](https://alternativeto.net/software/tinan-lena-vi/?utm_source=badge&utm_medium=referral)

