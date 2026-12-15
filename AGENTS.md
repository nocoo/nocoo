# nocoo

Public GitHub profile repository for `nocoo`: [README.md](README.md) is the deliverable, with no application code, package manifest, build, or versioned release.
Docs: [README.md](README.md) · [Retrospective](Retrospective.md) · Profile skill: `system1-github-profile` (in `nocoo/system`, `system1/skills/system1-github-profile/SKILL.md`)

## Commands

Run from the repository root (Git only; no dependency install, dev server, test runner, or build step).

```sh
git diff --check
git diff -- README.md AGENTS.md Retrospective.md
```

- Review changed links, factual claims, and Markdown rendering manually; GitHub preview is a `manual` publication check, not an automated gate.
- Commands supplied by `system1-github-profile` retain that skill's own scope and authorization rules.

## Invariants

- **Factual content only**: verify badges, descriptions, and links against source repos; never invent stats, unpublished repos, or capabilities.
- **Layout & `hexly.ai` sync**: preserve unrelated entries, groups, and `<!-- BLOG-POST-LIST:START/END -->` markers; sync per `system1-github-profile`.
- **Public privacy**: never commit credentials, secrets, or private content; review public Markdown for secrets even without dependencies.
- **No automated gates**: no CI, test runner, or Git hooks installed (`manual` diff/render review); never claim automated enforcement.
- **Documentation-only scope**: do not add Cloudflare resources, databases, package tooling, or test frameworks to this repository.
- **Canonical skill**: profile rules live in `nocoo/system` (`system1-github-profile`); local `skills/` is a non-authoritative legacy stub.
- **Consumer symlinks**: `.claude/skills` and `.opencode/skills` symlink to `skills/`; resolve sources before editing and never duplicate skills.
- **Authorized publication**: pushing requires explicit authorization; afterward verify the remote revision and rendered GitHub profile.
