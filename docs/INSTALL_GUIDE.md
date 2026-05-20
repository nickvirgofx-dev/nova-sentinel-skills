# Nova Sentinel Skills Install Guide

Draft status: manual local install guide. This guide does not publish, deploy, or connect to any paid service.

## Who This Is For

Use this guide when you want to try the Sentinel skill pack locally in a Codex-style skills folder.

Do not use this guide to publish the pack publicly. Public release needs a separate owner approval, final license, sanitation scan, and dry run.

## Manual Install

1. Pick a local package folder:

```text
<PUBLIC_PACKAGE_ROOT>
```

2. Pick your local skills folder:

```text
<CODEX_SKILLS_DIR>
```

3. Review the package before copying anything:

```text
README.md
SECURITY.md
docs/PUBLIC_SCOPE.md
docs/PRIVATE_DATA_POLICY.md
skills/*/SKILL.md
```

4. Copy one skill folder at a time from:

```text
<PUBLIC_PACKAGE_ROOT>/skills/<skill-name>
```

to:

```text
<CODEX_SKILLS_DIR>/<skill-name>
```

5. Start with `sentinel-router`. Add child skills only after you confirm the router loads correctly.

## Verify

Check that each copied skill has this shape:

```text
<CODEX_SKILLS_DIR>/<skill-name>/SKILL.md
```

The top of each `SKILL.md` should contain frontmatter with:

```text
name:
description:
```

Then try a safe prompt:

```text
Use Sentinel to review a browser-game screenshot for UI overlap and first-click clarity. Do not edit project files.
```

Expected result:

- The agent should choose an appropriate Sentinel review workflow.
- The agent should ask for evidence or inspect the provided evidence before making strong claims.
- The agent should avoid private paths, credentials, publishing, deployment, and runtime edits unless explicitly approved.

## Rollback

If the skills do not load or you want to remove them, delete only the copied Sentinel skill folders from:

```text
<CODEX_SKILLS_DIR>
```

Do not delete unrelated skills.

## Safety Checklist

Before sharing the package or installing it for another person:

- Confirm there are no private paths or private memory references.
- Confirm there are no credentials, tokens, account IDs, paid-service setup steps, or deployment commands.
- Confirm there are no proprietary game files, unreleased screenshots, private reports, or copied third-party code.
- Confirm `README.md`, `SECURITY.md`, `docs/PUBLIC_SCOPE.md`, and `docs/PRIVATE_DATA_POLICY.md` are included.
- Confirm every skill has a clear `name` and `description`.

## Not Included Yet

This draft does not include:

- automatic install scripts;
- marketplace packaging;
- public repository metadata;
- license finalization;
- full example projects;
- compatibility guarantees across all Codex versions.

Add these only after a sanitation scan, local dry run, and explicit release approval.
