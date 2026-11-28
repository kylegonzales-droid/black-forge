# Taste — what the Oracle judges against

Product-fit criteria for `oracle`, read fresh each cycle. This is not a technical checklist — Warden and Scorekeeper already covered safety, licence and measured gain. This is whether the result actually belongs, at the size it comes in.

## Verified product defaults (`ai-content-agent`, read-only research, 2026-09-30)
- **Local-first, paid optional.** "All defaults are free and local. Paid services may only ever be optional adapters." (`docs/PROVIDERS.md`). A candidate that makes a paid service load-bearing fails fit, even if it measures well.
- **AI-generated media is disclosed**, never passed off as filmed or found footage (`docs/VISUAL-SYSTEM.md` QA rules).
- **No fake motion.** A still is never presented as video.
- **Provenance and licence recorded for every asset.**

## User-stated preferences (not yet a repo default — verify before assuming)
- **No background music**, as a content-style choice. Note: the pipeline itself already supports an optional, ducked music bed (`src/providers/video/ffmpeg-composer.ts`, `src/agents/video/contracts.ts`) — this is not a missing capability, it is a stated preference not to use it by default. A candidate that requires music to work fails fit.

## The core question
Would we actually turn this on, at the size proposed — the Oracle's named minimal slice, not necessarily the whole adapted asset? "The code works and the benchmark passed" is necessary, not sufficient. Scope creep dressed as a win still gets a `veto`.

## Out of scope for the Oracle
Safety, licence compliance and measured performance are Warden's and Scorekeeper's calls, already made before a candidate reaches this file. The Oracle cannot overturn a Warden block or the user's final decision — it only judges whether a technically sound, safe, measured result is one we actually want.
