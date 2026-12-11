---
name: git-pr-create
description: Use when asked to create, open or raise a pull request.
---

# PR create

**Nothing leaves the machine until the title and description are approved.**

## Steps

1. **Check the branch.** The base is the one the person names, otherwise the default branch (`gh repo view --json defaultBranchRef`). Run `git status` and `git log --oneline <base>..HEAD`. Stop if you're on the default branch or have nothing to raise. Mention uncommitted changes, and don't commit them here.
2. **Check for an existing PR** with `gh pr view`. If there's an open one, give its URL and ask what to change.
3. **Read the change** with `git diff <base>...HEAD`, and the ticket if there is one.
4. **Run lint and tests** if the project has them. Report failures and let the person decide.
5. **Draft the title and description.** Follow the repo's PR template and title style if it has them.
6. **Show the draft**, with the branch and base, and **wait for approval.** If the text or the commits change, show it again. If you can't ask the person from where you're running (a subtask), return the draft, branch and base, and stop. Continue once they've approved it.
7. **Push the current branch only:** `git push -u origin HEAD`. Never force-push. If the push is rejected, stop and say why.
8. **Open a draft PR** with `gh pr create --draft --base <base>`, using the approved text exactly.
9. **Return the URL** and offer to start a review.

## Description

If there's no template:

```markdown
## Why

- the problem, and who it affects

## What changed

- the behaviour that's different now

## How it was tested

- what you ran and the result, plus anything not tested
```

Write "why" in terms of product outcomes and customer value. Keep the technical detail precise. Only claim tests you ran.

## Limits

Approval covers this push and this PR. Don't mark it ready, add reviewers or merge unless asked.
