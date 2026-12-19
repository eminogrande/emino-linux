# repo-check

Read-only weekly health check for every git repository under one root
(`~/Development/git` by default). It answers two questions: is anything out of
place, and is anything private in a public repository?

## What it checks

Per repository:

- `git fetch --all --prune`, then commits not pushed and commits behind the upstream
- uncommitted changes and untracked files
- stashes
- detached HEAD, current branch without upstream
- other branches without upstream, and whether their commits are on any remote
- linked worktrees: missing directory, uncommitted or untracked files, stale registrations

For repositories whose `origin` is public on GitHub:

- the Wi-Fi network name in tracked files and in the full history (`git log --all -p`)
- private-key headers in tracked files

Installed copies against their repository copies, for the pairs listed in the
private config: `pair` for one file, `pairdir` for a directory.

## What it never does

- It never changes a working tree, a branch or a commit: no push, merge, reset,
  checkout or file edit. It does fetch, which updates remote-tracking refs.
- It never writes the Wi-Fi network name to the report, the journal or this
  repository. The name is read from NetworkManager at run time and kept in memory.

## Output

The report is `~/.local/state/repo-check/latest.txt`; the last 12 runs are kept.
Each line starts with a level:

- `ALERT`: private data found in a public repository. Act now.
- `ATTENTION`: something to fix (uncommitted work, unpushed commits, drift).
- `INFO`: worth knowing, nothing to do.

The exit code is 0 unless `-s` is given and there is an ALERT or ATTENTION.

## Install (user service, no root)

    ln -sfn "$PWD/repo-check" ~/.local/bin/repo-check
    systemctl --user link "$PWD/repo-check.service" "$PWD/repo-check.timer"
    systemctl --user enable --now repo-check.timer
    systemctl --user start repo-check.service        # run once now
    journalctl --user -u repo-check.service -n 80    # read the report

The timer runs on Mondays at 09:00 local time. `Persistent=true` makes a missed
run happen at the next start. To fire while nobody is logged in, the user
manager must keep running: `loginctl enable-linger $USER`.

## Usage

    repo-check          # full report on stdout
    repo-check -q       # summary line only
    repo-check -n       # no network: no fetch, no GitHub lookup, no name scan
    repo-check -s       # exit 1 if anything needs action (for scripts)
    repo-check -r DIR -c FILE

Without network, public repositories are taken from the cache that the last
online run wrote to `~/.local/state/repo-check/public-repos.txt`.

## Private config

`~/.config/repo-check/repo-check.conf` (override with `-c` or
`REPO_CHECK_CONFIG`). Keep it in a private repository and symlink it into
place. One directive per line, `#` starts a comment, paths have no spaces.

    allow   <repo>/<path>                           reviewed key-header hit, do not report
    pair    <repo>/<path> <installed path>          compare one file
    pairdir <repo>/<path> <installed dir> [extras]  compare every tracked file under the directory;
                                                    `extras` also lists installed files that are not in the repository

`<repo>` is the directory name under the root. The Wi-Fi name is not stored here.
