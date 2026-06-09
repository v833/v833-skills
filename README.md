# v833-skills

Personal agent skills published for reuse.

## Skills

### cloudflare-public-deploy

Builds, exposes, updates, and verifies user-created programs or websites through the existing `wq1115.com` Cloudflare Tunnel pattern. It keeps public app deployments fresh after user-requested changes, maps host ports through Tunnel ingress, and verifies the HTTPS URL end to end.

Secrets are intentionally excluded from the repository. Configure a token locally with `CLOUDFLARE_API_TOKEN`, a private untracked `references/private-token.md`, or a DPAPI encrypted local secret.

### github-followup-issue

Creates high-quality follow-up GitHub issues when an agent discovers a separate problem, defect, missing test, documentation gap, DX improvement, architecture risk, security concern, or optimization while working on an issue, PR, code review, debugging task, QA pass, or implementation.

It is repository-agnostic:

- Detects the target repository from the request, current git remote, linked issue/PR, or workspace.
- Checks repository issue templates and existing labels when available.
- Searches open and closed issues before drafting to avoid duplicates.
- Requires explicit confirmation before creating a remote issue.
- Produces actionable issue drafts with background, goal, requirements, acceptance criteria, test plan, risks, and effort estimate.

## Install

Copy the skill folder into one of your agent skill directories:

```powershell
Copy-Item -Recurse .\skills\cloudflare-public-deploy "$env:USERPROFILE\.agents\skills\cloudflare-public-deploy"
Copy-Item -Recurse .\skills\github-followup-issue "$env:USERPROFILE\.agents\skills\github-followup-issue"
```

Or reference this repository from tooling that supports installing skills from GitHub repositories.

## Repository Layout

```text
skills/
  cloudflare-public-deploy/
    SKILL.md
    references/
      wq1115-cloudflare.md
      private-token.example.md
  github-followup-issue/
    SKILL.md
```
