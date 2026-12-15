---
name: sway-foot-tmux-pi-linux
description: Configure a normal (non-root) Debian/Linux user with sudo access, Sway + foot + tmux (`set $term foot tmux new -A -s main`), and non-root `pi` execution when `pi` was initially installed under `/root` (including bundled `pi-node`, `managed-install.json`, auth/settings migration, and a multi-user `/usr/local/bin/pi` wrapper). Use when setting up a Sway + foot + tmux + pi desktop workflow or fixing `pi` permission denied for a normal user without removing GNOME or weakening `/root` permissions.
metadata:
  created: "2026-12-15"
  updated: "2026-12-15"
  scope: project
  source_repo: eminogrande/emino-linux
---

# Sway + foot + tmux + Non-Root `pi` on Linux

AUDIENCE: AI CODING AGENTS ONLY. Zero human fluff.

## 1. Hard Invariants

1. **Do NOT remove GNOME (or existing DE)** unless the user explicitly asks.
2. **NEVER weaken `/root` permissions** (`chmod 755 /root` is forbidden; keep `/root` at `0700`).
3. **NEVER write directly over a symlinked `/usr/local/bin/pi`** without `rm /usr/local/bin/pi` first. When `/usr/local/bin/pi -> /root/.pi/agent/bin/pi`, writing to `/usr/local/bin/pi` clobbers `/root/.pi/agent/bin/pi` and breaks the live root `pi` installation.
4. **Never leak secrets:** Do not print or commit `auth.json` or `models-store.json` contents. Keep both files `0600` owned by `<user>:<user>`.
5. **Isolate user sessions:** Copy `bin/`, `install/`, and config files (`auth.json`, `models-store.json`, `settings.json`), NOT `/root/.pi/agent/sessions/`.
6. **No unsolicited full OS upgrades:** Install only `sway`, `foot`, `tmux`.

## 2. Verified Environment

- **OS:** Debian GNU/Linux 13 (`trixie`), kernel `6.12.121+deb13-amd64` (verified 2026-12-15)
- **Packages:** `sway 1.10.1-2`, `foot 1.21.0-2`, `tmux 3.5a-3`
- **Pi runtime:** `pi 1.10.0` with bundled `pi-node` (`node-v22.24.0-linux-x64`)
- **UNVERIFIED:** Graphical Sway login launch from GDM/TTY and live interactive `Mod+Return` spawning `foot tmux new -A -s main` (config syntax and binaries verified headlessly).

## 3. Deterministic Execution Sequence (Run as `root`)

Set target normal user once:
```sh
TARGET_USER="em" # replace with target non-root user
TARGET_HOME="$(getent passwd "$TARGET_USER" | cut -d: -f6)"
test -n "$TARGET_HOME" && test -d "$TARGET_HOME"
```

### Step 1 — Grant `sudo` Access
```sh
usermod -aG sudo "$TARGET_USER"
```

### Step 2 — Install Packages (Keep GNOME Intact)
```sh
apt update && apt install -y sway foot tmux
```

### Step 3 — Configure Sway for `$TARGET_USER` (Not `root`)
```sh
mkdir -p "$TARGET_HOME/.config/sway"
[ -f "$TARGET_HOME/.config/sway/config" ] || cp /etc/sway/config "$TARGET_HOME/.config/sway/config"
sed -i 's|^set \$term .*|set $term foot tmux new -A -s main|' "$TARGET_HOME/.config/sway/config"
chown -R "$TARGET_USER:$TARGET_USER" "$TARGET_HOME/.config/sway"
```

### Step 4 — Inspect Existing `pi` + Bundled Node Layout
```sh
ls -la /usr/local/bin/pi /root/.pi/agent /root/.local/share/pi-node 2>/dev/null || true
readlink -f /usr/local/bin/pi || true
```

Common root-install trap:
- `/usr/local/bin/pi` symlinks to `/root/.pi/agent/bin/pi` (inaccessible to non-root because `/root` is `0700`).
- Bundled Node lives in `/root/.local/share/pi-node/node-v*-linux-x64` (referenced via `${XDG_DATA_HOME:-$HOME/.local/share}/pi-node/current/bin/node`).
- `/root/.pi/agent/install/managed-install.json` hardcodes `"path": "/root/.pi/agent/bin/pi"`.

### Step 5 — Migrate Managed `pi` + Bundled `pi-node` to `$TARGET_USER`
```sh
# Check config files contain zero hardcoded /root paths (never print file contents)
grep -c '/root' /root/.pi/agent/auth.json /root/.pi/agent/models-store.json /root/.pi/agent/settings.json || true

mkdir -p "$TARGET_HOME/.pi/agent" "$TARGET_HOME/.local/share/pi-node"
cp -a /root/.pi/agent/bin "$TARGET_HOME/.pi/agent/"
cp -a /root/.pi/agent/install "$TARGET_HOME/.pi/agent/"

for f in auth.json models-store.json settings.json; do
  [ -f "/root/.pi/agent/$f" ] && cp -a "/root/.pi/agent/$f" "$TARGET_HOME/.pi/agent/"
done

NODE_DIR="$(basename "$(readlink -f /root/.local/share/pi-node/current)")"
cp -a "/root/.local/share/pi-node/$NODE_DIR" "$TARGET_HOME/.local/share/pi-node/"
ln -sfn "$TARGET_HOME/.local/share/pi-node/$NODE_DIR" "$TARGET_HOME/.local/share/pi-node/current"

# Rewrite entrypoint path in user's managed-install.json
sed -i "s|/root/.pi/agent/bin/pi|$TARGET_HOME/.pi/agent/bin/pi|g" \
  "$TARGET_HOME/.pi/agent/install/managed-install.json"

chown -R "$TARGET_USER:$TARGET_USER" "$TARGET_HOME/.pi" "$TARGET_HOME/.local/share/pi-node"
chmod 600 "$TARGET_HOME/.pi/agent/auth.json" "$TARGET_HOME/.pi/agent/models-store.json" 2>/dev/null || true
```

### Step 6 — Replace `/usr/local/bin/pi` Symlink with Multi-User Wrapper
**CRITICAL:** `rm` the symlink FIRST so `/root/.pi/agent/bin/pi` is NOT overwritten.
```sh
rm -f /usr/local/bin/pi
cat <<EOF > /usr/local/bin/pi
#!/bin/sh
if [ -x "\$HOME/.pi/agent/bin/pi" ]; then
  exec "\$HOME/.pi/agent/bin/pi" "\$@"
elif [ -x "$TARGET_HOME/.pi/agent/bin/pi" ]; then
  exec "$TARGET_HOME/.pi/agent/bin/pi" "\$@"
else
  printf 'pi binary not found for user %s\n' "\$(id -un)" >&2
  exit 127
fi
EOF
chmod 0755 /usr/local/bin/pi
chown root:root /usr/local/bin/pi
```

Why this wrapper works cleanly:
- `$HOME/.pi/agent/bin/pi` is executed directly with `$0=$HOME/.pi/agent/bin/pi`, so `pi`'s launcher resolves per-user `PI_MANAGED_INSTALL_ROOT` and `pi-node` automatically.
- `pi update` works as `$TARGET_USER` without `sudo`.
- `root` continues using `/root/.pi/agent/bin/pi` without breaking an active root session.

## 4. Verification Assertions (All Must Pass)

```sh
# 1. sudo group membership
groups "$TARGET_USER" | grep -qw sudo

# 2. Sway $term line
grep -Fx 'set $term foot tmux new -A -s main' "$TARGET_HOME/.config/sway/config"

# 3. Ownership & secret file permissions
stat -c '%U:%G' "$TARGET_HOME/.config/sway" "$TARGET_HOME/.config/sway/config" "$TARGET_HOME/.pi/agent"
stat -c '%a %U:%G' /root "$TARGET_HOME/.pi/agent/auth.json" "$TARGET_HOME/.pi/agent/models-store.json"

# 4. Non-root pi execution
su - "$TARGET_USER" -c 'which pi && test -x "$(which pi)" && pi --version'

# 5. Root pi still intact
which pi && pi --version
```

## 5. Failure Map (`symptom -> fix`)

| Symptom | Root Cause | Fix |
|---|---|---|
| `which pi` fails or `Permission denied` as normal user | `/usr/local/bin/pi -> /root/.pi/agent/bin/pi` behind `0700 /root` | Run Steps 5–6; never `chmod 755 /root`. |
| `env: 'node': No such file or directory` when normal user runs `pi` | Bundled Node lives only in `/root/.local/share/pi-node/` | Copy `/root/.local/share/pi-node/node-*` to `$TARGET_HOME/.local/share/pi-node/` and update `current` symlink. |
| Root `pi` stops working after editing `/usr/local/bin/pi` | Wrote wrapper through existing symlink into `/root/.pi/agent/bin/pi` | Always `rm -f /usr/local/bin/pi` before creating the wrapper. |
| `pi update` fails as normal user | `managed-install.json` or `PI_MANAGED_INSTALL_ROOT` points to `/root` or root-owned files | Fix `managed-install.json` `entrypoint.path`, ensure `chown -R $TARGET_USER:$TARGET_USER $TARGET_HOME/.pi`, and dispatch via Step 6 wrapper. |
| Sway ignores custom `$term` | Config placed in `/root/.config/sway` or owned by `root:root` | Place in `$TARGET_HOME/.config/sway/config` and `chown -R $TARGET_USER:$TARGET_USER $TARGET_HOME/.config/sway`. |
