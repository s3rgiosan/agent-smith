# Claude Scripts

Part of [Agent Smith](../../README.md): tools, scripts and skills for agent-driven development.

Shell scripts that keep Claude Code installations running smoothly: a status line worth looking at, installers for this repo's commands and skills, a manager for the projects a Claude home collects, and a picker for spinner verb themes.

Each script runs in place from a clone of the repo and prints its flags with `--help`. Every script also has an extensionless symlink (`claude_statusline`, `install_claude_commands`, `install_claude_skills`, `manage_claude_projects`, `manage_claude_spinner_verbs`) that runs it.

```bash
git clone https://github.com/s3rgiosan/agent-smith.git
cd agent-smith/claude/scripts
```

---

## `claude_statusline.sh`

Everything you'd otherwise go looking for, right under the prompt: which account you're on, how much context is left, and how close you are to the rate limits. Claude Code runs the script with the session's JSON on stdin and draws its output as three powerline rows:

```
 macbook   Personal   Opus 5.5 (1M)   Extra high   Normal
 $12.50   8%   5h 24% (14:30)   7d 41% (Fri 09:00)
 0/3   agent-smith   main*   #42 changes requested   my-feature
```

### Row 1: who and what

| Segment | Example | Why it's there |
|---------|---------|----------------|
| Host | `macbook` | The machine Claude Code runs on, so a session on a server never passes for a local one. |
| Account | `Personal` | Two Claude homes look the same; this one tells you which you're in. |
| Model | `Opus 5.5 (1M)` | The model, by its product name. `(1M)` marks the 1M-token context window. |
| Thinking | `Extra high` | Effort level (`Low` to `Max`), or `Off`. It changes with `/effort`. |
| Speed | `Fast` / `Normal` | Whether fast mode is on. |

### Row 2: how much is left

| Segment | Example | Why it's there |
|---------|---------|----------------|
| Cost | `$12.50` | Session cost at list price. On a claude.ai plan it's an estimate, not a bill. |
| Context | `8%` | Context window used: your cue to `/compact` or start fresh. |
| 5-hour limit | `5h 24% (14:30)` | Usage of the 5-hour window and when it resets. |
| 7-day limit | `7d 41% (Fri 09:00)` | Usage of the weekly window and when it resets. |

### Row 3: where you are

| Segment | Example | Why it's there |
|---------|---------|----------------|
| tsk | `0/3` | Tasks done this session/total for the folder's tsk project. Total is live tasks plus those done this session; `0/0` when there are none. |
| Project | `agent-smith` | The git repository, or the project folder outside one. |
| Branch | `main*` | Current branch; `*` when the working tree has changes. |
| Pull request | `#42 changes requested` | The open PR for the branch and its review state. |
| Worktree | `my-feature` | The worktree the session runs in. |

Segments with nothing to say stay out of the way: rate limits show only on claude.ai plans, the pull request only while one is open, the worktree only in a worktree session, and tsk progress only when `tsk` is installed. Colours run on across the rows, so no two neighbours match.

Tasks already done when the session starts don't count. The script saves their ids on the session's first update, in `~/.cache/claude-statusline/` (or `$XDG_CACHE_HOME`), and removes files older than 30 days. A resumed session keeps its count.

### Set it up

Point a Claude home's `settings.json` at the script:

```json
"statusLine": {
  "type": "command",
  "command": "/path/to/agent-smith/claude/scripts/claude_statusline.sh --account Work --theme onedark",
  "padding": 0
}
```

The line shows up on the next update (a reply, a mode change, `/compact`). Edits to the script apply on the next update too.

| Flag | Description |
|------|-------------|
| `--account` | Account name for the first segment (default: the folder name of `$CLAUDE_CONFIG_DIR`, or `.claude`) |
| `--theme` | Segment colours: `catppuccin-mocha` (default) or `onedark` |
| `--safe-git` | For hosts where agents write the repositories (see below) |
| `--help` | Show usage |

Every value is printed without control characters, so a folder or branch name can't send escape sequences to your terminal.

#### `--safe-git`

Claude Code runs the status line outside its Bash sandbox. On a host where agents write the repositories they work in, a repository's own config could make the status line start a program: `core.fsmonitor`, or a clean filter that `git status` runs while it refreshes the index. With `--safe-git`:

- git runs with `core.fsmonitor` and hooks off;
- `git status` is skipped, so the branch has no `*` marker;
- the tsk segment is left out.

Install the script where agents can't write it (root-owned, outside the repo) and point the `statusLine` at that copy.

Needs `jq`, a [Nerd Font](https://www.nerdfonts.com/) for the icons and a truecolor terminal for the colours.

---

## `install_claude_commands.sh`

Installs the slash commands from `claude/commands/` into a Claude home, so they show up as `/<name>` in every session.

Symlinks by default — edits in the repo take effect immediately, no reinstall. Pass `--copy` for a detached snapshot. Existing files are replaced (use `--backup` to keep a timestamped `.bak`; symlinks are replaced without one). Idempotent.

The script refuses to run when the target `commands/` folder is the repo's own `claude/commands/`, or overlaps it through a symlink. Without `--yes` it asks for confirmation, so a run with no terminal needs `--yes`.

Pass one or more command names to install (or uninstall) just those; with no names, every shipped command is processed.

```bash
# Install all commands into ~/.claude (or $CLAUDE_CONFIG_DIR)
./install_claude_commands.sh

# Install only specific commands
./install_claude_commands.sh orchestrate cf-settings-report

# Snapshot copies into a non-default Claude home
./install_claude_commands.sh --claude /Users/MrAnderson/.claude-work --copy

# Preview, then remove
./install_claude_commands.sh --uninstall --dry-run
./install_claude_commands.sh orchestrate --uninstall
```

Flags:

| Flag | Description |
|------|-------------|
| `--claude` | Path to the Claude home directory (default: `$CLAUDE_CONFIG_DIR` or `~/.claude`) |
| `--copy` | Copy the files instead of symlinking them |
| `--backup` | Save a timestamped `.bak` of any regular file being overwritten (a numeric suffix is added when the name is taken) |
| `--uninstall` | Remove the symlinks that point into this repo, then exit. Real files with a matching name (including `--copy` copies) and symlinks to other places are skipped with a warning |
| `--dry-run` | Print planned actions, write nothing |
| `--yes` | Skip the confirmation prompt |
| `--help` | Show usage |

`README.md` in the commands directory is skipped. A new session (or restart) is needed before Claude Code picks up newly installed commands.

---

## `install_claude_skills.sh`

Installs the skills from `claude/skills/` into a Claude home. A skill is a directory containing a `SKILL.md`; each such directory is installed as `<claude_home>/skills/<name>`.

Symlinks by default — edits in the repo take effect immediately, no reinstall. Pass `--copy` for a detached snapshot. Existing skill directories are replaced (use `--backup` to keep a copy; symlinks are replaced without one). Idempotent.

The script refuses to run when the target `skills/` folder is the repo's own `claude/skills/`, or overlaps it through a symlink. Without `--yes` it asks for confirmation, so a run with no terminal needs `--yes`.

Pass one or more skill names to install (or uninstall) just those; with no names, every shipped skill is processed.

```bash
# Install all skills into ~/.claude (or $CLAUDE_CONFIG_DIR)
./install_claude_skills.sh

# Install only a specific skill
./install_claude_skills.sh grill-me

# Snapshot copies into a non-default Claude home
./install_claude_skills.sh --claude /Users/MrAnderson/.claude-work --copy

# Preview, then remove
./install_claude_skills.sh --uninstall --dry-run
./install_claude_skills.sh grill-me --uninstall
```

Flags:

| Flag | Description |
|------|-------------|
| `--claude` | Path to the Claude home directory (default: `$CLAUDE_CONFIG_DIR` or `~/.claude`) |
| `--copy` | Copy the directories instead of symlinking them |
| `--backup` | Copy any skill directory being overwritten to `<claude_home>/backups/skills/<name>.<timestamp>`, outside the folder Claude Code loads skills from |
| `--uninstall` | Remove the symlinks that point into this repo, then exit. Real directories with a matching name (including `--copy` copies) and symlinks to other places are skipped with a warning |
| `--dry-run` | Print planned actions, write nothing |
| `--yes` | Skip the confirmation prompt |
| `--help` | Show usage |

Only subdirectories with a `SKILL.md` are installed. A new session (or restart) is needed before Claude Code picks up newly installed skills.

---

## `manage_claude_projects.sh`

Lists every project a Claude home knows about and lets you move or purge them. A project is any folder under `projects/` plus any entry in the Claude config file that has no folder.

Each row shows last activity, session count, and the project's real path, with markers:

| Marker | Meaning |
|--------|---------|
| `[missing]` | The path no longer exists on disk (moved or deleted) |
| `[memory]` | The project has `memory/` or `MEMORY.md` |
| `[config only]` | Only a config entry is left; there is no folder under `projects/` |

Folder names encode the path lossily (every non-alphanumeric character becomes `-`), so the real path comes from the matching config key or from the `cwd` recorded in the project's sessions. A project with neither shows its raw folder name, dimmed. Rows are sorted by path, so sub-projects sit under their parent.

Keys:

| Key | Action |
|-----|--------|
| `↑` / `↓` or `k` / `j` | Move cursor |
| `PgUp` / `PgDn` | Jump by page |
| `g` / `G` | Top / bottom |
| `space` | Tick / untick the current row |
| `a` | Tick / untick all |
| `m` | Move the project under the cursor |
| `d` | Purge the ticked projects (the cursor row when none is ticked) |
| `q` | Quit |

**Move** asks for the new path (tab-completion works; `~` and relative paths are expanded), shows a dry-run preview and asks for confirmation. For a row whose path is unknown it first asks for the old path and only accepts one that encodes to the folder name. Leaving a path prompt empty goes back to the list. A new path inside the old one, or the other way round (`/x/proj` and `/x/proj/sub`), is rejected. A move:

1. Renames the project's folder under `projects/` and the folders of its sub-projects. Folders are matched by their real path, so moving `/x/proj` leaves a sibling `/x/proj-v2` alone. When the target folder already exists, only what it lacks is moved in; anything left over stays in the old folder with a warning.
2. Rewrites path references in the text files inside those folders (sessions, subagents, memory), anchored to a path-segment boundary. A second pass rewrites `~/…` forms when the old path is inside `$HOME`. Other projects' folders and the rest of the Claude home, such as `backups/`, are left as they are.
3. Rewrites the `projects` map of the config file as JSON; the rest of the config is left as it is. When the new path already has an entry, the two are merged: the existing entry's values win and the moved entry fills in what it lacks.
4. Rewrites the `project` field of the matching entries in `history.jsonl`, so prompt history follows the project. Prompt text, and lines that are not valid JSON or UTF-8, are left as they are.

Before any write, a move checks that the config is valid JSON and that `history.jsonl` can be read. The config and `history.jsonl` are copied to `<file>.move-bak.<epoch>` before they are edited, then replaced in one step with their file mode kept. If a step fails partway, the output names the step, the steps already done, and the backups.

**Purge** lists the picked projects, asks whether to delete memory too (only when one has memory), and asks for confirmation. It removes each project's sessions and their `file-history/<session>/` backups, its `sessions-index.json`, its folder once empty, and its config entry. Purge first checks that the config is valid JSON and stops with a warning before deleting anything if it is not. A timestamped `<config>.purge-bak.<epoch>` backup is written before the config is edited. Prompt history in `history.jsonl` is kept.

After each action the list is rebuilt.

```bash
# Open the project list for ~/.claude
./manage_claude_projects.sh

# Use another Claude home (one set through CLAUDE_CONFIG_DIR)
./manage_claude_projects.sh --claude /Users/MrAnderson/.claude-work

# Preview every action without writing anything
./manage_claude_projects.sh --dry-run

# Move without the list (no confirmation)
./manage_claude_projects.sh \
  --old /Users/MrAnderson/projects \
  --new /Users/MrAnderson/work/projects
```

Flags:

| Flag | Description |
|------|-------------|
| `--claude` | Path to the Claude home (default: `~/.claude`) |
| `--old` | Original project path; with `--new`, moves without the list |
| `--new` | New project path |
| `--dry-run` | Preview every action without writing anything |
| `--backup` | Keep `.bak` copies of the session and memory files a move rewrites (`.bak.<epoch>` when a `.bak` already exists) |
| `--no-tilde` | Skip the extra `~/foo` pass on a move |
| `--help` | Show usage |

Behavior notes:

- The config file is `~/.claude.json` for the default home `~/.claude`, and `<home>/.claude.json` for any other home (where Claude Code writes it when `CLAUDE_CONFIG_DIR` is set).
- Sessions are UUID-named top-level entries of a project folder: `<uuid>.jsonl` files and `<uuid>/` dirs.
- Requires `python3`. Works with bash 3.2 (macOS) and BSD or GNU `sed`.
- The list renders inline (no alternate screen). Terminal state is restored on normal exit, `Ctrl-C`, or `SIGTERM`.

## `manage_claude_spinner_verbs.sh`

Sets the spinner verbs in a Claude Code settings file from the themes in [`claude/spinner-verbs/`](../spinner-verbs/README.md), so no JSON gets edited by hand. Run it with no flags for a menu, or use flags in scripts.

The menu asks for a settings file, then loops:

| Choice | Action |
|--------|--------|
| `1` | Use one or more themes; their verbs replace the current list |
| `2` | Add one or more themes to the current list |
| `3` | Remove one or more themes' verbs from the current list |
| `4` | Add your own phrases, one per line |
| `5` | Switch the mode between `replace` and `append` |
| `6` | Show the current verbs |
| `7` | Remove `spinnerVerbs` from the file |
| `8` | Turn the daily theme rotation on or off (user settings file only) |
| `q` | Quit |

Every change prints the before and after counts and asks for confirmation before it writes.

```bash
# Open the menu
./manage_claude_spinner_verbs.sh

# Use one theme in ~/.claude/settings.json (or $CLAUDE_CONFIG_DIR)
./manage_claude_spinner_verbs.sh --use pirate

# Stack a second theme and add a phrase of your own
./manage_claude_spinner_verbs.sh --add portuguese-football --verb "Brewing a bica"

# Add a theme to the built-in verbs, for you in this project only
./manage_claude_spinner_verbs.sh --use monty-python --mode append --scope local

# Remove the spinner verbs from ~/.claude/settings.json
./manage_claude_spinner_verbs.sh --reset

# Rotate all themes, one each day
./manage_claude_spinner_verbs.sh --install-rotation

# Rotate only two themes
./manage_claude_spinner_verbs.sh --install-rotation --themes portuguese,portuguese-football
```

Flags:

| Flag | Description |
|------|-------------|
| `--use` | Replace the current verbs with a theme's verbs (repeat to combine themes) |
| `--add` | Add a theme's verbs to the current verbs (repeatable) |
| `--remove` | Remove a theme's verbs from the current verbs (repeatable) |
| `--verb` | Add one phrase of your own (repeatable) |
| `--mode` | `replace` (only these verbs) or `append` (these plus Claude Code's built-in verbs); default: the current mode, else `replace` |
| `--reset` | Remove `spinnerVerbs` from the settings file |
| `--show` | Print the current verbs |
| `--list` | Print the available themes |
| `--install-rotation` | Add a `SessionStart` hook that runs `--rotate`, then set the theme of the day (user scope only) |
| `--remove-rotation` | Remove that hook; the current verbs stay |
| `--rotate` | Set the theme of the day; the hook runs this, and it prints nothing unless an error occurs |
| `--themes` | Comma-separated themes for the rotation (default: all themes) |
| `--scope` | `user` (default): `<claude_home>/settings.json`; `project`: `<dir>/.claude/settings.json`; `local`: `<dir>/.claude/settings.local.json` |
| `--claude` | Path to the Claude home for the `user` scope (default: `$CLAUDE_CONFIG_DIR` or `~/.claude`) |
| `--project` | Project directory for the `project` and `local` scopes (default: the current directory) |
| `--backup` | Save a timestamped copy of the settings file under `<claude_home>/backups/spinner-verbs/` before a change |
| `--dry-run` | Print the planned change, write nothing |
| `--yes` | Skip the confirmation prompt |
| `--help` | Show usage |

Behavior notes:

- A theme is a file name from `claude/spinner-verbs/` without `.json`, or a path to any JSON file in the same format.
- Duplicate verbs are skipped. A list that ends up empty removes `spinnerVerbs` from the file.
- Other keys in the settings file are kept. The file is written in one step, with its indent and file mode kept; a symlinked settings file stays a symlink.
- A settings file that is not valid JSON is left alone. A `spinnerVerbs` with an unexpected shape can only be removed (`--reset`).
- The script warns when another scope's file also sets `spinnerVerbs`.

Daily rotation:

- `--install-rotation` adds a `SessionStart` hook to `<claude_home>/settings.json`. The hook runs this script from the clone with `--rotate`, so moving or deleting the clone breaks it; run `--install-rotation` again from the new place.
- Each UTC day shows the next theme, in alphabetical order or in the `--themes` order. Without `--themes`, a new theme file joins the rotation after a `git pull`, and the order shifts.
- The rotation keeps the current mode, and it writes nothing when the theme of the day is already set.
- Manual changes in the user settings file last until the next session start, when the hook sets the theme of the day again.
- Requires `python3`. Works with bash 3.2 (macOS).

---

## What's Inside

```
scripts/
├── README.md                      ← you are here
├── claude_statusline.sh           ← three-row powerline status line
├── install_claude_commands.sh     ← installs claude/commands/ into a Claude home
├── install_claude_skills.sh       ← installs claude/skills/ into a Claude home
├── manage_claude_projects.sh      ← moves and purges a Claude home's projects
├── manage_claude_spinner_verbs.sh ← sets spinner verb themes in a settings file
└── <name>                         ← extensionless symlink to each <name>.sh
```

---

## License

[MIT](../../LICENSE)
