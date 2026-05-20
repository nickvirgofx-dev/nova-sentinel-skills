# Nova Sentinel Skills Examples

These examples are generic. They do not include private game data, private reports, credentials, or third-party project code.

## UI Overlap Review

Prompt:

```text
Use Sentinel to review these browser-game screenshots for UI overlap, text readability, first-click clarity, and mobile layout risk. Do not edit project files.
```

Expected output shape:

```text
summary:
- likely overlap risk:
- first confusing click:
- mobile risk:
- evidence needed before patching:
- safe next step:
```

## Browser Game Playtest Evidence

Prompt:

```text
Use Sentinel to plan a browser-game playtest for <GAME_URL>. Check page health, screenshots, console errors, input smoke, and visible HUD readability. Report evidence paths if a runner is available.
```

Expected output shape:

```text
checks:
- page health:
- screenshot coverage:
- console/page errors:
- input smoke:
- HUD/readability:
blocked:
- missing URL or runner:
```

## Game Design Review

Prompt:

```text
Use Sentinel to review this roguelike/survivor browser-game concept. Focus on core loop, player choices, reward pacing, enemy readability, and whether complexity stays easy to understand.
```

Expected output shape:

```text
strengths:
- 
risks:
- 
questions:
- 
safe proposals:
- 
do not change yet:
- 
```

## Safe Learning Review

Prompt:

```text
Use Sentinel safe-learning governance to turn these repeated UI mistakes into a small lesson. Do not rewrite stable memory broadly; propose a narrow rule and verification check.
```

Expected output shape:

```text
lesson candidate:
- repeated signal:
- evidence:
- narrow rule:
- verification:
- promotion gate:
```

## Public Skill Packaging Review

Prompt:

```text
Use Sentinel public-skill-packaging to review this skill pack before release. Check private paths, secret patterns, risky commands, license readiness, and install clarity. Do not publish anything.
```

Expected output shape:

```text
release status:
- pass/blocked:
blockers:
- 
warnings:
- 
required before publish:
- 
```
