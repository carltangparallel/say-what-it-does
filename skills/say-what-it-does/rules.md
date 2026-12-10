# Wording rules

Scope: all text that people read, in any language.
- Product text: UI labels, hints, detail text, status names, alerts, e-mails, error messages that reach a page, operation logs, messages to customers.
- Text for your team: replies, reports, tickets, handoffs.
- An alert, log or message that operations or support staff read is product text. Team text is only text for the people who build the system.
- Check operation logs with every rule, not only rule 12. A log line that says "succeeded" must be true for that branch.
  - Bad: "Manual renewal succeeded", when the system only records a renewal that a librarian did by phone. Good: "Manual renewal recorded".

## 1. Accuracy

1. Name the thing that the code does. Do not use a stronger, weaker or vaguer word.
   - Bad: "Ban member" (the code sets `borrowing_paused = true`, and a librarian can undo it).
   - Good: "Pause borrowing".
   - Find every code branch that shows the text. The text must be true for each branch. If one message serves two causes, name both.
   - Bad: "This card belongs to another member" (also shown when no card has that number). Good: "No card has this number, or it belongs to another member."
   - A label or placeholder whose meaning changes with another control must be true for each option. An example is a field that is required for one option and optional for another. Name the difference in the label or in the option.
   - Bad: label "Reason", required when the waiver type is Other and optional for the other types. Good: "Reason (required for Other)".
2. For a temporary state, give the duration.
   - Bad: "Borrowing paused".
   - Good: "Borrowing paused for 14 days".
   - Use the largest whole unit of minutes, hours or days: "Snoozed for 2 hours", not "Snoozed for 120 minutes".
   - When the duration is a setting and the text is fixed (a label), write "temporarily". Give the number in the text that reads the setting.
   - Good: label "Borrowing temporarily paused". Detail "Borrowing paused for 14 days".
   - Write "temporarily" only when the text gives no duration. With a duration, "paused for 14 days" is enough. In the glossary, use the plain verb ("pause"), not "temporarily pause".
3. For each amount, say which amount: list price, sale price or amount paid. For a sum, say "total".
   - Bad: "Price at least $20" (the field holds the list price).
   - Good: "List price at least $20".
   - Do not use a size word (large, high, small) alone. Name the amount and its threshold, or point to the place where the threshold shows.
   - Bad: "Large fines". Good: "Fines over $20".
4. For a percent, say the base.
   - Good: "25% off (25% of the list price)".
5. A hint names only controls that exist on the screen.
   - Bad: "Try another tag", on a to-do list that has no tags.
   - Good: "No tasks yet. Tap New task to add one."
   - When the text points the reader to a field, use the label that the field has on that surface. The glossary names the concept; another surface can label it differently.
   - Bad: "See the loan note", in an e-mail that labels that field "Details". Good: "See Details below."
   - When the text names a menu path, compare each step with the menu label in the same language.
   - Before you send the reader to a control, check that the control works for this case.
   - Bad: "Go to Holds and choose Cancel hold", for a hold that the Holds page cannot cancel.

## 2. No ambiguity

6. For each limit, say if it counts the current action (this loan, this booking). Say if the reader must pass one limit or all limits.
   - Bad: "4 books, limit 5".
   - Good: "4 books on loan. You can borrow 1 more (limit 5, this one included)."
   - Bad: "Limit 8 books, deposit $200".
   - Good: "Up to 8 books or $200 total deposit, whichever comes first."
   - Write every limit in one form on every surface: "limit N (this one included)" or "limit N (this one excluded)". Do not mix "limit N" with "blocked at N".
   - Bad: "limit 5" in one message and "blocked at 5" in another.
   - Good: "3 books on loan (this one excluded), limit 5" in both.
   - Count the current action only when it belongs to the counted set. A loan request is not a loan yet, so write "this one excluded".
   - Bad: "6 books on loan (this one included), limit 5", for a request that is not a loan yet. Good: "5 books on loan (this one excluded), limit 5".
7. When the reader will count the records again, say which records count.
   - Good: "Loans in the last 30 days (this loan included, renewals excluded)".
8. Each time on screen shows its time zone. "Today" means a calendar day in a named zone. Write a rolling window as "in the last N minutes" or "in the last N hours". Do not use "today" or "daily" for a rolling window.
   - Bad: "3 tasks done today", when the code counts the last 24 hours.
   - Good: "3 tasks done in the last 24 hours".
   - Show the zone once per screen, for example in the column header: "Time (UTC)". Then "today" on that screen needs no zone.
9. Put a noun before a bare number when the number can read as a count.
   - Bad: "Book 12".
   - Good: "Book ID 12".
10. A status name gives the result, not an action. Do not use a word that the system also uses for its own actions, such as "process" or "flag".
    - Bad: "Unchecked / Flagged", for a returned book.
    - Good: "To check / Damaged / OK".
    - A column that also shows "to check" is a status column. Call it "Check status", not "Check result".
11. Do not use a word that means a different thing in the same domain.
    - Bad: "Return", for a refund where the customer keeps the goods ("return" means the goods come back). Good: "Refund only".
    - Bad: "Member", for a staff login, when "member" means a customer. Good: "Staff account".

## 3. Consistency

12. Use one word for one concept on every surface: the page, other pages, alerts, operation logs, messages to customers.
13. Each project keeps a glossary with four columns: concept, chosen word, banned words, code state. New text uses the glossary. Add a new concept to the glossary before you use it. The project picks the place, for example `docs/glossary.md`.
    - Example row: borrowing stopped for a time | "Pause borrowing" | "Ban", "Block" | `borrowing_paused = true`
    - Before you pick a word, search all product text for each candidate, including other pages and forms. Prefer the word that another page already uses for the same state, unless this page already has its own word (see below).
    - Before you pick a word, also search other pages for the same word used for a different state. If another page uses it for another state, pick another word (rule 11).
    - Bad: "Processing" for a refund in progress, when the orders page uses "Processing" for an order being packed.
    - If this page already uses a word for the concept, keep it unless a rule rejects it. Use another page's word when the text sends the reader to that page.
    - A word that staff already see in logs and in the old system can stay if the glossary lists it. Rule 15 does not ban it then. Example: "API renewal" for a renewal that the system sends to a partner library, when the loan log and the old system also say "API renewal".
14. Use one counting word for each entity. Show actual values and limits in the same number format.
    - Two counting words for one kind of record name one entity. Check the data: if one row is one copy of a book, use one word for it everywhere.
    - Bad: "3 copies on loan, limit 6 books" (the page counts the same thing as copies and as books).
    - Bad: "Spent $1,250.00 of $2k".
    - Good: "3 books on loan, limit 6 books". "Spent $1,250 of $2,000".
    - Some languages put a measure word (a counter word) between the number and the noun, for example Chinese and Japanese. A measure word is a counting word. Use one measure word for each entity on every surface, shared components included, such as the pager's "N total".

## 4. No developer words in product text

15. Product text does not show enum values, table names, field names, hashes or internal states.
    - Bad: "archived", "loan_record", "`due_date must not be null`", "Flush cache".
    - Good: "Deactivated", "Loan history", "Choose a due date", "Refresh".
16. An error message that can reach a user uses the words of the page, not code identifiers.
17. Text for your team can use code names, paths and IDs. Give the plain meaning first. Then give the code name. An alert for operations or support staff is product text (see Scope), not team text.

## 5. Edge values

18. For zero or a special case, write what it means.
    - Bad: "Cleared 0 reminders".
    - Good: "No reminders were waiting".
    - Good: add "Borrowing was already paused" when the action changed nothing.
    - A dash, a blank or a joined value is text too. Check a value template (for example `{name}/{id}`) with each part empty.
    - Bad: "/M102", when the member has no name. Good: "— (M102)".
    - For an empty list, say whether it is empty or failed to load.
    - Bad: "—" for a loan history that is empty or failed to load. Good: "No loans yet" or "Could not load the loan history".

## 6. Brevity

19. Remove words that repeat what the screen or the context already shows.
    - Bad: "Edit this task" (the dialog already shows the task).
    - Good: "Edit".
20. Do not cut a condition that the reader needs to decide. Text that follows rules 6 and 7 can be longer than the original.
21. Use the punctuation and number style of the text's language. Use one style on every surface.
    - Bad: "Due: 12/03" on one page and "Due 3 Dec" on another.
    - Good: "Due: Dec 3" on every page.
22. Alert text gives three things: the cause, the action that the system did, and how to undo it or what to check.
    - Good: "Member A102 has 2 books overdue by more than 21 days. Borrowing is paused for 14 days. You can resume it early on the member page."
    - This rule also applies to a remark, note or status detail that asks staff to act. Say what to do for each result of the check.
    - Bad: "Payment result unknown. Check the card terminal." Good: "Payment result unknown. Check the card terminal. Paid: choose Mark as paid. Not paid: choose Cancel fine."
23. A report for your team starts with the conclusion or the decision the reader must make. Then give the facts the reader needs. Then say what you did not check. No filler, no restated question, no sales words.

## 7. Check steps

When you add or change text that people read:
1. Find the code or the fact that the text describes. Compare the words with it (rules 1–11). If the text exists in two languages, compare the versions. When one version is vaguer, it contains a vague word.
   - If you cannot find the code for a claim, search the other product text for the same claim.
   - If you still cannot verify the claim, leave it out of the new text and list it under "not checked". Do not copy an unverified claim into new text.
2. Check each term against the project glossary (rules 12–14). If the concept is new, add it to the glossary first. Then check your own new text:
   - List every word in it that is not in the glossary, and every size word (rule 3). A word that you add in a fix is a new term.
   - Go through the new text word by word. List every noun, verb and status word that is not a glossary row. Do not list only the words you think are new.
   - Fix each listed word, or add it to the glossary.
   - For each concept, put all your new texts side by side: button, confirm, done message, error, log, and the opposite action (for example pause and resume). Use one verb and one form for all of them.
3. Compare the language versions of each new text. Each version names the same thing and gives the same facts.
4. Search product text for developer words (rules 15–17).
5. Check zero and special cases (rule 18).
6. Cut for brevity. Read each sentence once more and cut words that carry no fact. If you have a plain-language or humanizer tool, run it. Keep every condition from step 1 (rules 19–23).
7. Self-review (always do this step). Review your new text once, as if someone else wrote it. Run steps 1–6 on it, with all rules. Fix what you find. Then give the text.
