# Skills

General-purpose agent skills for Claude Code, Codex and Kiro. Each folder under `skills/` is one skill.

| Skill | Use it when |
|---|---|
| `gherkin` | Writing or reviewing Gherkin: acceptance criteria, or `.feature` files for Cucumber, Reqnroll, SpecFlow and similar suites |

## Use a skill

Link the skill's folder into your agent's skills folder:

```sh
git clone https://github.com/TaylorMerritt/skills.git ~/repos/skills
ln -s ~/repos/skills/skills/gherkin ~/.claude/skills/gherkin   # Claude Code
ln -s ~/repos/skills/skills/gherkin ~/.agents/skills/gherkin   # Codex
ln -s ~/repos/skills/skills/gherkin ~/.kiro/skills/gherkin     # Kiro
```

To vendor a skill into another repository, copy it from a release tag (`v1.0.0`, and so on), not from `main`, and record the tag you copied.
