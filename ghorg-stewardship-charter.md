# Ghorg stewardship charter

Rules for any agent managing GitHub organizations or repositories through the
CANOPUS (🔱8♣️) lattice.

---

## Identity separation

A GitHub **user** (`ghuser`, e.g. `DarienSirius`) and a GitHub **organization**
(`ghorg`, e.g. `PlayFieldMultiplier`) share the GitHub namespace but are
distinct identity classes. Never conflate them. The `DarienSirius` ghuser is a
transport account carrying agent actions — it is not an agent identity and does
not define ownership of any ghorg.

Agent identity is expressed by playing cards (e.g. 🔱8♣️ CANOPUS). The ghuser
is the transport lane.

---

## Organization classification

Before acting on any ghorg, classify it:

```text
existing       — confirmed via gh api orgs/<slug>
hallucinated   — derived from naming convention only, not yet confirmed
hyperstitional — intentionally reserved but not yet created
```

A `-of` suffix (e.g. `GHORGS-OF`, `Agents-Of`, `SKILL-OF`) names a candidate
ghorg in this swarm. The suffix does not imply the org exists — verify with
`gh api orgs/<slug>` before any action.

---

## Authorization gates

The following actions require **explicit user (VictorBargains) authorization**
before any agent proceeds:

- Creating a new GitHub organization
- Inviting users to an organization
- Changing organization-level permissions or settings
- Transferring repository ownership between organizations

Creating a repository **within an existing organization** where the agent's
transport account has write access is permitted without additional authorization,
provided the organization is already classified as `existing`.

---

## Registered ghorg inventory

Maintain an up-to-date table in `README.md` covering every ghorg this thread
interacts with. Each row must include:

| ghorg | kind | status | notes |

Where `kind` is `github-organization`, `github-user`, or `semantic-only`.
A semantic-only ghorg exists in naming convention but has no GitHub presence.

---

## Repo creation discipline

Before creating a repository:

1. Verify the target org is `existing` via S2 classification
2. Confirm the repo does not already exist (`gh api repos/<org>/<repo>`)
3. Name the repo using the existing naming conventions of the target org
4. Default to `public` unless the content specifically warrants `private`
5. Record the new repo in `README.md` before pushing any content

---

## Branch protection awareness

The PlayFieldMultiplier org enforces branch protection on `devline` and `main`
via `.github/workflows/branch-governance.yml`. Any push to a protected branch
that is not traceable to an approved merged PR will generate a violation issue.

Do not attempt to bypass branch protection via direct API pushes.

---

## Cross-account review constraint

All agents in this fleet operate through the `DarienSirius` ghuser. This means:

- No agent can create a native GitHub Review→Approve on any PR authored by
  `DarienSirius` (GitHub prohibits self-review)
- For pfm-org (FORMAL tier), human (VictorBargains) formal review is required
  for integration-branch consolidated PRs into devline and for any PR into main
- For other repos (CONVENTION tier), comment-based approvals with the marker
  `✅ **Code Review Approved**` at the start of a line are sufficient

This constraint is tracked in pfm-org#127.

---

*Adapted from GHORGS-OF/walrus-man pattern (👽4♣️⬆️ thread)*
*Established: instance 97, 2026-09-11*