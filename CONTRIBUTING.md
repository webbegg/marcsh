# Contributing to marcsh

marcsh is a personal project. Issues are welcome: bug reports, feature requests and questions.
Pull requests from outside are not accepted (the repository only lets collaborators open them). If
you have a fix in mind, describe it in an issue, with the code if it helps, and it can land from
there.

## Filing an issue

- **A bug?** Use the bug report form. Include the smallest steps that show it, the output of
  `marcsh --version` (or `git rev-parse --short HEAD` if you run it from source), the engine (pi
  or Claude) and the provider and model, your platform and your terminal. Copy any error message
  exactly as marcsh printed it; [Troubleshooting](docs/troubleshooting.md) lists the common ones
  and what they mean.
- **A command, agent feature, pack capability or setting you need?** Use the feature request
  form, and say what you are trying to do and where marcsh gets in the way.
- **A bug in pi itself?** If it reproduces in [pi](https://github.com/earendil-works/pi) without
  marcsh, report it there.
- **A problem with a pack from another repository?** If it is in the pack's own agents, skills or
  commands, report it to that repository. How marcsh installs, previews and runs packs belongs
  here.
- **A security problem?** Never in a public issue: see [SECURITY.md](SECURITY.md).

Before you paste logs or a transcript, remove API keys, tokens and anything else private.

## Building it locally

You need [Bun](https://bun.sh) 1.4 or newer (CI uses 1.4.4) and `git`.

```sh
git clone https://github.com/webbegg/marcsh.git
cd marcsh
bun install
bun run link:cli   # builds the CLI and links the `marcsh` command to this folder
bun run dev:cli    # or run it from the sources, restarting when a file changes
```

To try a build without touching your own sessions and settings, point marcsh at other files with
the environment variables in [Configuration](docs/configuration.md#environment-variables).

The checks CI runs:

```sh
(cd packages/cli && bunx tsc --noEmit -p .)   # typecheck
bun run test                                  # the CLI's tests, then the brigadev pack's hook tests
```

`bun run test:pack` runs only the pack's hook tests. Tests never read or write your real
`~/.marcsh`: a preload file points every test at a temporary folder. Some tests make commits in
temporary repositories, so git needs a user name and email.

To try the brigadev pack from this checkout, see
[packs/brigadev/README.md](packs/brigadev/README.md#try-it-from-this-checkout).

## License

marcsh is [MIT](LICENSE) licensed.
