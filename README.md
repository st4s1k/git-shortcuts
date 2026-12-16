# git-shortcuts

Drop-in shell aliases and functions for common Git workflows. Works in **bash** (3.2+), **zsh**, and **ksh**, on macOS, Linux, and Windows (Git Bash).

## Setup

Source the file from your shell profile:

```sh
# ~/.bashrc, ~/.zshrc, or equivalent
source /path/to/git-shortcuts/.shortcuts
```

On Windows, use `~/.bashrc` and a Git Bash path, such as `/c/Users/you/git-shortcuts/.shortcuts`.

## Configuration

No configuration is needed. Two variables control which branches the "dev" and "main" aliases target:

| Variable              | If not set                                                        |
| --------------------- | ----------------------------------------------------------------- |
| `PROJECT_DEV_BRANCH`  | `develop`                                                         |
| `PROJECT_MAIN_BRANCH` | the default branch of `origin`, found per repo (`main`, `master`) |

```sh
export PROJECT_DEV_BRANCH="develop"
export PROJECT_MAIN_BRANCH="main"
```

Override them before sourcing, or in a per-project `.env` / shell profile.

## Aliases

### Git basics

| Alias   | Command                        |
| ------- | ------------------------------ |
| `ga`    | `git add`                      |
| `gaa`   | `git add -A`                   |
| `gb`    | `git branch`                   |
| `gbd`   | `git branch -d`                |
| `gbD`   | `git branch -D`                |
| `gbl`   | `git branch -l`                |
| `gbu`   | `git branch -u`                |
| `gbud`  | `git branch -u origin/$DEV`    |
| `gc`    | `git add -A && git commit`     |
| `gco`   | `git checkout`                 |
| `gcob`  | `git checkout -b`              |
| `gcod`  | `git checkout $DEV`            |
| `gf`    | `git fetch`                    |
| `gfo`   | `git fetch origin`             |
| `gp`    | `git push`                     |
| `gpf`   | `git push --force-with-lease`  |
| `gpfu`  | `git push --force-with-lease -u origin HEAD` |
| `gpu`   | `git push -u origin HEAD`      |
| `gpull` | `git pull`                     |
| `grm`   | `git rm`                       |
| `grmc`  | `git rm --cached`              |
| `grs`   | `git reset`                    |
| `grss`  | `git reset --soft`             |
| `grssh` | `git reset --soft HEAD^`       |
| `gst`   | `git status`                   |
| `gstash`| `git stash`                    |
| `gsl`   | `git stash list`               |
| `gspop` | `git stash pop`                |

### Reset to remote (hard)

| Alias   | Description                                                          |
| ------- | -------------------------------------------------------------------- |
| `grsho` | Hard-reset current branch to its upstream                            |
| `grshd` | Hard-reset current branch to remote `$DEV`                          |
| `grshm` | Hard-reset current branch to remote `$MAIN`                         |
| `grso`  | *(alias for `grsho`)*                                                |
| `grsd`  | *(alias for `grshd`)*                                                |
| `grsm`  | *(alias for `grshm`)*                                                |
| `drsho` | Checkout `$DEV`, then hard-reset it to remote `$DEV`                |
| `mrsho` | Checkout `$MAIN`, then hard-reset it to remote `$MAIN`              |
| `drso`  | *(alias for `drsho`)*                                                |
| `mrso`  | *(alias for `mrsho`)*                                                |
| `grsundo` | Undo the last hard reset                                           |

### Reset to remote (soft)

| Alias   | Description                                                          |
| ------- | -------------------------------------------------------------------- |
| `grsso` | Soft-reset current branch to its upstream                            |
| `grssd` | Soft-reset current branch to remote `$DEV`                          |
| `grssm` | Soft-reset current branch to remote `$MAIN`                         |
| `drsso` | Checkout `$DEV`, then soft-reset it to remote `$DEV`                |
| `mrsso` | Checkout `$MAIN`, then soft-reset it to remote `$MAIN`              |

All reset aliases ask first, and only `y` or `yes` continues. The optional **`-y`** flag skips the question.

### Other

| Alias   | Command                              |
| ------- | ------------------------------------ |
| `mci`   | `mvn clean install`                  |
| `mcist` | `mvn clean install -Dmaven.test.skip=true` |
| `beep`  | Repeating terminal bell (Ctrl+C to stop) |

## Functions

### `git_reset_hard_branch [[target] source] [-y]`

Fetches from the remote, then **hard-resets** the local branch to match a remote branch. The whole repo ends up clean, untracked files included.

Safeties:

- It lists what you would lose, then asks once. With `-y` it doesn't ask, and lists afterwards what was removed and saved.
- It saves your uncommitted changes and untracked files first, also with `-y`. `grsundo` brings them back, together with the old commits.
- It stops, with nothing changed, on unresolved conflicts, an unknown branch, or a failed fetch.

The remote is the one your branch tracks, or `origin` if it tracks none.

```
git_reset_hard_branch                       # reset to upstream
git_reset_hard_branch develop               # reset to origin/develop
git_reset_hard_branch feature develop       # checkout feature, reset to origin/develop
git_reset_hard_branch develop develop -y    # skip confirmation
```

### `git_reset_undo`

Undoes the last hard reset. It refuses if you have changed tracked files or the branch since, and prints how to get the backup by hand. Only the last reset can be undone. Ignored files are not saved; a reset leaves them alone unless the remote branch has a file with the same name.

### `git_reset_soft_branch [[target] source] [-y]`

Same as above but uses `--soft` reset (keeps changes staged). Untracked files stay.

## License

Do whatever you want with it.
