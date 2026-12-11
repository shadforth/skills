# skills

Skills I use with Claude Code.

| Skill | Use it to |
| --- | --- |
| [task-start](skills/task-start/SKILL.md) | Understand a ticket before changing code |
| [git-commit](skills/git-commit/SKILL.md) | Make focused commits with useful messages |
| [git-pr-create](skills/git-pr-create/SKILL.md) | Open a draft pull request once you approve the wording |
| [git-pr-review](skills/git-pr-review/SKILL.md) | Review a pull request and verify the findings |
| [teach-back](skills/teach-back/SKILL.md) | Explain the code back before you merge it |
| [unslop](skills/unslop/SKILL.md) | Make writing sound like a person again |
| [reflect](skills/reflect/SKILL.md) | Turn a session's lessons into skill edits you approve |

## Install

In your terminal:

```bash
claude plugin marketplace add shadforth/skills
```

```bash
claude plugin install jacqui@shadforth
```

Start a new session and run `/jacqui:teach-back`.

## How I pair

[`global/AGENTS.md`](global/AGENTS.md) is the general instructions file I use across projects. The plugin doesn't install it. Take the parts you like into your own `~/.claude/CLAUDE.md`: it's written for me and my stack.

## Credits

These are heavily influenced by [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan (poteto). `unslop`, `teach-back`, `git-pr-review`, `task-start` and `reflect` adapt its ideas and some of its wording, under [pstack's MIT licence](skills/unslop/LICENSE-pstack).

## Licence

[MIT](LICENSE)
