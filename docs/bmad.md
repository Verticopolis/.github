# The BMAD install

Every Verticopolis repository that plans or reviews with
[BMad Method](https://github.com/bmad-code-org/BMAD-METHOD) carries the same
install: the skills in `.agents/skills/` (`.claude/skills` links to it), the
workflow engine in `_bmad/`, the repository's own overrides in
`_bmad/custom/`, and its own outputs in `_bmad-output/`. Each repository's
CONTRIBUTING.md ("The BMAD setup") has the rules for changing it. This page
records which versions we run, why, and how to move to new ones.

Last checked against upstream: 2026-12-16.

## What we run

| Module | Version | Source | What we use it for |
| --- | --- | --- | --- |
| core | 6.9.0 | `bmad-method` | Party mode, brainstorming, research, the adversarial and edge-case review lenses, `bmad-customize` |
| bmm (BMad Method) | 6.9.0 | `bmad-method` | The analyst, PM, architect, UX and dev agents; PRDs, architecture, epics and stories; `bmad-code-review` |
| gds (Game Dev Studio) | v0.6.0 | `bmad-module-game-dev-studio` | The game designer, game architect and game dev agents; `gds-code-review`; the game test skills (`gds-test-design`, `gds-test-review`, `gds-test-automate`, `gds-performance-test`, `gds-playtest-plan`) |
| cis (Creative Intelligence Suite) | v0.2.1 | `bmad-creative-intelligence-suite` | Storytelling, design thinking and problem solving voices in party rounds |

`_bmad/_config/manifest.yaml` in each repository is the record of the
install, with the commit of each external module.

Not installed, on purpose:

| Module | Why not now |
| --- | --- |
| TEA (Test Architect) 4.x | It needs BMad v7 core. The game test skills in gds cover risk-based test design, test review and performance test planning for us today. Revisit with the v7 move. |
| BMad Builder / Toolsmith | We customize installed agents through `_bmad/custom/` (party members, review rules, project facts) and keep a few hand-written skills such as `stand-in-pr-review`. Nothing yet needs a generated module. |
| bmad-loop, Founder, Creative (v7) | No need that the installed modules and our own review process do not already meet. |

## Why we hold at 6.9.0

BMad v7.0.0 (2026-11-29) rebuilt the method on the Agent Skills format: a new
installer, the `bmad` agent in place of `bmad-help`, a ticket tree in place of
epics and sprint status files, `bmad-quick-dev` renamed `bmad-build`, the
review layers reworked, the Creative Intelligence Suite replaced, and strict
validation of `_bmad/custom/` overrides. The 6.10 to 6.12 releases already
renamed or retired several skills our instructions name. The hold covers the
whole 7.x line: later 7.x releases (7.2.1 is npm's `latest` on 2026-12-16)
build on the same rebuild and change none of the reasons below.

Game Dev Studio has no release for v7 yet (its newest, v0.7.2, follows
v6), and our review rules depend on `gds-code-review`. Moving now would break
the review flow every repository's CLAUDE.md requires, for no gain a player
would see.

## When to move

Move to v7 when all of these hold:

1. Game Dev Studio has a release that supports v7 core.
2. No release candidate is under test in any repository (an install change
   never lands in the middle of a release).
3. One repository has run the new install on a real pull request: the review
   skills it requires ran end to end, and their overrides still apply.

Until then, upstream fixes on the 6.x line are taken only when one fixes a
problem we actually hit.

## How to upgrade

1. Read the upstream CHANGELOG entries between our version and the target,
   and list every renamed or removed skill and every override key that
   changed. Check each one against the CLAUDE.md, AGENTS.md, CONTRIBUTING.md
   and `_bmad/custom/` files that name it.
2. Try it in the smallest repository first, on a branch: run the installer
   for the target versions with the same modules, then `git diff` the result.
   Only `.agents/skills/`, `_bmad/` outside `_bmad/custom/`, and the manifest
   should change. Port any override whose keys moved, in `_bmad/custom/`.
3. Run a party round and both review skills on a real change in that
   repository. An override that no longer takes effect is a failed trial.
4. Ship the same install to every repository on the same day, one pull
   request per repository, each linking the others. Before each one opens,
   compare it with the reference install from side-by-side checkouts; the
   only differences should be in `_bmad/custom/` and `_bmad-output/`:

   ```sh
   diff -r ../web/.agents/skills .agents/skills
   diff -r -x custom ../web/_bmad _bmad
   ```

5. Update the instruction files that name a renamed skill in the same pull
   request, update the version table on this page, and record what changed
   in each repository's CONTRIBUTING.md "The BMAD setup".

## Customizing without forking

- A repository's own need goes in `_bmad/custom/<skill>.toml` (team,
  committed) or `<skill>.user.toml` (personal, ignored). Never edit an
  installed file under `.agents/skills/` or `_bmad/`: the next install
  overwrites it.
- Party members and rooms are `[[workflow.party_members]]` and
  `[[workflow.party_groups]]` in `_bmad/custom/bmad-party-mode.toml`. They
  merge by `code` and `id`, so a member restated there survives an upstream
  rename.
- Review rules shared by every repository (the hot-path checklist, the test
  rules) live in the review overrides, `bmad-code-review.toml` and
  `gds-code-review.toml`, which read the one hot-path page in
  Verticopolis/web.
- A hand-written skill lives beside the installed ones in `.agents/skills/`
  and is copied to every repository with the same same-day rule.

## Known differences in v7 to plan for

These are the changes in our own overrides a v7 move needs, so the work is
known before it starts:

- `_bmad/custom/bmad-quick-dev.toml` and `gds-quick-dev.toml` become
  `bmad-build.toml` (v6.11 rename; v7 removes the shim).
- `persistent_facts` and `activation_steps_*` move from `[workflow]` to
  `[agent]` for agent skills, and every key must be declared by the skill's
  own `customize.toml` or the renderer halts.
- `bmad-party-mode` loses `auto` mode and defaults to `session` mode; rooms
  that need independent answers keep asking for `--mode subagent`.
- The review overrides' `on_complete` and `activation_steps_append` need
  checking against v7's `workflow.review` levers.
