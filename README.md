# Nova Sentinel Skills Draft

Draft status: local release candidate, not published.

Nova Sentinel Skills is a small skill-pack draft for AI-assisted browser game review. It helps an agent inspect playable browser games, catch common UI and onboarding failures, reason about game-design quality, and keep public sharing separated from private project memory.

License: MIT.

## What This Is

- A public-friendly skill pack for browser-game QA and game-design review.
- A reusable workflow for screenshot-based UI review, playtest notes, and design critique.
- A safety wrapper for learning from evidence without importing private game memory.
- A draft package that still needs final license, examples, dry run, and owner approval before release.

## What This Is Not

- Not a game engine.
- Not a deployment system.
- Not a replacement for a human creative director.
- Not permission to edit runtime game files without explicit approval.
- Not a bundle of private project notes, private reports, credentials, or proprietary game content.
- Not a shortcut for copying code or assets from external projects.

## Skill Inventory

| Skill | Use it for |
| --- | --- |
| `sentinel-router` | Choose the right Sentinel skill for a browser-game task. |
| `browser-game-playtest-sentinel` | Run or interpret browser-game playtest evidence, screenshots, layout checks, and route reports. |
| `game-ui-review` | Review game UI, readability, overlap, hierarchy, mobile risk, and first-click clarity. |
| `game-design-review` | Review core loop, progression, roguelike/survivor fit, player choices, and complexity/readability balance. |
| `safe-learning-governance` | Capture lessons safely from evidence without rewriting stable memory too broadly. |
| `public-skill-packaging` | Prepare a skill pack for public sharing while blocking private data leaks. |

Package layout:

```text
README.md
LICENSE
SECURITY.md
docs/
  INSTALL_GUIDE.md
  PUBLIC_SCOPE.md
  PRIVATE_DATA_POLICY.md
  RELEASE_APPROVAL_DECISION_PACK.md
  UI_METADATA_PLAN.md
examples/
  README.md
skills/
  sentinel-router/
  browser-game-playtest-sentinel/
  game-ui-review/
  game-design-review/
  safe-learning-governance/
  public-skill-packaging/
```

## Quick Start

1. Read `docs/PUBLIC_SCOPE.md` to understand what this package is allowed to contain.
2. Read `docs/PRIVATE_DATA_POLICY.md` before copying project examples or reports into the package.
3. Follow `docs/INSTALL_GUIDE.md` for manual local installation.
4. Start with `sentinel-router` when you are unsure which skill applies.
5. For any real game project, inspect the live project files and runtime evidence before making claims.
6. Read `examples/README.md` for generic public prompts that do not reveal private game data.

Example safe prompt:

```text
Use Sentinel to review this browser game UI from screenshots and report likely overlap, first-click clarity, and onboarding risks. Do not edit runtime files unless I approve a specific patch.
```

## Safety

- Use placeholders in public docs:

```text
<PROJECT_ROOT>
<GAME_URL>
<REPORT_DIR>
<PUBLIC_PACKAGE_ROOT>
<CODEX_SKILLS_DIR>
```

- Do not include private paths, private memory notes, private playtest reports, credentials, paid-service setup, deployment commands, or unreleased game content.
- Do not import external repositories, code, assets, or licenses into this package without a separate approval and license review.
- Do not include commands that deploy, publish, push, rewrite user memory, or modify production data.
- Treat all skill outputs as advice until verified against the actual project and runtime evidence.

## Verify Before Sharing

Run a private-path and secret scan against the package root, then review every match:

```text
rg -n "<private-path-pattern>|<private-memory-pattern>|<sensitive-value-pattern>" <PUBLIC_PACKAGE_ROOT>
```

Also verify every skill has frontmatter:

```text
skills/<skill-name>/SKILL.md
```

Each `SKILL.md` must start with frontmatter containing at least `name` and `description`.

## Before Public Release

Blocked until separately approved:

- public repository creation;
- public push, release, marketplace submission, or package publishing;
- install helper scripts that write into user skill folders;
- external examples copied from third-party projects;
- any claim that the pack is production-ready.

Recommended next steps:

1. Run a full sanitation scan and create an issue list.
2. Do a local dry run as a new user with a temporary skills folder.
3. Add small generic examples that do not reveal private project data.
4. Choose a license after reviewing whether all content is original and safe to share.
