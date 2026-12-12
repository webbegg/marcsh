# Security

## Reporting a vulnerability

Please don't open a public issue. Report it privately through
[GitHub's private vulnerability reporting](https://github.com/webbegg/marcsh/security/advisories/new),
with what you found, how to reproduce it, the version (`marcsh --version`) and what it lets an
attacker do. You'll get a reply as soon as possible, and credit in the fix if you want it.

## What matters most

marcsh is pre-1.0 and only the latest release gets fixes. It lets a model read your files and run
commands, so these are the boundaries we care about most. [docs/security.md](docs/security.md)
describes each one in full, and lists what marcsh does not protect against: a command you approve
runs with your permissions and is not sandboxed.

- **Approvals.** On pi, every tool call asks first unless it is a read, a question, a subagent
  start (whose own calls ask) or a look at this session's own background work, and the Plan agent
  cannot write files or run commands. The git
  guard blocks commits on the default branch and always asks before `git push`, `gh pr create`,
  `gh pr merge` and package publishing. A way for a direct tool call to run without the prompt it
  should get, or for a read-only agent to write, is a vulnerability.
- **Project trust.** A project's `.pi/` files (settings, extensions, MCP servers), its
  `.marcsh/commands` and its git filter drivers are not used until the user reviews them, and stop
  applying when they change. marcsh never runs `git status` in a repository whose git settings are
  not trusted as they are now.
- **Packs.** A pack is fetched from a public repository over HTTPS only, with credential helpers
  and password prompts off, and without hooks, submodules or large-file downloads. Symlinks out of
  the pack and packs over the size limits are rejected, MCP servers from a pack never run, and a
  pack's hooks stay off until the user reviews the exact commands and files of that commit.
- **Secrets.** pi's provider logins are stored in `~/.marcsh/agent`, readable only by the user.
  Before tool output is saved in `~/.marcsh/marcsh.db`, marcsh hides the secrets it recognises
  (`Bearer` tokens, `sk-` keys, JWTs). Secret-looking values in the command lines of leftover
  processes are hidden too, in `/ps` and from the agent.
- **Startup.** The `marcsh` launcher starts Bun without reading a `.env` or `bunfig.toml` from the
  folder it runs in, so a repository cannot change how marcsh starts.
- **Installer and upgrade.** `install.sh` checks the release archive's checksum and never uses
  `sudo`. `marcsh upgrade` accepts only an `https://` installer address (plain `http` only for
  `127.0.0.1` and `localhost`), and every redirect must pass the same rule.
- **Stopping processes.** marcsh stops only leftover processes that carry this run's random
  `MARCSH_SESSION` marker, and checks the marker and start time again right before each signal.
- **Background results.** Output from background work is given to the agent as data, never as the
  user's words, and a `/command` in it is not run.
