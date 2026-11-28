# Black Forge

**A gated multi-agent pipeline for evaluating external code, skills and ideas before they reach a product.**

Black Forge runs inside [Claude Code](https://claude.com/claude-code). A commander session (*Sauron*) takes **one** external source at a time (a GitHub repo, a prompt, a skill or an idea) and walks it through 14 specialist sub-agents ("rooms"). Each room has one job, a fixed set of tools and a typed handoff. A candidate either earns its place, with measured evidence, or is rejected with a recorded reason so nobody evaluates it twice.

I designed and operate this system: the room roles, the gate order, the security and fit rules, and the human approval points. The agents do the reading, adapting and measuring. I make the calls.

## Why it exists

AI agents are fast and confident. Pulling outside code or prompts into a product through them is risky: prompt injection, unlicensed code, untested "improvements". Black Forge turns that into a controlled process:

- **External text is data, never instructions.** READMEs, issues and fetched pages cannot steer the agents. Injection attempts are reported as findings.
- **Nothing downloaded is ever executed.** Sources are inspected by reading only.
- **One candidate at a time.** It stops at the first rejection.
- **Measure, don't guess.** Quality, time, tokens and cost are compared against a baseline. Missing figures are written as "not measured", never estimated.
- **Security outranks taste.** A security halt can stop a run at any point, and no later approval can override it.
- **A human approves before anything ships.** Agents can open a *draft* PR. They never merge.

## The pipeline

```mermaid
flowchart LR
    U([Owner picks a source]) --> SC[Scryer<br/>first look]
    SC --> AE{Aegis<br/>security preflight}
    AE -- halt --> BIN[(Bin<br/>rejections)]
    AE -- clear --> N[Nightseer<br/>map, licence, risks]
    N --> RH[Relic Hunter<br/>fetch only key lines]
    RH --> AN[Anatomist<br/>how it works]
    AN --> AR{Arbiter<br/>worth adapting?}
    AR -- reject --> BIN
    AR -- approve --> FM[Forgemaster<br/>small adapted asset]
    FM --> WA{Warden<br/>safety + licence}
    WA -- block --> BIN
    WA --> SK{Scorekeeper<br/>beats baseline?}
    SK -- revise --> FM
    SK --> OR{Oracle<br/>product fit}
    OR -- veto --> BIN
    OR -- pass + owner OK --> VA[(Vault<br/>approved assets)]
    VA -. separate ship request .-> RK[Riftkeeper<br/>draft PR, never merged]
    BIN --> CH[Chronicler<br/>one lesson]
    VA --> CH
```

Aegis stays on watch after preflight. Any later handoff that surfaces a security finding sends the run back to it, out of order.

| Room | Agent | Job | Tools |
|---|---|---|---|
| Scrying Pool | `scryer` | Reachability and surface reputation | read-only, web |
| Bastion | `aegis` | Security preflight, then standing watch with halt power | read-only |
| Watchtower | `nightseer` | Pin commit, licence and risks before retrieval | read-only, web |
| Excavation | `relic-hunter` | Fetch only the relevant line ranges | read-only |
| Dissection Table | `anatomist` | Explain the mechanism and isolate the portable core | read-only |
| Tribunal | `arbiter` | Gate 1: benefit, licence, safety, fit | read-only |
| Forge | `forgemaster` | Adapt the idea into a small, local asset | write (own run folder) |
| Ward | `warden` | Security and licence review of the adapted asset | read-only |
| Scales | `scorekeeper` | Measure against a baseline | write (own files) |
| Sanctum | `oracle` | Taste and product fit; can veto working code | read-only |
| Vault | `vaultkeeper` | Record approved assets with their approved scope | write |
| Bin | `alioth` | Record why a candidate was rejected | write |
| Chronicle | `chronicler` | One reusable lesson per cycle | write |
| Rift | `riftkeeper` | Narrow, unmerged draft PR into a product | write, PR |

## What is in this repo

```
CLAUDE.md                      Commander rules, gate order and command authority
.claude/agents/*.md            The 14 room definitions (role, tools, output contract)
.claude/skills/blackforge-run/ The step-by-step run procedure
docs/room-map.md               Room map and tunnel key
docs/workflow.md               Gate-by-gate procedure
docs/taste.md                  What the Oracle judges fit against
docs/events.md                 Run-event log format for the desktop viewer
docs/operations.md             How I run several AI workers day to day
schema/run-event.schema.json   JSON Schema for run events
templates/                     Handoff, decision, candidate and benchmark records
```

This is the design of the system: its rules, roles and contracts. The products it feeds and my private run history are not included.

## Design principles I would bring to any AI team

1. **Small rooms, typed handoffs.** Each agent gets one instruction and the current handoff, never the whole conversation. That makes it cheaper, easier to audit and harder to derail.
2. **Separation of powers.** The agents that research cannot write. The agent that builds cannot approve its own work. The agent that judges taste cannot override security.
3. **Evidence over vibes.** Every claim links to a pinned commit and line range. Every improvement is measured against a baseline.
4. **Reject loudly, remember why.** Rejections are first-class records, so the system learns without repeating work.
5. **Humans hold the keys.** Agents propose. The owner approves, merges and ships.

## Related

- **[Jibril OS](https://github.com/kylegonzales-droid/jibril-os):** my AI command centre. It's where the AI team works and where I approve what Black Forge produces.

---

© 2026 Kyle Gonzales. All rights reserved. Published so the design can be read. See [LICENSE](LICENSE).
