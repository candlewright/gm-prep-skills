# GM Prep Skills

**Continuity and prep tools for human GMs. Reads your notes, never runs your game.**

Open [Agent Skills](https://agentskills.io) for tabletop RPG game masters. Every skill here is system-neutral: it works from your own notes, whatever game you run.

> **Status: early draft.** `continuity-check` has been run against one sample scenario on two models, and its wording was tuned on that same sample. It has not passed its own benchmark yet: see [the results](evals/harbor-of-salt/results.md), which contain spoilers for the sample. Expect missed problems and false alarms on your own notes.

## Skills

| Skill | What it does | Status |
|---|---|---|
| [continuity-check](skills/continuity-check/SKILL.md) | Checks new prep against your existing notes. Reports contradictions, secrets revealed too early and clues with a single source, quoting both sides. | Draft. Tested on one sample, [not passed yet](evals/harbor-of-salt/results.md) |
| session-prep | Planned. | Not started |

## Install

```sh
npx skills add candlewright/gm-prep-skills
```

Add `--skill continuity-check` to install one skill, `-a claude-code` or `-a cursor` to choose the agent, and `-g` to install for all your projects. The command comes from the [skills CLI](https://github.com/vercel-labs/skills).

While this repository is private, installing needs read access to it. The CLI uses your own git or `gh` login.

### Manual install

Download or clone this repository, then copy the `skills/continuity-check` folder:

- **Claude Code:** into `.claude/skills/` in your project, or `~/.claude/skills/` for all projects.
- **Cursor:** into `.agents/skills/` in your project. If the skill does not appear, check Cursor's skills documentation for the current folder.

## Use

Open your agent in your notes folder and ask:

> Run a continuity check on prep-session-05.md against the rest of this folder.

To try it without your own notes, copy [samples/harbor-of-salt](samples/harbor-of-salt) to a folder of its own and ask the same thing there.

The report comes back in the chat. Each finding quotes both sides and suggests the smallest fix:

```markdown
### 1. The lantern is in two places · Contradiction
- **New:** "Mirel lifts the green lantern from her pack." (prep-06.md, Scene 2)
- **Established:** "They left the green lantern burning in the mill as a signal." (session-log.md, Session 5)
- **Smallest fix:** Give her an ordinary lamp, or add a line in which she collects the green one from the mill.
```

## Limits

- **Read-only by instruction, not by enforcement.** The skill tells the agent not to edit, move or delete your notes, but nothing technically prevents it. Keep a backup or use version control, and deny write permission if your agent lets you.
- It can miss problems and raise false alarms. You decide what to change.
- It does not judge game rules, balance or writing quality, and it does not write content or run the game.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) to propose a skill and [SECURITY.md](SECURITY.md) to report a problem.

## License

[MIT](LICENSE)
