# Roadmap and Install Story

## Phasing

Ordered so every phase ships something usable on its own, and nothing built
earlier is discarded later. Phases 1–3 are Tier A complete; phase 4 adds
Tier B; phase 5 is exploratory.

### Phase 1 — Trustworthy capture core (rebuild of the prototype's kernel)

The Snapshotter as a short-lived, timer-driven CLI. Carries over the
prototype's good ideas (staging tree, manifest with reasons, per-file
high-risk skips, append-only branch, lock+pending) and fixes the review
findings by design rather than by patch:

- structural redaction of `openclaw.json` (values → salted short hashes)
- bare-token + entropy secret scanning; metadata tracking of skipped files
- case-insensitive, segment-aware exclude matching
- tolerant of vanishing files; unicode-safe git plumbing (`-z` / `quotePath`)
- harness version + plugin list recorded in every manifest
- timer units for systemd (+ `enable-linger` docs) and launchd; cron fallback
- push retry on next tick; loud on persistent push failure

Explicitly deleted: the long-running watcher, debounce logic, watch-state
file, hash-polling loop, dead `messages.py`, prune-paths vestige.
Deliverable: `init`, `snapshot`, `status`, `install-timer`. This phase alone
is a better tool than the current prototype.

### Phase 2 — Warden v1 (the differentiating feature, pulled early)

The GitHub Actions pair (`warden-review.yml`, `warden-digest.yml`) seeded by
`init`, the two-stage review pass, red-flag classes, weekly digest, issue
alerts. Runner-agnostic prompt pack from day one.

Deliberately *before* the Scribe: a Warden over bare diffs is already useful,
and it forces the history-repo format to stabilize early.

### Phase 3 — Scribe plugin (why-context)

The OpenClaw plugin: activity journal + snapshot nudge. Warden digests
upgrade from "what changed" to causal narrative. Also ships the read-only
"my history" skill for the watched agent (self-inspection, YoloFS-style).

### Phase 4 — Tier B hardening kit

Not new machinery — recipes plus small affordances that make the separate-user
CoW path first-class: `--source-snapshot` ingest mode (point at a frozen
tree, delete after ingest), the cross-check (`unexplained-change`,
`journal-gap`) computed at ingest and surfaced in manifests, and the
per-platform hardening guides from `03-deployment-profiles.md`. Privileged
setup remains human-run, out-of-band, by policy.

### Phase 5 — Exploration (kept out of core until proven)

Restore/rollback with harness-version pinning; digest compaction into a
curated branch; metadata summaries for excluded databases; watching *other*
harnesses (the Snapshotter/Warden are OpenClaw-agnostic — only the Scribe and
default policy are OpenClaw-specific); comparing notes with the YoloFS /
agent-filesystem research line as it productionizes.

## Install story

Target: an OpenClaw user gets Tier A running in ~10 minutes, guided by the
agent itself via the Claw Keeper skill.

```
User:  creates private GitHub repo; adds deploy key (public half) +
       one ANTHROPIC_API_KEY secret for the Warden       [human-only steps]
Agent (via skill):
  1. uv tool install claw-keeper
  2. openclaw plugins install claw-keeper-scribe          [phase 3+]
  3. claw-keeper init --source ~/.openclaw --repo ~/openclaw-history
         --remote <ssh-uri>
         → seeds .github/workflows/warden-*.yml into the repo
  4. claw-keeper install-timer --push
  5. claw-keeper snapshot --reason initial --push
Result: history accumulating, Warden reviewing every push,
        weekly digest arriving as a commit + optional email.
```

Skill guardrails carried over from the prototype: never print private keys,
never guess the repo URI, verify SSH before first push, recommend branch
protection on `raw-history`. Tier B is offered as a link, not a step — it
requires root/admin action the skill must refuse to perform itself.

## What happens to the existing code

Kept (concepts and, where convenient, code): policy/manifest design, staging
tree, lock+pending, high-risk skip flow, init/status UX, skill-branch sync
workflow, `MIRROR_RISK_MODEL.md`'s honesty. Replaced: watcher loop and
everything downstream of "long-running process" as listed in phase 1.
The repo review of 2026-08 (bugs and blindspots) serves as the checklist of
things phase 1 must fix by construction.

## Open questions

- Redaction keys for `openclaw.json`: curated list vs. schema-aware walk;
  how to handle secrets nested in plugin-specific config blobs.
- Journal privacy: how much parameter summary is safe to commit; probably a
  per-field allowlist with lengths/hashes for everything else.
- Warden memory: prior digests are enough for v1; does it need structured
  state (trend files) to spot slow drift reliably?
- Digest delivery: commit-only vs. email vs. messaging the *user* through a
  channel the watched agent does not mediate (Tier B nicety).
- Multi-agent households: one history repo per agent vs. per machine.
