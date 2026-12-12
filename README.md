<div align="center">

# marcsh

**A terminal app for working with coding agents, that asks before it changes anything.**

You chat with an agent in your project folder, and it reads files, edits code and runs commands.
marcsh runs the conversation on [pi](https://github.com/earendil-works/pi), which works with many
model providers, or on Claude through the Claude Agent SDK. By default it asks for your approval
before it edits a file or runs a command.

[![ci](https://github.com/webbegg/marcsh/actions/workflows/ci.yml/badge.svg)](https://github.com/webbegg/marcsh/actions/workflows/ci.yml)
![Bun 1.4+](https://img.shields.io/badge/bun-1.4%2B-black)
![macOS | Linux](https://img.shields.io/badge/platform-macOS%20%7C%20Linux-lightgrey)
![status: pre-1.0](https://img.shields.io/badge/status-pre--1.0-yellow)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

<img alt="marcsh's start screen: the prompt, with the agent, model, engine and branch below it" src="docs/images/marcsh-home.png" width="400">&nbsp;<img alt="The command palette (ctrl+p) listing /new, /agents, /models, /login, /logout, /trust, /engine and /permissions" src="docs/images/marcsh-palette.png" width="400">

</div>

> [!NOTE]
> marcsh is pre-1.0 (the current release is 0.10.0) and changes between releases; the
> [changelog](CHANGELOG.md) lists what each one changed. pi is the engine marcsh is built and
> tested on first. The Claude engine is less used and less tested, and some features are pi-only.

## Why use marcsh

- **Many providers, one screen.** On pi you sign in to the providers you want with `/login`
  (Anthropic, OpenAI, Google, GitHub Copilot, OpenRouter and others) and pick a model with
  `/models`. A Claude Code user can switch to the Claude engine with `/engine` and keep their
  Claude sign-in, settings and MCP servers.
- **You approve what changes things.** Reads run without asking; edits, commands and MCP tools
  ask first. A git guard blocks commits on the default branch and always asks before
  `git push`, `gh pr create`, `gh pr merge` and package publishing. Two permission modes, `auto`
  and `yolo`, let ordinary edits and commands run without a prompt on a feature branch; anything
  remote still asks.
- **Agents with a permission level.** Build edits and runs commands, asking first; Plan reads and
  changes nothing. Write your own agent as a short Markdown file, with its own prompt, model and
  tool list.
- **Packs you read before you install.** A pack is a public GitHub repository of agents, skills
  and commands. marcsh shows what is inside first, pins the commit you saw, runs nothing at
  install, and keeps a pack's hooks off until you review them.
- **Sessions you can come back to.** Every conversation is saved; resume it with `/sessions` or
  `marcsh -c`. marcsh snapshots your files around each turn, so `/undo`, `/redo` and `/diff`
  work on what the agent changed.
- **Work that keeps going (pi).** Steer a running reply or queue the next message while you
  type. The agent can leave commands and subagents running in the background (`/ps`,
  `/subagents`), and their results come back to it when they finish.
- **A start screen for the daily work.** marcsh opens on a menu of **New feature**, **Fix a
  bug**, **Work on a ticket** and **Review a PR**. Each runs a loaded command of that kind (a
  pack's `/feature`, for example) or opens the prompt with a starter text. Your own slash
  commands are Markdown files in `~/.marcsh/commands` or a project's `.marcsh/commands`.
- **Files in the message.** `@` completes a project path, and a pasted or dropped image or PDF
  goes with the next message.
- **A project's own files stay off until you trust them.** A project's `.pi/` files, its
  `.marcsh/commands` and its git filter drivers are not used until you review them with `/trust`.
- **Scriptable.** `marcsh run` sends one message without the interface and prints the reply as
  text or JSON Lines; `marcsh session`, `models`, `mcp`, `stats` and `upgrade` do one job and exit.

## Quick start

You need [Bun](https://bun.sh) 1.4 or newer (the installer can install it for you) and `git`, on
macOS or Linux.

```sh
curl -fsSL https://raw.githubusercontent.com/webbegg/marcsh/main/install.sh | bash

cd ~/projects/my-app
marcsh
```

1. If the status line says `no model · run /login`, type `/login` and follow the steps, then
   `/models` to pick a model.
2. Press `Esc` to close the home menu, type a task and press `Enter`, for example
   `Explain what src/index.ts does`.
3. When a prompt asks for approval, press `y` to allow it once.

[Getting started](docs/getting-started.md) walks through the full first task. `marcsh --version`
prints the version, and `marcsh --help` lists the commands and options.

## Install

### Requirements

- [Bun](https://bun.sh) 1.4 or newer. The installer can install it for you.
- `git`, to install packs.
- macOS (Apple silicon or Intel) or Linux (x86_64 or arm64) for the one-line installer. On other
  systems, install [from source](#from-source). On Linux the launcher needs GNU coreutils 8.30 or
  newer (see [Troubleshooting](docs/troubleshooting.md#an-error-from-env-about-the--s-option)).

### The installer

On macOS or Linux, run:

```sh
curl -fsSL https://raw.githubusercontent.com/webbegg/marcsh/main/install.sh | bash
```

The installer downloads the latest release, checks its checksum, and installs it in
`~/.marcsh/app`. The checksum guards against a broken or incomplete download. It does not prove
who published the release. It then links the `marcsh` command in `~/.local/bin`. It never uses
`sudo`. If `~/.local/bin` is not on your `PATH`, it prints the line to add to your shell profile.

The install script itself is fetched from the `main` branch and runs as it arrives, so you trust
it because of where it comes from (GitHub, this repository). Only the release archive has its
checksum checked. To fetch a fixed copy of the script, use the tag URL shown below.

Releases are built by GitHub Actions with a provenance attestation. To check a release archive
you downloaded:

```sh
gh attestation verify marcsh.tar.gz --repo webbegg/marcsh
```

Add options after `bash -s --`:

```sh
curl -fsSL https://raw.githubusercontent.com/webbegg/marcsh/main/install.sh | bash -s -- --with-bun --modify-path
```

- `--with-bun` runs Bun's official installer first, if you don't have Bun 1.4 or newer. That
  installer comes from bun.sh and is not verified, and it may add Bun to your shell profile.
- `--modify-path` adds `~/.local/bin` to your `PATH` in your shell's profile: `~/.zshrc` for zsh.
  For bash it uses `~/.bashrc` on Linux. On macOS it uses the profile a login bash reads:
  `~/.bash_profile`, or your `~/.bash_login` or `~/.profile` when you have one of those and no
  `~/.bash_profile`. For another shell (fish, for example) it changes nothing and prints the line
  to add.
- `--uninstall` removes marcsh's app and the `marcsh` command. Your sessions, agents and packs in
  `~/.marcsh` stay.

To update, run `marcsh upgrade` or the same command again. The previous version is kept, so a failed update leaves
the version you had working.

To install a specific version, set `MARCSH_VERSION` and fetch the script from the same tag:

```sh
curl -fsSL https://raw.githubusercontent.com/webbegg/marcsh/v0.10.0/install.sh | MARCSH_VERSION=0.10.0 bash
```

Check which version you have with `marcsh --version`. To roll back, run the installer again with
the previous version, as shown above. Versions before 0.9.0 install on macOS only.

### From source

You can also run marcsh from a copy of this repository:

```sh
git clone https://github.com/webbegg/marcsh.git
cd marcsh
bun install
bun run link:cli
```

`link:cli` builds the CLI and links it with Bun. The `marcsh` command runs the code in this
folder, so you do not need to link again after you pull changes. If the command is not found, run
`packages/cli/bin/marcsh` from the repository. On Linux, if the launcher fails with an error about
`env`, see
[Troubleshooting](docs/troubleshooting.md#an-error-from-env-about-the--s-option).

## What's inside

marcsh is one Bun workspace package, `@marcsh/cli`, written in TypeScript. The interface is React
on [OpenTUI](https://www.npmjs.com/package/@opentui/core); the engines are pi's coding agent and
the Claude Agent SDK.

| Path | What it holds |
| --- | --- |
| [`packages/cli/bin/marcsh`](packages/cli/bin/marcsh) | The launcher. It starts Bun without reading a `.env` or `bunfig.toml` from the folder you run it in |
| [`packages/cli/src/screens`](packages/cli/src/screens) | The home screen and the session screen |
| [`packages/cli/src/components`](packages/cli/src/components) | The input, the transcript, the status line, dialogs, and the approval and trust prompts |
| [`packages/cli/src/lib/engine`](packages/cli/src/lib/engine) | The two engines, `pi.ts` and `claude.ts`, with permissions, project trust, subagents and MCP |
| [`packages/cli/src/lib/background`](packages/cli/src/lib/background) | Background terminals and subagents, result delivery, and leftover processes |
| [`packages/cli/src/lib`](packages/cli/src/lib) | Approval policy, agents, packs and pack hooks, sessions storage, snapshots, keybinds |
| [`packages/cli/src/cli`](packages/cli/src/cli) and [`run`](packages/cli/src/run) | The `session`, `models`, `mcp`, `stats` and `upgrade` commands, and `marcsh run` |
| [`packages/cli/plugin`](packages/cli/plugin) | The bundled `marcsh:` commands and skills, and the git guard hook |
| [`packs/brigadev`](packs/brigadev) | The brigadev pack: an orchestrator agent with subagents, skills, commands and hooks |
| [`install.sh`](install.sh) | The one-line installer |
| [`scripts`](scripts) | `build-release.ts` builds the release archive; `brigadev-pack-dev.sh` mirrors the pack into a local repository, so marcsh can install it from this checkout |
| [`docs`](docs) | The user documentation, linked below |

Your data lives in `~/.marcsh`: sessions in `marcsh.db`, preferences, your agents, installed packs
and pi's logins. [Configuration](docs/configuration.md#files-under-marcsh) lists every file and
the environment variables that move them.

## Testing

```sh
bun install
(cd packages/cli && bunx tsc --noEmit -p .)   # typecheck
bun run test                                  # the CLI's tests, then the brigadev pack's hook tests
bun run test:pack                             # only the pack's hook tests
```

Tests use Bun's test runner, and a preload file points every test at a temporary folder, so a test
run never reads or writes your real `~/.marcsh`. Interface tests render screens headless and press
keys. One test checks that every relative link in this README and in `docs/` resolves. Some tests
make commits in temporary repositories, so git needs a user name and email.

CI ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) runs the typecheck and the full suite
on macOS on every pull request and push to `main`. A second job builds a release from the commit
and installs it with `curl | bash` on macOS, Linux x86_64 and Linux arm64.

## Status and platforms

- **Pre-1.0.** Releases are tagged and published by
  [`.github/workflows/release.yml`](.github/workflows/release.yml); the curl installer fetches the
  latest one. Behaviour can still change between releases.
- **macOS and Linux.** The installer supports macOS (Apple silicon and Intel) and Linux (x86_64 and
  arm64). The full test suite runs on macOS only; on Linux, CI runs the installer's tests and a real
  install. On Linux the clipboard needs a Wayland or X11 desktop session. Windows is not tested.
- **pi first.** The Claude engine lacks some features: typing while a reply runs, background
  terminals and subagents, and MCP servers set up in marcsh. See
  [Engines and models](docs/engines-and-models.md#the-claude-engine).
- **Bun 1.4 or newer.** CI uses Bun 1.4.4.

## Documentation

### Using marcsh

- [Getting started](docs/getting-started.md): your first task, from start to quit.
- [Plan, then build](docs/guides/plan-then-build.md): make a change safely.
- [Resume your work](docs/guides/resume-work.md): pick up where you left off.
- [Install a pack](docs/guides/install-a-pack.md): add what someone shared.

### Customizing it

- [Write an agent](docs/guides/write-an-agent.md): make an agent for a job.
- [Switch model or engine](docs/guides/switch-engine-or-model.md): try another model or provider,
  or the Claude engine.
- [Agents](docs/agents.md): an agent is a role with a permission level, such as Build or Plan.
  Switch agents and write your own.
- [Configuration](docs/configuration.md): files under `~/.marcsh`, MCP servers and environment
  variables.
- [Keybinds](docs/keybinds.md): the command palette, the leader key and changing the keys.

### Building packs

- [Build and publish a pack](docs/guides/publish-a-pack.md): build a pack and share it.
- [Building a pack](docs/building-a-pack.md): the layout and files of a pack.
- [Pack hooks](docs/pack-hooks.md): commands a pack can run around tool calls. They stay off until
  you turn them on.

### Reference

- [Commands](docs/commands.md): every `/` command and the key bindings.
- [Command line](docs/cli.md): `marcsh run`, `session`, `models`, `mcp`, `stats` and `upgrade`.
- [The screen](docs/screen.md): the screens, the input, the status line, toasts and approval
  prompts.
- [Sessions](docs/sessions.md): a session is one saved conversation. Start, find and resume them.
- [Engines and models](docs/engines-and-models.md): sign in to a provider, choose a model, and the
  Claude engine.
- [Packs](docs/packs.md): a pack is a public GitHub repository that adds agents, skills and
  commands. Install one from GitHub.
- [Security](docs/security.md): what marcsh asks about, what it trusts and what it never runs.
- [Troubleshooting](docs/troubleshooting.md): common problems and their messages.
- [Changelog](CHANGELOG.md): what each release changed.

## Contributing

marcsh is a personal project. Issues are welcome: bug reports, feature requests and questions.
Pull requests from outside are not accepted (only collaborators can open them), so if you have a
fix in mind, describe it in an issue. [CONTRIBUTING.md](CONTRIBUTING.md) says how to file a good
one. Security reports go through [SECURITY.md](SECURITY.md), not public issues.

## License

marcsh is released under the [MIT License](LICENSE). It includes code ported from, or modelled on,
other MIT-licensed projects; their notices are in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Acknowledgements

marcsh runs on [pi](https://github.com/earendil-works/pi) and on Anthropic's
[Claude Agent SDK](https://www.npmjs.com/package/@anthropic-ai/claude-agent-sdk), draws its
interface with [OpenTUI](https://www.npmjs.com/package/@opentui/core) and React, and runs on
[Bun](https://bun.sh). Its background terminals and subagents are ported from or follow
[my-pi-setup](https://github.com/davis7dotsh/my-pi-setup); its spinner, clipboard and paste handling
follow [opencode](https://github.com/anomalyco/opencode); and its spinner frames come from
[cli-spinners](https://github.com/sindresorhus/cli-spinners).
