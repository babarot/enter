# enter

Press Enter. See where you are.

![](https://gazo.dev/assets/549097a1-1d5a-4548-8c94-c7b6ff222e85.png)

[![Tests](https://github.com/babarot/enter/actions/workflows/build.yaml/badge.svg)](https://github.com/babarot/enter/actions/workflows/build.yaml)
[![Coverage](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/babarot/5f07873547f89c2d2b930848a96e9113/raw/enter-coverage.json)](https://github.com/babarot/enter/actions/workflows/build.yaml)

## Why

We deal with more context than ever. Git branch, Kubernetes cluster, GCP project, Claude Code usage, Codex CLI config — all things you need to be aware of, and all things that change depending on where you are.

The traditional answer is to cram this into your shell prompt or tmux statusline. But that approach doesn't scale: the prompt gets long, the statusline gets crowded, and neither adapts well to what actually matters in each directory.

**enter** takes a different approach. Instead of displaying context *all the time*, it shows it **on demand** — when you press Enter on an empty command line. It detects the current directory, figures out what's relevant (git repo? Claude Code project? Kubernetes context?), and displays a clean, structured summary. Nothing clutters your prompt. Nothing runs on every command. Just press Enter when you need to know.

- **Directory-aware**: Only shows what's relevant. Git info appears in repos, Claude usage appears in Claude projects, Codex config appears in Codex projects, kube context appears when configured.
- **Pluggable**: Each info source (git, kube, gcp, claude, codex, ls) is an independent module. Enable what you need.
- **Configurable display**: Table or inline format. Tree-style keys. Themes. Symbol customization. All via a single YAML file.
- **Fast**: All modules run in parallel. The display order follows your config file — no extra `order` fields needed.

## Install

**Homebrew**:

```bash
brew install babarot/tap/enter
```

**go install**:

```bash
go install github.com/babarot/enter/cmd/enter@latest
```

**Build from source**:

```bash
git clone https://github.com/babarot/enter.git
cd enter
make build
```

## Verifying a release

Each asset of a release, and its checksums file, comes with a [build provenance attestation](https://docs.github.com/en/actions/security-for-github-actions/using-artifact-attestations/using-artifact-attestations-to-establish-provenance-for-builds) made by the release workflow. Check that an asset you downloaded was built by that workflow from this repository with the [GitHub CLI](https://cli.github.com/manual/gh_attestation_verify):

```bash
gh attestation verify enter_Linux_x86_64.tar.gz \
  --repo babarot/enter \
  --signer-workflow babarot/enter/.github/workflows/release.yaml \
  --source-ref refs/heads/main
```

A checksum taken from the same release only shows that the download matches that release; the attestation also shows that the asset was built by this repository's release workflow, not uploaded from somewhere else. Releases before the first one with attestations have none.

## Setup

Add to your shell config:

**zsh** (`~/.zshrc`):

```zsh
eval "$(enter --init-shell zsh)"
```

**bash** (`~/.bashrc`):

```bash
eval "$(enter --init-shell bash)"
```

Only fires on **empty Enter** (pressing Enter with no command). Running commands like `ls` or `git status` will not trigger the display.

How it works:
- **zsh**: Uses `bindkey '^m'` with a custom widget + `precmd` hook. The widget sets a flag on empty input, and `precmd` runs `enter` only when the flag is set. This avoids overriding `accept-line` directly, preventing conflicts with other plugins (fzf-tab, etc.).
- **bash**: Uses `DEBUG` trap + `PROMPT_COMMAND` to detect whether a command was entered.

## Options

```
--format <table|inline>           Display format (overrides config)
--theme <name>                    Color theme (overrides config)
--config <path>                   Path to config file
--last-dir <path>                 Previous directory (for trigger: on_cd)
--init-shell <zsh|bash>           Print shell integration snippet
--init-config                     Generate default config file
--edit-config                     Open config file in $EDITOR
--version, -v                     Show version
--help                            Show help
```

## Configuration

Config file location: `~/.config/enter/config.yaml`

Generate a default config:

```bash
enter --init-config
```

Edit the config in your editor:

```bash
enter --edit-config
```

### Full Config Reference

```yaml
# Color theme: default | tokyo-night | catppuccin | dracula | nord | gruvbox
theme: "default"

# Display format:
#   table  - bordered table with labeled rows (default)
#   inline - single line with separator
format: "table"

# Separator between segments in inline format
separator: " │ "

# When to show output on empty Enter:
#   always - every empty Enter (default)
#   on_cd  - only when directory changed
trigger: "always"

# Key display style in table format:
#   flat - "git.summary"
#   tree - "├── summary"
key_style: "tree"

# Module display order follows YAML key order.
# Reorder sections below to change display order.
# Unlisted modules are appended in default order.
modules:
  cwd:
    enabled: true
    style: "short"             # short | parent | full | basename

  git:
    enabled: true
    indicator: true            # show "not a git repo" outside repos
    fields:                    # list fields to display (order matters, omit to hide)
      url:                     # repository HTTPS URL (parsed from remote)
      cwd:
        style: "tree"          # breadcrumb | tree
      summary:
        symbols:
          unstaged: "*"
          staged: "+"
          stash: "$"
          untracked: "%"
          ahead: "↑"
          behind: "↓"
      status:
        style: "short"         # short | long
      worktree:
        mode: "auto"           # auto (linked worktree only) | always
      base:
        ref: ""                # "" = origin/HEAD → origin/main → origin/master
        mode: "auto"           # auto (hide when upstream is the base) | always
        fetch_age: true        # show time since last fetch

  kube:
    enabled: false
    fields:
      context:
        clean: true            # strip cloud provider prefixes (GKE/EKS/AKS)

  gcp:
    enabled: false
    # when:                    # conditional display (see below)
    #   dir: "~/src/github.com/mycompany/**"
    #   git_repo: true         # only inside git repos (false = only outside)

  claude:
    enabled: true
    mode: "auto"               # always | auto
    fields:                    # list fields to display (order matters, omit to hide)
      usage:
        bar_style: "block"     # block (▰▱) | dot (●○) | fill (█░)
        time_style: "absolute" # absolute (3:00pm) | relative (22m left)
        cache_ttl: 120         # cache duration in seconds
      config:
        mode: "auto"           # always (show ✓/✗) | auto (show existing only)

  codex:
    enabled: true
    mode: "auto"               # always | auto
    fields:                    # list fields to display (order matters, omit to hide)
      config:
        mode: "auto"           # always (show ✓/✗) | auto (show existing only)

  ls:
    enabled: false
    cmd: "ls"                  # command to run (e.g. "eza --icons --color=always .", "tree -L 1")
```

### Table Row Keys

| Key | Source | Description |
|-----|--------|-------------|
| `cwd` | cwd module | Current working directory |
| `git.url` | `fields: url:` | Repository HTTPS URL |
| `git.cwd` | `fields: cwd:` | Position in repo (breadcrumb or tree) |
| `git.summary` | `fields: summary:` | Branch, flags, ahead/behind, operation |
| `git.status` | `fields: status:` | git status output (short or long) |
| `git.worktree` | `fields: worktree:` | Linked worktree and the path of the main worktree |
| `git.base` | `fields: base:` | Commits ahead/behind the base branch, with time since last fetch |
| `kube.context` | `fields: context:` | Kubernetes context (cleaned if `clean: true`) |
| `kube.namespace` | `fields: context:` | Kubernetes namespace (defaults to "default") |
| `kube.cluster` | `fields: context:` | Kubernetes cluster name |
| `gcp.project` | gcp module | GCP project name |
| `gcp.account` | gcp module | GCP account email |
| `gcp.region` | gcp module | Compute region |
| `gcp.config` | gcp module | Active gcloud config (hidden if "default") |
| `claude.usage.5h` | `fields: usage:` | 5-hour rolling window utilization |
| `claude.usage.7d` | `fields: usage:` | 7-day rolling window utilization |
| `claude.config` | `fields: config:` | Project config status (CLAUDE.md, rules, skills, etc.) |
| `codex.config` | `fields: config:` | Project config status (AGENTS.md, config.toml, etc.) |
| `ls` | ls module | Output of the configured command |

### Themes

Six built-in themes:

| Theme | Description |
|-------|-------------|
| `default` | Balanced palette for dark terminals |
| `tokyo-night` | Based on Tokyo Night color scheme |
| `catppuccin` | Based on Catppuccin Mocha |
| `dracula` | Based on Dracula theme |
| `nord` | Based on Nord color scheme |
| `gruvbox` | Based on Gruvbox dark |

### Module Order

The display order of modules is determined by the key order in the config file. Simply reorder the module sections to change the display order:

```yaml
modules:
  claude:    # ← shown first
    enabled: true
  git:       # ← shown second
    enabled: true
  cwd:       # ← shown third
    enabled: true
```

Modules not listed in the config file are appended in default order (`cwd`, `git`, `kube`, `gcp`, `claude`, `codex`, `ls`).

### Field Visibility

Each module's `fields:` section controls **which fields are displayed** and **in what order**. Visibility is determined by presence — there is no `enabled` flag on individual fields.

| Situation | Behavior |
|-----------|----------|
| `fields:` not specified | All fields shown in default order |
| `fields:` with listed keys | Only listed fields shown, in listed order |
| Empty key (e.g. `url:`) | Field is shown with default settings |
| Field omitted from `fields:` | Field is hidden |
| `fields:` with no keys | Warning emitted, no fields shown |

```yaml
modules:
  git:
    enabled: true
    fields:
      status:      # ← shown first
        style: "short"
      summary:     # ← shown second
        symbols: ...
      cwd:         # ← shown third
        style: "tree"
      # url is omitted → hidden
```

No separate `order` field is needed. Both module order and sub-key order are driven entirely by YAML key order.

### Conditional Display

Each module supports a `when` field that controls when the module is shown based on the current working directory. If `when` is not set, the module is always shown (when enabled).

```yaml
modules:
  gcp:
    enabled: true
    when:
      dir: "**/github.com/mycompany/**"

  kube:
    enabled: true
    when:
      dir:
        - "**/github.com/mycompany/**"
        - "**/k8s-*/**"

  # Only show inside git repos
  git:
    enabled: true
    when:
      git_repo: true

  # Only show outside git repos
  cwd:
    enabled: true
    when:
      git_repo: false

  # Conditions can be combined (AND logic)
  claude:
    enabled: true
    when:
      dir: "~/src/**"
      git_repo: true
```

- `dir` accepts a single glob pattern or a list of patterns
- Multiple `dir` patterns are OR'd — the module is shown if **any** pattern matches the current directory
- Patterns use [doublestar](https://github.com/bmatcuk/doublestar) glob syntax (`**` matches any number of path segments)
- `~/` is expanded to the home directory
- `git_repo` accepts `true` or `false` — controls whether the module is shown inside or outside git repositories
- When multiple conditions are specified (`dir` + `git_repo`), all must match (AND logic)

| Condition | Behavior |
|-----------|----------|
| `enabled: false` | Module is always hidden (condition is not evaluated) |
| `enabled: true`, no `when` | Module is always shown |
| `enabled: true`, `when.dir` set | Module is shown only when cwd matches |
| `enabled: true`, `when.git_repo` set | Module is shown only when git repo condition matches |

### Ls Module

The `ls` module runs an arbitrary command and displays its output. Useful for showing directory contents with tools like `eza`, `tree`, or plain `ls`.

```yaml
modules:
  ls:
    enabled: true
    cmd: "eza --long --group-directories-first --icons=always --color=always ."
```

- `cmd` is passed to `sh -c`, so shell features (pipes, `&&`, quoting) work as expected
- YAML block scalars (`|`) are supported — newlines are collapsed into spaces before execution
- ANSI color codes from the command are preserved in the output
- If the command fails, stderr is shown in the output for debugging
- Commands have a 5-second timeout to prevent hangs

Multi-line example:

```yaml
modules:
  ls:
    enabled: true
    cmd: |
      eza
      --long
      --group-directories-first
      --icons=always
      --color=always
      .
    when:
      git_repo: false
```

### Git Symbols

The `symbols` map in the git config customizes the status indicators shown in `git.summary`:

```
(main *+$% ↑1↓2|REBASE 3/5)
       ││││ │ │  └── in-progress operation
       ││││ │ └── commits behind upstream
       ││││ └── commits ahead of upstream
       │││└── untracked files
       ││└── stash entries
       │└── staged changes
       └── unstaged changes
```

### Worktree and Base

`git.summary` shows ahead/behind against the branch's upstream. That does not tell you how far you are from `main` when the upstream is a different branch, as with a topic branch pushed to `origin/<topic>` or a worktree created by a tool that sets its own upstream. `worktree` and `base` cover this:

```
├── worktree │ linked ← ~/src/github.com/owner/repo
├── base     │ origin/main ↓10 (fetched 1m ago)
```

- `worktree` shows `linked` inside a worktree added by `git worktree add`, with the path of the main worktree. In `mode: "always"` it also shows `main worktree` in the main one
- `base` counts commits between `HEAD` and the base ref. With `ref: ""` the base is `origin/HEAD`, falling back to `origin/main` and then `origin/master`
- In `mode: "auto"`, `base` is hidden when the upstream is the base itself (e.g. `main` tracking `origin/main`), since `git.summary` already shows the same counts
- `base` reuses the `ahead` / `behind` symbols of `summary`
- enter never fetches, so the counts are as fresh as the last fetch. `fetch_age` shows how old they are. It takes the latest of the base ref's reflog and every worktree's `FETCH_HEAD`, because `FETCH_HEAD` is written per worktree while remote-tracking refs are shared

## License

MIT
