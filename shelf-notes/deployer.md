## Team-private Library release procedure

This section is org-specific. Append it to the aweb team's private-shelf `deployer`
`skills/deploy/SKILL.md` through the reviewed profile asset proposal flow; do not publish
it as part of the generic catalog profile.

Library production is operated from the canonical `awebai/library` service repository.
The checked-in operator runbook is `docs/production-operations.md`; the pinned Render
topology is `ops/render-production.json`. Run only these Make targets:

- `prod-ops-test` for mocked platform, secret-redaction, failure, and recovery tests;
- `prod-status` for read-only topology and current-live preflight;
- `prod-deploy` for the explicit clear-cache forward mutation and wait;
- `prod-wait` to resume an interrupted wait for one exact deploy ID and commit;
- `prod-verify` for exact Render metadata, origin/edge health, raw materialization,
  released-client compatibility, and real Claude Code/Pi harnesses;
- `prod-rollback` for a pinned current-live deployment and distinct known-good rollback
  artifact;
- `prod-recovery` for the release-specific recovery fingerprint.

Never replace these targets with Render dashboard actions, raw API/CLI requests, inline
shell, or a temporary script. If a required operation is absent, stop and add it to the
service repository with tests and independent review before seeking production approval.

Render credentials are read from `~/.aweb-render/env`; never print or copy
`RENDER_API_KEY`. The current Library Render service and generated origin are pinned by
the repository topology allowlist, not by memory or stale `render.yaml`. Production
mutations require the human's explicit approval naming the exact service and candidate.

Library signs and validates materialization requests for its canonical public audience.
Use the generated Render origin only for the no-redirect health surface. Send authenticated
materialization gates to `https://library.aweb.ai`; a request signed for the generated
origin must return 401, and audience validation must not be weakened to make an origin
probe pass.
