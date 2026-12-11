# Cheatsheet

Keys, editor bindings, and conventions from this repo. For aliases, functions,
scripts, and git aliases, run `cmds` (or `cmds <context>`, e.g. `cmds git`) —
it reads them straight from the source. Shell is zsh in **vi mode**, so `ESC` →
normal mode, `i` → insert.

- [Shell](#shell)
- [Key bindings](#key-bindings)
- [fzf](#fzf)
- [note](#note--task-runner-over-notes)
- [Git](#git)
- [tmux](#tmux)
- [vim](#vim)
- [REPLs](#repls)
- [Maintenance](#maintenance)

---

## Shell

| Type | Get |
| --- | --- |
| `Documents/notes` | Bare directory path = `cd` into it (`AUTOCD`) |
| `cmd # note to self` | `#` comments work at the prompt |
| `<space>secret-cmd` | Leading space keeps the command out of history |
| `!!` | Previous command — expands inline when you hit `Space` |
| `!$` | Last argument of the previous command |
| `~dl` | Named directory for `~/Downloads` — works anywhere a path does |
| `doc<Tab>` | Case-insensitive completion → `Documents` |
| `<Tab><Tab>` | Interactive completion menu — arrow or `Tab` through matches |

---

## Key bindings

### `^O` leader (custom widgets)

| Press | Get |
| --- | --- |
| `^O c` | Copy the current command line to the clipboard |
| `^O g c` | Insert `git commit -m ""` with the cursor between the quotes |

### Line editing

| Press | Get |
| --- | --- |
| `↑` / `↓` | History **substring** search on what you've typed so far |
| `Ctrl+←` / `Ctrl+→` | Move by word |
| `Ctrl+K` | Kill to end of line |
| `→` / `End` | Accept the autosuggestion |
| `ESC` then `v` | Open the current command in `$EDITOR` |
| `ESC` then `cw` / `ci"` / `dd` / `.` | vi normal mode on the command line |

---

## fzf

| Press | Get |
| --- | --- |
| `Ctrl+T` | Paste a file path onto the line (with `bat` preview) |
| `Ctrl+R` | Fuzzy history search |
| `Alt+C` | `cd` into a subdirectory |
| `**<Tab>` | Fuzzy completion trigger after any command |

---

## `note` — task runner over `~/.notes`

| Type | Get |
| --- | --- |
| `note` | Help |
| `note <path>` | Display a note (`glow`, or `bat` + copy for `snippets/*`) |
| `note find` | Fuzzy-pick, then display |
| `note copy` | Fuzzy-pick, then copy to clipboard |
| `note edit` | Fuzzy-pick, then open in `$EDITOR` |
| `note new <path>` | Create dirs as needed and edit |
| `note log <name>` | New timestamped note under `log/` |
| `note search <pattern>` | `rg` across all notes |
| `note list` | List every note |
| `note persist` | `git add . && git commit && git push` in the notes repo |

---

## Git

### In the pager (delta)

| Press | Get |
| --- | --- |
| `n` / `N` | Jump to the next / previous diff section |

### Commit messages

Conventional Commits, imperative, lowercase, ≤50 chars.

```
feat(zsh): add bookmarks module
fix(git): quote paths in sweep alias
feat(api)!: drop v1 endpoints
```

Types: `feat` `fix` `perf` `refactor` `style` `docs` `test` `build` `ci`
`chore` `revert`.

---

## tmux

**Prefix is `Ctrl+X`** (not `Ctrl+B`).

| Press | Get |
| --- | --- |
| `prefix r` | Reload `~/.config/tmux/tmux.conf` |
| `prefix \|` / `prefix -` | Split vertical / horizontal, keeping the current path |
| `prefix c` | New window in the current path |
| `prefix h j k l` | Select pane left/down/up/right |
| `prefix H J K L` | Resize pane by 5 (repeatable) |
| `prefix I` | Install plugins (TPM) |
| `Ctrl+L` | Clear screen **and** scrollback (no prefix needed) |

### Copy mode (vi keys)

| Press | Get |
| --- | --- |
| `prefix ESC` | Enter copy mode |
| `v` / `V` / `r` | Begin selection / select line / rectangle toggle |
| `y` | Copy and exit |
| `prefix p` | Paste buffer |
| `prefix Ctrl+C` / `prefix Ctrl+V` | tmux buffer ↔ macOS clipboard |
| Mouse drag | Selects and copies to the macOS clipboard on release |

---

## vim

Leader is `,`.

| Press | Get |
| --- | --- |
| `jj` | Escape to normal mode |
| `,,` | Switch to the previous file |
| `,t` | FZF file finder |
| `,p` | FZF buffer list |
| `,a` | `Ack!` search (uses `ag` when present) |
| `,e` / `,v` | Edit / view a file in the current file's directory |
| `,l` | Toggle invisible characters |
| `,rt` | Remove trailing whitespace |
| `,d` | Dash lookup for the word under the cursor |
| `gV` | Visually reselect the last edited or pasted text |
| `Ctrl+h/j/k/l` | Window navigation |
| `Ctrl+]` / `g Ctrl+]` | Jump to tag / pick from ambiguous matches |
| `%%` (cmdline) | Expands to the current file's directory |
| `w!!` (cmdline) | Save with sudo |
| `F2` | Toggle paste mode |

### Tabs

`,tt` new · `,te` edit · `,tc` close · `,to` only · `,tn` next · `,tp` prev ·
`,tf` first · `,tl` last · `,tm` move

### Alignment (Tabular)

`,ae` on `=` · `,ar` on `=>` · `,at` on `|` · `,ac` on `:`
Markdown tables auto-align as you type `|`.

### Ruby / RSpec

| Press | Get |
| --- | --- |
| `,r` | Send the current test file to tmux |
| `,R` | Send the focused test (cursor line) to tmux |
| `,g` | Run the whole suite (detects zeus / `bin/rspec_all` / `bin/rspec`) |
| `F7` / `F6` | xmpfilter run / mark |
| `:PromoteToLet` | Turn `foo = bar` into `let(:foo) { bar }` |

### Code Climate

`,aa` project · `,ao` open files · `,af` current file

### In an fzf window

`Ctrl+T` tab · `Ctrl+X` split · `Ctrl+V` vsplit · `Ctrl+Q` → quickfix list

### Commands

| Type | Get |
| --- | --- |
| `:Shell <cmd>` | Run a shell command into a scratch buffer |
| `:TagFiles` | List the active tag files |
| `:PlugInstall` / `:PlugClean!` | vim-plug install / prune |

---

## REPLs

### psql

| Type | Get |
| --- | --- |
| `:show_slow_queries` | Saved query — top 100 statements by total time from `pg_stat_statements` |

### pry

`c` continue · `s` step · `n` next · `f` finish

### irb

| Type | Get |
| --- | --- |
| `ap obj` | `awesome_print` an object |
| `y obj` | Dump an object as YAML |

---

## Maintenance

| Type | When |
| --- | --- |
| `rcup` | After pulling changes, or adding a new file to the repo |
| `env RCRC=$HOME/Workspaces/dotfiles/rcrc rcup` | First install only |
| `mise run lint` | **Required** after editing `hooks/`, `local/bin/`, `.mise/tasks/`, or `config/zsh/` |
| `exec zsh` | Reload the shell after a config change |
| `prefix r` | Reload tmux config |
| `:PlugInstall` | After adding to `vimrc.bundles` |
| `brew upgrade` | Quarterly, alongside a `CLAUDE.md` review |
