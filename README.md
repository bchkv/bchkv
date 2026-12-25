# Python, data and desktop tools

I build Python tools for working with data and plugins that automate everyday tasks in Anki and IINA.

- **[Bank statement reconciliation](https://github.com/bchkv/bank-statement-reconciliation)** · Python, PostgreSQL, Docker. Import a statement twice without duplicating transactions, reconcile balances and trace discrepancies. The demo uses 323 synthetic transactions across two accounts.
- **[Cards GPT for Anki](https://github.com/bchkv/anki-simple-batch-plugin)** · Use OpenAI for text and illustrations, and Phonon for local US English speech synthesis. One text request can process up to 20 notes. [See the audio workflow](https://github.com/bchkv/anki-simple-batch-plugin/blob/main/media/phonon-example.png).
- **[Clip Export for IINA](https://github.com/bchkv/IINA-Trim-Plugin)** · Mark the start and end of a clip with `Option+S` while watching a video. The JavaScript plugin uses FFmpeg to export the selection to a file or the clipboard, with optional [480p compression](https://github.com/bchkv/IINA-Trim-Plugin/pull/2).

## Open source

- **[RipMe · merged](https://github.com/RipMeApp/ripme/pull/2185)** — Added per-domain cookie settings, troubleshooting for HTTP 401 and 403 errors, and six JUnit 5 regression tests.
- **[telegram-mcp · pull request](https://github.com/chigwell/telegram-mcp/pull/375)** — Added a local JSONL audit log for deletion tools, with file locking for concurrent writers.
- **[Transmission · pull request](https://github.com/transmission/transmission/pull/9345)** — Added a per-torrent sequential download control to the macOS Inspector and tested changes during active downloads.
