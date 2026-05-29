---
name: github-followup-issue
description: "GitHub follow-up issue creation for any repository. Use when handling an issue, PR, bug, code review, implementation, debugging, refactor, QA pass, or support investigation and you discover a new problem, related defect, cleanup opportunity, missing test, documentation gap, DX improvement, architecture risk, security concern, or worthwhile optimization that should become a separate GitHub issue. Triggers: '发现新问题再提 issue', '不要和已有重复', 'create follow-up issue', 'file a GitHub issue', 'open a separate issue', 'worth tracking separately', '值得优化的地方'."
---

IRON LAW: NEVER CREATE OR DRAFT A FOLLOW-UP ISSUE UNTIL YOU HAVE PROVED IT IS DISTINCT FROM THE CURRENT TASK AND NOT A DUPLICATE OF EXISTING ISSUES.

Copy this checklist and check off items as you complete them:

- [ ] Step 1: Capture Candidate
  - [ ] 1.1 What exactly was discovered while handling the current issue?
  - [ ] 1.2 Is it outside the current issue/PR scope?
  - [ ] 1.3 Would fixing it now expand the current task or hide an unrelated change?
- [ ] Step 2: Decide Whether It Deserves an Issue ⚠️ REQUIRED
  - [ ] 2.1 Is there a concrete user/developer pain, failure mode, or maintenance cost?
  - [ ] 2.2 Can success be verified with checkboxes or commands?
  - [ ] 2.3 Is it more than a tiny inline cleanup that belongs in the current PR?
- [ ] Step 3: Deduplicate ⛔ BLOCKING
  - [ ] 3.1 Search open and closed issues in the target repo.
  - [ ] 3.2 Search with at least 3 keyword sets: feature terms, affected module, and symptom.
  - [ ] 3.3 If a matching issue exists, report the existing issue instead of drafting a new one.
- [ ] Step 4: Draft Repository-Native Issue ⚠️ REQUIRED
- [ ] Step 5: Confirm Before Creating ⚠️ REQUIRED
- [ ] Step 6: Create or Hand Off
- [ ] Step 7: Final Report

## Target Repository

Determine the target repository from the user's request, the current git remote, the linked issue/PR, or the active workspace. If ambiguous, ask one concise question before searching or creating issues.

Prefer `gh issue list/view/create` when `gh` is installed and authenticated. If `gh` is unavailable, use GitHub web/API for read-only deduplication and provide a ready-to-submit Markdown draft; do not claim the issue was created.

Before drafting, inspect the repository's own issue conventions when available:

- `.github/ISSUE_TEMPLATE/**`
- `CONTRIBUTING.md`
- Existing high-quality open or closed issues in the same repo
- Existing labels from the repository

## Step 1: Capture Candidate

Ask:

- What work exposed this problem?
- Which files, commands, logs, tests, or user flows showed it?
- Why is it not part of the current requested fix?
- What happens if nobody tracks it?

Keep the candidate to one deliverable. If the discovery contains multiple independent ideas, split them or choose the highest-value one.

## Step 2: Deserves-Issue Gate

Create a follow-up issue only if all are true:

- The problem or improvement is actionable.
- It has a clear owner area, component, package, workflow, or user-facing surface.
- It can be validated by tests, commands, screenshots, or documented behavior.
- It is not just speculative architecture, taste, or a broad "make better" request.

If it fails this gate, mention it as a note in the final response instead of drafting an issue.

## Step 3: Deduplication

Search examples:

```powershell
gh issue list --repo <owner>/<repo> --state all --search "关键词"
gh issue view <number> --repo <owner>/<repo>
```

If `gh` is unavailable, use GitHub search/API. Search both English and Chinese terms when relevant.

Treat as duplicate when an existing issue has the same affected area and same desired outcome, even if the title differs. If it is related but narrower/wider, reference it in a `Related` / `关联` / `Dependencies and Risks` section using the repository's language.

## Step 4: Draft Format

Use the repository's own issue template if one exists. If no template exists, use the general structure below and adapt headings to the repository's language.

Use this template structure:

    > Suggested labels: `area/...`, `priority/...`, `type/...`

    ## Background

    Current behavior:

    - ...

    Problem:

    - ...

    Needed change:

    - ...

    ## Goal

    Implement ...

    ## User Stories

    - As a ..., I want ..., so that ...
    - As a ..., I want ..., so that ...
    - As a ..., I want ..., so that ...

    ## Requirements

    ### 1. ...

    - ...

    ### 2. ...

    - ...

    ## Examples / Output

    Include a fenced `text`, `json`, or command example when the issue changes CLI, reports, config, JSON, Markdown, or TUI output.

    ## Acceptance Criteria

    - [ ] ...
    - [ ] ...
    - [ ] Documentation, configuration examples, or migration notes are updated if needed
    - [ ] Unit, integration, e2e, or manual tests cover the key paths

    ## Test Plan

    - Automated tests: ...
    - Manual verification: ...
    - Regression coverage: ...

    ## Out of Scope

    - ...

    ## Dependencies / Risks

    - ...

    ## Effort Estimate

    - Implementation: ...
    - Tests + docs: ...
    - Total: ...

For bug follow-ups, keep the repository's bug template if available. Otherwise:

- Add `## Reproduction Evidence` with observed commands, logs, screenshots, traces, or failing tests.
- Include expected behavior, actual behavior, environment, acceptance criteria, and test plan.

## Step 5: Confirmation Gate

Before creating an issue, show:

- Proposed title.
- Proposed labels.
- Duplicate search summary with searched terms and closest matches.
- Full Markdown body or a concise preview if long.

Ask for explicit confirmation. Do not run `gh issue create`, POST to GitHub, or otherwise mutate remote state without confirmation.

## Step 6: Creation

After confirmation, create with `gh` when available:

```powershell
gh issue create --repo <owner>/<repo> --title "<title>" --body-file <utf8-markdown-file> --label "area/..." --label "priority/..."
```

Use UTF-8 for temporary body files on Windows. Delete temporary files after successful creation if they are outside a project artifact path.

If creation fails because auth or `gh` is missing, provide the title, labels, and body in the final response.

## Anti-Patterns

- Do not file duplicates because the old issue used different words.
- Do not turn minor cleanup noticed during coding into a full feature issue.
- Do not hide current-task bugs inside a follow-up issue when they must block the current fix.
- Do not create vague issues titled "优化体验", "完善功能", or "重构一下".
- Do not omit tests, acceptance criteria, risks, or out-of-scope sections.
- Do not include secrets, private logs, API keys, or `.env` content in the issue body.
- Do not force one repository's issue style onto another repository when it has templates or conventions.

## Pre-Delivery Checklist

- [ ] The candidate is clearly outside the current scope.
- [ ] The target repository is explicit.
- [ ] Repository issue templates and label conventions were checked when available.
- [ ] Duplicate search covered open and closed issues.
- [ ] Title is precise and follows the repository's convention when one exists.
- [ ] Body uses the repository's issue template or the general structure above.
- [ ] Acceptance criteria are checkbox items that can be verified.
- [ ] Test plan names concrete test files, commands, or manual verification.
- [ ] Labels match repo conventions.
- [ ] Remote creation happened only after explicit user confirmation.
