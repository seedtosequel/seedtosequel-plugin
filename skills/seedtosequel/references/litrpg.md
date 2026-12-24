# LitRPG and progression systems

Read this beside writing.md for a chapter, continuity.md for a check, or brainstorming.md for a system.

## Finding the numbers
- get_ranks as of the chapter before, with subject for whoever acts. Its history also lists later chapters: use nothing past your place.
- It knows, and checks, only recorded values. Where it has none, search the text for the last status window and what changed since. A stat a window leaves out is not shown, not zero.

## Recording them
- update_ranks only once the text is in the book, not while it waits as a suggestion. When a check finds slips, let the author settle each one first; never record a number you know is wrong.
- A gain or cost is a `change` ("+3"); what a window says is a `state`.
- A buff is one `change` with `until_chapter`. Don't also record the boosted number a window shows: it is then reported as an error.
- Skills, classes and items go in a `list` track, never a label. Each one is a canon entry first (if the text hasn't made one, create it: a skill or class has kind lore); then `item` names it, with the value "gained", "lost" or "evolved → the new entry".
- Formulas take + - * /, parentheses, min, max, floor, ceil, round and abs. There are no powers: a rule such as "doubles every level" stays a plain number track, so say it won't be checked.
- `tracks` replaces the whole list: send back every line get_ranks prints, plus your change. Ladders run lowest first, even when their numbers count down (Sequence 9 before 8).

## Building a system with the author
- Their rules are theirs: show the sums and what breaks, then ask; never adjust a rule or formula yourself.
- Light or number-heavy, one ladder or several, familiar or new: all work. Show the ways, don't steer. An overpowered hero or huge numbers are taste, not faults.
- To make one stand out, change one thing and follow it through: what earns power, what using it costs, who runs it, who it is unfair to.
- Rank names should show their order: a scale readers know (bronze, silver, gold), one image that grows (candle, torch, bonfire), or a number beside the name. Check each against the others for lookalikes and for a word that already means something else in the book. Never rename or reorder their ladder unasked.
