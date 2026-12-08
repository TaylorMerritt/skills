# Skills

General-purpose agent skills for Claude Code, Codex and Kiro. Each folder under `skills/` is one skill.

| Skill | Use it when |
|---|---|
| `gherkin` | Writing or reviewing Gherkin: acceptance criteria, or `.feature` files for Cucumber, Reqnroll, SpecFlow and similar suites |
| `frontend-design` | Designing and building user-facing pages and apps: layout, hierarchy, typography, motion and responsive behavior |

## Use a skill

Link the skill's folder into your agent's skills folder:

```sh
git clone https://github.com/TaylorMerritt/skills.git ~/repos/skills
ln -s ~/repos/skills/skills/gherkin ~/.claude/skills/gherkin   # Claude Code
ln -s ~/repos/skills/skills/gherkin ~/.agents/skills/gherkin   # Codex
ln -s ~/repos/skills/skills/gherkin ~/.kiro/skills/gherkin     # Kiro
```

To vendor a skill into another repository, copy it from a release tag (`v1.0.0`, and so on), not from `main`, and record the tag you copied.

## Licenses

Everything here is under the MIT license in `LICENSE`, except `frontend-design`, which adapts OpenAI's `frontend-skill` under the Apache License 2.0; its `NOTICE.md` says what changed.
