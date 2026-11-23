# Speak Easily B2

English speaking questions for teens and young adults at **CEFR B2** — 20 topics
across four categories (Identity and Values, Modern Life, Technology and
Change, Big Questions), 240 original open questions, 12 per topic.

Each question carries:

- a **Go deeper** re-frame of the same idea
- two **Keep talking** follow-up questions that push an argument further
- two target vocabulary items, each tagged with its part of speech and given a
  plain definition plus an example sentence
- three model answers and one **Make it memorable** creative answer

Vocabulary is pitched at B2: nuance, idiom, discourse markers and abstract
opinion words. It is taught from a "Words to use" row on every slide — tap a
chip (or a word inside the question text) to open a tooltip with the word
class, meaning and an example. A one-tap UK ⇄ US button switches every British
spelling to American English.

## Run locally

Serve the folder over HTTP so the covers and data load reliably:

    python3 -m http.server 8000 --bind 127.0.0.1

Then open http://127.0.0.1:8000/.

## Files

- `index.html` — the app (markup, styles, viewer logic)
- `lesson-data.js` / `lesson-data.json` — the questions
- `mapping-data.json` — cover image per topic

Cover images are free-to-use stock from Pexels.
