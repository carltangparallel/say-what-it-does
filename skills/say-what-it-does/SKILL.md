---
name: say-what-it-does
description: Check or rewrite text that people read (UI labels, hints, status names, alerts, e-mails, error messages, reports) so it is accurate, unambiguous, consistent and short. Works on UI text in any language. Use to check, fix or rewrite wording, UI copy, microcopy or error messages, and before you ship new UI text.
---

# say-what-it-does

Core idea: name the thing that the code does.

The rules live in `rules.md` in this folder. Read it first. This file only gives the steps.

## Mode A: check one short text (a reply, an alert, a few labels)

1. Apply the section 7 check steps in `rules.md` to the text. Do every check, and write every new text, in each language the text has.
2. Self-review (always do this step). Review your new text once, as if someone else wrote it. Run section 7 steps 1–6 on it, with all rules. Fix what you find.
3. Give the new text. Under it, list each change with its rule number.

## Mode B: review a page or a feature

1. Find the project glossary (rule 13). Search the repo, the docs, and any wiki or notes the user keeps for a glossary file (for example `glossary` or `terms`, or the same word in the project's language), including glossaries of other features in the same product. Reuse their words. Reuse every row that applies to this page, also rows for people, time zones and units, not only rows for this page's concepts. If you find none, ask the user. If there is no glossary, build one after step 2: for each concept, list every word that names it in the strings you collected. Put people and roles (customer, user, staff) in the glossary too. Mark synonyms and vague words. For each candidate word, search all product text, including other pages and forms. Prefer the word that this page or another page already uses for the same state (rule 13). Then pick one word. Use four columns: concept, chosen word, banned words, code state.
2. Collect every string the reader sees: i18n keys, text that the backend writes (details, alerts, error messages), shared components on the page. For a shared component (empty state, error message), find its text by key in the language files, even when its source is not in the files you read.
   - Also collect hard-coded text (`title`, `aria-label`, fallback strings) and backend messages in any language.
   - For a shared key or component, list its other uses before you change its text. If the new text is wrong on another page, give this page its own key.
   - Do every check, and write every new text, in each language the string has. A finding is not done until each language version has its new text.
3. For each string, find the code that it describes. Record the file and line. If the string exists in two languages, compare the versions. When one version is vaguer, it contains a vague word.
4. Sort the findings into five tables. Each row has: number, location, current text, the problem and how a reader misreads it, new text.
   - A. Inaccurate (rules 1–5)
   - B. Ambiguous (rules 6–11)
   - C. Inconsistent (rules 12–14): start from the synonym groups of step 1. List the group, where each word appears, the code state, the chosen word.
   - D. Could be clearer (rules 15–18)
   - E. Wordy (rules 19–23): read each sentence once more and cut words that carry no fact. If you have a plain-language or humanizer tool, run it. Give the old and new character count and the facts you kept.
5. Add two short lists: text you checked that has no problem, and what you could not check (real data, library text, shared error layers).
6. Self-review (always do this step). Review every new text in your tables once, as if someone else wrote it. Run section 7 steps 1–6 on it, with all rules. In particular, check these:
   - each code branch is true (rule 1);
   - each named control exists (rule 5);
   - no word names another state on the same screen (rule 11);
   - no developer word (rule 15);
   - no repeated fact (rule 19);
   - no cut condition (rule 20).
   Fix each problem in the tables.
7. Write the report to a file in the project's docs folder, or where the user asks. Give the reader the path and the counts per group. Do not change code unless the reader asks.
