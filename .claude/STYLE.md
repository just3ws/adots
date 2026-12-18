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

## 5. Writing for a Reader

This is guidance toward more humane text, not a rulebook. The rules above still come first. Agent prose is rarely too wordy. It's usually too compressed, like notes the writer kept for themselves. Write for a smart colleague who hasn't seen the code, reads once, top to bottom, and won't look anything up. Who that reader is changes with the text: a ticket comment may reach someone who never sees the diff, while a reviewer reading a PR's change list has it open.

**Habits worth breaking:**

- **Arrows and symbols in place of verbs.** "X → Y" doesn't say whether X causes Y, comes before it, or becomes it. Write the verb. Chat with me stays terse ("Short and direct").
- **Code names in place of what the reader sees.** Describe the page, the button, the rule, or the deadline. Name code when the reader needs to find it, and say what it is the first time.
- **Abbreviations and dropped words.** Write "address," not "addr." Keep the small words that carry the logic: "the," "because," "so," and "but." Cut whole sentences, not the words that hold one together.
- **Important facts tucked away.** Parentheses are for asides. A fact that matters gets its own sentence.
- **Labels in place of sentences.** "Fix:" mid-paragraph leaves the reader to finish the thought. Headings and commit trailers are labels by convention, and that's fine.
- **Facts without reasons.** Say why, so the reader can trust the point and apply it to the next case.
- **An explanation chopped into bullets.** A list suits parallel items (files, steps, options). Cause and effect reads better as a paragraph.

**Habits worth keeping:** lead with the claim, then the detail. One point a sentence. Go in order: the claim, the reason, the consequence. One concrete case beats a general rule. Before a code sample, say what to look for, and don't repeat it after.

**A last read:** read it once as the person who'll get it. Could they say the main point back? Did an arrow, slash, or label stand in for a sentence? Does each decision say why?

**Links:** everything that can be linked is linked, every mention, not only the first. A PR, a ticket, or a commit is a link. In a PR body or a comment, so is code: existing code at its line on a pinned commit of the main branch (a branch name moves; a commit doesn't), the PR's own code at its head commit, and a library or test helper at its docs. Text posted on GitHub can stay `#123` and a bare commit hash, since GitHub links them; anywhere else, write the full link. After a rebase, recheck the commit links already posted, since the old hashes are gone. Commands and commit messages stay plain.

**Commits.** The repo's own convention wins. Otherwise: a subject of about 50 characters, never past 72, in the imperative ("Add the check," not "Added"), with no period. It finishes "If applied, this commit will …" Then a blank line and a body wrapped at 72 that says what changed and why. The diff shows how. Never "Fix bug" or "WIP" alone. A subject that's hard to write may mean two changes. (Tim Pope, "A Note About Git Commit Messages," *tbaggery*, April 19, 2008, https://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html; Chris Beams, "How to Write a Git Commit Message," August 31, 2014, https://cbea.ms/git-commit/.)

**Pull requests.** The repo's template comes first. The first lines carry the most weight: someone skimming a list should know what the PR does and why. The problem is told in the product's words, for a reader without the diff. The change list is for the reviewer with the diff open, so file and class names belong there. When a link may not open for every reader, say in a sentence what it shows. Reread the body against the final diff before asking for review and again before the merge. (Google, "Writing Good CL Descriptions," *Google Engineering Practices Documentation*, https://google.github.io/eng-practices/review/developer/cl-descriptions.html.)

**Review replies** are talk: take the point, give the reasoning, and leave the door open.
