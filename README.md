# v833-skills

Personal agent skills published for reuse.

## Skills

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
Copy-Item -Recurse .\skills\github-followup-issue "$env:USERPROFILE\.agents\skills\github-followup-issue"
```

Or reference this repository from tooling that supports installing skills from GitHub repositories.

## Repository Layout

```text
skills/
  github-followup-issue/
    SKILL.md
```
