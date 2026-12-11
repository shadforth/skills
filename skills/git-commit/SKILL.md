---
name: git-commit
description: Use when asked to commit changes, write a commit message or split work into commits.
---

# Git commit

## Steps

1. Run `git status`, `git diff` and `git diff --staged`. Check `git log --oneline -15` for the repo's message style.
2. On the default branch, create a branch first.
3. Group changes by intent. Unrelated changes get separate commits.
4. Run the project's lint and tests if it has them. Report failures instead of committing past them.
5. Show the proposed commit message and the files it covers, plus anything you're leaving out. For several commits, show each. **Wait for approval.** Asking you to commit is not approval of the message.
6. Once approved, stage those files by name, not `git add -A`, and commit with that exact message. Leave out secrets, local config, debug output and files you can't account for. If the message or the files change, show them again.

## Message

Follow the repo's style. If it has none, use [Conventional Commits](https://www.conventionalcommits.org/):

```text
fix: stop retries duplicating orders

The client retried after a timeout even when the server had
already accepted the order. Send an idempotency key instead.
```

The subject says what changes, in the imperative, in about 50 characters. The body says why, and is only needed when the subject doesn't.

## Limits

Committing is not permission to push, amend or rebase. Ask first. Don't skip hooks with `--no-verify`.
