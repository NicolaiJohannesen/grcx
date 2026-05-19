# Resolver Backends — Cost, Auth, and When to Use Which

> **Audience**: Neil and anyone else operating GRCX.
> **Purpose**: explain the four LLM backends the resolver supports, their cost models, and which one to pick for each deployment scenario. Especially: *can you avoid Anthropic API spend by using a Claude Pro / Max subscription instead?* Short answer: **yes, in some scenarios, no in others — and the difference matters.**

This document is a deeper companion to the "Resolver backends" section in the README. The README tells you *how to switch*; this tells you *what you're trading off when you switch*.

---

## Quick reference

The resolver is the LLM-driven assessment layer at [grcx/resolver/resolver.py](../grcx/resolver/resolver.py). For every new regulatory publication × configured framework, it asks an LLM "does this matter, against this framework, how, and what should we do." That call has to go *somewhere*. There are four choices, switched via `resolver.llm` in [grcx.yaml](../grcx.yaml).

| `resolver.llm` value | Backend | Where the call goes | Who pays |
|---|---|---|---|
| `claude-haiku-4-5-…` / `claude-sonnet-4-…` / any `claude-*` model id | Anthropic Python SDK | Anthropic API (api.anthropic.com) | Whoever owns the `ANTHROPIC_API_KEY` — billed per token at published rates |
| `claude-cli` | `claude -p` subprocess (the standalone Claude Code CLI) | Anthropic, authenticated as the *logged-in human* on that machine | The Claude Pro / Max / Team subscription of that human — **$0 in real dollars**, metered against the plan's usage cap |
| `gemini-2.5-flash` / any `gemini-*` model id | Google Gen AI SDK | Google Gemini API | Whoever owns the `GEMINI_API_KEY` — free tier covers GRCX's volume |
| anything else (e.g. `llama3.3:70b`) | Local Ollama HTTP API | `http://localhost:11434` | Nobody. Local compute. |

All four are already wired and tested. Switching is a one-line config change. No code edits required.

---

## The mental model

Before we get into "should you use `claude-cli` in production?", we need to be precise about what "production" means here. The word covers three very different situations:

- **A. Personal use.** You (Neil) want a working copy of GRCX running for yourself, on your laptop or workstation, against your own configured feeds.
- **B. Self-hosted lab / personal cloud.** You run GRCX continuously on a server you own (Raspberry Pi, NAS, fly.io machine), feeding your own dashboard.
- **C. Customer-facing SaaS.** You're selling GRCX to other compliance teams — they sign up at grcx.dev and analyses run on your infrastructure for them.

These three scenarios have *radically* different answers to the resolver-backend question. Most documentation pretends they're the same. They aren't.

---

## Scenario A — Personal use, running on your laptop

**Question**: should I use `claude-cli` (subscription) or pay for the API?
**Answer**: `claude-cli`, no contest.

### Setup

1. Install Claude Code CLI (one-time):
   ```bash
   npm install -g @anthropic-ai/claude-code
   # or the curl installer:
   curl -fsSL https://claude.ai/install.sh | bash
   ```
   Note: the **VS Code extension and JetBrains plugins do NOT put `claude` on your shell PATH**. You need the standalone CLI install separately, even if you already use the extension.

2. Authenticate once:
   ```bash
   claude
   # → follows the OAuth flow in your browser, logs in to your Anthropic account
   ```

3. Configure GRCX:
   ```yaml
   # grcx.yaml
   resolver:
     llm: claude-cli
     auto_remediate: notify_only
   ```

4. Run as usual:
   ```bash
   grcx watch
   ```

That's it. Every resolver call now goes through `claude -p` and consumes your subscription cap. **API spend: $0.**

### What you trade off

The resolver shells out to a subprocess for every analysis. Compared to a direct Anthropic SDK call:

| Aspect | Anthropic SDK | `claude -p` |
|---|---|---|
| Tokens shipped per call | ~2–3k (just the prompt) | ~30k (prompt + Claude Code system context + cwd info + memory + skills) |
| Latency per call | network roundtrip + inference time | ~1–2s subprocess startup + network + inference |
| Auth | static env var | OAuth tokens on disk |
| Billing | per-token API charge | counts against subscription cap |
| Real-dollar cost | meaningful | zero |

For GRCX's actual volume (a few dozen items/day across all feeds × number of frameworks), this is fine on Max 5x. Math:

```
~30 items/day × 6 frameworks                  = 180 calls/day
180 calls/day × ~30k tokens per call          ≈ 5.4M tokens/day  (subscription cap consumption)
```

Max 5x can absorb this. Pro plan would feel it.

### Failure modes

- Your machine sleeps or shuts down → watcher stops.
- Claude auth expires (~3-monthly under normal use, sooner if you log out elsewhere) → resolver writes `resolver.error` entries until you re-auth.
- Heavy GRCX usage eats your subscription cap → other Claude Code work in your session gets throttled.

If any of those bite you regularly, switch to `claude-haiku-4-5-20251001` and pay the ~$5/month it actually costs. Or move to Scenario B and accept the operational complexity.

---

## Scenario B — Self-hosted on a server you own

**Question**: can I keep using `claude-cli` if I move GRCX off my laptop?
**Answer**: technically yes, operationally fragile.

### What "moving GRCX to a server" requires

To run `claude -p` on a remote machine, that machine needs:

1. The `claude` binary installed.
2. A persistent `~/.claude/` directory holding the OAuth tokens.
3. Some way to perform the initial OAuth login. Usually: SSH in, run `claude`, click a link in *your local* browser, paste the resulting code back into the SSH session.
4. The auth to *stay* valid. Tokens can be revoked server-side at any time.

In a container deployment (fly.io, Kubernetes, etc.), step 3 and 4 are painful:

- Containers are typically ephemeral. The `~/.claude/` dir resets on every redeploy unless you mount a volume.
- Many container hosts don't have an interactive shell available.
- If Anthropic decides to refresh-or-invalidate tokens (common after policy updates), your watcher silently dies and you have to log in again manually.

### When this works

- You run GRCX on a **dedicated VM** (DigitalOcean droplet, Hetzner box) that you SSH into yourself.
- You're the **only operator** — there's no team rotation where multiple people would need to do the OAuth dance.
- You're comfortable **re-authing every few weeks** when tokens expire.

For a personal lab GRCX setup on a Raspberry Pi or a home server, this is fine.

### When this breaks down

- Production deploy via CI/CD with no human involvement: pick API.
- Multi-region active-active GRCX: pick API.
- Auto-scaling: definitely API.

The friction is around **authentication**, not GRCX itself.

---

## Scenario C — Customer-facing SaaS (commercial GRCX)

**Question**: can grcx.dev / app.grcx.dev use my Max subscription to serve customers?
**Answer**: **don't do this.** Three independent reasons.

### Reason 1 — Anthropic's terms

Pro and Max subscriptions are explicitly **for individual human use**. The terms say something like "personal, internal, non-commercial use by you, the subscriber." Routing other businesses' workloads through one human's subscription is not what those plans cover. Team plan is closer but still capped per-seat, not per-tenant-workload.

If Anthropic notices (and they have telemetry — the `claude-cli` calls carry user identity), the account can be terminated. That's not the kind of risk you want in a compliance product whose customers are betting their audit log on it.

The clean architecture: each commercial customer pays for their own Anthropic API usage. Either:
- Charge customers a subscription that includes the API cost as a line item (pass-through with markup), or
- Have customers provide their own `ANTHROPIC_API_KEY` (BYOK — bring your own key).

### Reason 2 — Single point of cap failure

Even ignoring terms: one Max account is one cap. If one busy customer hits it, every customer experiences degraded service. The whole point of selling to multiple customers is workloads are independent. Sharing one quota across them recreates the problem you're trying to solve.

### Reason 3 — Data flow gets weird

When `claude -p` is invoked on your server with one customer's regulatory content, that call is *authenticated as you*. The data is processed under your Anthropic account, with your retention policies. Customers' compliance officers will, correctly, ask "why is our data flowing through your personal Anthropic account." You will not have a good answer.

### What to do instead

Architect GRCX for two deployment modes:

```
        ┌─────────────────────┐
        │  Open-source GRCX   │
        │  (the binary)       │
        └──────────┬──────────┘
                   │
        ┌──────────┴──────────┐
        │                     │
        ▼                     ▼
  Self-hosted              Commercial
  (Scenarios A, B)         (Scenario C)
        │                     │
        │ resolver.llm:       │ resolver.llm:
        │   claude-cli  ✅    │   claude-haiku-4-5  ✅
        │   gemini-flash ✅   │   (each customer's API key)
        │   llama3.3:70b ✅   │
```

The same codebase serves both. Operators choose. That's the architecture you already have — don't break it by forcing one backend.

---

## The `claude-cli` backend in technical depth

For when you (Neil) or another reviewer want to understand exactly what the subprocess does.

### Code path

[grcx/resolver/resolver.py:181–199](../grcx/resolver/resolver.py#L181-L199), inside `_analyse_one`:

```python
if self._use_claude_cli:
    import subprocess
    result = subprocess.run(
        ["claude", "-p", "--output-format", "json"],
        input=prompt,
        capture_output=True,
        text=True,
        timeout=180,
    )
    if result.returncode != 0:
        raise RuntimeError(
            f"claude CLI failed (exit {result.returncode}): "
            f"{result.stderr.strip()[:200]}"
        )
    envelope = json.loads(result.stdout)
    if envelope.get("is_error"):
        raise RuntimeError(
            f"claude CLI returned error: {envelope.get('result', '')[:200]}"
        )
    raw = (envelope.get("result") or "").strip()
```

The prompt is built exactly as for the SDK path (same `RESOLVER_PROMPT` template, same controls summary, same publication details), and passed to `claude -p` on **stdin** — never as a CLI argument. Two reasons that matters:

1. **Argv length limits**: prompts can be tens of KB; some shells truncate at 128KB.
2. **Shell injection**: passing user-controlled content via argv is dangerous; via stdin it's data, not commands.

The CLI's `--output-format json` flag wraps the model's reply in a JSON envelope:

```json
{
  "type": "result",
  "subtype": "success",
  "is_error": false,
  "result": "<the actual model output text>",
  "duration_ms": 3050,
  "total_cost_usd": 0.013552,
  "usage": { … },
  "session_id": "…"
}
```

We extract `result` (the model's text reply, which is the JSON the resolver expects), then run the same tolerant JSON extraction and schema validation that all other backends use.

### Why `total_cost_usd` shows a number for subscription users

Look closely at the envelope: `total_cost_usd: 0.013552` — for a single "say hi" test call we made during development. Confusing, because on Max 5x you don't pay this.

**The field is informational, not a bill.** It tells you what the call *would* have cost on API rates. Anthropic includes it for users who want to forecast a future API migration, or to compare backends. Your real-dollar cost on Max remains $0. The number you should watch is *subscription cap consumption*, which the envelope reports as `usage.input_tokens + cache_creation_input_tokens + cache_read_input_tokens + output_tokens`.

### Authentication mechanics

`claude -p` looks for credentials in this order:
1. `ANTHROPIC_API_KEY` env var if set (uses API billing).
2. OAuth tokens in `~/.claude/.credentials` (or platform equivalent — keychain on macOS).
3. If neither is present, errors out asking the user to run `claude` interactively to authenticate.

For the `claude-cli` resolver backend to use your *subscription* and not API billing, **`ANTHROPIC_API_KEY` must NOT be set in the environment where `grcx watch` runs**, or it must point at a different account than the one you're subscribed with. If both are present, API wins and you start getting billed without knowing it.

Defensive operator practice: explicitly unset it in your run script:

```bash
unset ANTHROPIC_API_KEY
grcx watch --config grcx.yaml
```

### Why each call ships ~30k tokens of context

When you run `claude -p`, the CLI prepends a substantial system prompt to your input — including:

- The Claude Code system prompt (~10–15k tokens)
- Your CLAUDE.md files (project + user-level, ~5–10k)
- Your auto-memory files (~2–5k)
- Current-directory metadata, environment info, available tools (~3–5k)
- Skill definitions if any are loaded (~variable)

For a one-shot resolver call, **almost all of that context is wasted** — you don't need Claude Code's tool-calling instructions to answer "does this regulation matter against framework X." But you pay for it (in cap consumption) on every invocation.

There's a `--bare` flag intended to skip most of this, but it **requires `ANTHROPIC_API_KEY`** (it disables OAuth) — so it defeats the whole "use subscription" purpose. As of this writing there's no clean way to get subscription auth without the bloated context.

Practical implication: if you're running GRCX heavily on `claude-cli`, your cap consumption is dominated by Claude Code overhead, not by the regulatory analysis itself. For low-volume GRCX this is invisible. For polling every 5 minutes across 10 jurisdictions × 6 frameworks, it adds up.

### When the auth might suddenly fail

OAuth tokens get refreshed silently behind the scenes most of the time. They can stop working when:

- You log out of Claude on any other device (the web UI's "log out everywhere" includes the CLI).
- You change your Anthropic account password.
- Anthropic invalidates session cookies after a security update.
- The token expiry window passes (typical: months, not days, but bounded).

When auth fails, `claude -p` exits non-zero with stderr like `Authentication failed. Please run \`claude\` to log in.`. The resolver catches this as `RuntimeError` and writes a `resolver.error` entry — visible in the dashboard, audible in the operator workflow.

**Mitigation**: monitor the audit log for a rising rate of `resolver.error` entries from the claude-cli path. If you see them, re-auth.

---

## Cost comparison — concrete numbers

For a realistic GRCX workload — assume ~30 regulatory items per day across all configured feeds, analysed against 6 frameworks each = ~180 resolver calls per day.

### Anthropic SDK with Haiku 4.5 (`claude-haiku-4-5-20251001`)

Per call: ~2,000 input tokens (prompt) + ~500 output tokens (JSON response).

```
180 calls/day × 2,000 input tokens   = 360,000 input tokens/day
180 calls/day × 500 output tokens    = 90,000 output tokens/day

Haiku 4.5 pricing: $1/M input, $5/M output
Daily cost:        360k × $1/M + 90k × $5/M
                   = $0.36 + $0.45
                   = $0.81/day
Monthly:           ~$24/month
```

### Anthropic SDK with Sonnet 4.6 (`claude-sonnet-4-6`)

Same volume, but Sonnet is ~3× the price of Haiku:

```
Daily cost:    ~$2.40/day
Monthly:       ~$72/month
```

### `claude-cli` (your Max 5x subscription)

```
Cost: $0/month in real dollars.
Cap consumption: 180 × ~30k = ~5.4M tokens/day against Max cap.
```

Max 5x's cap is generous — typically tens of millions of tokens per rolling window. 5.4M/day is significant but not exhausting.

### Gemini Flash 2.5 free tier

Free up to 1500 requests/day. GRCX volume = 180/day, well under. Real-dollar cost: **$0**. Subscription cap consumption: not applicable.

### Local Ollama (e.g. `llama3.3:70b` on a workstation)

Free forever. The trade-off is quality (top open models are good but not Sonnet-good) and hardware (a 70B model needs ~40GB RAM and a decent GPU for sane latency).

---

## Decision tree

```
Are you the only operator and running GRCX on your own machine?
  │
  ├─ YES → Use `claude-cli`. $0 forever.
  │       Set `resolver.llm: claude-cli` and install the Claude Code CLI.
  │
  └─ NO → Is this a commercial / customer-facing deployment?
            │
            ├─ YES → Use the Anthropic SDK with `claude-haiku-4-5-…`.
            │       Don't try to use anyone's subscription.
            │       Either pass through API cost to customers
            │       or absorb it as part of your pricing.
            │
            └─ NO (self-hosted on a server) → Three viable options:
                   │
                   ├─ A. Use `claude-cli` if you can keep auth alive.
                   │     Best quality, free, requires ops discipline.
                   │
                   ├─ B. Use `gemini-2.5-flash` with the free-tier API key.
                   │     Decent quality, free, vendor lock-in to Google.
                   │
                   └─ C. Use local Ollama (llama3.3 / qwen2.5).
                         Fully offline, no vendor at all.
                         Quality below Sonnet but adequate for triage.
```

---

## How to switch backends safely

The backend choice is purely a `grcx.yaml` config change. No code modifications. No data migration. The audit log format is identical across backends — switching does not invalidate the chain.

What you cannot do: run two backends simultaneously against the same audit log. The resolver runs serially per item; the backend it uses depends on whatever `grcx.yaml` says when `grcx watch` starts.

What you can do: run **the same `grcx watch` instance** with `claude-haiku-4-5-…` for live monitoring, and **a separate `grcx` invocation** (e.g. CLI re-analysis of an old item) using `claude-cli`. Both write to the audit log; the chain logic handles concurrent writers correctly (see [TEST_REPORT.md](../TEST_REPORT.md) finding #2 if locking isn't yet merged).

### Switching from API to subscription

1. Install Claude Code CLI on the host (`npm install -g @anthropic-ai/claude-code`).
2. `claude` once and log in.
3. Update `grcx.yaml`:
   ```diff
   -  llm: claude-haiku-4-5-20251001
   +  llm: claude-cli
   ```
4. Restart `grcx watch`.

### Switching back to API

1. Update `grcx.yaml`:
   ```diff
   -  llm: claude-cli
   +  llm: claude-haiku-4-5-20251001
   ```
2. Ensure `ANTHROPIC_API_KEY` is set in the env.
3. Restart `grcx watch`.

No data loss either way. The dashboard shows everything from before and after the switch identically.

---

## Open questions worth thinking about

Not asking for an answer today, but flagging for when you have time:

1. **Per-customer BYOK in commercial GRCX.** If/when grcx.dev becomes a multi-tenant SaaS, each customer should provide their own `ANTHROPIC_API_KEY` and grcx.dev should never see it. The resolver would need to accept a per-tenant key at runtime. Currently the key is read once at process start from env.

2. **Audit log of which backend was used.** Right now the audit entry records the *prompt result* but not *which model produced it*. For non-repudiation ("we used Sonnet 4.6 on 2026-03-04 for this finding"), the resolver should log model identifier and version into each `resolver.assessment` entry. Small change, big value for compliance posture.

3. **Failover.** If `claude-cli` auth fails, GRCX silently writes `resolver.error` entries. Should it auto-fall-back to a configured secondary backend? Argument for: less operational pain. Argument against: surprising behavioural changes are themselves a compliance risk.

4. **`--exclude-dynamic-system-prompt-sections` for `claude -p`.** Could meaningfully cut the per-call cap consumption when using `claude-cli` (drops the cwd / env / memory bloat). Worth testing whether the model still behaves well without that context for the resolver's specific JSON-output task.

---

## Bottom line

The `claude-cli` backend is a *real* tool that delivers a *real* benefit (zero API spend) under specific conditions. It is **not** a magic "production without paying" button. Use it for what it's good at — a self-hosted GRCX on hardware you control, run by an operator who's already paying for Claude. Don't use it as the architecture for grcx.dev's commercial offering.

The choice is a config knob, not a code rewrite. You can run any backend, switch any time, and the audit log doesn't care. Pick the one that matches your deployment, not the one that sounds clever.

---

*This document was written following a conversation between Neil and the open-source contributor working on the test-suite + claude-cli branch. If anything here is wrong or unclear, the PR adding this doc is the place to raise it.*
