# Roadmap

Item numbers refer to the improvement list in the owner's (local-only) study, `docs/fork/private/context-mode-fork-analise.md`.

## Phase 1 — Fork foundation on 1.0.169 — done (2026-10-16)

`1.0.169-plus.1` → `plus.3`: fork identity, no code echo, batch dedup, user rules as single source, tool-aware subagent injection, event-driven nudges, RTK awareness, timeline returning recent entries, tests isolated from `~/.claude`.

## Phase 2 — Rebase on upstream 2.x — `2.1.7-plus.1` (2026-11-10)

Upstream 2.0 is a full rewrite. The fork took its tree and kept only what 2.x still lacks:

| 1.x fork feature | In 2.1.7-plus.1 |
|---|---|
| Fork identity, update and version signals | Ported (Claude Code key `context-mode@context-mode-plus`, D1 tags and issues from the fork repo) |
| Timeline returns recent entries | Ported (2.x returns the oldest first) |
| Tests isolated from `~/.claude` | Ported in the gate (temp `HOME`, no `CLAUDE_CONFIG_DIR`) |
| No code echo, batch dedup | Covered upstream |
| Event-driven nudges, subagent filter, registry heal, RTK Bash deferral, content-store labels | Moot in 2.x's design |
| User rules as single source | `@context-mode-usage.md` in `~/.claude/CLAUDE.md` (no code) |
| RTK section in doctor | Dropped |

## Phase 2.1 — Upstream 2.2.23 — `2.2.23-plus.1` (2026-12-22)

Merge of the tag `v2.2.23` (724 commits after `v2.1.7`). Every fork change above stays; upstream has no equivalent of the newest-first timeline. New places that got the fork's identity: the setup marketplace undo, `install.md`, `docs/install/omp.md`, the fetch User-Agent, the 1.x upgrade stop message, and the guards on `fixed-on-main.yml` and `ci-verified`. The 34 commits on upstream `main` after the tag were left for its next release.

## Phase 3 — Next

| Item | Notes |
|---|---|
| Events journal retention (item 9) | Still open in 2.2.23: sources are pruned after 30 days idle and capped in size, now also with a session open, but the events journal is never pruned; `ctx_purge` has no age option |
| Merge cadence for upstream releases | Upstream shipped 27 releases between 2.1.7 and 2.2.23 (six weeks); merge a tag into a branch, rerun the gate, fix identity pins |
| Narrower PreToolUse `mcp__` matcher (item 11) | Recheck against 2.x's matcher before porting |

## Deferred / not planned

- RTK checks in doctor: dropped with the 2.x rebase; revisit only if RTK and 2.x collide.
- Removing unused agent adapters: widens the upstream diff.
