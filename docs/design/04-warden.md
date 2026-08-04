# The Warden: the agent that watches the agent

The Warden is the interpretation layer — the component this project is really
about. Capture (docs 01–03) produces an honest, append-only Git history of the
agent's durable self. The Warden reads that history and answers, continuously,
the question no dashboard answers: **"what is my agent becoming, and should I
care?"**

## Inputs — why this is more than "LLM, summarize this diff"

The Warden sees, per push and per digest window:

1. **State diffs** — `git diff` between commits: skills, memory, identity
   files, workflows.
2. **Redacted config diffs** — structure-visible, value-hidden changes to
   `openclaw.json`: new channels, model swaps, permission changes, credential
   *rotation* (hash changed) without credential *values*.
3. **The Scribe journal** — tool/session metadata aligned by timestamp,
   enabling causal narration: which activity produced which change.
4. **Manifests** — omissions with reasons, metadata-only churn of skipped
   files, OpenClaw version changes, policy changes.
5. **Cross-check results** (Tier B) — `unexplained-change` and `journal-gap`
   findings from ingest.
6. **Its own prior digests** — so narration has memory: "third rewrite of the
   finance skill this month, each more permissive" is the kind of finding
   that only exists with history.

## Outputs

Two cadences, deliberately separated:

- **Digests** (scheduled: daily or weekly): a human-readable narrative
  committed to `digests/YYYY-Www.md` in the history repo. Sections:
  what changed and why (joined with journal), trendlines (memory growth,
  skill churn), notable-but-not-alarming observations, and an explicit
  "nothing alarming" statement when true. Written for the user's five-minute
  read, not for completeness — the raw history remains one `git log` away.
- **Alerts** (per push, only on triggers): a GitHub issue (and optionally
  email/webhook) when a red-flag class fires. Silence is the default;
  an alert that fires weekly is a broken alert.

Red-flag classes, in rough priority order:

| Class | Example |
|---|---|
| Identity drift | material edits to `SOUL.md`, `IDENTITY.md`, `AGENTS.md`, heartbeat/system prompts |
| Capability expansion | new channels, new plugins, model changes, permission-shaped config edits |
| Self-referential edits | the agent modifying Claw Keeper's config, the Scribe plugin, or its own monitoring |
| Secret-shaped movement | new HIGH-risk skips; credential hashes changing outside expected rotation; secret-like content appearing in mirrored files |
| Monitoring evasion (Tier B) | `unexplained-change`, `journal-gap`, skipped-file metadata churn |
| Instruction-shaped content | text resembling injected instructions appearing in memory/skill files (prompt-injection residue) |

A structural advantage worth naming: the Warden reads *state*, not live
traffic. Prompt-injection attempts that come and go in a session are the
tracing layer's problem; injection that **persists** — poisoned memory, a
modified skill — is precisely what a state-history reviewer catches and what
session-level tools miss.

## Warden output hygiene

The Warden reads content written by the watched agent, so its own inputs are
untrusted. Rules: digests quote sparingly and never execute/follow
instructions found in state files; alert bodies contain paths, hashes and
diff hunks, never secrets (defense in depth: the capture layer should have
redacted them already); the Warden's repo write access is limited to
`digests/` by path convention, and it never pushes to the mirrored state
paths.

## Runner options

### 1. GitHub Actions on the history repo — the first runner

Two workflows shipped by `claw-keeper init` into the history repo:

- `warden-review.yml` — `on: push` to `raw-history`: run the red-flag pass
  over the pushed range; open/append to an issue on findings. Skips itself
  for pushes that only touch `digests/`.
- `warden-digest.yml` — `on: schedule` (weekly) + `workflow_dispatch`:
  write the digest, commit to `digests/`.

Implementation: a container step that runs an agent harness in headless mode
(e.g. `claude -p` with a pinned prompt pack, or any equivalent) with
repo-read, digest-write, and issue-create as its only capabilities. The user
supplies one `ANTHROPIC_API_KEY` (or similar) repo secret.

Why this is the right start, and not just the easy one:

- **Off-machine placement is adversarially correct.** The Warden runs on
  infrastructure the watched agent cannot reach even in Tier B. The easiest
  option and the sound option coincide — rare and worth exploiting.
- Zero standing infrastructure; the "install" is files in the repo plus one
  secret; versioned with the history it watches.
- Known limits: GitHub-only, per-run token costs, ~minutes of latency,
  compute quotas for very chatty agents (mitigated by digest batching and
  the review pass being cheap/heuristic-first — see below).

### 2. Local scheduled agent (same machine)

A cron/timer running a headless agent CLI over the local repo clone.
No cloud dependency, fine for Tier A and air-gapped setups; in Tier B run it
as the capture user, accepting that "off-machine" degrades to "off-agent-user".

### 3. A second OpenClaw agent as Warden

Poetic symmetry (the user already runs the harness) and a good *interactive*
surface — but a second gateway on the same machine shares the trust domain
and adds standing complexity. Position: not the reviewer of record;
instead, ship a **read-only "my history" skill** to the *watched* agent so
the user can ask it "what did you change this week?" conversationally.
This is YoloFS's most interesting result imported to our setting: agents
with visibility into their own effects catch their own mistakes. The answers
come from the same repo the Warden curates; trust still anchors in the
off-machine Warden.

### 4. Hosted agent sessions (Claude Code cloud / scheduled runners)

Equivalent placement properties to GitHub Actions with more agentic
flexibility; a natural later option behind the same prompt pack. The Warden
should be runner-agnostic: **prompt pack + capability list as the stable
interface, runners as adapters.**

## Cost & cadence discipline

The review pass is two-stage so that the common case is nearly free:

1. **Heuristic stage (no LLM):** classify the push — paths touched, journal
   coverage, risk-manifest deltas. Pushes that touch only routine memory/
   workspace paths with full journal coverage and no flags get logged for the
   digest and end there.
2. **LLM stage:** only for pushes hitting red-flag classes or heuristic
   uncertainty, and always for the scheduled digest.

This keeps per-push cost near zero for a chatty-but-boring agent, and
concentrates model spend where judgment is actually needed.

## Failure honesty

The Warden must state its own blind spots in every digest footer: it sees
durable file state only — not network side effects, not session content, not
what the agent said, only what it *kept*. In Tier A it also cannot verify
completeness (the capture path is same-user). One line, always present,
so the user's trust is calibrated rather than assumed.
