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

| repo | status | local path | active branch | notes |
|---|---|---|---|---|
| pfm-org | existing | C:\Users\victorb\.AWG26\.AO\PlayFieldMultiplier | feat/auto-load-office-procedures | primary workspace |
| LeagueOS | existing | coordination-only | - | KPFM Personnel Manager tracking |
| pfm-project-management | existing | repos/pfm-project-management | main | fleet roster (#219) |
| wiltba-station-of-blue-line | existing | repos/wiltba-station-of-blue-line | feat/expand-station-1-and-add-stations-2-6 | PR #1 open, CANOPUS APPROVED |
| rituals-of-station-of-blue-line | existing | repos/rituals-of-station-of-blue-line | feat/add-stations-2-6-procedures | PR #1 open, CANOPUS APPROVED |

### Agents-Of

| repo | status | local path | active branch | notes |
|---|---|---|---|---|
| office-procedures | existing | repos/office-procedures | docs/constants-in-own-files | PRs #4-#7 open, sequenced |
| PlayFieldMultiplier | existing | repos/agents-of-playfieldmultiplier | - | fleet roster source |

### SKILL-OF

| repo | status | local path | active branch | notes |
|---|---|---|---|---|
| github-collaboration | existing | repos/github-collaboration | feat/assignment-poll-and-attribution-v2 | PR #8 open, CANOPUS APPROVED |
| instance-identification | existing | coordination-only | - | npm incident PR #54 open |

### GHORGS-OF

| repo | status | local path | active branch | notes |
|---|---|---|---|---|
| canopus | existing | - | main | this registry |

---

## State machine reference

Before any mutation: S0 workspace-only -> S1 checkout-discovered -> S2 remote-classified -> S3 branch-classified -> S4 fetch-classified (git fetch --prune origin) -> S5 quest-ready -> S6 mutation-authorized.

Every transition requires command evidence. S4 is mandatory before any branch creation or push.

See full detail in repo-state-practice.md (coming soon).

---

*Pattern from: GHORGS-OF/walrus-man (the 👽4♣️⬆️ thread's equivalent)*
*Initialized: instance 97, 2026-09-11*