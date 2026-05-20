# Nova Sentinel Skills Release Approval Decision Pack

Draft status: release decision support only. This file does not approve publishing.

## Current Release State

Local package status: `release candidate draft with MIT license file`.

Public release status: `blocked`.

The package passed sanitation and local new-user dry run checks. The owner then approved moving toward repo distribution, so MIT was applied locally. Public repository creation, push, release, marketplace submission, or package publishing still require a reachable target repo or a tool that can create the repo.

## License Recommendation

Selected local release-candidate license: `MIT`.

Why:

- simple and familiar for open-source users;
- permissive for reuse and modification;
- short enough for a small skill pack;
- appropriate for original workflow text and lightweight skill instructions;
- lower friction than a heavier license for an early public utility pack.

Alternative: `Apache-2.0`.

Use Apache-2.0 if the package later includes substantial scripts, integrations, or contributor workflows where a more explicit patent grant and notice process is wanted.

Not recommended for this package as the primary license:

- `CC-BY-4.0`: better for pure documentation/media than code-adjacent skill folders.
- `GPL-family`: strong copyleft may make adoption harder for a small utility skill pack.
- custom license: harder for users and tools to understand.
- no license: blocks safe public reuse.

This is practical release guidance, not legal advice.

## Release Approval Gate

Do not release publicly until all are true:

- owner explicitly approves the final release target;
- a top-level `LICENSE` file is present;
- `README.md` states the license;
- sanitation scan passes again after license insertion;
- local new-user dry run passes again after license insertion;
- examples contain no private project data;
- no public repo is created without separate approval;
- no publish, release, deploy, marketplace submission, credential use, paid service setup, auth/payment setup, database migration, save migration, or external-code adoption is performed without separate approval.

## Suggested Approval Wording

Local license insertion approval already received in the broader repo-distribution instruction.

For a future exact public push:

```text
อนุมัติ push Nova Sentinel Skills to <owner/repo> public repo after final scan passes.
```

For public release later:

```text
อนุมัติ public release of Nova Sentinel Skills with <LICENSE-ID> after final scan and dry run pass. Public repo/push/release scope: <exact scope>.
```

## Next Safe Work

Before any release action:

1. Add generic public examples with no private game data.
2. Draft optional UI metadata plan.
3. Prepare a local-only license insertion task for owner approval.
4. Re-run sanitation and dry run after any license/example changes.
