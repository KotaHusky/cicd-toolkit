---
name: integrate-cicd-toolkit
description: Integrate KotaHusky/cicd-toolkit reusable workflows and composite actions into the current repo — pick the right workflow, wire up the caller file, and set required secrets securely. Use when adding CI/CD (build verification, commitlint, Docker/GHCR, CDK deploys, static-site S3/CloudFront deploys, Lambda Web Adapter container deploys, automatic versioning, AI-generated releases) to a repo that consumes cicd-toolkit.
---

# Integrate cicd-toolkit

You are wiring the current repo up to reusable workflows from `KotaHusky/cicd-toolkit`.

## Step 1: Fetch the current docs — do not rely on memorized inputs

Workflow inputs/outputs change; the toolkit README is the source of truth. Fetch it fresh:

```
https://raw.githubusercontent.com/KotaHusky/cicd-toolkit/main/README.md
```

For a ready-to-copy caller file, list `examples/` in the repo and fetch the one matching the chosen workflow:

```
https://api.github.com/repos/KotaHusky/cicd-toolkit/contents/examples
```

Adapt the example rather than authoring a caller from scratch.

## Step 2: Pick the workflow

| Consumer need | Workflow |
|---|---|
| PR build/test/lint for Node (Turborepo-aware) | `build-verify.yml` — one job, affected-only on PRs (Turbo 2.1+), and a `CI OK` gate job to make the **only** required branch check. Also runs an advisory Claude review on PRs (once per open/ready, never on drafts; add `ready_for_review` to the caller's `pull_request` types) when the caller passes `ANTHROPIC_API_KEY` or `CLAUDE_CODE_OAUTH_TOKEN` (opt out with `claude-review: false`; caller job needs `pull-requests: write` for comments) |
| Enforce Conventional Commits on PRs | `commitlint.yml` |
| Build + push Docker image to GHCR | `docker-ghcr.yml` (opt-in provenance attestations via `attest: true`) |
| Deploy AWS CDK app (OIDC auth) | `cdk-deploy.yml` (synth-only check: `cdk-synth.yml`, which includes a report-only checkov policy scan by default) |
| Static site (Next.js/Astro/Vite) → S3 + CloudFront | `static-s3-deploy.yml` |
| Per-PR preview environments for static sites | `preview-s3-deploy.yml` — needs `pull-requests: write`, a base-path-aware build (`PREVIEW_BASE_PATH`), and `previewIndexRewrite: true` on StaticSiteStack. See `examples/preview-env.yml` |
| Containerized Node/Express app (scale-to-zero) | Lambda Web Adapter + Function URL + `EcsExpressEdgeStack` (CloudFront) — deploy infra with `cdk-deploy.yml`. See [br-event-platform](https://github.com/KotaHusky/br-event-platform) as the canonical example. **VPC/ECS/Fargate is denied by org policy.** |
| Automatic versioning + AI release on every merge to main (recommended) | `auto-version.yml` — computes the semver bump from conventional commits (no checkout, pure API), tags, and runs `release.yml`; pair with `commitlint.yml`. Caller needs `contents: write` |
| GitHub Release with AI-generated notes on manual `v*` tag | `release.yml` |
| Claude AI review on every PR (inline + sticky summary) | `claude-review.yml` — needs the [Claude GitHub App](https://github.com/apps/claude) installed and `ANTHROPIC_API_KEY` **or** `CLAUDE_CODE_OAUTH_TOKEN`; advisory by default (never blocks CI), `strict: true` to enforce |
| Semver tag automation (tag only — does not chain to a release; prefer `auto-version.yml`) | `semver-tag.yml` |
| End-user "what's new" panel in the app | `release.yml` (whats-new assets) + `whats-new-path` input on `static-s3-deploy.yml`/`docker-ghcr.yml` + `cicd-toolkit/lib/whats-new` — see the What's-New section below |
| AI diagnosis when default-branch CI goes red (auto-closing issue) | `ci-doctor.yml` — wire via `workflow_run` on the repo's CI workflows; needs `issues: write` + an Anthropic secret. See `examples/ci-doctor.yml` |
| Staged promotion (dev → prod approval gates) or deployment tracking | `environment` / `track-deployment` inputs on every AWS deploy workflow — see the README's "Environments, Promotion & Rollback" section |
| Roll back to a previous release | `examples/rollback.yml` — redeploy the old tag via `checkout-ref` |
| Invite-only Cognito signups | `packages/invite-gating` — self-contained CDK construct (pre-signup Lambda + DynamoDB codes + SSM admin runbook); see the README's InviteGating section |
| Azure Container Apps | `aca-provision.yml`, `aca-deploy.yml` |
| Cloudflare DNS management | `cloudflare-dns.yml` |

Reference pattern (all are `workflow_call`):

```yaml
jobs:
  ci:
    uses: KotaHusky/cicd-toolkit/.github/workflows/<workflow>.yml@main
    with: ...
    secrets: ...
```

Composite actions (`turbo-setup`, `ecr-mirror`, `cfn-recover`) are referenced as
`uses: KotaHusky/cicd-toolkit/actions/<action>@main` inside a consumer's own job steps.

## Step 2b: Deploy trigger and required checks

- **Ask which deploy trigger the repo wants**, then set the `DEPLOY_MODE`
  repository variable (`gh variable set DEPLOY_MODE -b release -R <owner>/<repo>`;
  variables aren't secrets, so this is fine to run in-session):
  `release` (default) deploys only when a merge cuts a version; `push`
  deploys every merge to main. Copy the deploy job's `if:` from the example.
- **Run `auto-version.yml` from exactly one workflow.** When a deploy gates on
  its tag, call it in the same workflow as the deploy with `run-release: false`
  and run `release.yml` as a parallel job (see `examples/ci.yml`). Don't also
  add `examples/auto-version.yml`.
- In `release` mode, configure Dependabot with `commit-message: prefix: fix(deps)`
  so security bumps cut a version and deploy.
- **Branch protection:** require only the `CI OK` check from `build-verify.yml`,
  shown as `<caller job id> / CI OK` (e.g. `verify / CI OK`). Requiring per-task
  checks breaks when PRs run affected-only or tasks are skipped. If the repo
  still requires the old `<job id> / Build`/`Test`/`Lint` checks, replace them.
- **turbo.json:** confirm Turbo is 2.1+ (for `--affected`), give tasks precise
  `inputs`/`outputs`, and add a `typecheck` task before enabling `run-typecheck`.

## Step 3: Secrets — never let a secret enter the conversation

Determine which secrets the chosen workflow needs (from the fetched README). Common ones:

- `AWS_DEPLOY_ROLE_ARN` — for any AWS deploy workflow; produced by the OIDC bootstrap (see the `bootstrap-oidc` skill). No static AWS keys, ever.
- `ANTHROPIC_API_KEY` — for `release.yml` AI release notes. Optional: with no Anthropic credential at all, `release.yml` still creates the release from GitHub-generated notes (warning annotation; AI notes and what's-new skipped).
- `TURBO_TOKEN` / `TURBO_TEAM` — optional, Turbo remote cache.
- `NODE_AUTH_TOKEN` — optional, private GitHub Packages during builds.

**Handoff procedure (mandatory):** secret handling happens entirely **outside the Claude session** — never ask the user to paste a secret into chat, never compose a command containing one, and don't run the storage command yourself (not even via the `!` prefix; keeping the whole flow out of the session guarantees no secret can enter the conversation). Have the user copy the value (from the Anthropic Console, AWS output, etc.) and run this **in their own terminal**:

```sh
# user's own terminal — not inside the Claude session
pbpaste | gh secret set <SECRET_NAME> -R <owner>/<repo>
```

The value flows clipboard → gh → GitHub's encrypted store without ever being displayed or entering shell history. On Linux replace `pbpaste` with `xclip -selection clipboard -o` or `wl-paste`.

For Claude/Anthropic tokens specifically, follow the flows in the next section.

## Claude token setup (reviewer / release workflows)

Two token types, two flows. Both run **entirely in the user's own terminal, outside
the Claude session** (per the handoff procedure above; `claude setup-token` is also
interactive — browser auth — and won't run under a session shell). Ask which the user
wants if unclear: OAuth token uses a Claude Pro/Max subscription; API key bills per-token.

**`CLAUDE_CODE_OAUTH_TOKEN`** — the preferred, one-token-for-everything option:
used by `anthropics/claude-code-action` workflows (`claude-review.yml`, the
review embedded in `build-verify.yml`) and preferred by `release.yml` for both
release notes and what's-new generation. This one *can* be generated locally.
Give the user these steps to run in their own terminal:

```sh
# user's own terminal — not inside the Claude session
claude setup-token   # browser auth; prints a long-lived OAuth token (Pro/Max required)
# copy the printed token, then:
pbpaste | gh secret set CLAUDE_CODE_OAUTH_TOKEN -R <owner>/<repo>
```

**`ANTHROPIC_API_KEY`** — pay-per-token fallback for `release.yml` (which
prefers `CLAUDE_CODE_OAUTH_TOKEN` when set — one token covers both review and
release workflows). API keys
**cannot** be created programmatically (the Admin API only lists/renames/disables
existing keys). The user creates a key at https://console.anthropic.com/settings/keys,
copies it, then in their own terminal:

```sh
# user's own terminal — not inside the Claude session
pbpaste | gh secret set ANTHROPIC_API_KEY -R <owner>/<repo>
```

Verify either with `gh secret list -R <owner>/<repo>` — names and timestamps only;
values are never readable back, which is the point.

## Review-thread discipline

Both review surfaces add a "Review Threads Resolved" status check (input
`require-resolved-review-threads`, default true): it fails while the PR has
unresolved review threads. When helping in a consumer repo, disposition each
finding — push a fix, or resolve the thread with a reply saying why it's
dismissed — then re-run the failed gate job only. Never resolve without a
reply.

## What's-New summaries (end-user release notes)

`release.yml` produces two tiers on every release (auto via `auto-version.yml`
or a manual `v*` tag): engineer-focused notes (the GitHub Release body) and a
public, end-user-facing `whats-new.json` + `releases.json` (release assets)
generated from a curated context file, sanitized by a redaction judge, and
gated by a deny-list.

**When wiring this up in a consumer repo:**

1. Create `.github/whats-new-context.md` from the toolkit's
   `examples/whats-new-context.md`. Interview the user for: what the app is
   and who uses it, feature names exactly as the UI shows them, tone, and
   internal names for the deny-list. This file is the ONLY app knowledge the
   public summarizer receives.
2. Enable baking: set `whats-new-path: public/whats-new.json` (or equivalent)
   on the repo's `static-s3-deploy.yml` or `docker-ghcr.yml` caller.
3. Render it: `useWhatsNew()` from `cicd-toolkit/lib/whats-new/react` (or
   `fetchWhatsNew()` from `cicd-toolkit/lib/whats-new` without React). Handle
   `null` — the file is absent until the first release + deploy.

**Maintenance (mandatory, ongoing):** `.github/whats-new-context.md` is a
living document. Whenever a change in the consumer repo adds, renames, or
removes a user-facing feature — or changes user-visible vocabulary — update
the context file **in the same PR**, exactly like README drift. A stale
context file produces generic or wrong public summaries. When reviewing or
implementing feature work in a repo that has this file, check it for drift
before finishing.

**Safety rules for the context file:** everything in it can influence public
text. Never add internal service names, architecture, dependencies, or
secrets — internal names belong only under its `## Deny-list` heading, which
blocks publication if they ever appear in a summary.

## Gotchas

- Consumers pin `@main` — toolkit changes ship to this repo immediately on merge upstream. Pin a tag or SHA if the consumer needs stability.
- Grant each caller job the `permissions:` block shown in the toolkit README for that workflow (OIDC deploys need `id-token: write`).
- `release.yml`, `auto-version.yml`, and `commitlint.yml` assume Conventional
  Commit messages. With `auto-version.yml`, commit types decide versioning
  (feat → minor, fix/perf → patch, breaking → major; docs/chore/ci release
  nothing) — enforce them with `commitlint.yml` or versions will drift.
- Verify by opening a small PR (or pushing a tag for release flows) and watching the run — reusable workflows can't be executed locally.
