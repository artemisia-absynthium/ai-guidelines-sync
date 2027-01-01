---
description: Every user-facing string uses the agreement forms the platform offers, in every language the app ships, never a slash form; numbers, dates, sizes and units come from the platform's formatters as they are; a label that does not fit shrinks with a line limit
---

# Localized strings — the platform's agreement forms, formatters and scaling

## Agreement: every form the language needs

- A string that changes with a count, a gender or a device uses the platform's own mechanism for it:
  plural categories, grammatical gender, device variations.
- **Every language the app ships has its own set of forms.** One language needs two plural
  categories, another needs six. The source language's set is never copied onto the others.
- **Never a slash or bracket form** ("second/s", "item(s)"). It shows the user a choice the app
  should have made.
- When the gender is not known, the sentence is phrased so that it needs none.
- A sentence is never assembled in code from translated pieces: agreement and word order cross them.

## Numbers, dates, sizes and units: the platform's formatters

Every one of them goes through the platform's formatter, in the user's locale. Its output is not
reworded by hand, even when it looks odd. If another form is wanted, it comes from an option the
formatter offers; if there is none, the output stays.

## Fit: the text shrinks, within a line limit

A label that can wrap or truncate badly gets the platform's text scaling: a minimum size and a line
limit. The translation is not shortened to fit, and no font size is set by hand for one language.
Text meant to be read in full, such as a paragraph, wraps instead. Check the longest translation at
the largest text size the app supports.

## Before naming an API

Read its current documentation; never name one from memory. These APIs differ by platform and by
version.

**Why (owner, 2027-01-01):** a screen showed "secondo/i" for a count, under a heading that wrapped.
A review then proposed replacing the system formatter's "Zero KB" with a hand-written "0 KB".
