# GM Prep Skills

**Continuity and prep tools for human GMs. Reads your notes, never runs your game.**

Open [Agent Skills](https://agentskills.io) for tabletop RPG game masters. Every skill here is system-neutral: it works from your own notes, whatever game you run.

> **Status: early drafts.** Both skills have been run against one sample scenario on two models, and their wording was tuned on that same sample. Neither has passed its own benchmark yet: see the results for [continuity-check](evals/harbor-of-salt/results.md) and [session-prep](evals/harbor-of-salt/session-prep-results.md), which contain spoilers for the sample. Expect mistakes on your own notes.

## Skills

| Skill | What it does | Status |
|---|---|---|
| [continuity-check](skills/continuity-check/SKILL.md) | Checks new prep against your existing notes. Reports contradictions, secrets revealed too early and clues with a single source, quoting both sides. | Draft. Tested on one sample, [not passed yet](evals/harbor-of-salt/results.md) |
| [session-prep](skills/session-prep/SKILL.md) | Builds a one-page brief of a session from your notes: the planned events, the forks your notes set up, and the NPCs and encounters, each with the file and heading where it is written. Adds nothing of its own. | Draft. Tested on one sample, [not passed yet](evals/harbor-of-salt/session-prep-results.md) |

## Install

```sh
npx skills add candlewright/gm-prep-skills
```

Add `--skill continuity-check` or `--skill session-prep` to install one skill, `-a claude-code` or `-a cursor` to choose the agent, and `-g` to install for all your projects. The command comes from the [skills CLI](https://github.com/vercel-labs/skills).

While this repository is private, installing needs read access to it. The CLI uses your own git or `gh` login.

### Manual install

Download or clone this repository, then copy the folder of the skill you want from `skills/`, for example `skills/continuity-check`:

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

For a brief of the session instead of a check, ask:

> Prep me for session 5.

```markdown
## Forks

- **Whether they pay Mirel's debt** (Scene 3)
  - They pay: she rows them to the mill at dusk.
  - They do not pay: not prepared

## NPCs

| NPC | In this session | Find them in |
|---|---|---|
| Mirel Ashdown, "the ferryman" | Offers passage to the mill (Scene 3) | canon.md, People · hold-back.md, item 2 · session-log.md, Session 5 |
```

## Limits

- **Read-only by instruction, not by enforcement.** The skills tell the agent not to edit, move or delete your notes, but nothing technically prevents it. Keep a backup or use version control, and deny write permission if your agent lets you.
- `continuity-check` can miss problems and raise false alarms. You decide what to change.
- `session-prep` only reorganizes what you wrote. It can leave an item out, misstate a detail in a summary line, or point to a place that mentions an NPC but is not their latest appearance.
- Neither skill judges game rules, balance or writing quality, writes content, or runs the game.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) to propose a skill and [SECURITY.md](SECURITY.md) to report a problem.

## License

[MIT](LICENSE)
