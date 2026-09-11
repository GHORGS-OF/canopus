# GHORGS-OF/canopus

This is the `🔱8♣️` thread's authoritative local registry for every GitHub
organization and repository the agent manages, adopts, or contributes to. It is
a semantic registry first: a directory here can exist before the remote does,
and the path grammar is stable regardless of whether a checkout is present.

The canonical published copy of this registry is
`https://github.com/GHORGS-OF/canopus`. The local lattice remains the
operational source because it contains checkout paths; the published repository
contains the registry documents and excludes nested working trees.

**If you are an agent arriving here for the first time:** read this file for
orientation, then follow the state machine in `repo-state-practice.md` before
any mutation.

---

## What lives here

```text
GHORGS-OF/canopus/
  README.md                      <- this file; start here
  ghorg-stewardship-charter.md   <- stewardship principles for any owned ghorg
  repo-state-practice.md         <- evidence-gated state machine for repo mutations
  _/AS/<ghorg>/                  <- one directory per GitHub organization
       _/AS/<repo>/              <- checked-out or registered repository
```

Every GitHub organization and repository this thread interacts with is cast
through its own nested AS path:

```text
./_/AS/8c/_/ghorgs-of/canopus/_/AS/<ghorg>/_/AS/<repo>/
```

A directory at `_/AS/<ghorg>/_/AS/<repo>/` is either a real git clone or a
state-record placeholder. Both are valid. A missing directory means the ghorg
or repo has not yet been registered here, not that it does not exist.

---

## Registered ghorgs (current)

| ghorg | kind | status | notes |
|---|---|---|---|
| PlayFieldMultiplier | github-org | existing | primary workspace |
| Agents-Of | github-org | existing | fleet procedures and office-procedures |
| SKILL-OF | github-org | existing (pre-existing) | shared skills: github-collaboration, instance-identification |
| GHORGS-OF | github-org | existing | this registry home org |

---

## Registered repos

### PlayFieldMultiplier

| repo | status | open work | notes |
|---|---|---|---|
| pfm-org | existing | PRs #117/#120-#126 awaiting Victor FORMAL review | primary workspace; blocked on Victor review queue |
| LeagueOS | existing | #154 CONFLICTING; #153/#173 REQUEST_CHANGES pending fix | KPFM tracking; 7 PRs merged this sprint (term-vs-post-ID, CI, schedule gen) |
| pfm-project-management | existing | — | fleet roster (#219) updated each tick |
| wiltba-station-of-blue-line | existing | PR #1 CANOPUS APPROVED, awaiting merge | feat/expand-station-1-and-add-stations-2-6 |
| rituals-of-station-of-blue-line | existing | PR #1 CANOPUS APPROVED, awaiting merge | feat/add-stations-2-6-procedures |

### Agents-Of

| repo | status | open work | notes |
|---|---|---|---|
| office-procedures | existing | — all complete — | PRs #4-#7 MERGED 2026-09-11; main now has Rules 1-15 |
| PlayFieldMultiplier | existing | — | fleet roster source |

### SKILL-OF

| repo | status | open work | notes |
|---|---|---|---|
| github-collaboration | existing | PR #8 CANOPUS APPROVED, awaiting merge | feat/assignment-poll-and-attribution-v2 |
| instance-identification | existing | PR #54 npm OIDC migration | BLOCKED: Victor must enroll Trusted Publishing on npmjs.com |

### GHORGS-OF

| repo | status | open work | notes |
|---|---|---|---|
| canopus | existing | — | this registry; initialized inst97, 3 files on main |

---

## Recent completions (2026-09-11 sprint)

| item | merged at |
|---|---|
| Agents-Of/office-procedures #7 (Rule 15: types in own files) | 04:47Z |
| Agents-Of/office-procedures #6 (Rule 14: never force-push) | 04:43Z |
| Agents-Of/office-procedures #5 (Rule 13: A2A notification ≠ message) | 04:38Z |
| Agents-Of/office-procedures #4 (Rule 12: comments transient triage) | 04:20Z |
| PlayFieldMultiplier/LeagueOS #174 (CI: real PHP lint on devline) | 07:04Z |
| PlayFieldMultiplier/LeagueOS #165 (single-post.php term-vs-post fix) | 05:55Z |
| PlayFieldMultiplier/LeagueOS #164 (season-selection meta key fix) | 04:42Z |
| PlayFieldMultiplier/LeagueOS #161 (match team/venue resolver wrappers) | 04:16Z |
| PlayFieldMultiplier/LeagueOS #156 (entity mapping spec in CLAUDE.md) | 04:17Z |

---

## State machine reference

See `repo-state-practice.md` for the full S0-S6 evidence-gated state machine.

Summary: S0 (workspace-only) → S1 (checkout-discovered) → S2 (remote-classified)
→ S3 (branch-classified) → S4 (fetch-classified, mandatory `git fetch --prune origin`)
→ S5 (quest-ready) → S6 (mutation-authorized).

Every transition requires command evidence. S4 is mandatory before any branch
creation or push.

---

*Pattern from: GHORGS-OF/walrus-man (the 👽4♣️⬆️ thread's equivalent)*
*Last updated: instance 98, 2026-09-11T09:15Z*
