# System Architecture

Claw Keeper v2 is four components around one Git repository. Each component is
independently replaceable; the Git history repo is the only contract between
them.

```
                        TIER A (cooperative)
  ┌──────────────────────────────────────────────────────────┐
  │  OpenClaw gateway process                                │
  │   ┌───────────────┐   tool/session events                │
  │   │ SCRIBE plugin  │──────────────┐                      │
  │   └───────────────┘              ▼                       │
  │                        activity journal (JSONL)          │
  └──────────────────────────────────────────────────────────┘
            │ live files                     │
            ▼                                ▼
   ┌────────────────┐  filter/redact  ┌─────────────────────┐
   │  SNAPSHOTTER    │───────────────▶│  HISTORY REPO (Git)  │
   │  (timer-driven) │                │  private remote      │
   └────────────────┘                 └─────────────────────┘
                                                 │ push events
        TIER B adds:                             ▼
   ┌────────────────┐                 ┌─────────────────────┐
   │ separate-user   │                │  WARDEN              │
   │ CoW snapshots + │────same path──▶│  (off-machine agent) │
   │ ingest          │                │  digests + alerts    │
   └────────────────┘                 └─────────────────────┘
```

## Component 1: the Snapshotter

**What it is:** a short-lived CLI invocation (`claw-keeper snapshot`) run by a
timer — systemd timer on Linux, launchd on macOS, cron anywhere. No
long-running watcher, no debounce logic, no file-hash polling loop. It runs
every N minutes (default 5; 1 is fine), does its work, and exits.

This is a deliberate simplification over the current prototype. Change
*detection* is delegated to Git: build the candidate tree, and if nothing
differs from HEAD, exit without committing. An empty run costs a few dozen
milliseconds of hashing on a typical state dir. Missing intermediate states
between ticks is accepted: for drift monitoring we care about the trajectory,
not every keystroke, and trying to catch an agent racing the interval is
adversarial-scope creep that polling can never win anyway (that case belongs
to Tier B).

**What one run does:**

1. Resolve the **capture source**: the live state dir (Tier A) or the newest
   frozen filesystem snapshot (Tier B — see below). Everything downstream is
   identical for both.
2. Build the filtered, redacted candidate tree (see "Policy" below).
3. Fold in the Scribe's activity journal since the last snapshot (Tier A).
4. Write the manifest: file list with hashes; every omission with a reason;
   metadata-only entries (size/hash) for tracked-but-not-mirrored files;
   OpenClaw version and plugin list; policy version.
5. Commit to the append-only branch with a deterministic message (reason,
   changed areas, risk notes, session references from the journal). Narrative
   prose is the Warden's job, *after* the fact — the commit path stays
   LLM-free, deterministic, and secret-free.
6. Push. A failed push is retried next tick (and the repo state makes missed
   pushes visible, unlike the current watcher which swallows them).

**Locking** stays as in the prototype (flock + pending flag) but matters much
less: with no long-running watcher, the only concurrency is a manual run
overlapping a timer run.

## Component 2: the Scribe (OpenClaw plugin)

**What it is:** a small TypeScript OpenClaw plugin (~100–200 lines) that
subscribes to gateway events and does two things only:

1. **Journal:** append one JSON line per notable event to an
   **activity journal** (`journal/YYYY-MM-DD.jsonl` inside the captured
   tree): timestamp, event type, tool name, redacted parameter summary,
   session id, and a short hash of the triggering user message. No message
   bodies, no tool outputs — the journal is metadata, because it gets
   committed to the history repo and must be safe there.
2. **Nudge:** after events that plausibly changed durable state (file-write
   tools, skill installs, config edits, session end), touch the Snapshotter's
   pending flag so the next timer tick — or an immediately triggered run —
   captures it. This gives event-shaped freshness without event-shaped
   machinery: the timer remains the only scheduler.

The Scribe is what turns commit history from "what changed" into "what changed
*and during which activity*". The Warden joins journal entries to file diffs
by timestamp to write causal narratives ("while handling your Tuesday request
about invoices, the agent rewrote `skills/finance/SKILL.md`").

The Scribe is **optional in every tier**. Capture never depends on it; it only
enriches. In Tier B its journal gains a second job: it is one side of the
cross-check (below).

## Component 3: the History Repo

A private Git repository (typically GitHub, dedicated deploy key) with:

```
raw-history branch (append-only):
  workspace/ identity/ memory/ agents/ skills/ ...   ← mirrored state
  openclaw.redacted.json                             ← structurally redacted config
  journal/*.jsonl                                    ← Scribe activity metadata
  manifests/latest.json                              ← capture manifest
  digests/                                           ← written by the Warden
```

Policy decisions carried over from the prototype's review, now normative:

- **Structural redaction over exclusion** for config: `openclaw.json` is
  parsed and values under secret-shaped keys (`token`, `apiKey`, `secret`,
  `password`, `auth`, …) are replaced with `"[REDACTED:sha256:8]"` — a short
  hash of the value, so the Warden can see *that* a credential changed
  without ever seeing it. Config structure changes (new channels, model
  swaps, permission changes) are prime monitoring material and must not be
  invisible.
- **Content scanning catches bare secrets**, not just env-var assignments:
  key-shaped tokens (`sk-ant-…`, `ghp_…`, `xox[abp]-…`, `AKIA…`, PEM blocks,
  Telegram bot tokens) at HIGH severity; entropy heuristics at MEDIUM.
  HIGH-risk files are skipped individually, recorded in the manifest **with
  size and content hash**, so a skipped file's continued churn remains
  visible — "make the file look secret to hide it" produces a visible
  metadata trail, not silence.
- **Case-insensitive, segment-aware exclusion patterns** (the prototype's
  `*auth*`-matches-`authors.md` and misses-`TOKEN.md` bugs are policy bugs,
  not implementation details).
- **Append-only enforcement at the remote:** branch protection on
  `raw-history` (no force push, no deletion). In Tier B the deploy key is
  readable only by the capture user.

## Component 4: the Warden

The agent that watches the agent. Runs **off-machine** (GitHub Actions on the
history repo is the first runner), reads commits/diffs/journal/manifests, and
writes digests and alerts. Full design in `04-warden.md`. Architecturally,
only two things matter here:

- The Warden consumes **only the history repo**. It has no access to the
  agent's machine, which is what makes its placement sound even in Tier B.
- The Warden writes back to the repo (digest files, annotated tags) and to
  alert channels (GitHub issue, email). It never writes to the agent's
  machine.

## Tier B: the hardened capture path

Tier B changes *who takes the picture* and *who holds the pen*, nothing else:

1. **Separate OS user** (`clawkeeper`) owns: the filesystem snapshots, the
   local history repo clone, and the deploy key. The agent's user has no read
   access to the key and no write access to snapshots or repo.
2. **CoW snapshots as capture source.** A root/`clawkeeper` timer takes a
   read-only snapshot of the state subvolume/volume every N minutes
   (btrfs/ZFS/APFS per platform — see `03-deployment-profiles.md`), then the
   Snapshotter ingests *the snapshot* instead of the live tree, and the
   snapshot is deleted after ingest. Snapshots need to live for minutes; Git
   is the durable record.
   - Bonus: ingesting frozen trees eliminates the entire
     vanishing-file/torn-read bug class that plagues live-tree copying.
3. **The cross-check.** The Scribe (running inside the agent, hence
   untrusted in this tier) still journals claimed activity. At ingest, the
   Snapshotter compares observed file changes against journaled tool
   activity in the same window and records the delta in the manifest:
   - files changed with no plausible journaled activity → `unexplained-change`
   - journal silent for a window where changes occurred → `journal-gap`
   The Warden treats both as alert-worthy. This turns the cooperative
   plugin's absence or subversion into a *positive signal* instead of a
   blind spot.
4. **What Tier B still cannot do** (stated honestly, in docs and in the
   skill): stop the agent from acting, observe non-file side effects
   (network calls — that's the tracing ecosystem's layer), or survive an
   attacker with root. It guarantees a record the agent's user cannot
   silently falsify — tamper-*evident*, not tamper-*proof*.

## What this replaces in the current prototype

| Current | v2 |
|---|---|
| Long-running `watch` loop, sha256-polling every file every 5 s | timer-driven short-lived runs; Git detects change |
| Debounce/quiet-period machinery + watch-state file | none — coalescing falls out of the timer interval |
| `openclaw.json` copied verbatim | structurally redacted |
| Assignment-only secret patterns | bare-token patterns + entropy + metadata-tracking of skips |
| Mirror-only trust model | tiered: same-user (A) / separate-user CoW ingest (B) |
| Deterministic-only commit messages as an apology for missing LLM | deterministic commits as a *feature*; narration moved to the Warden |
| systemd-only service | timer/launchd/cron profiles per platform |

Restore (`restore-plan`/`restore`) keeps the prototype's design intent —
manifest-driven, overlay not directory-replace, dry-run default — and gains
the harness-version pin from the manifest.
