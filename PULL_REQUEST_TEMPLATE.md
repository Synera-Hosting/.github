## What and why

<!-- One or two sentences. Link the issue: Closes #n or Refs #n. Every PR has an issue. -->

Refs #

## How it was checked

<!-- Each check: the command and its result. "CI will tell us" is not a check. -->

| Check | Command | Result |
|---|---|---|
| Tests | | pass / fail / not-run (why) / n-a |
| Lint | | |
| Security scan | | |

## Blast radius and rollback

<!-- What else could break, including after a reboot or redeploy. How to undo it. "None" needs a reason. -->

## Review

- [ ] The review report names this PR's current HEAD sha. A push after review means a new review.
- [ ] No check was weakened to get green (no skip, ignore, continue-on-error, `|| true`, narrower scope).
- [ ] No credential, token, key or internal address was added.
