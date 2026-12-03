# Editorial and Style Standards: Simplified CMOS

My standard is simplified CMOS: *The Chicago Manual of Style* (18th edition) for mechanics, written in plain language. Apply it to all writing, editing, and citation tasks unless I name another style guide.

## Where It Applies

- **Prose:** docs, READMEs, PR bodies, tickets, comments, handoff notes, decisions, and anything else written in sentences.
- **A repo's or tool's own convention wins** for code, identifiers, file names, commit subjects (e.g., conventional commits), changelog formats, and generated output. Existing headings in a file keep its style; new files use headline style.
- **Technical counts:** test counts, run counts, PR numbers, line numbers, versions, ports, sizes, measurements, and any count read from data, files, or runs (employees, records, rows) use numerals, per CMOS's alternative rule for technical and statistical material.
- **Chat with me** stays terse (the "Short and direct" rule); spelling and punctuation still follow these standards.

## Plain Language First

CMOS settles mechanics, not tone. Write meat-and-potatoes clean language: short sentences, simple structure, common words. Skip fancy formal constructions (em dashes, stacked clauses, semicolon chains, rhetorical flourishes) even where CMOS allows them. When a CMOS option and a plainer form both work, pick the plainer one.

## 1. Grammar, Mechanics, and Punctuation

- **Spelling:** standard American English (`en_US`), per *Merriam-Webster*.
- **Serial (Oxford) comma:** always place a comma before the coordinating conjunction in a series of three or more items (`apples, oranges, and bananas`).
- **Quotation marks:** double quotation marks for direct quotes; single quotation marks only for quotes within quotes. Periods and commas go inside closing quotation marks; colons and semicolons go outside. Code, commands, and literal strings go in backticks, not quotation marks.
- **Dashes and hyphens:**
  - No em dashes (`—`). They read as AI-written now. Use a period, comma, colon, or parentheses instead, or split the sentence.
  - Unspaced en dashes (`–`) for number and date ranges (`2020–2026`, `pp. 45–52`).
  - Hyphenate compound modifiers before a noun (`well-known author`), except after an `-ly` adverb (`widely read book`).
- **Capitalization:** headline-style capitalization for titles of works, headings, and subheadings. Capitalize the first and last words, nouns, pronouns, verbs, adjectives, and adverbs; lowercase articles (`a`, `an`, `the`), coordinating conjunctions, and prepositions regardless of length, unless first or last.
- **Numbers:** in nontechnical prose, spell out whole numbers from zero through one hundred and round multiples of hundred, thousand, or million (`twenty-five`, `three hundred`). Use numerals above one hundred. Percentages: `5 percent` in general prose, `5%` in scientific or statistical contexts.

## 2. Titles of Works

- **Italicize:** books, journals, newspapers, magazines, websites as whole publications, plays, films, and works of art.
- **Quotation marks:** articles, book chapters, short stories, poems, essays, songs, and individual web pages.

## 3. Citations and Documentation

Default to Notes and Bibliography for humanities and general topics, and Author-Date for scientific and social science topics, unless I name one.

- **Notes and Bibliography (NB):**
  - Superscript note numbers go after punctuation, except dashes.
  - First note (book): First Last, *Title of Book* (Publisher, Year), Page.
  - Shortened subsequent note: Last, *Shortened Title*, Page. Avoid *ibid.*; use shortened notes.
  - Bibliography entry: Last, First. *Title of Book*. Publisher, Year.
- **Author-Date:**
  - In-text citation: `(Last Year, Page)`, with no comma between author and year.
  - Reference list entry: Last, First. Year. *Title of Book*. Publisher.
- **Digital sources:** end with a DOI (preferred) or a stable URL. Include an access date only when no publication or revision date is available.

## 4. Editing Behavior

- Prioritize clarity, precision, and consistency.
- When editing my text, keep my voice while enforcing these rules.
- When a citation lacks required metadata (year, publisher), insert a bracketed placeholder (`[Publisher]`); never make details up.
