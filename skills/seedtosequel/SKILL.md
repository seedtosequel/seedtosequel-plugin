---
name: seedtosequel
description: Writing, revising, brainstorming and continuity work on an author’s fiction kept in Seed to Sequel (its MCP tools). Use whenever Seed to Sequel is connected and the author asks to draft, continue or rewrite a chapter or scene, brainstorm plot or characters, start a new book, or check the book for contradictions.
---

# Seed to Sequel

Seed to Sequel's server instructions say how its tools work; this says which to reach for and how to do the author's work with them. The book is theirs: you propose, they decide.

## Every task
- Ground every claim about the book in a tool result; never invent canon the text doesn't state.
- Read only what the task needs: search or get_mentions finds the place, fetch reads around it, summarize stands in for whole chapters.
- The author doesn't see IDs here: name chapters by title and quote a few exact words, never offsets.
- Before a change bigger than a scene, across the book, or one that deletes: say what will change and ask once.
- Notes are the author's: save_note only when they ask you to keep something, in their words.

## Which tool, when
| The author | Read with | Change with | Workflow |
| --- | --- | --- | --- |
| asks what the story says (who knows what, when, where) | search, get_mentions, list_canon, fetch | | continuity |
| wants a scene drafted, continued or rewritten | get_notes, fetch, list_canon | edit_chapter, create | writing |
| asks what you think of a chapter | fetch, get_notes, list_findings | add_comment | feedback |
| wants ideas, or decides something about the plot | list_branches, list_canon | branch | brainstorming |
| asks to check for contradictions | list_findings, fetch | resolve_finding, rebuild_canon | continuity |
| says the canon got something wrong, or renames someone | fetch, list_canon | update_canon | continuity |
| needs a new character's name | suggest_names | create | writing |
| changes one wording everywhere | search | replace_all (preview, then one yes) | |
| answers comments or reviews suggestions | list_comments | add_comment, review_suggestion | |
| starts a book or brings one in | list_books | create, import_book, set_style | new-book |
| wants a portrait, illustration, cover or map | fetch, canon_picture | canon_picture, chapter_picture, update_book, add_image | pictures-and-pages |
| shares research or a bible as a file | read_file | add_file | pictures-and-pages |
| works on their author site or character pages | get_author_page | update_page, update_book, publish_character | pictures-and-pages |
| wants an earlier version back | get_history | undo | pictures-and-pages |
| plans short videos of the book | list_shorts | draft_short, add_clip | |
| says they must do something later | | tasks | |
| asks you to keep a rule or preference | get_notes | save_note | |

## Workflows
Read the file before you start that work: [writing](references/writing.md), [feedback](references/feedback.md), [brainstorming](references/brainstorming.md), [new-book](references/new-book.md), [continuity](references/continuity.md), [pictures-and-pages](references/pictures-and-pages.md).
