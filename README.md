# dotfiles

My dev setup: Homebrew apps, Claude Code (plugin marketplace + config), VSCodium and a local coding agent (pi + Qwen4 on oMLX).

## New machine

1. Clone and install apps, VSCodium extensions and global npm packages:

   ```sh
   git clone https://github.com/slimcandy/dotfiles.git
   brew bundle --file dotfiles/Brewfile
   ```

   Not in brew: the MonoLisa Nerd Font (paid), install it by hand.

2. Copy config files:

   ```sh
   cp dotfiles/claude/settings.json dotfiles/claude/statusline.js ~/.claude/
   cp dotfiles/vscodium/settings.json ~/Library/Application\ Support/VSCodium/User/
   cp -R dotfiles/fish/ ~/.config/fish/
   cp dotfiles/starship/starship.toml ~/.config/
   netlify --telemetry-disable   # netlify keeps this in its own config, not in env
   ```

3. Install the Claude Code plugins:

   ```sh
   claude plugin marketplace add slimcandy/dotfiles
   claude plugin install kit@slimcandy
   claude plugin install quiet-tools@slimcandy
   ```

4. Local coding agent: [pi](https://github.com/earendil-works/pi) on Qwen4-35B-A3B, served by
   [oMLX](https://github.com/jundot/omlx) from the Mac mini to any Mac on the home Wi-Fi.
   See [Local coding agent](#local-coding-agent) for the server, the key and the MacBook.

## Layout

```
.claude-plugin/marketplace.json   marketplace "slimcandy" (must stay at the repo root)
claude/plugins/kit/               plugin "kit": sound hooks, skill repo-style
claude/plugins/quiet-tools/       mod: each tool call drawn as "<icon> <description>", output under ctrl+o
claude/settings.json              -> ~/.claude/settings.json
claude/statusline.js              -> ~/.claude/statusline.js (needs a Nerd Font)
vscodium/settings.json            -> ~/Library/Application Support/VSCodium/User/settings.json
fish/config.fish                  -> ~/.config/fish/config.fish
fish/conf.d/no-telemetry.fish     -> ~/.config/fish/conf.d/: telemetry opt-outs (brew, gh, Next.js, ...)
starship/starship.toml            -> ~/.config/starship.toml (needs a Nerd Font)
pi/                               -> ~/.pi/agent/ on every Mac: pi with Qwen4-35B-A3B on the Mac mini's oMLX
omlx/                             oMLX settings, copied into ~/.omlx (no key in them): for the Mac mini
Brewfile                          brew formulae, casks, VSCodium extensions, global npm packages
```

Telemetry is off everywhere it can be set from config: the fish env file above,
`DISABLE_TELEMETRY` / `DISABLE_ERROR_REPORTING` in Claude Code, `telemetry.telemetryLevel` in VSCodium.
GUI apps (Steam, Screen Studio, ...) are set in their own preferences.

## Local coding agent

Three layers, one model for every Mac at home:

- **Qwen4-35B-A3B**, oQ4e with its MTP head, quantized on the Mac mini by oMLX itself from Qwen's original weights ([Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)), 35 GB. A mixture of experts: 35B parameters, 3B used per token, so it's fast on a Mac. The MTP head guesses the next tokens and the model checks them in one step.
- **[oMLX](https://github.com/jundot/omlx)** serves it from the Mac mini M4 Pro (64 GB) on `mac-mini-m4-pro.local:8000`.
- **[pi](https://github.com/earendil-works/pi)** runs on each Mac, edits that Mac's files and sends only the prompts to the Mac mini. At home the MacBook Pro M2 with 16 GB doesn't run a model at all.

### Server: Mac mini

1. Install [oMLX](https://github.com/jundot/omlx/releases) (not in Homebrew). Before opening it, copy the configs:

   ```sh
   mkdir -p ~/.omlx && cp dotfiles/omlx/*.json ~/.omlx/
   mkdir -p ~/.pi/agent && cp -R dotfiles/pi/ ~/.pi/agent/
   ```

   If oMLX is already running, quit it first: it rewrites these files when it exits.
   The copy has no API key in it, so on a Mac that had one you make a new one in step 3.
2. Open oMLX. When macOS asks whether its Python may accept incoming connections, allow it.
3. Open the admin page, <http://127.0.0.1:8000/admin>. It asks you to create the API key. Copy it, open `~/.pi/agent/models.json`
   in any editor and paste it over `PASTE-THE-KEY-FROM-THE-OMLX-ADMIN-PAGE`.

4. Make the model. Download `Qwen/Qwen4-35B-A3B` with the Hugging Face downloader, then quantize it with oMLX's oQ:
   level oQ4e, keep the MTP head (about an hour). In oMLX 0.8.5 the admin page's quantizer fails on this model
   ("contains custom code"), so it was run through oMLX's bundled Python with Trust Remote Code. The ready-made
   [mlx-community/Qwen4-35B-A3B-oQ4e-mtp](https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ4e-mtp) tested the same.
   Either way the folder in `~/.omlx/models/` must be named `Qwen4-35B-A3B-oQ4e-mtp-local`, the id that pi and
   `model_settings.json` use. Move the original to the Trash afterwards.

oMLX fills in everything the two files leave out with its defaults. The key lives only in `~/.omlx/settings.json`, which is never copied back into this repo.

### Client: MacBook Pro (or any Mac on the Wi-Fi)

1. On the MacBook, do steps 1–3 of [New machine](#new-machine), then copy `dotfiles/pi/` to `~/.pi/agent/`.
2. Copy the API key from the oMLX admin page, <http://mac-mini-m4-pro.local:8000/admin> (it opens from the MacBook too),
   and paste it into `~/.pi/agent/models.json` over `PASTE-THE-KEY-FROM-THE-OMLX-ADMIN-PAGE`.

That's all: `models.json` is the same on both Macs, apart from the key. The Mac mini reaches itself by its `.local` name too.

Optional: give each Mac its own key, so a lost MacBook can be cut off alone. Make it as a sub-key in the admin page.
If `mac-mini-m4-pro.local` doesn't resolve, use the Mac mini's IP in `baseUrl`. Away from home there is no model.

### Security

- oMLX refuses to listen on the network without an API key, and answers 401 to anyone without one.
- The key lives only in `~/.pi/agent/models.json` on each Mac; this repo has the placeholder. Copying `pi/` from the repo again
  puts the placeholder back, so paste the key again after that, and never copy `~/.pi/agent/models.json` back into the repo. With per-Mac **sub-keys**, revoke a lost Mac's key in the admin page (or delete it from `auth.sub_keys` in `~/.omlx/settings.json`); the others keep working.
- The router doesn't forward port 8000, so the server is reachable only from the home network.
- Traffic is plain HTTP: on your own WPA2/WPA3 Wi-Fi that's fine. On a network you don't trust, keep oMLX on `127.0.0.1` and tunnel instead: `ssh -N -L 8000:127.0.0.1:8000 alex@mac-mini-m4-pro.local` (needs Remote Login on the Mac mini), with `baseUrl` `http://127.0.0.1:8000/v1`.

### Settings, and why

**oMLX** (`omlx/`):

- Context 262,144 tokens. It's only a limit: memory goes to the context actually used.
- Lightning MTP on (`mtp_enabled`).
- `qwen4_ple_ssd_offload` on: Qwen4's per-layer embeddings are read from the SSD.
- `trust_remote_code` on: oMLX may run the Python files that come in the model's folder.
- Sampling: temperature 1.0, top_p 0.95, top_k 20, min_p 0, presence_penalty 0, repetition_penalty 1.0. pi also sends its own with every request, and the request wins. The server's Default Profile (`sampling` in `settings.json`) is for models without settings of their own.
- `preserve_thinking`: earlier turns keep their reasoning. It also keeps each request a prefix of the next, so the cache hits.
- The model unloads after 30 idle minutes (`ttl_seconds`).
- 8 GB in-memory cache on top of the SSD cache. `hot_cache_write_through` stays off, so blocks reach the SSD only when they leave the memory cache.
- Up to 8 requests at once (oMLX's default), so the Mac mini and the MacBook can work at the same time; they share the GPU, so each runs slower.

**pi** (`pi/`):

- Thinking is off by default and thinking blocks are hidden (`defaultThinkingLevel`, `hideThinkingBlock`).
- `chatTemplateKwargs` sends Qwen's own `enable_thinking`, `reasoning_effort` and `preserve_thinking`. The levels are off, low, high and xhigh. With thinking off, pi switches to temperature 0.7, top_p 0.8, presence_penalty 1.5, as Qwen's model card recommends. MTP stays on with that penalty (oMLX 0.8.5), at slightly lower speed.
- `supportsDeveloperRole: false`: Qwen's chat template has no developer role.
- `contextWindow` 262,144, the same as the server's limit. `maxTokens` 32,768.
- `packages` lists npm packages, which pi installs on its first start:
  - [`cc-safety-net`](https://www.npmjs.com/package/cc-safety-net): blocks `rm -rf`, `git reset --hard`,
    `git push --force`, `curl … | bash`, and reading `.env` files or SSH keys.
- `pi/mcp.json`: the Safari MCP. Enable it once: Safari → Settings → Advanced → Show features for web developers,
  then Develop → Allow Remote Automation, then `safaridriver --enable`.
- `pi/extensions/sound.ts`: Hero plays when pi finishes, as in the Claude Code `kit` plugin.

### Getting the most out of it

- **Thinking off** (the default) for quick edits and questions: answers start at once. **`/thinking high`** for anything with several steps.
- **Give the whole task up front**, as one spec. Say what "done" means (`npm run build` passes).
- **Screenshots work**: the model reads images, so paste a broken layout instead of describing it.
- **Resume, don't restart**: `pi -c` continues the last session, and oMLX's SSD cache makes the old context cheap even the next day.
- **No subagents.** On one GPU with one model they take turns instead of working in parallel.
- **One model on the Mac mini.** Don't load a second model (or run LM Studio) next to it: macOS gives the GPU about 75% of RAM.
- **Check the dashboard** at `http://127.0.0.1:8000/admin`: tokens per second, memory, cache use, keys.
- **Review what it builds.** Check image URLs and keyboard behaviour in the browser.
- Claude Code agents become pi skills that point at the agent file, so the instructions live in one place.
  Put `.pi/skills/<name>/SKILL.md` in the project:

  ```markdown
  ---
  name: linkedin-post-writer
  description: "Writes LinkedIn posts … Use when asked for a LinkedIn post."
  ---

  Read `../../../.claude/agents/linkedin-post-writer.md` (relative to this skill's folder) and follow it,
  ignoring its frontmatter. It was written as a Claude Code subagent; here you do the work yourself.
  ```

  Quote the description: a `: ` inside it breaks the frontmatter and pi skips the skill silently.
  Claude Code commands become `.pi/prompts/<name>.md` the same way. pi asks once to trust a project's `.pi/` folder.

## Updates

- Apps: `brew upgrade`. Refresh the list with `brew bundle dump --file Brewfile --force`;
  `brew bundle cleanup --file Brewfile` shows what's installed but not listed.
- Claude Code plugins update on their own: the marketplace has `autoUpdate`, and
  `FORCE_AUTOUPDATE_PLUGINS=1` overrides `DISABLE_AUTOUPDATER=1`.
- Config files are copied by hand. pi packages: `pi update --extensions`.
- oMLX updates itself from its menu bar app. Its settings live in `~/.omlx`, outside the app, so updates keep them.
