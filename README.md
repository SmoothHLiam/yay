# yay

A small terminal assistant that runs entirely on your Mac. It chats, reads and writes files, runs shell commands, reads images, converts audio and image files and uses MCP servers, with every bit of thinking done on-device through [LM Studio](https://lmstudio.ai). Nothing leaves your Mac unless you ask it to search the web with `/search` or add a remote MCP server yourself.

It is one Python file with no dependencies beyond the standard library.

```
╭──────────────────────────────────────────────────────────────╮
│ ◆ yay                                                        │
│   local · private · Frontier                                 │
│   ~/code/my-project                                          │
╰──────────────────────────────────────────────────────────────╯
  /model · /think · ctrl-t show thinking · /auto · /allow · /deny · /mem · /mcp · /search · /cd · /new · ctrl-d
```

## What you need

- An Apple Silicon Mac. It was built and measured on an M5 Pro with 24 GB of memory; the four largest brains (Sage, Cyber+, Frontier and Frontier 2) need about that much.
- LM Studio, with its `lms` command available at `~/.lmstudio/bin/lms`.
- Python 3.9 or newer and `curl` (both come with macOS).

## Install

```bash
git clone https://github.com/SmoothHLiam/yay.git
```

```bash
chmod +x yay/yay.py && mkdir -p ~/.local/bin && ln -s "$PWD/yay/yay.py" ~/.local/bin/yay
```

Make sure `~/.local/bin` is on your `PATH`, then:

```
yay                 chat
yay "question"      one quick answer from Puck, the fastest brain, then exit
yay code            code mode (see below)
yay --selftest      check the plumbing without a model
```

## Models download when you ask for them

The repository contains no model files. The first time you pick a brain that isn't on your Mac, yay tells you its size and where it comes from and asks before downloading. Files are fetched from Hugging Face in parallel pieces, checked against a SHA-256 checksum, and placed in LM Studio's own models folder (`~/.lmstudio/models`). An interrupted download resumes when you try again.

`/model` shows the list and marks what you don't have yet:

| # | Brain | Model | Abliterated | Download | Good for |
|---|---|---|---|---|---|
| 1 | Spark | Qwen3.5 9B | No | about 6 GB | Quick questions and small edits. Reads images |
| 2 | Sage | Huihui Qwen3.8 27B | Yes | 14.3 GB | Careful work on hard problems. Reads images |
| 3 | Somnium | Google Gemma 4 12B | No | 7.2 GB | Teaching and explaining. Reads images |
| 4 | Cyber | Attestor 4.4 3B | Yes | 3.3 GB | Security questions on pasted code and logs. Chat only, no tools |
| 5 | Cyber+ | RavenX CyberAgent 35B | Yes | 15.4 GB | Hands-on security work with tools |
| 6 | Frontier | Huihui Qwen3.6 35B-A3B | Yes | 15.4 GB | The default all-rounder |
| 7 | Frontier 2 | Qwen 4 35B-A3B | No | 28.0 GB | An all-rounder that also reads images |
| 8 | Puck | Huihui LFM2.5 8B-A1B | Yes | 5.2 GB | The fastest brain (about 180 tok/s on an M5 Pro) for instant answers and simple commands; it knows the least |

A fresh `yay` tries to load Frontier, `yay "question"` loads Puck, and `yay code` loads Frontier 2. If a brain is already loaded, plain `yay` and `yay "question"` use that one. If you have less than 24 GB of memory, say no to that download and pick Spark, Somnium, Cyber or Puck with `/model` instead.

Frontier 2 is started by yay itself with LM Studio's bundled `llama-server` on port 1235, because LM Studio's loader refuses Qwen 4 on a 24 GB Mac (it counts the model's on-disk lookup table as memory). It keeps running until you switch brains or it has been idle for an hour.

Spark comes from LM Studio's own catalog (`lms get`); the others come from the Hugging Face repositories listed in the `SOURCES` table near the top of `yay.py`.

These are third-party models with their own licences and behaviour. Five are abliterated, meaning their built-in refusals were removed: Sage, Cyber, Cyber+, Frontier and Puck. The other three, Spark, Somnium and Frontier 2, are the stock models with their normal refusals. The two security brains are meant for systems you own or are authorised to test.

## Commands

| Command | What it does |
|---|---|
| `/model` | Pick the brain. `/model 3` and `/model sage` also work. |
| `/think` | Turn deep thinking on or off. Off is much faster. |
| ctrl-t or `/thoughts` | Show or hide the model's thinking. |
| `/auto` | Auto mode: safe actions run without asking, risky ones still ask. |
| `/allow pattern` | In auto mode, run matching commands in this folder without asking, e.g. `/allow swift build*`. Repeat it to remove the rule; no pattern lists the rules. |
| `/deny pattern` | In auto mode, always ask about matching commands in this folder, e.g. `/deny git commit*`. |
| `/mem <text>` | Save a fact to permanent memory. `/mem` alone prints it. |
| `/search <question>` | Answer this one message with web search. Without it, the brain is never offered the search tools and cannot run them. |
| `/mcp` | List the tools that came from MCP servers. |
| `/mcp add name ...` | Add an MCP server and connect to it straight away: `/mcp add wiki https://mcp.deepwiki.com/mcp` for a remote one, `/mcp add blender uvx blender-mcp` for a local command. |
| `/mcp remove name` | Remove a server and its tools. |
| `/cd <folder>` | Change the folder yay works in, like the shell's `cd`. `/cd` alone goes to your home folder. The banner is drawn again with the new folder. |
| `/new` | Start a fresh conversation. |
| ctrl-c | Stop the current answer. |
| ctrl-d | Quit. |

## Converting files

Ask it to convert a file ("convert 'drum loop.aif' to wav", "make a jpg from cover.psd") and it calls its `convert` tool. Audio goes between wav, mp3, aiff, flac, ogg, opus, m4a and aac, using `ffmpeg`. Images go between png, jpg, webp, gif, bmp, tiff, ico, heic, avif and psd, using `sips`, which ships with macOS (plus `cwebp` to write WebP); a layered `.psd` comes out flattened. The new file is saved beside the original, which is never changed or overwritten. With no format named: wav becomes mp3, other audio becomes wav, png becomes jpg, other images and `.psd` become png.

Needs `brew install ffmpeg` for audio and `brew install webp` to write WebP.

## Web search

Web search is off unless you ask for it. Start a message with `/search` and, for that message only, the brain gets two extra tools from Exa's hosted MCP server (`SEARCH` near the top of `yay.py`; no account or key): one to search and one to read a page. Each call still shows its query and asks `Allow?`. On any other message the tools are hidden from the model and refused if it names them anyway, and yay does not contact the server at all until the first `/search`. What a search sends (the query, and any page address it reads) goes to Exa; nothing else does. Set `SEARCH = ""` to remove the feature.

## Code mode

`yay code` starts yay as a coding agent for the project in the current folder:

- **Frontier 2** is the brain (it is swapped in if another one is loaded).
- **Auto mode is on**, so safe commands and writes inside the project run without asking; risky ones still ask.
- **It starts briefed.** Every message carries the git branch, the number of files with uncommitted changes, the file list (first 60) and the start of `AGENTS.md`, `CLAUDE.md` or `README.md`, so it knows the project before it reads anything.

`yay code "fix the failing test"` does one task in code mode and exits.

## How it behaves

- **It asks before acting.** Every file write and shell command is shown in full and needs a `y`. In auto mode a guard (the loaded model, plus a fixed list of commands that always ask, such as `rm`, `sudo`, `curl` and `git push`) lets safe actions through. The guard is a model and can be wrong. Answering `a` instead of `y` approves that exact action for the rest of the session. `/allow` and `/deny` rules are kept in `rules.json` beside `yay.py`, not in the project, so a cloned repository cannot approve its own commands; an allow rule only covers a single plain command (no `;`, `|`, `&`, `$` or redirects).
- **Roles.** `roles.md` tells each brain what its job is. Edit it freely; it is reread on every message.
- **Memory.** yay keeps what it learns about you in `me.md`, next to `yay.py`. The file is created the first time something is saved and is listed in `.gitignore` so it is never committed.
- **Images.** Put an image's path in your message (dragging the file into the terminal does this) and a brain that reads images gets the picture.
- **MCP.** Servers listed in `~/.lmstudio/mcp.json` (the file LM Studio uses) are connected and their tools offered to the model. Both local servers (a `command`) and remote ones (a `url`, over streamable HTTP, as in llama.cpp's web UI) work; `/mcp add` saves one to that file. A remote server needing a token takes it from a `"headers"` object in the file; OAuth sign-in and SSE-only servers are not supported. A remote server is the one place anything leaves your Mac. Tool lists use context on every message, so add servers one at a time.
- **Long chats.** At 85% of the context window the conversation is summarised and carries on.
- **Thinking loops.** If a model's thinking repeats itself or runs away, yay cuts it off and answers without it.

## Adding or changing a brain

Add a line to `MODELS` in `yay.py` (name, LM Studio key from `lms ls`, context size, description), a matching entry in `SOURCES` so it can be downloaded, and a `## Name` section in `roles.md`. Add the name to `VISION` if it reads images, to `OWN` if LM Studio refuses to load it and yay should start the engine itself, or to `CHAT_ONLY` if it cannot make tool calls. Then run `yay --selftest`.

## Limits

- Tested on one machine (M5 Pro, 24 GB). The speeds in `/model` were measured there.
- Downloading Spark through LM Studio's catalog has not been tested from a clean machine; the Hugging Face downloads have.
- yay expects LM Studio to name a downloaded model after its folder. If a brain downloads but then isn't found, compare `lms ls` with the key in `MODELS`.
- The 35B brains leave little memory for anything else on a 24 GB Mac.

## Licence

MIT, see [LICENSE](LICENSE). The models yay downloads are not part of this repository and carry their own licences.
