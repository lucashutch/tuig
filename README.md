# Tuig

**A mouse-first Git client for the terminal.**

Tuig, pronounced "twig", combines a visual branch graph with a terminal Git workflow. Browse history, inspect diffs, stage changes, create commits, and manage branches without leaving your terminal.

Tuig is written in Rust on OpenTUI and runs the Git executable already installed on your system. It does not replace Git or hide it behind a custom repository implementation.

> Tuig is under active development. The core workflow is usable, but releases may still change interactions and configuration.

## What it looks like

A tab row keeps multiple repositories open in one Tuig session. Under it, a header spans the screen with the active repository name, current branch, ahead/behind counts, dirty file count, and how long ago you last fetched. A centred toolbar carries Fetch, Pull, Push, Undo, Stash, Pop, and Refresh, each greyed out when the repository cannot take that action. Below those sit three resizable panes:

- **Repository.** Local and remote branches, with markers showing checked-out and local/remote state, plus submodules, stashes, and worktrees. The worktree you have open carries the same `◉` marker as the checked-out branch, and a prunable worktree is flagged with `⚠`.
- **History.** A compact, one-line-per-commit colored graph with branch labels, subjects, committers, and short SHAs. Select a commit to see its changed-file tree, then click a file to open its diff.
- **Changes.** Separate collapsible Unstaged and Staged sections, each showing its file count over a Material-icon file tree, with pane actions to discard or stage everything and a commit composer with a summary, a description, and a commit button. Selecting a commit replaces both sections with that commit's changed files.

The bottom row is split. Keybinding hints for the focused pane stay on the left, and transient messages, progress, and errors appear on the right without overwriting them. `Tab` moves focus between the history and changes panes; the highlighted divider and pane heading show where input is going.

Drag the history header dividers after Branch / Tag, Graph, or Message to resize
those columns. Hold `Shift` while scrolling over history to pan a wide graph
left or right. A horizontal mouse wheel also works. Right-click the history
header to show or hide Committer and SHA. Tuig remembers these column settings, the pane sizes, and the collapsed panes between sessions.

Tuig starts with One Dark. You can change the interface, graph, diff, and syntax colors through the command palette.

Diffs highlight syntax for JavaScript/JSX, TypeScript/TSX, Python, Go, Rust, C,
C++, HTML, CSS, JSON, Bash/shell, Markdown, and Zig. Parsers are installed with
Tuig, so highlighting works offline. Other file types retain the normal diff
colors without syntax highlighting. C headers (`.h`) use the C parser; C++
headers such as `.hpp` and `.hh` use C++.

To limit memory use, diffs at or above 1 MiB or 20,000 lines display without
syntax highlighting or line wrapping. Tuig stops collecting a diff above
5 MiB and shows a warning instead. Press `Shift+L` on that warning to load the
full diff without highlighting. This override applies only to that load and
can use substantial memory. Selecting another file or closing the diff cancels
its pending Git read and releases the displayed document.

## Requirements

- Linux (glibc 2.17 or newer) or macOS 13 or newer, on x86_64 or aarch64
- Git 2.43 or newer recommended
- A patched [Nerd Font](https://www.nerdfonts.com/) for Material file icons
- A terminal with mouse reporting and true-color support
- Optional: the [GitHub CLI](https://cli.github.com/), signed in, for pull requests

## Install

Download the archive for your platform from the [latest release](https://github.com/lucashutch/tuig/releases/latest). The platforms are `x86_64-linux`, `aarch64-linux` and `aarch64-macos`. Intel Macs are not supported. Each archive has a `.sha256` file beside it.

```sh
VERSION=0.2.0 PLATFORM=x86_64-linux
curl -LO https://github.com/lucashutch/tuig/releases/download/v$VERSION/tuig-$VERSION-$PLATFORM.tar.gz
tar -xzf tuig-$VERSION-$PLATFORM.tar.gz
install tuig-$VERSION-$PLATFORM/tuig ~/.local/bin/
```

The binary has no run-time dependencies other than the system C library and Git. Run `tuig update` later to replace it with the latest release.

If you installed an earlier version with `bun install -g`, remove it with `bun remove -g tuig` and install the binary as shown above. The `tuig update` command of those versions cannot install this release.

To build from source, see [docs/building.md](docs/building.md).

## Run

Open a repository by path:

```sh
tuig ~/code/my-project
```

The path is optional. Running `tuig` without one opens the current directory.

Command-line options:

```text
tuig --help                  Show usage
tuig --version               Show the installed version
tuig -C ~/code/my-project    Open a repository without changing directories
tuig --clean [path]          Open only one repository and replace saved tabs
tuig update                  Install the latest Tuig release
```

`tuig update` downloads the newest GitHub release for your platform, checks its SHA-256 sum, and replaces the running binary. See [CONTRIBUTING.md](CONTRIBUTING.md) for a development checkout and release instructions.

## Using Tuig

Tuig is designed for the mouse, with keyboard controls for common actions.

| Action                         | Mouse                        | Keyboard                  |
| ------------------------------ | ---------------------------- | ------------------------- |
| Move focus between panes       | Click history or changes     | `Tab`                     |
| Open the command palette       |                              | `Ctrl+P`                  |
| Open another repository        | Click `+` in the tab row     | `Ctrl+T`                  |
| Switch repository tab          | Click a tab                  | `Ctrl+Tab`                |
| Reorder repository tabs        | Drag a tab                   |                           |
| Close repository tab           | Click `×` on a tab           | `Ctrl+W`                  |
| Move through history           | Wheel over graph             | `j` / `k`, arrow keys     |
| Check out a branch             | Double-click its graph label |                           |
| Open a worktree or submodule   | Double-click it in sidebar   |                           |
| Select a pull request's commit | Click it in sidebar          |                           |
| Open a pull request on GitHub  | Double-click it in sidebar   |                           |
| Open graph actions             | Right-click a row or label   |                           |
| Filter branches                |                              | `/`                       |
| Inspect a commit               | Click commit                 | `Enter`                   |
| Return to working changes      |                              | `Esc`                     |
| Select a file                  | Click file                   | Left / right arrows       |
| Open the selected file diff    | Click file                   | `Enter` (changes pane)    |
| Expand or collapse a folder    | Click `▶` / `▼`             |                           |
| Switch staged/unstaged section | Click a section's file       | `t`                       |
| Collapse a section             | Click section heading        |                           |
| Stage all changes              | Click `✚ Stage all`          | `a`                       |
| Discard all unstaged changes   | Click `✖ Discard all`       | `d` (twice to confirm)    |
| Stage selected file            |                              | `s`                       |
| Unstage selected file          |                              | `u`                       |
| Stage or unstage first hunk    |                              | `h`                       |
| Select diff lines to stage     | Click a changed line         | `Enter` to stage/unstage  |
| Add lines to the selection     | `Ctrl`+click, `Alt`+click    |                           |
| Select a range of lines        | `Alt`+drag                   |                           |
| Clear the line selection       |                              | `Esc`                     |
| Show file history or blame     | Right-click a file or line   |                           |
| Compare two commits            | Right-click a commit         |                           |
| Write a commit message         | Click summary or description | `c`, `Tab` between fields |
| Commit staged changes          | Click the commit button      | `Enter` in the summary    |
| Fetch / pull / push            | Toolbar                      | `f` / `l` / `p`           |
| Undo a local history change    | Toolbar                      |                           |
| Stash or pop changes           | Toolbar                      |                           |
| Refresh                        | Toolbar                      | `r` (when not typing)     |
| Resize a pane                  | Drag divider                 |                           |
| Collapse left/right pane       | Click divider                | `[` / `]`                 |
| Quit                           |                              | `q`                       |

Clicking a short SHA copies it through OSC 52. Right-click a branch, tag, stash, worktree, submodule, changed file, or graph row for actions that apply to that item.

Click `+` or press `Ctrl+T` to open the repository picker. When its path field is empty, the "Recently opened (closed tabs)" section lists repositories that are not currently open. Use the arrow keys and `Enter`, or click a path, to open one. Press `Delete` or `Backspace` on an empty field to remove the selected recent path from the list. This does not close its tab. Type a path to browse folders, use `Tab` to complete a folder, and press `Enter` to open the typed path. Closing a repository tab leaves it in the recent list.

The command palette provides searchable access to common repository, change, navigation, view, and setting actions. Type to filter, use the arrow keys or mouse wheel to move, press `Enter` to run the selected command, and press `Esc` to close it. Unavailable commands remain visible with a reason.

The repository picker starts in the directory where Tuig was launched. It lists non-hidden folders and filters them as you type. Use the arrow keys to select a folder and `Tab` to complete it, or click a folder. Press `Enter` to open the path as a repository and `Esc` to cancel. Closing the final tab exits Tuig.

Tuig saves the open repositories, their tab order, and the active tab in `~/.config/tuig/session.json` and restores them on the next normal launch. Without a path, `tuig` opens the restored tabs and does not need to run inside a repository. It opens the current directory only when no saved repository is available. An explicit path is added after the restored tabs and becomes the active tab. Use `--clean` to start with only the supplied path, or the current directory when no path is supplied. The clean session replaces the previously saved tab list.

Double-clicking a worktree or submodule in the repository pane opens it in a new repository tab. Tuig shows the branch of each worktree beside its name.

Open a changed file to see its diff. Tuig shows a side-by-side diff when the window is at least 120 columns wide, and an inline diff when it is narrower. Click the diff toggle in the tab row to switch between Side by side and Inline. Tuig saves the choice in `~/.config/tuig/layout.json`. The toggle reads "Split (narrow)" when you prefer side by side but the window is too narrow.

To stage part of a file, open its diff from the Unstaged or Staged section. Click a changed line to select it. Use `Ctrl`+click or `Alt`+click to add or remove a line, and `Alt`+drag to select a range. Press `Enter` to stage the selected lines, or to unstage them when you opened the Staged section. Right-click the selection to stage, unstage, or discard the lines, or to clear the selection. Press `Esc` to clear it. Context lines cannot be selected. The `h` key still applies the first hunk of the selected file.

Right-click a changed file, or a line in its diff, and choose **Show file history** to list the commits that changed that file. A right-click on a diff line also offers **Blame line** and **Show history for line**. Press `Esc` to leave the file history and return to the full graph.

To compare two commits, right-click the first commit and choose **Select for comparison**. Then right-click the second commit and choose **Compare**. The diff pane shows the changes between them. Choose **Clear comparison start** to cancel.

Double-clicking a branch label in the graph switches to that branch. Double-clicking a remote-only label creates the matching local branch and tracks it; if a local branch of that name already exists and has diverged, Tuig asks before moving it onto the remote tip, because local-only commits are abandoned.

Right-clicking a graph row opens a menu. On a branch label it offers checkout, rebase, reset (with a soft/mixed/hard submenu), copy branch name, create branch, and delete. On a tag label it offers push and delete. On any row it offers comparison, a detached checkout of the commit, rebase onto it, reset to it, create branch, cherry-pick, create tag, and copy commit SHA. Hard resets, branch deletion, tag deletion, and overwriting a local branch ask for confirmation first; `Esc` or a click outside closes the menu.

Tuig watches the files of the active repository. A commit, checkout, stage, fetch, or file edit made in another terminal shows up a fraction of a second later. Edits to files that Git ignores do not cause a refresh. Tuig also refreshes every 30 seconds in case it missed a change. If the repository cannot be watched, for example because the inotify watch limit is reached, Tuig refreshes every 10 seconds instead. Other tabs refresh when you switch to them. Press `r` to refresh when you are not typing.

Tuig fetches and prunes remote refs every minute by default. This picks up new and deleted remote branches, including branches removed after a pull request is merged. Set `remoteFetchIntervalMinutes` in `~/.config/tuig/layout.json` to change the interval. Use `0` to disable automatic fetching. The setting takes effect the next time Tuig starts.

Tuig also saves layout choices in the same file and applies them to every repository. `leftWidth` and `detailsWidth` hold the sidebar and details pane widths in cells. `leftCollapsed` and `detailsCollapsed` are booleans. `historyColumns` holds `branchWidth`, `graphWidth`, and `committerWidth` in cells, plus the booleans `showCommitter`, `showSha`, and `showPr`. `unstagedHeight`, `composerHeight`, `sidebarHeights`, and `sidebarCollapsed` hold the changes and sidebar section layout. Tuig saves 150 ms after the last resize or toggle, and writes through a temporary file. On start it clamps saved widths to the terminal size, and it ignores invalid values one field at a time. Tuig keeps keys it does not know when it writes the file.

Tuig cannot answer password or passphrase prompts. Fetch, pull, and push need credentials that Git finds without asking: a Git credential helper for HTTPS remotes, or an SSH key loaded in `ssh-agent` for SSH remotes. When credentials are missing, the status bar names the remote and says what to set up. Tuig runs SSH with `BatchMode=yes` so it fails at once instead of prompting, unless you set `GIT_SSH_COMMAND`, `GIT_SSH`, or `core.sshCommand`. If an SSH host key is not trusted, run `ssh` to that host once in a terminal to accept it. After a credential failure, automatic fetch pauses for that repository until a fetch, pull, or push succeeds.

Press `Esc` to cancel a fetch, pull, or push that is still running. Tuig prevents a second repository mutation from starting until the first one finishes.

Click Undo to preview and confirm restoration of the previous local history state from the HEAD reflog. Undo supports commits, amended commits, resets, and merges with standard reflog messages. It requires a clean working tree and refuses unsupported or ambiguous actions, including checkout, rebase, and cherry-pick. It does not change remotes or recover discarded file edits. An undo cannot itself be undone with this button.

Do not run Git commands from another terminal or tool during Undo. Tuig rechecks the preview before restoring history, but that check and the reset are not atomic. Custom reflog messages can also prevent Tuig from identifying an action correctly.

History rows show one ref label. When a commit carries more refs than fit, the extra count appears as `+N`, and tags are included rather than hidden. Branch labels use a laptop for local refs and a globe for remote refs. In the repository pane, `◉` marks the checked-out branch, `◆` marks a branch available locally and remotely, `○` marks a local branch, and `◌` marks a remote-only branch.

## GitHub pull requests

Tuig shows open GitHub pull requests when the [GitHub CLI](https://cli.github.com/) (`gh`) is installed and signed in. Run `gh auth login` once to sign in. Tuig asks `gh` for the pull requests of the repository's GitHub remote. If `gh` is missing, you are not signed in, or the repository is not on GitHub, Tuig hides the pull request section and the PR column.

The **Pull requests** section sits under the local branches in the repository pane. It lists open pull requests that you wrote, then pull requests that ask for your review, each newest first. A pull request in both groups appears once, with yours. Rows that ask for your review carry an eye icon (``) after the number. The section can be collapsed, resized, and scrolled like the other sections. If `gh` reports an error, the section shows the message on one dim row.

Click a pull request to select its head commit in the graph. Nothing is checked out. Tuig finds the commit through a local branch with the pull request's branch name, then a remote branch with that name. A pull request from a fork has no branch in this repository, so Tuig selects its head commit if that commit is already loaded in the graph. If neither is found, Tuig says that the branch is not fetched. Double-click a pull request to open it in your browser with `xdg-open`.

The history pane has a **PR** column. A commit that carries a branch label for an open pull request shows `#N` and the checks icon. The number is green for an open pull request and dim for a draft. Any open pull request in the repository counts here, not only yours. When more than one pull request matches a commit, the column shows the newest and `+N` for the others. The number is a terminal hyperlink to the pull request. Tuig uses plain clicks in the history pane, so most terminals open the link with Ctrl+click or Shift+click. Right-click the history header to hide or show the column. Tuig hides the column when there is no pull request data.

Icons use a [Nerd Font](https://www.nerdfonts.com/), like the rest of Tuig:

| Icon            | Meaning                                                                |
| --------------- | ---------------------------------------------------------------------- |
| `` (green)     | Open pull request                                                      |
| `` (dim)       | Draft pull request                                                     |
| `✗` (red)       | A check failed, was cancelled, timed out, or needs action              |
| `⠋` (yellow)    | A check is running. The spinner turns while it is on screen.           |
| `✓` (dim green) | Every started check passed, but some checks are queued and not started |
| `✓` (green)     | Every check passed. Skipped and neutral checks count as passed.        |
| `…` (dim)       | Checks exist, but none has started                                     |
| `·` (dim)       | The head commit has no checks                                          |

A failed check wins over a running one, so `✗` appears as soon as any check fails.

Tuig reads the pull request list when it starts, with one GitHub API request through `gh`. When you switch back to a tab, Tuig shows that tab's last list at once and reads it again only when the next read is due. It reads the list again every minute while a pull request has running, queued, or not-started checks, and every 3 minutes otherwise. A fetch, pull, or push from Tuig reads the list again 3 seconds later. The automatic background fetch does not. The command palette has **Refresh pull requests** and **Open pull request for current branch**.

## Themes

Press `Ctrl+P` and select **Change theme** to choose a theme. Select **Change theme mode** to choose light, dark, or system mode. Changes apply without restarting Tuig. Tuig saves the selection in `~/.config/tuig/theme.json` for the next launch.

Built-in themes include One Dark (the default), OpenCode, Catppuccin, Dracula, Everforest, GitHub, Gruvbox, Monokai, Nord, Rose Pine (`rosepine`), Solarized, and Tokyo Night (`tokyonight`). The additional palettes come from OpenCode and support light and dark modes.

Highlight a theme or mode to preview it. Press Enter or click to save the selection. Dismiss the palette to restore the previous theme.

System mode follows the terminal's reported appearance and uses dark when the terminal does not report it. If a theme provides only one mode, Tuig uses that mode for either selection.

Tuig accepts [OpenCode V2 theme JSON files](https://opencode.ai/v2/docs/cli/theme) unchanged. These files use `base` tokens and `light` or `dark` palettes. Older OpenCode V1 theme files use a different format and are not supported.

Copy a theme into Tuig's global theme directory:

```sh
mkdir -p ~/.config/tuig/themes
cp my-theme.json ~/.config/tuig/themes/
```

If `XDG_CONFIG_HOME` is set, use `$XDG_CONFIG_HOME/tuig/themes/` instead. The filename without `.json` becomes the theme name. You can also put themes in `.tuig/themes/` in a project or its parent directories. A theme closer to the repository replaces a parent or global theme with the same name.

Tuig uses OpenCode's semantic colors for Git status, graph lanes, diff rows, syntax highlighting, and UI controls. It does not read or change your OpenCode settings.

The `diff.text.added` and `diff.text.removed` tokens color diff signs, not highlighted code. OpenTUI 0.5.7 does not render hunk-header rows, so `diff.text.hunkHeader` has no visible effect.

## Git and submodules

Tuig runs Git with argument arrays through a typed service layer. Repository state uses porcelain, NUL-delimited paths, and explicit formats instead of localized display output.

After a branch switch, Tuig runs:

```sh
git submodule sync --recursive
git submodule update --init --recursive
```

This keeps submodule URLs and recorded commits aligned with the selected branch.

## Current limitations

Tuig is useful, but not finished. Current limitations include:

- The `h` key applies only the first hunk of the selected file. To stage other parts, select lines in the diff.
- Worktrees can be opened, locked, unlocked, and removed from the UI, but creating one still requires Git.
- Commit revert and conflict-specific views are not available yet.
- Windows is not supported.

See the [roadmap](docs/roadmap.md) for planned work. Bugs and focused contributions are welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md).

## Credits

- [OpenTUI](https://github.com/anomalyco/opentui) provides the terminal renderer and diff component.
- The diff workflow and theme format follow [OpenCode](https://github.com/anomalyco/opencode). The bundled theme and palettes include their MIT attribution in `assets/themes/`.
- The virtual file-tree and icon matching approach follows [Druk](https://github.com/letstri/druk).
- Graph-routing design is independently inspired by [Serie](https://github.com/lusingander/serie) (MIT); no Serie code is copied.
- Material icon associations derive from [Material Icon Theme](https://github.com/material-extensions/vscode-material-icon-theme). The bundled attribution is in [`licenses/`](licenses/).

## License

Tuig is available under the [MIT License](LICENSE).
