# Sway + foot + tmux + Non-Root `pi` on Debian Linux

Verified on **2026-12-15** on Debian GNU/Linux 13 (`trixie`) without removing GNOME.

## Verified Environment

| Item | Observation |
|---|---|
| OS | Debian GNU/Linux 13 (`trixie`) |
| Kernel | Linux `6.12.121+deb13-amd64` |
| Packages | `sway 1.10.1-2`, `foot 1.21.0-2`, `tmux 3.5a-3` |
| `pi` version | `1.10.0` |
| Bundled Node | `node-v22.24.0-linux-x64` (`pi-node`) |
| Desktop coexistence | GNOME retained untouched |
| Verified checks | `sudo` group, Sway `$term` config + ownership, `pi --version` as both non-root user and `root` |
| `UNVERIFIED` | Interactive GDM/TTY Sway login and live `Mod+Return` terminal spawn |

## Why Normal Users Cannot Run Root-Installed `pi`

When `pi` is initially installed as `root` via the managed installer:

1. `/usr/local/bin/pi` is created as a symlink: `/usr/local/bin/pi -> /root/.pi/agent/bin/pi`.
2. `/root` is mode `0700` (`drwx------`), blocking non-root traversal.
3. The launcher script `/root/.pi/agent/bin/pi` resolves:
   - `pi_agent_dir` from its own symlink target (`install/current-version`, `install/releases/<ver>/node_modules/.bin/pi`).
   - Bundled Node from `${XDG_DATA_HOME:-$HOME/.local/share}/pi-node/current/bin/node`, which only exists in `/root/.local/share/pi-node/` when `node` is not installed system-wide.
4. `/root/.pi/agent/install/managed-install.json` records `"entrypoint": { "path": "/root/.pi/agent/bin/pi" }`.

Weakening `/root` permissions (`chmod 755 /root`) is insecure and still fails for bundled `pi-node` and user-owned `pi update`. Instead, give the normal user their own managed copy under `$HOME/.pi/agent` + `$HOME/.local/share/pi-node` and replace `/usr/local/bin/pi` with a multi-user wrapper.

## Step-by-Step Setup (Run as `root`)

```sh
TARGET_USER="em" # replace with target non-root user
TARGET_HOME="$(getent passwd "$TARGET_USER" | cut -d: -f6)"
```

### 1. Grant `sudo` Access

```sh
usermod -aG sudo "$TARGET_USER"
```

### 2. Install Sway, foot, and tmux

Do not remove GNOME unless explicitly requested.

```sh
apt update && apt install -y sway foot tmux
```

### 3. Configure Sway for the Normal User

Copy `/etc/sway/config` into `$TARGET_HOME/.config/sway/config` (if missing), set `$term` to attach/create a persistent `tmux` session named `main`, and fix ownership:

```sh
mkdir -p "$TARGET_HOME/.config/sway"
[ -f "$TARGET_HOME/.config/sway/config" ] || cp /etc/sway/config "$TARGET_HOME/.config/sway/config"
sed -i 's|^set \$term .*|set $term foot tmux new -A -s main|' "$TARGET_HOME/.config/sway/config"
chown -R "$TARGET_USER:$TARGET_USER" "$TARGET_HOME/.config/sway"
```

### 4. Migrate Managed `pi` and Bundled `pi-node` to the Normal User

Copy `bin/`, `install/`, bundled `pi-node`, and non-session config (`auth.json`, `models-store.json`, `settings.json`). Keep sessions isolated (do not copy `/root/.pi/agent/sessions/`):

```sh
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

sed -i "s|/root/.pi/agent/bin/pi|$TARGET_HOME/.pi/agent/bin/pi|g" \
  "$TARGET_HOME/.pi/agent/install/managed-install.json"

chown -R "$TARGET_USER:$TARGET_USER" "$TARGET_HOME/.pi" "$TARGET_HOME/.local/share/pi-node"
chmod 600 "$TARGET_HOME/.pi/agent/auth.json" "$TARGET_HOME/.pi/agent/models-store.json" 2>/dev/null || true
```

### 5. Replace `/usr/local/bin/pi` Symlink with Multi-User Wrapper

**Important:** Remove `/usr/local/bin/pi` first! If it is still a symlink to `/root/.pi/agent/bin/pi`, redirecting directly to `/usr/local/bin/pi` will overwrite `/root/.pi/agent/bin/pi`.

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

## Verification

```sh
groups "$TARGET_USER" | grep -qw sudo
grep -Fx 'set $term foot tmux new -A -s main' "$TARGET_HOME/.config/sway/config"
su - "$TARGET_USER" -c 'which pi && test -x "$(which pi)" && pi --version'
which pi && pi --version
stat -c '%a %U:%G %n' /root "$TARGET_HOME/.config/sway/config" \
  "$TARGET_HOME/.pi/agent/auth.json" "$TARGET_HOME/.pi/agent/models-store.json"
```

Expected results:
- `groups "$TARGET_USER"` includes `sudo`.
- `grep` prints `set $term foot tmux new -A -s main`.
- Non-root `which pi` prints `/usr/local/bin/pi` and `pi --version` exits `0`.
- Root `pi --version` still exits `0`.
- `/root` remains `700 root:root`; `auth.json` and `models-store.json` are `600` owned by `$TARGET_USER:$TARGET_USER`.
