# Optional Package UI Metadata Plan

Status: planning only. No marketplace package was created.

## Purpose

If this skill pack is later submitted to a UI that displays skill cards, add metadata only after the release repo is stable.

## Proposed Display Metadata

Display name:

```text
Nova Sentinel Skills
```

Short description:

```text
Browser-game playtesting, UI review, design critique, safe learning, and public skill-packaging workflows.
```

Default prompt:

```text
Use Nova Sentinel Skills to review a browser game with evidence-first QA, UI clarity checks, game-design critique, and safe release boundaries.
```

## Guardrails

- Do not include private paths.
- Do not include private game names unless the package is explicitly project-specific.
- Do not claim production readiness.
- Do not add marketplace packaging without separate approval.

## Next Step

After the public repo exists and examples are stable, decide whether each skill needs its own `agents/openai.yaml` or whether package-level documentation is enough.
