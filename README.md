# Naturalization Drill

A study app for the **2025 USCIS naturalization civics test** — the 128-question
version, which applies to Form N-400 filed on or after 20 October 2025.

**[Open the app](https://rikkitissier.github.io/naturalization-drill/)**

On a phone, use your browser's *Add to Home Screen* to install it. It works
offline after the first load.

## What it does

Two ways to practise:

- **Flashcards** — spaced repetition over all 128 questions (Leitner boxes), 20
  per sitting. The question is read aloud, you answer out loud, flip the card, and
  grade yourself. No typing. There is deliberately no multiple choice: the real
  test is oral and gives you no options to pick from.
- **Exam** — a mock test following the actual stop rule (the officer stops at 12
  correct or 9 incorrect). You type your answers and they are matched on meaning,
  not exact strings: spelling slips, missing apostrophes, extra words and partial
  phrasings all pass. Questions that ask you to name several things require that
  many distinct answers. Every call can be overridden.

Plus:

- **A real readiness estimate.** Every load runs 4,000 simulated tests (20
  questions drawn from the 128, 12 needed to pass) using your per-question
  confidence, and reports how many you'd pass.
- **English reading and writing drills** built from the official USCIS vocabulary
  lists.
- **Separate profiles**, each stored locally in that browser. Nothing is uploaded.

## Sources

Questions and answers are reproduced verbatim from USCIS
[M-1778 (09/25)](https://www.uscis.gov/sites/default/files/document/questions-and-answers/2025-Civics-Test-128-Questions-and-Answers.pdf),
retrieved 28 August 2026, and spliced in by a build script rather than retyped.

English sentences are **not** official — USCIS publishes the reading and writing
*vocabulary lists*, not the test sentences. Every sentence here is checked
programmatically to use only words from those lists.

Four answers (President, Vice President, Speaker, Chief Justice) change with
elections and appointments. They are marked in the app with the date they were
correct. Re-check them at
[uscis.gov/citizenship/testupdates](https://www.uscis.gov/citizenship/testupdates)
before an interview.

## Privacy

No accounts, no analytics, no network calls except Google Fonts. Your answers,
progress and interview date stay in your own browser's local storage.

## Disclaimer

An unofficial study aid. Not legal advice, and not affiliated with or endorsed by
USCIS or any government agency.
