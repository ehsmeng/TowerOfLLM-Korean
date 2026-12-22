# TowerOfLLM — Korean

This is an experiment by Marcus Engene to solve his own problem: learning
languages efficiently.

The most common Korean word forms, taught one at a time in frequency order,
each with short example sentences, English translations, grammar notes and an
audio file. Every sentence uses only words you have already met (an "n+1"
course), so you can read and listen from the first page. Both casual and
polite Korean are taught, and every sentence says which one it is.

> **Status: in progress.** The first 250 words have their entries, book
> and audio. Further books of 250 words may follow. The word list ([`json/words.json`](json/words.json)) already ranks 5,000 forms
> in learning order.

- **Book:** `first 250 korean words.pdf` — the course as one printable PDF,
  with a romanization for every word and polite sentences marked.
- **Audio:** `audio/` — one mp3 per word: the word, then each example
  sentence in Korean followed by its English translation.
- **Data:** [`json/`](json) — the same content as structured JSON, for apps,
  flashcard decks or your own tools.

This repo holds only the finished course. The tools that build it live in the
hub repo, [TowerOfLLM](https://github.com/ehsmeng/TowerOfLLM).

## How the course works

- **Each verb form is its own word.** `있어`, `있어요` and `있습니다` (all *there
  is / have*) are separate entries, because that is how you meet them in real
  Korean.
- **Particles are words of their own.** `은`/`는`, `이`/`가`, `을`/`를`, `에`
  and the rest are written joined to the word before them; the course teaches
  each once. So are the forms of *to be* that follow a noun (`이에요`, `예요`,
  `야`) and the plural `들`. `학생이에요` ("is a student") is `학생` + `이에요`.
- **Contractions stay whole.** `난` (`나` + `는`), `그건` ("that", as a topic)
  and `뭘` ("what", as an object) are entries, and so are `내가` ("I") and
  `누가` ("who"), where the pronoun changes its shape.
- **Casual and polite.** Korean marks the relationship between speakers in the
  verb: `있어` to a friend, `있어요` to a stranger. Words that are casual or
  polite by themselves are marked in the data (`"register"`).
- **Frequency order, lightly adjusted.** Words come in the order of how often
  they appear in Korean film and TV subtitles, with small moves (at most 50
  places) so that useful sentences are possible early.
- **Known words only.** A sentence in entry N uses only words 1 to N. The rare
  exceptions are marked in the data (`"ahead": true`).
- **Grammar when it first appears.** When a sentence first uses a new grammar
  point, a short note explains it.

## Files

Every word has a five-digit learning-order number and keeps it everywhere:

```
first 250 korean words.pdf    the book
audio/00001 <word>.mp3        word 1, audio
json/entries/00001 <word>.json  word 1, text: meanings, sentences, translations, notes
json/timings/00001 <word>.json  word 1, when each line of its mp3 starts and ends (for apps)
...
json/words.json               the word list in learning order (with frequency data)
json/grammar.json             the grammar notes, each tied to the entry that introduces it
```

- The number sorts the files into learning order, so `00001` is the first word
  to learn.
- An mp3 and its JSON always share the same name.
- Filenames keep the Korean word and are UTF-8, NFC.
- The JSON field names are documented in the hub's
  [`docs/format.md`](https://github.com/ehsmeng/TowerOfLLM/blob/main/docs/format.md).

## How it is made

The word counts come from Korean film and TV subtitles (titles from 2010 on),
split into words automatically with the Kiwi analyzer. Many of the subtitles
are translations of foreign films, so words from crime and war stories rank
higher than in daily life; names are removed. The sentences, translations and
notes are written by an LLM (Claude) and checked by script against the
known-words rule. Mistakes can still slip through: corrections are welcome as
issues on the [hub repo](https://github.com/ehsmeng/TowerOfLLM/issues).

## Licence and credits

- **Course content** (the PDF, audio and JSON in this repo) is licensed under
  [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/);
  full text in [LICENSE](LICENSE).
  You may share and adapt it, also commercially, as long as you give credit,
  e.g. "TowerOfLLM Korean course, https://github.com/ehsmeng/TowerOfLLM-Korean,
  CC BY 4.0".
- **Word frequencies** are derived from the OpenSubtitles v2024 corpus in
  [OPUS](https://opus.nlpl.eu), made from subtitles on
  [OpenSubtitles.org](http://www.opensubtitles.org/). See P. Lison and
  J. Tiedemann, 2016, *OpenSubtitles2016: Extracting Large Parallel Corpora
  from Movie and TV Subtitles*, LREC 2016. Only word counts were used;
  no subtitle files are in this repo.
  The course sentences were written by an LLM (Claude). Some, especially short
  ones, may coincide with sentences that already exist, in
  subtitles or elsewhere.
- **Word splitting** used [Kiwi](https://github.com/bab2min/kiwipiepy)
  (Apache License 2.0).
- **Audio voice:** synthetic speech made with Chatterbox Multilingual; the
  Korean voice is based on recordings from
  [Google FLEURS](https://huggingface.co/datasets/google/fleurs), licensed
  under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **The audio is synthetic.** No person recorded this course: the Korean voice
  was made by imitating a short reference recording of a real speaker
  (credited above), and the English lines use Chatterbox's built-in voice. No
  speaker endorses this project or is affiliated with it.
- The tools that generate the course are MIT-licensed, in
  [TowerOfLLM](https://github.com/ehsmeng/TowerOfLLM).
