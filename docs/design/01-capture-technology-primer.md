# Capture Technology Primer

A plain-language tour of the technologies that can record "what changed on
disk" underneath an agent, and how they compare to recording *inside* the
agent's harness. This is background for `02-system-architecture.md`; nothing
here is Claw-Keeper-specific.

## The problem in one sentence

We want a trustworthy answer to "what did the agent's files look like at time
T, and what changed between T1 and T2?" — ideally without the agent being able
to distort the answer, and without writing much code.

There are three places you can stand to observe an agent:

```
  inside the harness      below the process        below the machine
  ┌────────────────┐      ┌────────────────┐      ┌────────────────┐
  │ plugin hooks    │      │ filesystem      │      │ VM / microVM    │
  │ (tool events)   │      │ snapshots, FUSE │      │ snapshots       │
  └────────────────┘      └────────────────┘      └────────────────┘
  rich context,            complete, cheap,        complete, heavy,
  cooperative only         tamper-resistant*       cloud-oriented
```

(*when snapshots are owned by a different OS user than the agent)

## 1. Copy-on-write filesystems (btrfs, ZFS, APFS)

Modern filesystems store a file as a tree of pointers to fixed-size blocks of
data. **Copy-on-write (CoW)** means the filesystem never overwrites a block in
place: modifying a file writes *new* blocks and then swaps pointers. The old
blocks are still on disk until nothing references them.

This makes snapshots almost free. A **snapshot** just says "keep a frozen copy
of the current pointer tree." Nothing is copied at snapshot time — creation is
O(1) and takes milliseconds regardless of data size. Disk cost grows only with
*divergence*: if the agent changes 2 MB after the snapshot, the snapshot costs
~2 MB. A frozen snapshot is a read-only directory you can browse like any
other; the live filesystem and the snapshot share all unchanged blocks.

Why this matters for us:

- **Point-in-time consistency.** A snapshot is atomic. Copying a live
  directory file-by-file (what the current prototype does) can capture file A
  from before an agent edit and file B from after it, and crashes when files
  vanish mid-copy. Diffing two frozen snapshots has neither problem.
- **Tamper resistance for free.** Snapshots can be created by, and owned by,
  a *different OS user* (or root). The agent's user can keep writing its live
  files but cannot modify or delete a read-only snapshot it doesn't own. That
  one property is the entire foundation of Tier B.
- **Built-in diffing.** ZFS has `zfs diff snap1 snap2` (lists
  changed/added/removed paths directly). btrfs has `btrfs send -p` (a change
  stream) or you simply run a file-level diff between the two snapshot
  directories. Either way, "what changed" is a query, not a bookkeeping system
  we maintain.

The three implementations you'll actually meet:

| Filesystem | Where | Snapshot command | Notes |
|---|---|---|---|
| **btrfs** | Linux; default on Fedora/openSUSE; can be created *as a loopback file* on any Linux | `btrfs subvolume snapshot -r live/ snap/` | Snapshots are per-**subvolume** (a named subtree you designate), so you can snapshot just the OpenClaw state dir. The loopback trick (`truncate -s 10G state.img && mkfs.btrfs state.img && mount -o loop`) means you do **not** need btrfs as your root filesystem — any Linux VM can host a small btrfs image just for `~/.openclaw`. |
| **ZFS** | Linux (via OpenZFS), FreeBSD; common on storage-focused hosts | `zfs snapshot pool/openclaw@t1`, `zfs diff` | The most ergonomic diffing. Heavier to set up on a random cloud VM than the btrfs loopback. |
| **APFS** | macOS — every Mac since 2017, including a Mac mini | `tmutil localsnapshot` | Snapshots are per-**volume** (whole disk volume, not one directory) and are *system-managed*: macOS may thin them under disk pressure. Fine for us — we only need a snapshot to live for the minutes between capture and Git ingest; Git is the durable record. Mounting for reading: `mount_apfs -s <snapshot-name> / /mnt/point`. |

**Mental model:** a CoW snapshot is `git commit` implemented by the
filesystem — content-addressed, cheap, immutable — except it captures
*everything* (no staging, no ignore rules) and requires no cooperation from
the process being observed. Our job is then to filter/redact that raw capture
into the curated Git history.

## 2. overlayfs (union mounts)

overlayfs is the Linux mechanism underneath Docker images. You mount a stack:

```
   mounted view  =  upperdir (writable)  layered over  lowerdir (read-only)
```

Reads fall through to the lower layer; **every write lands in the upper
directory**. The consequence we care about: after the agent has been running,
`upperdir` *is literally the diff* — a plain directory tree containing exactly
the files created or modified, plus "whiteout" marker files for deletions.
Capture = archive the upper dir. Checkpoint = freeze the current upper dir and
stack a fresh empty one on top (this is what the DeltaBox research system does
at millisecond cost).

- Best fit: OpenClaw already running **in a container**, where the host
  controls the mount and the agent inside cannot touch it. The host reads
  diffs without the agent's involvement or knowledge.
- Poor fit: agent running directly on a Mac or bare VM under the same user —
  setting up the mount needs root, and if the agent's user has root anyway,
  the boundary is decorative.

## 3. FUSE (Filesystem in Userspace) — know it, don't build it

FUSE lets an ordinary program *pretend to be a filesystem*: the kernel
forwards every `open`/`read`/`write`/`rename` in a mounted path to your
program, which responds however it likes. This gives total mediation — you see
and can veto every file operation, with no per-tool enumeration, because every
action any agent takes eventually becomes file operations. This is the "narrow
waist" insight: mediate at the filesystem interface and you get completeness
for free.

This is how the research systems work: Microsoft's **YoloFS** (staging: agent
writes land in an isolated layer, become real only on commit; snapshots the
agent itself can diff to catch its own mistakes; in their eval agents
self-corrected 8 of 11 injected hidden side effects) and **AgentFS** (backs
the agent's filesystem with SQLite for instant snapshot/rollback).

Why we deliberately do **not** build one: a FUSE filesystem sits on the hot
path of every file operation. Bugs become data loss; performance and edge
cases (mmap, locking, permissions) are a long tail; and the ideas that make
YoloFS interesting (staging, agent-visible diffs) can be approximated on top
of CoW snapshots + Git at a fraction of the cost. If a production-quality
agent filesystem emerges from that research line, it slots into this design as
just another capture source. We watch this space; we don't compete with it.

## 4. Hard-link snapshots (`rsync --link-dest`) — the portable fallback

The pre-CoW trick, used by classic Time Machine and rsnapshot: each "snapshot"
is a directory where unchanged files are **hard links** to the previous
snapshot's files (near-zero cost) and changed files are real copies. Works on
*any* filesystem, any platform, no root.

Weaker than real snapshots — not atomic, and hard links share the inode, so
an in-place edit by the agent can alter "history" (mitigated because most
tools write-then-rename, and because we ingest into Git quickly). Listed here
because it's the answer when Tier B is wanted on a filesystem with no snapshot
support; a separate-user rsync + immediate Git ingest still beats nothing.

## 5. VM / microVM snapshots

One level further down: snapshot the whole virtual machine (Firecracker,
cloud-provider disk snapshots, or sandbox platforms like E2B/Modal that expose
snapshotting as an API). Complete and absolutely outside the agent's reach,
but heavyweight for our purpose: we'd still need to mount the disk image and
extract/diff the state directory, and it captures gigabytes to track
kilobytes. Relevant mainly when OpenClaw already runs on a platform that
offers it, in which case the platform's audit story may partially substitute
for Tier B.

## 6. Harness hooks (in-process plugins) — the other side of the ledger

OpenClaw has an in-process plugin system: TypeScript handlers registered with
`api.on(...)` that fire on gateway/agent/message/tool lifecycle events,
including before/after tool calls. A plugin can observe (and even veto)
tool executions and sees rich *semantic* context no filesystem can offer:
which tool ran, with what parameters, in which session, triggered by which
user request.

Strengths and the one fatal weakness:

- **Rich why-context** — this is the only layer that knows *why* a file
  changed. Filesystem layers see bytes; the hook sees "the agent edited
  SOUL.md while handling Telegram message X in session Y."
- **Cooperative only.** The plugin runs inside the process it observes. An
  agent that can edit its own config can disable it; a `bash` tool call can
  write files without triggering any file-edit-specific hook. Hooks are
  policy and telemetry, **not** a security boundary — every serious analysis
  of harness hooks lands on this same caveat.

## Putting it together: the comparison that drives the architecture

| | Plugin hook | CoW snapshot (btrfs/ZFS/APFS) | overlayfs | FUSE | VM snapshot |
|---|---|---|---|---|---|
| Completeness (catches every write) | no — only tool-mediated ones | **yes** | **yes** | **yes** | **yes** |
| Survives agent tampering | no | **yes** (separate-user) | **yes** (host-owned) | yes | **yes** |
| Semantic why-context | **yes** | no | no | partial | no |
| Setup cost | trivial | low (Linux), low-medium (Mac) | medium, container-shaped | high (don't) | platform-dependent |
| Works same-user, no root | **yes** | Linux: loopback needs root once; Mac: yes | no | mostly | n/a |
| Point-in-time consistency | n/a | **yes** | yes | yes | **yes** |

Conclusions the architecture is built on:

1. No single layer is sufficient: hooks have the context, filesystems have
   the truth. **Tier A uses hooks + a simple same-user snapshotter; Tier B
   adds a separate-user CoW capture path. Both feed the same Git history.**
2. Where both layers run, **disagreement between them is itself a signal**:
   file changes on disk with no corresponding tool activity (or vice versa)
   means something is writing outside the tool layer or a hook has been
   silenced. This cross-check costs almost nothing and exists in no tool we
   surveyed.
3. Git remains the universal downstream format. Every mechanism above
   reduces to "produce a directory tree as of time T"; filtering, redaction,
   manifests, diffing, narration, and rollback all operate on the Git
   history and never care which mechanism produced it.
