# Run events

A small, durable, append-only log that lets the local desktop app (`desktop/` — PySide6 + Qt Quick/QML, an independent window, not a browser page) show a cycle's real state — nothing more. It is bookkeeping, not control: nothing in the app ever changes what Sauron does, and no event file is read by any agent to make a decision.

## Where it lives
`runs/<id>/events.jsonl` — one JSON object per line, created at Preflight, appended to for every `dispatch` and every `handoff`, never rewritten or reordered. It moves with the rest of `runs/<id>/` — into `vault/<id>/events.jsonl` on approval (Vaultkeeper's `git mv` carries it), or into quarantine at `bin/<id>/events.jsonl` on rejection, alongside the other rejection evidence Alioth keeps. Disposable run-owned copies of candidate files are deleted; the event log is evidence, not source material, so it is kept.

## Format
Each line validates against `schema/run-event.schema.json`: `run_id`, `candidate_id`, `source_commit`, `timestamp`, `agent`, `event_type`, `decision`, `evidence_path`, `next_state`. See that file for the exact enums.

Two events per room in the common case: a `dispatch` when Sauron opens the door, and a `handoff` when the room's record comes back. An Aegis `halt` is its own `event_type`, whether it fires at preflight or is re-triggered mid-route. Vaultkeeper's write gets a `vault` event; Riftkeeper's PR (a separate `ship` request) gets a `ship` event.

## Example (abbreviated)
```jsonl
{"run_id":"2026-09-30-example-repo","candidate_id":"2026-09-30-example-repo","source_commit":null,"timestamp":"2026-09-30T12:00:00Z","agent":"scryer","event_type":"dispatch","decision":null,"evidence_path":null,"next_state":null}
{"run_id":"2026-09-30-example-repo","candidate_id":"2026-09-30-example-repo","source_commit":null,"timestamp":"2026-09-30T12:00:05Z","agent":"scryer","event_type":"handoff","decision":"continue","evidence_path":null,"next_state":"aegis"}
{"run_id":"2026-09-30-example-repo","candidate_id":"2026-09-30-example-repo","source_commit":null,"timestamp":"2026-09-30T12:00:06Z","agent":"aegis","event_type":"dispatch","decision":null,"evidence_path":null,"next_state":null}
{"run_id":"2026-09-30-example-repo","candidate_id":"2026-09-30-example-repo","source_commit":null,"timestamp":"2026-09-30T12:00:10Z","agent":"aegis","event_type":"handoff","decision":"clear","evidence_path":null,"next_state":"nightseer"}
```

## Who writes it
The local runner (`python -m blackforge nightseer`, see `docs/runner.md`) writes real Nightseer events today, validating each line against the schema before appending. In Claude Code sessions, Sauron does, per `CLAUDE.md`'s Dispatch section and the `/blackforge-run` skill's Events step — plain appends with the standard library or `git`-tracked file writes, no server, no daemon, nothing that runs between cycles. No `.claude/agents/*.md` room writes to it directly; that would be one more thing for a read-only room to do, for no benefit.

## Who reads it
Only the `desktop/` app's own Python backend (`desktop/backend/events_store.py`), reading straight from local disk — no server, no port, no browser involved. It is read-only there too — the app has no write path back into `runs/`, `bin/`, `vault/` or `chronicle/`. See `desktop/README.md` for what it actually shows versus what still requires a real local AI runner.
