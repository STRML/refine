<p align="center">
  <img src="assets/hero.svg" alt="refine: find the real goal, beat your reflex answer, ask only the forks you would lose a bet on" width="100%">
</p>

<p align="center">
  <a href="skills/refine/SKILL.md">SKILL.md</a> ·
  <a href="skills/refine/REFERENCE.md">REFERENCE.md</a> ·
  <a href="#install">Install</a> ·
  <a href="#make-it-automatic">Auto-entry</a> ·
  <a href="LICENSE">MIT</a>
</p>

An agent skill for Claude Code, Codex, Gemini/Antigravity, and OMP that replaces both `brainstorming` and `grill-me`. It forces an agent to find the artifact-free goal, beat its median reflex, collide its framing blindly against another model family, and ask only the forks it would lose a bet on.

Most brainstorming skills turn open design work into a 20-question intake form inside the model's first (average) framing. In a 48-hour sample of my own sessions, 84% of agent questions were answered with Option 1 `(Recommended)`. That means 4 out of 5 interruptions were reversible defaults the agent already knew. `refine` turns those into one-line assumptions and reserves your attention for genuine forks, taste calls, and plan stress-tests.

## Six falsifiable mechanisms

| Mechanism | Typical brainstorm / grill-me | `refine` |
|---|---|---|
| Entry gate | "Enter if ambiguous" (the model holding the median thinks it has one sensible path) | Enter whenever you cannot state the goal without naming the requested artifact, or on one-way doors, visible craft, or plan stress-tests |
| Anti-median | "Think outside the box" (unverifiable self-report) | Record the reflex in one line; the proposal must show how it beats that reflex, or defend keeping it |
| Diversity of thought | Ask model B to critique model A's draft (anchors B to A's frame) | Seal your own framing first; send only the artifact-free goal to a second model family asking for a problem statement and what to delete |
| Questions & taste | 2-4 rounds of multiple choice, `(Recommended)` on everything | The Bet Loop below: assume reversible defaults, show 2 concrete variants on one axis when unsure, save every miss as a taste rule |
| Anti-goals | Buried in prose or omitted | Every alignment and contract carries a **Refusal List** of what downstream builders are forbidden from smuggling in |
| Spec verification | "Review this spec for gaps" (manufactures nitpicks) | Hand ONLY the contract to a fresh builder to emit a file tree and test names; diff that output against intent |

## The bet loop

Arbitrary question quotas ("max 2 rounds", "up to 24 questions") miss the point. A question earns a turn only when the agent would lose a bet on your answer and getting it wrong is costly to undo.

```
  fork ─▶ predict the user's pick
            ├─ would bet on it ──▶ take it, state as a one-line assumption
            └─ unsure + costly ──▶ show 2 concrete variants on ONE axis
                                     ├─ hit  ──▶ ask less on this class of fork
                                     └─ miss ──▶ save the miss as a taste rule
```

People reject faster than they specify. Concrete artifacts (an ASCII layout, sample copy, a 60-second throwaway spike) wake up taste in seconds. Every time you override an assumption or pick against the agent's prediction, that miss is recorded as a durable taste rule so the question count drops over time.

## Sealed blind collision

Showing a second model your draft anchors it to your frame before it writes a token. On big, creative, or premise-sensitive work, `refine` keeps both sides blind:

```
  Active model (e.g. Claude)           Contrasting family (e.g. Codex / Gemini)
  ──────────────────────────           ────────────────────────────────────────
  1. Seal problem + boldest cut        2. Receives ONLY artifact-free goal
     in writing first                     + hard constraints (no draft, no UI nouns)
                                          Returns: problem statement + what to delete
               │                                         │
               └──────────────▶  COMPARE  ◀──────────────┘
                                    │
            ┌───────────────────────┼───────────────────────┐
            ▼                       ▼                       ▼
     Same problem            Same solution            Different worlds
    strong signal            median suspect           show both side by side
                             push past it             in a picture
```

When no second model family is available, the agent runs a forced opposite-constraint pass on itself ("solve this with zero new UI", "solve this in half the files").

## Worked example

Prompt: *"Redesign our notification settings page."*

```
  1. Entry check     Goal still names "notification settings page" -> enter refine.
  2. Artifact-free   Goal: stop unwanted alerts with zero friction.
  3. Reflex record   Reflex: categorized toggle matrix with per-channel checkboxes.
  4. Blind collision Second model (given only the goal): "Users never visit settings
                     until an alert annoys them. Delete the settings page; put a
                     one-click mute/snooze directly on the alert."
  5. Concrete fork   Variant A: inline "Mute this thread / Mute this type" on every
                     alert + tiny muted-rules drawer (settings page deleted).
                     Variant B: keep settings page, add inline mute as shortcut.
  6. Refusal list    Refusing: per-channel quiet-hours matrix, digest scheduler,
                     notification categories admin UI.
  7. Builder diff    Fresh builder reads ONLY the contract -> emits 3 files + 4 E2E
                     test names -> diff matches intent -> build.
```

## Stress-test mode (replaces `grill-me`)

When you hand the agent an existing plan or say "grill me" / "stress-test this", `refine` skips upfront ideation. It targets the single assumption most likely to collapse the plan, walks every load-bearing branch and failure seam (state transitions, irreversibility, edge cases, hidden dependencies), and draws the broken hop before proposing a fix.

## Install

`refine` has zero dependencies and uses the standard `skills/refine/SKILL.md` layout.

### Universal (`npx skills`)

```sh
npx skills add STRML/refine
```

### Claude Code plugin

```sh
claude plugin marketplace add STRML/refine
claude plugin install refine@strml-refine
```

### Manual global install (Claude Code, Codex, Gemini/Antigravity, OMP)

```sh
git clone https://github.com/STRML/refine.git ~/.local/share/refine
mkdir -p ~/.agents/skills
ln -s ~/.local/share/refine/skills/refine ~/.agents/skills/refine

# If your harness reads a separate skills directory:
ln -s ~/.agents/skills/refine ~/.claude/skills/refine      # Claude Code
ln -s ~/.agents/skills/refine ~/.omp/agent/skills/refine   # OMP
```

Codex and Gemini/Antigravity auto-discover `~/.agents/skills/` directly.

## Make it automatic

Most people never remember to type `/refine` before starting a task. Drop the 6-line trigger from [snippets/CLAUDE.md](snippets/CLAUDE.md) or [snippets/GEMINI.md](snippets/GEMINI.md) into your global instructions (`~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, or `~/.gemini/GEMINI.md`):

```markdown
## Refine before building

Auto-enter `~/.agents/skills/refine/SKILL.md` without asking permission whenever:
1. You cannot state the user's goal without naming the requested artifact.
2. The work involves visible craft, product feel, or a one-way architectural door.
3. The user brings an existing plan to stress-test ("grill me", "punch holes in this").

Skip silently on clear, reversible, self-contained edits. Never announce the skill;
lead with the insight, picture, or fork.
```

If you previously ran `superpowers:brainstorming` or `grill-me`, retire or demote them in your harness config (`"superpowers:brainstorming": "user-invocable-only"` in Claude Code `settings.json`, plus any `UserPromptSubmit` pipeline hook) so old triggers do not fight `refine`.

## Credits & provenance

Inspired by [@rickymetz](https://github.com/rickymetz)'s original `refine` skill, which supplied the sharpest foundation here: turning confident defaults into upfront assumptions ("if you're confident, it's an assumption, not a question"), keeping `(Recommended)` off pure taste calls, and letting code beat stale specs on re-runs.

From there, `refine` was distilled by running its own process across three model families. An early 5-phase draft went through blind adversarial passes from Codex (`gpt-6.2-sol`, which cut the phase ceremony and supplied the notification-settings subtraction), Claude (`sonnet`, which caught day-30 checklist drift, and `fable`, which supplied the artifact-free entry test, reflex record, sealed blind collision, refusal list, bet loop, and fresh-builder file-tree diff), and Gemini (`Neon`, which synthesized the final skill and cross-harness wiring).

Everything in [skills/refine/SKILL.md](skills/refine/SKILL.md) is 75 lines. Read it straight through in two minutes and fork it if you want different defaults.
