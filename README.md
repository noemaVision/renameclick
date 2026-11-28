# RenameClick

AI file renamer and organizer for macOS and Windows. RenameClick is a **closed-source desktop application**; this repository hosts public macOS release archives, checksums, and press assets.

Website: [https://rename.click](https://rename.click/)

## What RenameClick does

RenameClick reads what is inside supported files (document text, scanned pages, photos and screenshots, videos, and spoken audio) and suggests clear filenames and destination folders.

- **Rename workspace:** review and edit every suggested filename and destination folder before applying changes on disk, with Undo.
- **Sort folders:** organize files with **Your folders**, **Date and place** (from capture dates, GPS places, and camera/audio metadata without AI), or **Existing folders** (match folders already on disk).
- **Auto Flow:** watch folders such as Downloads or Scans while the app is running, filter incoming files, and prepare results for review or apply them automatically when Auto Apply is on.
- **AI Search:** index a folder locally on your computer, describe the document or image you need, and rename or move matches directly from the results.
- **Video and audio naming:** name MP4, MOV, M4V, and 3GP videos from pictures sampled across the video and (with Audio Transcription installed) from speech transcribed on the device; name MP3, WAV, FLAC, M4A, and AAC speech recordings locally.
- **Local AI and optional providers:** after a one-time local model download (about 4 GB), analysis runs on your computer. LM Studio, Ollama, and (in direct macOS and Windows builds) cloud providers and OpenAI-compatible APIs with your own API key are also supported.

Full format list: [Supported files](https://rename.click/docs/getting-started/supported-files)

## Built-in MCP server

RenameClick includes a **local MCP (Model Context Protocol) server** on every plan so AI agent apps (Claude, Codex, Cursor, VS Code, Windsurf, LM Studio, Zed, Cline, and other MCP clients) can set up RenameClick from plain-language requests.

- **Closed-source local server:** the MCP server runs inside the RenameClick desktop app on `127.0.0.1` (Streamable HTTP with a local private key, or `npx -y mcp-remote <address>`). RenameClick must be running (it can stay in the menu bar or system tray).
- **Review-first safety:** agents can create formats, rename instructions, folder sets, and Auto Flow rules, run AI Search, and queue files on the Rename screen, but RenameClick exposes no agent tool that renames, moves, or deletes files on disk directly.
- **Mac App Store note:** the sandboxed Mac App Store build cannot invoke other agent CLIs directly (use **Copy command** for terminal agents) and asks for folder access once when an agent references a new folder.

Setup guide and prompts: [MCP Server documentation](https://rename.click/docs/features/mcp-server)

## Install

- **macOS (direct):** download Apple Silicon or Intel DMG from [rename.click](https://rename.click/) or [GitHub Releases](https://github.com/noemaVision/renameclick/releases), or install with Homebrew:
  ```bash
  brew install --cask renameclick
  ```
- **Mac App Store:** [RenameClick on the Mac App Store](https://apps.apple.com/us/app/ai-file-renamer-organizer/id6766066303) (Apple in-app purchase and restoration; cloud AI providers are excluded).
- **Windows:** [RenameClick on the Microsoft Store](https://apps.microsoft.com/detail/9nwf30k6gfqg), or install with WinGet:
  ```powershell
  winget install 9NWF30K6GFQG -s msstore
  ```

## Plans

- **Free:** unlimited analysis, AI Search indexing and searching, and suggested names, plus 100 applied renames or moves per month. No card required. On Free, an internet connection is needed once before the first apply to receive monthly credits.
- **Pro (direct macOS and Windows):** removes the apply limit. $8/month or $36 lifetime, plus applicable tax. Email-linked license covering up to 3 active devices.
- **Pro (Mac App Store):** separate purchase through Apple with Apple pricing and restoration.

## Links

- Documentation: [https://rename.click/docs/getting-started/how-it-works](https://rename.click/docs/getting-started/how-it-works)
- Changelogs: [https://rename.click/changelogs](https://rename.click/changelogs)
- Demo video: [https://rename.click/demo](https://rename.click/demo)
- Press kit: [press/README.md](./press/README.md)
- X: [@RenameClick](https://x.com/RenameClick)
- Support: [Troubleshooting](https://rename.click/docs/help/troubleshooting) (`support@pithly.app`)
