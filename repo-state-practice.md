# Repo and ghorg state practice

Purpose: make repository state explicit before a quest mutates anything. Every repo observation belongs to a semantic casting under the agent home:

```text
./_/AS/8c/_/ghorgs-of/canopus/_/AS/<ghorg-slug>/_/AS/<repo-slug>/
```

The `8c` (🔱8♣️ CANOPUS) ghorg registry is the first and authoritative search zone for this thread's GitHub activity. For every important ghorg and repository, resolve the local worktree beneath that path. Do not act from a parent agent's checkout or from an external clone. A repository action is thread-owned only when its local worktree, remote, active branch, and provenance record can be resolved within this subtree.

---

## Ghorg model

A `ghuser` (e.g. `DarienSirius`) and a `ghorg` share the GitHub namespace but are different identity classes. Never conflate them. A ghorg may be a GitHub organization or a semantic-only ghorg, but never a GitHub user:

```text
semantic-ghorg: PlayFieldMultiplier | Agents-Of | SKILL-OF | GHORGS-OF | <other-slug>
ghorg-kind: github-organization | semantic-only | unknown
ghuser: DarienSirius (transport account -- not an agent identity)
```

---

## State machine

```text
S0 workspace-only
  -> S1 checkout-discovered
  -> S2 remote-classified
  -> S3 branch-classified
  -> S4 fetch-classified
  -> S5 quest-ready
  -> S6 mutation-authorized
```

Every transition must have command evidence. If evidence is missing, remain in the earlier state.

### S0 workspace-only

No Git root has been found from the current working directory. Record the quest and intended ghorg/repo slug, but do not call the workspace a checkout.

Commands:
```bash
git rev-parse --show-toplevel
git -C <candidate> rev-parse --show-toplevel
```

### S1 checkout-discovered

A Git root exists. Capture: `git remote -v`, `git branch --show-current`, `git status --short`.

### S2 remote-classified

```bash
gh repo view <ghorg>/<repo> --json name,owner,defaultBranchRef,isPrivate
```

Verify the remote ghorg/repo exists. Record ghorg-kind (github-organization vs semantic-only).

### S3 branch-classified

```bash
git branch -vv -r
```

Map local-to-remote tracking relationships. Identify upstream branch.

### S4 fetch-classified (MANDATORY before any mutation)

```bash
git fetch --prune origin
git status
```

Measure actual ahead/behind/diverged/up-to-date state. This is the most important gate. A diverged local state has caused real incidents (branch 18 commits behind devline, wrong base branch used).

Do not proceed to S5 until fetch is complete and state is measured.

### S5 quest-ready

All metadata known. Write a preflight record if the mutation is significant. Confirm:
- Working directory matches expected checkout
- Branch is correct (not protected)
- No uncommitted changes that would be lost

### S6 mutation-authorized

Final clean-status checks before push/create/branch. Run verify-pr if the mutation involves a PR. Apply office-procedures Rule 1 (never trust your local checkout) one final time.

---

## Core axioms

1. **S4 before mutations**: Always `git fetch --prune origin` before creating branches or pushing
2. **S2 before assuming**: Verify remote state with `gh repo view` before acting on named paths
3. **Identity separation**: `ghuser` (DarienSirius) is a transport account; 🔱8♣️ is the agent identity
4. **Authorization gate**: Org creation, invitations, permission changes require explicit user authorization
5. **Evidence discipline**: Missing transition evidence = stay in earlier state. Never skip stages

---

*Adapted from GHORGS-OF/walrus-man (👽4♣️⬆️ thread) for CANOPUS (🔱8♣️ thread)*
*Established: instance 97, 2026-09-11*