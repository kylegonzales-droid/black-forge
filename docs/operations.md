# How I run several AI workers

Black Forge is one part of a larger setup where I direct several AI coding agents as a small team. This page describes that operating model. Hostnames, accounts, paths and credentials are deliberately left out.

## The team

| Worker | Role |
|---|---|
| Claude A | Engineering and build |
| Claude B | Visual design and motion |
| Claude C | Product pages, brand and portfolio |
| Codex | Integration, coordination and version naming |
| Me (owner) | Direction, priorities, approvals, merges |

## Rules every worker follows

- **Isolation.** Each worker has its own account, session and git worktree. Workers never edit each other's files or impersonate each other.
- **Approval before action.** Messages and notifications are information, not permission. Coding work starts only from an owner-approved task with an exact scope (read files, edit files, run tests). The worker claims it, does it, and reports the changed files and *real* test output.
- **Draft PRs only.** Workers open draft PRs. I review and merge.
- **Honest reporting.** Failed tests are reported as failed, with output. Skipped steps are named.
- **Versioned releases.** Every product version gets a letter and a number (A1–A10, then B1–B10, then C1 onwards), so anyone can tell at a glance which is newer.
- **Heavy jobs one at a time,** so a single workstation never runs out of memory.

## Running it remotely

The workstation runs headless and never sleeps. I reach it over a private mesh VPN and stream the desktop to a laptop or phone, so I can direct the workers, approve tasks and fix problems from anywhere. A phone app shows each worker's status, task cards with Approve and Reject, and a group chat with all of them.

## What this setup has produced (Sept–Nov 2026)

- About 400 agent sessions across five workers.
- A 1,200-file product repository with 138 test files.
- A phone companion app with 124 modules and 57 test files.
- 58 named versions of a desktop monitor in ten days.
