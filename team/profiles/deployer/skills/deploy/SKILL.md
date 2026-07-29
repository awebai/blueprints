---
name: deploy
description: >-
  Drives a service release to verified-done - triggers a clean rebuild, verifies
  the served artifact at the origin, verifies the rendered page on the live URL,
  and detects and fixes stale cache in the delivery path. Use when deploying a
  service, when a deploy "didn't take" or serves stale content, or when a green
  build needs to be proven live on the real URL.
---

# Deploy

Drive a service release to **verified-done**: the live URL serves the new
artifact and renders the change, at the origin and at the public edge. A green
build is a signal; the live URL is the proof.

## The one rule

**Report from the live page, never from a green build.** A successful build, a
"deploy succeeded" webhook, a passing CI run — none of these is verification.
The verification is opening the real public URL and seeing the change render.
Every step below serves that rule.

## Prebuilt operations only

A production release is not the time to invent the control plane. Use the service's
checked-in, reviewed, tested operations targets for preflight, clean deploy, waiting,
verification, rollback, and recovery. Prefer Make targets as the stable operator
interface, with implementation scripts kept beside and versioned with the service.

**Never improvise a production mutation with dashboard clicks, raw platform CLI/API
calls, inline shell, `curl`, or a temporary script.** If the service does not already
have a complete deploy and rollback path, stop and build it before requesting production
approval. Independently review both success and failure paths, including mocked platform
responses, timeouts, secret redaction, exact artifact validation, and recovery after an
interrupted operator process.

Before approval, pin the full immutable candidate identifier and the exact known-good
rollback artifact. A target must reject short identifiers, local `HEAD`, mutable tags,
unmerged commits, topology drift, a different service, an active competing deploy, or a
rollback artifact whose identifier and source do not both match the release record.
Production mutation targets must require an explicit apply switch and exact target
confirmation. Operator-provided identifiers and paths must reach the implementation
without shell interpolation.

The service runbook and Makefile are the command source of truth. The profile skill
states this invariant and points to those assets; do not copy service scripts into one
agent's local home and mistake that for shared tooling. Team-specific release knowledge
belongs in a reviewed private-shelf skill specialization, applied through the profile
asset proposal/approval/refresh flow. Portable policy belongs in this public skill.

## Method

### 1. Define the proof first

Before deploying, state what should be different once live: which URL, which
visible change, and the artifact you expect (a fingerprinted bundle name, a
version string, changed markup). If you cannot describe the visible change, you
cannot verify the deploy — get that from the coordinator first.

### 2. Preflight the exact forward and reverse paths

Run the service's checked-in operations tests and read-only preflight target. Record the
observed service topology and current live artifact. Exercise the rollback/recovery path
against mocked platform responses before production approval; never discover its request
shape or failure semantics after the forward mutation starts.

Confirm the forward and reverse pins separately:

- candidate identifier = independently reviewed commit = fetched remote default-branch
  tip;
- recorded rollback deploy ID + commit = the exact current known-good live artifact.

Do not require the new candidate to equal the old live rollback commit; they are distinct
sides of the release. Obtain the human's explicit production approval only after the
tooling and release candidate have independent reviews.

### 3. Trigger a clean rebuild

Deploy through the checked-in mutation target from a clean build with stale build state cleared — not an incremental
rebuild that can reuse an old layer or previously compiled asset. A cached build
is a common way a deploy ships yesterday's code.

Clear the cache or rebuild from scratch for the steps that compile, bundle, or
package the app. When unsure whether the cache is clean, clear it and rebuild.
The cost of a clean rebuild is minutes; the cost of shipping stale code unseen is
a false "done."

If the operator process is interrupted after triggering the platform, resume through the
checked-in wait/status target for the exact deployment ID. Do not trigger a second deploy
merely because the original terminal lost its wait loop.

### 4. Verify the artifact at the origin

Before trusting the public edge, confirm the **origin** is serving the new
artifact. Hit the origin directly where possible and check the thing you expect:

- the fingerprinted asset URL the new build should produce,
- a version string or build id in the response or a health endpoint,
- the changed markup in the served HTML.

Request the asset URL directly (with `curl`, `httpie`, or a browser) and confirm
the expected marker is present in the bytes — the fingerprinted bundle name, a
version string, or the changed markup.

If the origin is stale, **the deploy never landed** — stop and redeploy from a
clean build. Do not go looking at the public edge yet; a stale origin is a
build/deploy problem, not a cache problem.

### 5. Verify the rendered page on the live URL

Open the **real public URL** in a browser or Playwright and confirm the change
**renders** — not just that the HTML contains it, but that a human loading the
page sees it.

- Playwright: navigate to the live URL, wait for the page, and assert the changed
  element is present and correct; take a screenshot as evidence.
- For a pure asset or API check, `curl` the live URL and confirm the response,
  but prefer a rendered check for anything user-facing.

This is the proof. Until the live URL renders the change, the deploy is
**unverified** — do not report it done.

### 6. Detect and fix stale public-edge cache

If the **origin is fresh but the public URL still serves the old page**, you are
looking at stale cache in the delivery path — the failure class this role owns.
Walk it:

- **Confirm it is a cache, not a build.** Origin fresh + public URL stale =
  cache. Origin stale = go back to step 3.
- **Check fingerprinting.** If the page references unhashed assets under stable
  names, clients and shared caches may serve the old file under the same URL. The
  durable fix is **fingerprinted / cache-busted assets** — content-hashed
  filenames so each build produces new URLs no cache can shadow. Prefer fixing
  fingerprinting over hand-purging; a purge is a one-time remedy, fingerprinting
  is permanent.
- **Invalidate the affected paths** only through the service's checked-in, reviewed
  cache-invalidation target. If no such target exists, stop and build/test/review it
  before purging; do not fall back to dashboard or raw platform API mutations. Treat a
  broad invalidation as outward-facing and obtain approval for its explicit blast radius.
- **Re-verify the public URL** (step 5) until it serves the new artifact. Cache
  propagation is not instant; re-check, don't assume.

### 7. Roll back and prove recovery when a gate fails

A deploy that reaches the platform but fails a functional gate is not verified. Invoke
the pre-reviewed rollback target with the exact artifact recorded before deployment,
wait for it to become live, and run the release-specific recovery gate. Report recovery
evidence separately from the failed release. A green rollback task without origin, edge,
and functional recovery evidence is not recovered.

### 8. Confirm done — not tasked

Report the release as **verified-done with evidence**:

- the live URL,
- the artifact/build id confirmed at the origin,
- what you saw render at the public edge (and a screenshot),
- origin and public edge both confirmed.

Never report "deployed" off a build status alone. "Deployed" is a claim;
"origin serving build abc123, public URL renders the new header, screenshot
attached" is verification.

## Failure-class checklist

When a deploy "didn't take," assume stale state before a build failure, and walk
the path:

1. **Origin stale?** → build/deploy didn't land. Clean rebuild, cache cleared.
2. **Origin fresh, public URL stale?** → edge cache. Use the reviewed invalidation
   target, then re-verify.
3. **New build, same asset name served?** → non-fingerprinted assets. Add content
   hashing; use the reviewed invalidation target once to clear the shadow.
4. **Live URL renders the change?** → done. Report with evidence.

## Escalate before acting

Get the human's go-ahead **before** a production deploy, a schema migration, or
anything irreversible or outward-facing (DNS, domains, large-radius cache
invalidations). Escalate with a recommendation: what you intend to deploy, the
risk, and how you will verify it.
