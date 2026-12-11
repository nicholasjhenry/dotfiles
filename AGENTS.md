# AGENTS.md

Personal macOS dotfiles. Single-user, managed with [rcm](https://github.com/thoughtbot/rcm). XDG-compliant zsh setup; bash scripts in `local/bin/`. No build system, no tests — edit, reload shell, observe.

## Architecture

- `zshenv` (→ `~/.zshenv`) sets XDG paths and `ZDOTDIR=$XDG_CONFIG_HOME/zsh`.
- `$ZDOTDIR/.zshrc` (written by `hooks/post-up`) sources `$ZDOTDIR/main`, which is the orchestrator.
- `config/zsh/main` has a **critical ordering contract**:
  1. `env` → `plugins` → `completion` (ordered prelude — fpath populated before `compinit`)
  2. feature modules (`commands/*`, `bindkey`, `bookmarks`, `fzf`, `mise`, etc. — order-independent)
  3. `prompt` (last, installs precmd hooks)
  4. `~/.config/secrets/shrc` (last of all — overrides everything)
- `hooks/post-up` runs after `rcup`: creates XDG dirs, bootstraps vim-plug + TPM, appends the `source $ZDOTDIR/main` line, provisions `~/.config/secrets/gitconfig` from 1Password.
- Secrets (`~/.config/secrets/`) live **outside the repo**. `gitconfig` is required because `commit.gpgsign = true`.

## Tech stack

- macOS, zsh, bash 3.2+ (system bash) for `local/bin/` scripts
- Homebrew-installed: starship, mise (runtimes + repo tasks), sheldon, eza, fd, fzf, bat, ripgrep, delta, gh, jq, glow, terminal-notifier, coreutils (`timeout`)
- Lint: shfmt, shellcheck (via `mise run lint`)
- 1Password CLI (`op`) for secret provisioning
- vim 9 (EDITOR fallback; Zed is primary editor)
- Format shell files with `shfmt -i 2` (2-space indent, Google style)

## Layout

```
zshenv              XDG + ZDOTDIR
rcrc                rcm config (which dirs to symlink)
config/zsh/         shell modules, sourced by main
config/zsh/commands/ zsh custom commands, one file per context (github, elixir, system, …)
config/git/         git config (incl. git aliases) + delta + commit template
config/{tmux,ghostty,mise,sheldon,zed,irb,pry,psql,ctags}/, config/starship.toml
local/bin/          scripts (custom commands; `cmds` lists them all)
hooks/post-up       rcm post-install hook
.mise/tasks/        repo dev tasks (`mise run lint`); hidden so rcm skips it
CHEATSHEET.md       keys, bindings, conventions — what `cmds` can't list; `tip` samples it
vim/, vimrc, vimrc.bundles
```

## Conventions

- **"Custom command"** means anything defined here that you type: a zsh alias or function (`config/zsh/`), a script (`local/bin/`), or a git alias (`config/git/config`). `cmds` lists them all; "command" alone also covers builtins and third-party binaries.
- **Name custom commands by context, with hyphens.** Prefix with the context so `<prefix><Tab>` lists the group: `ex-` (elixir), `gh-` (github), `claude-` (anthropic). Git helpers become git aliases (`git can`), or a `git-<name>` script, which git also runs as `git <name>`. zsh custom commands go in `config/zsh/commands/<context>`; scripts carry a `# Context: <context>` line in their header, since `cmds` groups by it (missing → `misc`).
- **Comments: WHY only.** Never describe what the code does. Every existing comment in this repo explains a non-obvious reason (a bug worked around, an ordering constraint, a shell quirk). If the WHY is obvious, omit the comment.
- **Exception: custom command doc headers.** Every custom command gets a header comment whose first sentence summarises it — `cmds` and `tip` display that sentence — followed by usage/examples for anything non-trivial.
- **`set -euo pipefail`** at the top of every bash script in `local/bin/` and `hooks/`.
- **Quote paths.** Recent history is mostly hardening quotes — don't regress.
- **Run `mise run lint`** after editing anything under `hooks/`, `local/bin/`, `.mise/tasks/`, or `config/zsh/` — it runs `shfmt -i 2 -d` and `shellcheck` over those trees, and a change isn't done until it's clean.
- **Guard optional tools:** `command -v bat >/dev/null && export MANPAGER=...`. Never assume Homebrew tools are present.
- **Cache expensive shell-outs once:** see `BREW_PREFIX` in `config/zsh/env`, reused by `plugins`, `completion`, `homebrew`.
- **XDG everywhere:** `HISTFILE="$XDG_STATE_HOME/zsh/history"`, `PSQLRC="$XDG_CONFIG_HOME/psql/psqlrc"`, etc. New tool configs go under `$XDG_CONFIG_HOME/<tool>/`.
- **Pick the simplest kind of custom command that works,** in this order:
  1. **git alias** (`config/git/config`) — a pure git operation: `git can`.
  2. **zsh alias** — static text, arguments only at the end: `ll`, `gh-ciw`. Global and suffix aliases can only be aliases.
  3. **zsh function** — only when it must run in the current shell: changes shell state (`cd`, `export`, `setopt`), is a zle widget, or reads shell variables/aliases/history.
  4. **script** (`local/bin/`) — everything else with logic. Scripts are callable from `xargs`, git, mise, and other programs (functions aren't), run under `set -euo pipefail`, lint as real bash, and cost nothing at shell startup. When in doubt, script.
- **Don't shadow builtins.** See `find_note` (not `find`) in `local/bin/note`.
- **No extensions on `config/zsh/` modules.** They're sourced by `main`, not executed — name by role (`env`, `fzf`, `history`), not language. Adding `.zsh` would churn every `source` line for editor syntax detection that belongs in editor config instead.

## Real examples

Guarded export (`config/zsh/env`):

~~~sh
command -v bat >/dev/null && export MANPAGER="sh -c 'col -bx | bat -l man -p'"
~~~

Idempotent append (`hooks/post-up`):

~~~sh
if ! grep -Fqs "$text" "$zshrc"; then
  printf "\n%s\n" "$text" >>"$zshrc"
fi
~~~

Script doc header (`local/bin/gh-pr-json` — pattern to follow for custom commands; `cmds` shows the first sentence and groups by `Context:`):

~~~sh
#!/usr/bin/env bash
#
# Print a pull request's body, comments, reviews, and metadata as one JSON
# object.
#
# Usage:
#
#    gh-pr-json [PR]   # number, URL, or branch; omitted, the current branch's PR
#
# Context: github
#

set -euo pipefail
~~~

## Do NOT

- **Don't add abstractions.** These are shell scripts — the simplest thing that works wins. No wrapper functions, no "framework", no indirection layer. Three similar lines beat a premature helper.
- **Don't add backward-compat shims.** Personal repo — break forward, delete the old code.
- **Don't write WHAT comments.** `# Set PATH` above `export PATH=...` is noise.
- **Don't use `xargs` to load env files** — quotes and spaces break it. Use `set -a; source ./.env; set +a` (see `local/bin/note`).
- **Don't use `echo -e`.** Use `printf` — portable and explicit.
- **Don't shell out repeatedly for the same value.** Cache it in a variable at first use (see `BREW_PREFIX`).
- **Don't break the `config/zsh/main` ordering.** Plugins must run before completion; secrets must be last. If unsure, ask before reordering.
- **Don't commit secrets or the contents of `~/.config/secrets/`.** That directory is intentionally outside the repo.

## Maintenance

- Update this file when: a new tool joins the stack, a new convention emerges from a commit-fix cycle, or an AI session keeps making the same mistake.
- Quarterly review aligned with `brew upgrade` cycles.
