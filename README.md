# Seed to Sequel plugin

[Seed to Sequel](https://seedtosequel.com/?s=k7) is a writing studio for novels, series and web serials. It reads your chapters and keeps a story bible (a series bible across books) in sync with them: characters, places and facts, each tied to the chapter and paragraph that says it. This plugin connects your AI assistant to your Seed to Sequel books and teaches it to work with them: find where something was said, check a chapter for continuity errors against earlier ones, draft or revise a scene in your book's style, suggest character names that fit the book, brainstorm from your own canon and record the decisions, track ranks and stats in progression books, and import a manuscript. Every change to your text is a revision you can undo. It needs a free Seed to Sequel account.

## What the server's tools can do in your name: send, publish, delete, pay, change access
Beyond reading your books and writing the drafts and suggestions you ask for:
- **Send:** On a book you share with others, `add_comment` emails the people a comment names or answers, and a suggestion from `edit_chapter` emails the people who review suggestions. On a book nobody shares, no tool sends anything. No tool sends email, messages or posts anywhere else.
- **Publish:** `publish_character` publishes (or unpublishes) a character page in a book’s reader companion. `update_page` and `update_book` change your public author, series and book pages, and `update_page` can connect a domain you own to them. Anyone with the address can read what is published.
- **Delete:** `delete` moves a book or chapter to the trash (restorable for 30 days) and removes a canon entry (one read from the text can be restored; one you created is deleted for good). `canon_picture` and `chapter_picture` delete a picture for good. `save_note`, `branch`, `update_ranks`, `update_canon`, `set_style`, `update_book`, `update_page` and `publish_character` can replace or clear what they set (notes, decisions, ranks, entry details, a book’s style, covers, page fields), with no undo history. `edit_chapter`, `replace_all`, `resolve_finding`, `review_suggestion`, `update_canon` (a rename with propagate) and `undo` change chapter text, and each change is a revision you can undo.
- **Pay:** No tool makes a payment or buys anything. The tools listed under “Answers another AI model writes” use your Seed to Sequel AI allowance, then any top-up you already bought.
- **Change access:** `update_page` and `update_book` (their `public` setting) and `publish_character` decide whether your pages and character pages are public. No tool shares a book, invites anyone, or changes who can read or edit your books.

## What it contains and what it sends
- **The Seed to Sequel connector**, a remote MCP server at `https://api.seedtosequel.com/mcp`. You sign in with your Seed to Sequel account (OAuth); the assistant reads and changes only the books in that account. Seed to Sequel receives only what the assistant passes to its tools (what to look up, the text it writes), not your conversation, and handles it as its [privacy policy](https://seedtosequel.com/privacy/) says: your books are read only by Seed to Sequel's own model and by open-weight models that Cloudflare runs for Seed to Sequel on Workers AI, under terms that bar training on your text and keep it only while it is processed; they are never sent to the companies that made the models, and never used to train a model.
- **The Seed to Sequel skill** (`skills/seedtosequel`): instructions only, with a reference file per workflow. It runs no code and fetches nothing else.

## Answers another AI model writes
Your assistant writes its own answers. These tools hand part of the work to another model, and their descriptions say so:
- `summarize` (with write): DeepSeek V4.1 Flash, an open-weight model that Cloudflare runs on Workers AI, writes the chapter and book summaries.
- `suggest_names`: Seed to Sequel's code makes the names; Clef, Cloudflare's model on Workers AI, scores how well each fits the book.
- `import_book`, `rebuild_canon`: Seed to Sequel's own reading model, run in Seed to Sequel's Cloudflare account, reads the canon from the text; Clef reads the traits it states.
- `create` (a canon entry): Clef reads the traits the new entry's note states.
- `get_notes`, `set_style`: Clef reads the book's style the first time it is asked for.

## Install
| App | Install |
| --- | --- |
| Claude (web, desktop) | Open [Seed to Sequel in the directory](https://claude.ai/directory/seedtosequel) and add it. Or Customize → Plugins → Add → Add marketplace → `seedtosequel/seedtosequel-plugin`, then install Seed to Sequel |
| Claude Code | `/plugin marketplace add seedtosequel/seedtosequel-plugin`, then `/plugin install seedtosequel@seedtosequel` |
| Codex, ChatGPT desktop | `codex plugin marketplace add seedtosequel/seedtosequel-plugin`, then install Seed to Sequel from Plugins |
| VS Code | [Install](https://vscode.dev/redirect?url=vscode%3A%2F%2Fchat-plugin%2Finstall%3Fsource%3Dseedtosequel%252Fseedtosequel-plugin%26plugin%3Dseedtosequel), or Chat: Install Plugin from Source → `https://github.com/seedtosequel/seedtosequel-plugin` |
| Copilot CLI | `copilot plugin install seedtosequel/seedtosequel-plugin` |
| Cursor | `cursor-agent plugin marketplace add https://github.com/seedtosequel/seedtosequel-plugin`, then `/plugin` → Seed to Sequel |
| Gemini CLI | `gemini extensions install https://github.com/seedtosequel/seedtosequel-plugin` |
| Anything else | Add the connector `https://api.seedtosequel.com/mcp` and copy `skills/seedtosequel` into the app's skills folder |

Then sign in to Seed to Sequel when your app asks, and try: "What does my main character know about the stolen letter by the end of chapter 12?", "Check chapter 14 for contradictions with earlier chapters." or "Draft the next scene of chapter 9 in my book's style."

Setup per app, what each permission allows, every tool and what your assistant sends: [https://seedtosequel.com/connect/](https://seedtosequel.com/connect/?s=k7).

## Support
Write to [authors@seedtosequel.com](mailto:authors@seedtosequel.com). If the assistant can't reach your books, remove the connector, add it again and sign in.

[Privacy](https://seedtosequel.com/privacy/) · [Terms](https://seedtosequel.com/terms/) · MIT licence. Generated from Seed to Sequel's own repo: changes made here are overwritten.
