# Seed to Sequel plugin

[Seed to Sequel](https://seedtosequel.com) keeps a book's chapters and its canon (characters, places, facts by chapter, each with receipts back to the text) in sync. This plugin connects your AI assistant to your Seed to Sequel books and teaches it how to work with them: find where something was said, draft or revise a scene in your book's voice, brainstorm from your own canon and record the decisions, start a new book step by step, and settle continuity findings. It asks before big rewrites, and every change it makes is a revision you can undo.

## What it contains and what it sends
- **The Seed to Sequel connector**, a remote MCP server at `https://api.seedtosequel.com/mcp`. You sign in with your Seed to Sequel account (OAuth); the assistant reads and changes only the books in that account. Seed to Sequel receives only what the assistant passes to its tools (what to look up, the text it writes), not your conversation, and handles it as its [privacy policy](https://seedtosequel.com/privacy) says: your books are read only by models in Seed to Sequel's own Cloudflare account, never sent to an AI company and never used to train a model.
- **The Seed to Sequel skill** (`skills/seedtosequel`): instructions only, with a reference file per workflow. It runs no code and fetches nothing else.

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

## Support
Write to [authors@seedtosequel.com](mailto:authors@seedtosequel.com). If the assistant can't reach your books, remove the connector, add it again and sign in.

[Privacy](https://seedtosequel.com/privacy) · [Terms](https://seedtosequel.com/terms) · MIT licence. Generated from Seed to Sequel's own repo: changes made here are overwritten.
