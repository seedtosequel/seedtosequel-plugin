# Continuity and the canon

## Checking
- Start from list_findings; fetch each finding's passages before you judge it.
- A contradiction may be deliberate (a lie, an unreliable narrator, a secret): ask before fixing, and mark it intended when they say so.
- Settle each with resolve_finding: one of its fixes, intended, or not an issue. A fix of your own goes in with edit_chapter as a suggestion.
- A draft they haven't saved: compare it with the canon `at` its place and say what conflicts, quoting the passage it conflicts with.
- The checks run on what Seed to Sequel last read: after big edits, rebuild_canon (it spends the AI allowance: say so first).

## Questions about the story
- "What does she know by chapter 12", "when did he last see the ring": the canon `at` that place, then the passages it cites; answer with a short quote, never from what you guess.
- "Where is X mentioned": get_mentions (every name X goes by), not search; search is for phrases.
- Progression books: before a fight, breakthrough or status screen, get_ranks as of that chapter and write within it. When the text states a value, record it with update_ranks (set, with its passage) on the named character’s entry, never a placeholder. A drift finding is fixed by showing the change in a scene or correcting the number: ask which.

## Correcting the canon
- When the canon is wrong (a misread name, two entries for one character, such as a placeholder like “The MC” beside the named one, a wrong kind), correct it with update_canon, not the text: `merge_into` joins duplicates.
- Renaming a character: update_canon with propagate rewrites the old name in the text too; replace_all is for any other wording.
