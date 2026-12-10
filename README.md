# say-what-it-does

An Agent Skill that checks or rewrites text people read: UI labels, hints, status names, alerts, e-mails, error messages and reports. It makes the text accurate, unambiguous, consistent and short. It works on UI text in any language.

## The problem

- Labels say more or less than the code does. "Banned" shows when the code pauses for 14 days and an admin can undo it, so users and support staff act on a false belief.
- Readers cannot check limits and counts. Does "limit 4" include this one? Is it one limit or all? Each doubt becomes a support ticket.
- The same thing has three names across pages, alerts and e-mails.
- Developer words leak into the UI: enum values, field names, raw error text.
- Zero and "nothing changed" results read like failures or successes, for example "Cleared 0 reminders".
- AI agents and developers write wordy reports that bury the decision.

This skill makes the agent read the code first, then write the words.

## Core idea

Name the thing the code does.

The rules are in [skills/say-what-it-does/rules.md](skills/say-what-it-does/rules.md).

## Install

Any agent that the [`skills` CLI](https://github.com/vercel-labs/skills) supports:

```sh
npx skills add carltangparallel/say-what-it-does --skill say-what-it-does
```

Claude Code plugin, inside a Claude Code session:

```
/plugin marketplace add carltangparallel/say-what-it-does
/plugin install say-what-it-does@say-what-it-does
```

On Claude Code 2.1.275 or later, one command does both steps:

```
/plugin install say-what-it-does --marketplace carltangparallel/say-what-it-does
```

Manual copy. The skill is the folder `skills/say-what-it-does/` (`SKILL.md` plus `rules.md`). For Claude Code, for all projects:

```sh
git clone https://github.com/carltangparallel/say-what-it-does.git
cp -r say-what-it-does/skills/say-what-it-does ~/.claude/skills/
```

For one project, copy the folder to `<project>/.claude/skills/` instead. For other agents that read `SKILL.md` files, copy the same folder into that agent's skills directory.

## Use

Ask the agent to check some text, or say "review the wording of this page".
- Short text: the agent returns the new text and lists each change with its rule number.
- A page or a feature: the agent writes a report in five groups (inaccurate, ambiguous, inconsistent, could be clearer, wordy) with file and line for each string.

A language model runs the checks, so two runs on the same text can give different results. The skill reviews its own rewrites once before it reports.

## Example

A library app shows this alert when a member has books overdue by more than 21 days:

Before:

> Member banned.

The code sets `borrowing_paused = true` for 14 days, and a librarian can undo it.

After:

> Member A102 has 2 books overdue by more than 21 days. Borrowing is paused for 14 days. You can resume it early on the member page.

Changes: the word matches the code (rule 1), the pause has a duration (rule 2), and the alert gives the cause, the action and the undo (rule 22).

## License

MIT. See [LICENSE](LICENSE).
