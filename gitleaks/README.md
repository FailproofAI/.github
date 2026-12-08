# Secret scanning with gitleaks

Every pull request in a FailproofAI repository is scanned for credentials with
[gitleaks](https://github.com/gitleaks/gitleaks), and it can't merge until the
scan passes. The workflow is [`.github/workflows/gitleaks.yml`](../.github/workflows/gitleaks.yml).
An organization ruleset requires it, so no repository needs its own copy.

## What gets scanned

- **A pull request:** the commits it adds.
- **A pull request that changes `.gitleaksignore` or `.gitleaks.toml`:** the
  repository's whole history.
- **A manual run (Actions, "Run workflow"):** the whole history of the branch.

Every repository's full history was scanned once when this was rolled out, in
December 2026.

## When the check fails

The log names the file, line, commit and rule. The value itself is redacted.

**A real credential:** treat it as leaked even if the pull request never
merges, because the branch is already on GitHub.

1. Rotate the credential at its provider, and record the rotation.
2. Take it out of the branch: rewrite the commits, or close the pull request and
   delete the branch.

**A test value, a placeholder, or an id that's public by design:** mark it so
the scan skips it. Either option shows up in review.

- Put `gitleaks:allow` in a comment on that line.
- Or add the finding's fingerprint (it's in the log) to `.gitleaksignore` at the
  repository root, with a one-line reason above it:

  ```
  # Stripe test-mode key in a fixture, not a credential
  4f1c2e9:tests/fixtures/payment.json:stripe-access-token:12
  ```

A repository can add rules or allow-lists in its own `.gitleaks.toml`. Start it
with `[extend]` and `useDefault = true`, so the default rules still apply.

## The gitleaks version

[`Dockerfile`](Dockerfile) here pins the gitleaks image by tag and digest.
Dependabot moves the pin each week once a release is 7 days old. Its pull
request runs the scan with the new image before it merges, and every
repository uses the new version from then on.
