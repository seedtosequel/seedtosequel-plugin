# Seed to Sequel plugin

[Seed to Sequel](https://seedtosequel.com) is a writing studio for novels, series and web serials. It reads your chapters and keeps a story bible (a series bible across books) in sync with them: characters, places and facts, each tied to the chapter and paragraph that says it. This plugin connects your AI assistant to your Seed to Sequel books and teaches it to work with them: find where something was said, check a chapter for continuity errors against earlier ones, draft or revise a scene in your book's style, suggest character names that fit the book, brainstorm from your own canon and record the decisions, track ranks and stats in progression books, and import a manuscript. Every change to your text is a revision you can undo. It needs a free Seed to Sequel account.

## What it contains and what it sends
- **The Seed to Sequel connector**, a remote MCP server at `https://api.seedtosequel.com/mcp`. You sign in with your Seed to Sequel account (OAuth); the assistant reads and changes only the books in that account. Seed to Sequel receives only what the assistant passes to its tools (what to look up, the text it writes), not your conversation, and handles it as its [privacy policy](https://seedtosequel.com/privacy) says: your books are read only by Seed to Sequel's own model and by open-weight models that Cloudflare runs for Seed to Sequel on Workers AI, under terms that bar training on your text and keep it only while it is processed; they are never sent to the companies that made the models, and never used to train a model.
- **The Seed to Sequel skill** (`skills/seedtosequel`): instructions only, with a reference file per workflow. It runs no code and fetches nothing else.

## Answers another AI model writes
Your assistant writes its own answers. These tools hand part of the work to another model, and their descriptions say so:
- `summarize` (with write): DeepSeek V4.1 Flash, an open-weight model that Cloudflare runs on Workers AI, writes the chapter and book summaries.
- `suggest_names`: Seed to Sequel's code makes the names; Clef, Cloudflare's model on Workers AI, scores how well each fits the book.
- `import_book`, `rebuild_canon`: Seed to Sequel's own reading model, run in Seed to Sequel's Cloudflare account, reads the canon from the text; Clef reads the traits it states.
- `create` (a canon entry): Clef reads the traits the new entry's note states.
- `get_notes`, `set_style`: Clef reads the book's style the first time it is asked for.

## What the tools can do in your name
Besides reading your books and writing the drafts and suggestions you ask for:
- **Publish:** `publish_character`, `update_page` and `update_book` change the public author, series, book and character pages anyone with the address can read, and `update_page` can connect a domain you own to them.
- **Send:** on a book shared with others, `add_comment` emails the people a comment names or answers, and suggestions from `edit_chapter` email the people who review them; a book nobody shares sends nothing.
- **Delete:** `delete` moves books and chapters to the trash (restorable for 30 days) and removes canon entries (an entry read from the text can be restored; one you created is deleted for good); `canon_picture` and `chapter_picture` delete a picture for good.
- **Overwrite:** `edit_chapter`, `replace_all`, `resolve_finding` and `undo` change chapter text, and each change is a revision you can undo. `save_note`, `branch`, `update_ranks`, `update_canon`, `update_book`, `update_page` and `publish_character` replace or clear what they set (notes, decisions, ranks, entry details, covers, page fields, a published character page), with no undo history.
- **Spend:** The tools in the list above that use another model draw on your Seed to Sequel AI allowance, then on any top-up you bought. Nothing else is charged.
- **Never:** No tool makes a payment, changes who can see or edit a book, or makes images, video or audio.

## Install
| App | Install |
| --- | --- |
| Claude (web, desktop) | Customize → Plugins → Add → Add marketplace → `seedtosequel/seedtosequel-plugin`, then install Seed to Sequel |
| Claude Code | `/plugin marketplace add seedtosequel/seedtosequel-plugin`, then `/plugin install seedtosequel@seedtosequel` |
| Codex, ChatGPT desktop | `codex plugin marketplace add seedtosequel/seedtosequel-plugin`, then install Seed to Sequel from Plugins |
| VS Code | [Install](https://vscode.dev/redirect?url=vscode%3A%2F%2Fchat-plugin%2Finstall%3Fsource%3Dseedtosequel%252Fseedtosequel-plugin%26plugin%3Dseedtosequel), or Chat: Install Plugin from Source → `https://github.com/seedtosequel/seedtosequel-plugin` |
| Copilot CLI | `copilot plugin install seedtosequel/seedtosequel-plugin` |
| Cursor | `cursor-agent plugin marketplace add https://github.com/seedtosequel/seedtosequel-plugin`, then `/plugin` → Seed to Sequel |
| Gemini CLI | `gemini extensions install https://github.com/seedtosequel/seedtosequel-plugin` |
| Anything else | Add the connector `https://api.seedtosequel.com/mcp` and copy `skills/seedtosequel` into the app's skills folder |

Then sign in to Seed to Sequel when your app asks, and try: "What does my main character know about the stolen letter by the end of chapter 12?", "Check chapter 14 for contradictions with earlier chapters." or "Draft the next scene of chapter 9 in my book's style."

Setup per app, what each permission allows, every tool and what your assistant sends: [https://seedtosequel.com/connect/](https://seedtosequel.com/connect/).

## Support
Write to [authors@seedtosequel.com](mailto:authors@seedtosequel.com). If the assistant can't reach your books, remove the connector, add it again and sign in.

[Privacy](https://seedtosequel.com/privacy) · [Terms](https://seedtosequel.com/terms) · MIT licence. Generated from Seed to Sequel's own repo: changes made here are overwritten.
