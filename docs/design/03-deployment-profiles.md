# Deployment Profiles

Concrete recipes for the setups an OpenClaw user actually has. Each profile
states the Tier A recipe (minutes to install, same-user) and the Tier B
hardening (separate user + CoW snapshots). Components are the same everywhere
— Snapshotter, Scribe, history repo, Warden — only the timer mechanism and the
snapshot primitive change.

Common to all profiles:

- Tool install: `uv tool install claw-keeper` (or from the public Git repo).
- Scribe: `openclaw plugins install <scribe-plugin>` — same on every platform,
  since it runs inside the gateway process.
- Warden: lives in the history repo as a GitHub Actions workflow; platform-
  independent by construction. `claw-keeper init` seeds the workflow file into
  the repo, so the Warden exists as soon as the first push lands and the user
  adds one API-key secret on GitHub.

## Profile 1: Linux cloud VM (the common OpenClaw setup)

Ubuntu/Debian VM, OpenClaw runs under a normal user, state in `~/.openclaw`.

### Tier A

1. `claw-keeper init --source ~/.openclaw --repo ~/openclaw-history --remote <ssh-uri>`
2. Install a **systemd user timer** (replaces the prototype's always-on
   service):

   ```ini
   # ~/.config/systemd/user/claw-keeper.timer
   [Timer]
   OnBootSec=2min
   OnUnitActiveSec=5min
   [Install]
   WantedBy=timers.target
   ```

   with a oneshot service running `claw-keeper snapshot --reason timer --push`.
3. `loginctl enable-linger $USER` — **required**; without lingering, user
   units do not run while the user is logged out, which on a headless VM is
   always. (The prototype omits this and its watcher silently never runs.)

### Tier B

The VM's root filesystem is usually ext4, so bring your own btrfs via a
loopback image — no repartitioning:

```bash
# one-time, as root
truncate -s 20G /var/lib/claw/state.img
mkfs.btrfs /var/lib/claw/state.img
mkdir -p /srv/openclaw-state
mount -o loop,compress=zstd /var/lib/claw/state.img /srv/openclaw-state   # + fstab entry
btrfs subvolume create /srv/openclaw-state/live
chown agentuser /srv/openclaw-state/live
# move ~/.openclaw onto it, leave a symlink behind
useradd -m clawkeeper
```

Then a **root or clawkeeper-owned system timer** every N minutes:

```bash
btrfs subvolume snapshot -r /srv/openclaw-state/live \
    /srv/openclaw-state/snap-$(date -u +%Y%m%dT%H%M%S)
```

and the Snapshotter runs **as `clawkeeper`**, pointed at the newest `snap-*`
directory (`--source /srv/openclaw-state/snap-…`), with the local repo clone
and deploy key in `/home/clawkeeper/`, deleting each snapshot after ingest.
The agent user: can write `live/`, cannot read the deploy key, cannot write
snapshots or the repo. ZFS works identically if the host has it
(`zfs snapshot`, `zfs diff` for free change lists).

## Profile 2: Mac mini (home-server OpenClaw)

macOS ships APFS, which has snapshots; the timer mechanism is launchd.

### Tier A

Identical logic; the timer is a **launchd agent**
(`~/Library/LaunchAgents/ai.clawkeeper.snapshot.plist` with
`StartInterval=300` running `claw-keeper snapshot --reason timer --push`).
Survives reboots; no lingering concept needed for LaunchAgents while the user
session exists — for a truly headless mini, install as a LaunchDaemon instead.

### Tier B

APFS snapshots are volume-wide and system-managed, which changes the recipe
but not the model:

1. Create a snapshot: `tmutil localsnapshot` (any admin context via
   LaunchDaemon).
2. Mount it read-only:
   `mount_apfs -s com.apple.TimeMachine.<timestamp>.local / /tmp/ck-snap`
3. Snapshotter (running as a **separate macOS user**, e.g. `clawkeeper`,
   via LaunchDaemon) ingests `/tmp/ck-snap/Users/agentuser/.openclaw`,
   then unmounts. Deploy key lives under the clawkeeper user with `chmod 600`.
4. Caveats to document honestly:
   - macOS may thin local snapshots under disk pressure — acceptable, since
     a snapshot only needs to survive minutes until Git ingest.
   - Volume-wide snapshots mean the capture user technically sees the whole
     volume at snapshot time; scope its read access with standard permissions
     and keep the ingest path pinned to the state dir.
   - If the agent user has admin rights on the mini, separation is advisory;
     for real Tier B, the agent user should be a standard (non-admin) account.

## Profile 3: containerized OpenClaw (Docker/compose, or a cloud sandbox)

If OpenClaw runs in a container, the *host* is naturally outside the agent's
reach and overlayfs is already in play.

### Tier A

Run the Snapshotter in the container image (or as a sidecar sharing the state
volume) on a cron; identical otherwise.

### Tier B — the cleanest of all profiles

Mount the state dir as a **named volume**; on the host, either:

- point the host-side Snapshotter (host cron, host-owned key) directly at the
  volume's backing directory — the container cannot touch host cron, keys, or
  the repo; or
- run the state volume itself on overlayfs and archive/rotate the `upperdir`,
  which *is* the diff since the last rotation.

Cloud sandbox platforms (Firecracker/microVM services) that expose filesystem
snapshot APIs slot in the same way: platform snapshot → mount → ingest. If the
platform already provides an immutable audit log, Tier B may be partially
redundant there; the history repo + Warden still add the state-history and
narrative layers the platform doesn't have.

## Profile 4: no snapshot-capable filesystem, no root (constrained hosts)

Fallback Tier B-lite: a second user runs `rsync --link-dest` hard-link
snapshots on a timer, ingests, deletes. Not atomic and weaker against
in-place edits (documented), but preserves the two properties that matter
most: capture initiated outside the agent's user, and credentials the agent
cannot read.

## Choosing

| Setup | Tier A effort | Tier B effort | Tier B quality |
|---|---|---|---|
| Linux VM | trivial | one loopback-btrfs setup session | excellent |
| Mac mini | trivial | moderate (APFS mount dance, LaunchDaemons) | good, with caveats |
| Container | trivial | smallest — host boundary already exists | excellent |
| Constrained | trivial | rsync fallback | fair |

Recommendation: every profile starts as Tier A (identical everywhere, ~10
minutes, agent-installable via the skill). Tier B is a documented upgrade that
changes only the capture path, requires human/root action out-of-band — the
skill must *never* perform privileged setup itself — and is most attractive on
Linux VMs and containers.
