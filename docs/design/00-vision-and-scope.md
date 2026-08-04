# Claw Keeper v2 — Vision and Scope

Status: design proposal. This document set describes where Claw Keeper should go
next. It is deliberately **not** constrained by the current implementation; the
existing code is treated as a prototype whose ideas we keep and whose plumbing
we are free to replace.

## The idea, restated

An OpenClaw agent accumulates a durable "self" over time: skills, memory files,
identity documents, workflows, configuration. That self evolves continuously,
mostly invisibly. Claw Keeper's job is to make that evolution **visible,
reviewable, and recoverable**:

1. **Capture** — record the agent's durable state over time, safely
   (no secrets), into an append-only Git history.
2. **Annotate** — attach *why* context to each recorded change: which tool
   calls, which sessions, which user requests were in flight when the change
   happened.
3. **Interpret** — have a second agent (the "Warden") read the history, write
   human-readable digests of how the agent is evolving, and raise flags when
   something looks wrong.
4. **Recover** — make "roll the agent's learned self back to last Tuesday" a
   mechanical, documented operation.

The single most important architectural decision in this design is the
separation of **capture** from **interpretation**:

- Capture is a *mechanical* problem. It is increasingly commoditized by
  filesystems, sandboxes, and harness hooks. Claw Keeper should use the
  cheapest trustworthy capture mechanism available on each platform, not
  compete with them.
- Interpretation is an *open* problem. Nobody today ships "an agent that
  watches your agent's durable self and tells you what it is becoming."
  That is the durable value of this project, and it works identically no
  matter which capture mechanism feeds it.

## Two threat models, two tiers

The conversation that produced this design identified two distinct regimes,
and the system is explicitly tiered to match:

### Tier A — Cooperative monitoring (default)

The agent is assumed to be *non-adversarial but fallible*: it drifts, makes
messes, self-modifies in ways we want to notice and sometimes undo. Nothing in
Tier A needs to survive deliberate tampering by the agent, because the agent
isn't trying to tamper. This covers the overwhelming majority of real value:

- See what the agent's instructions, skills, and memory became over time.
- Get a weekly narrative: "your agent rewrote its finance skill to be more
  cautious; it added 14 memory files about project X; it changed its own
  heartbeat prompt."
- Roll back a bad self-edit.

Tier A runs entirely as the same OS user as OpenClaw and installs in minutes.

### Tier B — Tamper-evident auditing (optional hardening)

The agent is assumed to be *possibly misaligned or compromised* (e.g. via
prompt injection). Here the honest boundary matters:

- **Containment** (stopping a capable malicious agent) is out of scope.
  That is sandbox/microVM territory owned by platforms and research groups.
- **Tamper-evident auditing** (a record the agent cannot silently falsify)
  is in scope, and is achievable with boring OS primitives: filesystem
  snapshots taken by a *different OS user*, ingested into a Git repo whose
  credentials the agent's user cannot read, with an off-machine Warden.

Tier B is Tier A plus a hardened capture path — same history format, same
Warden, same tools. Nothing built for Tier A is discarded.

A key detection idea unique to running both layers: **cross-checking**. The
in-process plugin reports what the agent *says* it did (tool calls); the
filesystem snapshot records what *actually changed on disk*. Divergence
between the two stories is itself a first-class anomaly signal — an agent
that writes files outside its tool layer, or a hook that has been disabled,
shows up as a mismatch without any semantic analysis at all.

## What Claw Keeper is not

Unchanged from the original non-goals, sharpened by this design:

- Not a sandbox and not containment. We record; we do not confine.
- Not a full-machine backup. Excluded state (credentials, session databases,
  runtime caches) is excluded *on purpose*: restoring three-month-old revoked
  tokens helps nobody. Claw Keeper restores the agent's **learned self**, not
  the machine. Full-machine recovery composes with VM/filesystem backups and
  is somebody else's job.
- Not another tracing/observability plugin. OpenTelemetry integrations,
  tool-call timeline recorders, and cost trackers already exist for OpenClaw.
  They produce event streams for dashboards. Claw Keeper produces a durable,
  diffable *state history* plus narrative. The tracing ecosystem is a
  neighbor, not a competitor — and the annotation plugin may happily consume
  the same events those tools consume.

## Rollback and the harness-coupling problem

Restoring old agent state under a newer harness is a schema-migration problem:
the files may be fine but the reader has moved. Design consequences:

- Every snapshot manifest records the **OpenClaw version** (and enabled
  plugin list) alongside the state. Rollback guidance is then "restore files
  *and* pin the harness to the recorded version", which package managers make
  cheap.
- Claw Keeper never promises that old state + new harness is safe. It
  promises that the matched pair is recoverable.

## Design principles

1. **Dumb capture, smart interpretation.** Prefer a one-line cron/timer over
   a clever watcher; prefer filesystem primitives over custom daemons. Spend
   the complexity budget on the Warden.
2. **Git is the interchange format.** Every capture path — same-user
   snapshotter, plugin-triggered, ZFS/btrfs/APFS ingest — produces the same
   thing: commits on an append-only branch of the history repo, with a
   manifest. Everything downstream (Warden, rollback, digests) sees only the
   repo and never cares how the bytes arrived.
3. **Redact, don't just exclude.** Files whose *shape* matters but whose
   *values* are secret (notably `openclaw.json`) are structurally redacted,
   not dropped. A monitoring tool that can't see config changes has a hole
   exactly where it matters.
4. **Every omission is visible.** Anything not captured (secret-bearing,
   binary, oversized, high-risk) appears in the manifest with a reason, and
   *changes to omitted files are still tracked as metadata* (size/hash), so
   "hide a change by making the file look secret" is a visible event, not an
   invisibility cloak.
5. **Off-machine by default for the Warden.** The interpretation layer runs
   where the watched agent isn't (GitHub Actions on the history repo, or any
   other runner). In Tier A this is convenience; in Tier B it is load-bearing.
6. **Installable by an agent.** The whole system — including the Warden
   workflow — should be installable by OpenClaw itself following a skill,
   with the user only creating the private repo and adding one API secret.

## Document map

| Doc | Contents |
|-----|----------|
| `01-capture-technology-primer.md` | Plain-language explanation of the underlying technologies: CoW filesystem snapshots (btrfs/ZFS/APFS), overlayfs, FUSE, harness hooks, and how they compare. |
| `02-system-architecture.md` | The four components (Snapshotter, Scribe, History Repo, Warden), their contracts, and the Tier A / Tier B capture paths. |
| `03-deployment-profiles.md` | Concrete recipes: Linux cloud VM, Mac mini, containerized OpenClaw — for both tiers. |
| `04-warden.md` | The watching agent: triggers, digest and alert design, GitHub Actions as the first runner, alternatives. |
| `05-roadmap.md` | Phasing, install story, and what happens to the existing code. |
