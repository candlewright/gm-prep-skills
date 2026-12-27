# GM Prep Skills

**Continuity and prep tools for human GMs. Reads your notes, never runs your game.**

Open [Agent Skills](https://agentskills.io) for tabletop RPG game masters. Every skill here is system-neutral: it works from your own notes, whatever game you run.

> **Status: early drafts.** All nine skills have been run against one sample scenario on two models, and their wording was tuned on that same sample. Only continuity-check has met its own pass mark on both models, in its latest set of three runs: see the results for [continuity-check](evals/harbor-of-salt/results.md), [session-prep](evals/harbor-of-salt/session-prep-results.md), [npc-maker](evals/harbor-of-salt/npc-maker-results.md), [faction-moves](evals/harbor-of-salt/faction-moves-results.md), [session-wrapup](evals/harbor-of-salt/session-wrapup-results.md), [handout-writer](evals/harbor-of-salt/handout-writer-results.md), [player-recap](evals/harbor-of-salt/player-recap-results.md), [thread-audit](evals/harbor-of-salt/thread-audit-results.md) and [rumor-mill](evals/harbor-of-salt/rumor-mill-results.md), which contain spoilers for the sample. On [a second campaign](evals/post-calamity/results.md) that no skill was tuned on, three of the nine meet their mark on Sonnet 5.6 and none on Haiku 5.5. Expect mistakes on your own notes.

## Skills

| Skill | What it does | Status |
|---|---|---|
| [continuity-check](skills/continuity-check/SKILL.md) | Checks new prep against your existing notes. Reports contradictions, secrets revealed too early and clues with a single source, quoting both sides. | Draft. Tested on one sample, [passed in the latest set](evals/harbor-of-salt/results.md) |
| [session-prep](skills/session-prep/SKILL.md) | Builds a one-page brief of a session from your notes: the planned events, the forks your notes set up, and the NPCs and encounters, each with the file and heading where it is written. Adds nothing of its own. | Draft. Tested on one sample, [not passed yet](evals/harbor-of-salt/session-prep-results.md) |
| [npc-maker](skills/npc-maker/SKILL.md) | Creates an NPC who fits your notes: looks, age, voice, want, secret, history and ties, with no stats. Lists every fact it adds to your canon for you to accept or cut. Starts from three concepts or a few questions, as you prefer. | Draft. Tested on one sample, [not passed yet](evals/harbor-of-salt/npc-maker-results.md) |
| [faction-moves](skills/faction-moves/SKILL.md) | Offers three things a faction from your notes might do before the next session, based only on what it could know. Each comes with two signs for the players, a weak point, and what happens if nobody steps in. | Draft. Tested on one sample, [not passed yet](evals/harbor-of-salt/faction-moves-results.md) |
| [session-wrapup](skills/session-wrapup/SKILL.md) | Turns your notes, a transcript or your memory of a session into a log entry. Shows a draft with up to five questions about what matters later, then the final entry. | Draft. Tested on one sample, [not passed yet](evals/harbor-of-salt/session-wrapup-results.md) |
| [handout-writer](skills/handout-writer/SKILL.md) | Writes a letter, notice, ledger page or other document for your players, with only what its author could know. Gives you separate notes with the lead, the gap and every new fact, then a clean page to print if you want one. | Draft. Tested on one sample, [passed on Sonnet, not on Haiku](evals/harbor-of-salt/handout-writer-results.md) |
| [player-recap](skills/player-recap/SKILL.md) | Writes a short recap that you can send to your players as it is, or a catch-up for one player who missed the session. Leaves out secrets and what only one character knows, and lists those separately for you. | Draft. Tested on one sample, [not passed yet](evals/harbor-of-salt/player-recap-results.md) |
| [thread-audit](skills/thread-audit/SKILL.md) | Goes through your whole session log and lists what play left open: promises, debts, clues, threats and acts without a consequence, each with where it began and was last touched. Also shows which characters have not had a moment of their own lately. Suggests nothing. | Draft. Tested on one sample, [not passed yet, close on Sonnet](evals/harbor-of-salt/thread-audit-results.md) |
| [rumor-mill](skills/rumor-mill/SKILL.md) | Turns your notes into six rumors to say aloud, each from someone who could know it. A table for you says which are true, exaggerated or biased, what is really so, and where each leads. Leaves out secrets and plans. | Draft. Tested on one sample, [passed on Sonnet, not on Haiku](evals/harbor-of-salt/rumor-mill-results.md) |

## Install

### Claude on the web, desktop or mobile

1. In Claude, open **Plugins** in the sidebar, or **Customize > Plugins**.
2. Choose **Add > Add marketplace** and enter `candlewright/gm-prep-skills`.
3. Add the **gm-prep-skills** plugin. It brings all the skills.
4. Start a chat, attach your notes and ask for what you need, as under [Use](#use).

If the skills do not run, check in **Settings > Capabilities** that code execution and file creation is on. On a work or school account, an admin may have to allow plugins. The benchmarks were run in Claude Code. On the web, the plugin has only been tried by hand on the sample notes.

### Claude Code

```
/plugin install gm-prep-skills --marketplace candlewright/gm-prep-skills
```

### Gemini and ChatGPT

These take one skill at a time, as a ZIP file. Download the ones you want:

[continuity-check](https://github.com/candlewright/gm-prep-skills/releases/latest/download/continuity-check.zip) · [session-prep](https://github.com/candlewright/gm-prep-skills/releases/latest/download/session-prep.zip) · [session-wrapup](https://github.com/candlewright/gm-prep-skills/releases/latest/download/session-wrapup.zip) · [npc-maker](https://github.com/candlewright/gm-prep-skills/releases/latest/download/npc-maker.zip) · [faction-moves](https://github.com/candlewright/gm-prep-skills/releases/latest/download/faction-moves.zip) · [handout-writer](https://github.com/candlewright/gm-prep-skills/releases/latest/download/handout-writer.zip) · [player-recap](https://github.com/candlewright/gm-prep-skills/releases/latest/download/player-recap.zip) · [thread-audit](https://github.com/candlewright/gm-prep-skills/releases/latest/download/thread-audit.zip) · [rumor-mill](https://github.com/candlewright/gm-prep-skills/releases/latest/download/rumor-mill.zip)

- **Gemini on the web:** on the Skills page, choose **Create > Upload** and pick the ZIP.
- **ChatGPT Business, Enterprise, Healthcare or Edu:** choose **Skills > Add > Upload from your computer**. Your workspace may have uploads turned off.
- **Other ChatGPT plans** have no skill upload that we know of. Instead, unzip the file, paste `SKILL.md` into a project's instructions, and add the files from `references/` and your notes to the project.

An uploaded skill does not update itself: download the new ZIP and upload it again. The skills were tuned and tested only on Claude. Nobody has tested them in Gemini or ChatGPT yet, so [tell us](https://github.com/candlewright/gm-prep-skills/issues/new/choose) how it goes.

### Codex

```sh
codex plugin marketplace add candlewright/gm-prep-skills
codex plugin add gm-prep-skills@candlewright
```

### Cursor, Gemini CLI and other agents

```sh
npx skills add candlewright/gm-prep-skills
```

Add `--skill` and a name, such as `--skill npc-maker`, to install one skill, `-a cursor`, `-a gemini-cli` or `-a antigravity` to choose the agent, and `-g` to install for all your projects. The command comes from the [skills CLI](https://github.com/vercel-labs/skills).

### Manual install

Download or clone this repository, then copy the folder of the skill you want from `skills/`, for example `skills/continuity-check`:

- **Claude Code:** into `.claude/skills/` in your project, or `~/.claude/skills/` for all projects.
- **Cursor:** into `.agents/skills/` in your project. If the skill does not appear, check Cursor's skills documentation for the current folder.

## Use

Open your agent in your notes folder, or attach your notes to a chat, and ask:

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

For a new character, ask:

> Make me an NPC for the mill road.

It asks whether you want three quick concepts or a few questions first. The finished NPC ends with what it would change:

```markdown
## New facts this adds to your canon

- Mirel learned to row from Oda and took over her license. Your notes don't say how Mirel became the ferryman.
- There is a toll gate on the mill road. Your notes mention the road but no gate.
```

To find out what a faction does between sessions, ask:

> Give me faction moves for the millers' league.

You get three moves to choose from. One might read, in part:

```markdown
## 1. The empty jetty

**Does:** The millers' league moves its flour carts to the upper road and stops hiring the ferry.
**Signs:**
1. Flour dust and fresh ruts on the upper road, which nobody has used since the flood.
2. Tam Greaves complains at the bar that the carters no longer stop for a drink.
```

After a game, ask:

> Wrap up last night's session from raw-notes.md.

You get a draft of the log entry, and questions about what your notes leave open:

```markdown
**Changed:** Jonas or Sefa has the lantern (unsure).
**Left open:** The ferry is due back in a week.

## Check these

1. Who has the lantern, Jonas or Sefa?
2. Did Mirel ask for anything in return for the ferry?
```

Answer what you can, and it gives you the final entry to paste into your log. With no notes at all, it asks you about the session first.

To tell your players what happened, ask:

> Write a recap of last session for my players.

Or, for someone who was away: "Sefa's player missed last night. Catch them up." You get the text to send first, then notes for you:

```markdown
## Send this

You reached the mill at noon.

- Mirel said that nobody had been there since the flood. The stove was warm.
- Rook fell through the rotten stair and hurt his knee.

## For you, don't send

**Kept out:** Jonas found a letter in the loft and told no one.
```

To see what you have left hanging, ask:

> Which threads are still open in my campaign?

```markdown
1. **The warm stove at the mill, where nobody is said to have been**
   - **Open:** who lit it
   - **Began:** Session 9: "The stove was warm" (log.md)
   - **Last touched:** Session 9
   - **Whose:** the whole group
```

For talk in the tavern, ask:

> What rumors are going around the mill town?

```markdown
## Say these

1. **Tam, at the inn:** "Stone, the new bridge. The league built it after the flood took the old one."
2. **A carter:** "The water in the inn stood higher than my head, I tell you. Higher than my head!"
```

A table below them tells you which one is true.

For something your players can hold, ask:

> Write the note that Oda sends to Tam, as a handout.

You get the text for the players first, then notes for you:

```markdown
## Player text

Tam,

Four through the gate since market day. Two carters, the tinker, and a woman in a gray hood who paid with a mill token.

## GM notes

**Lead:** the mill token, which Oda keeps at the toll gate.
**Can't know:** that the party has the green lantern. Nobody told her.
```

Say "make it printable" and it saves the player text, and nothing else, as a page that you open in a browser and print.

## Limits

- **Read-only by instruction, not by enforcement.** The skills tell the agent not to edit, move or delete your notes, but nothing technically prevents it. Keep a backup or use version control, and deny write permission if your agent lets you.
- `continuity-check` can miss problems and raise false alarms. You decide what to change.
- `session-prep` only reorganizes what you wrote. It can leave an item out, misstate a detail in a summary line, or point to a place that mentions an NPC but is not their latest appearance.
- `npc-maker` proposes new material and does not edit your notes. It can miss a new fact in its list or contradict a detail, more often on smaller models, so read the NPC before you use it. Say "NPC" in your request, or your agent may not load the skill.
- `faction-moves` works on one faction at a time and never creates one. It can still get a detail wrong or use something that only your prep says, more often on smaller models. If it stops after saying that it is working on the moves, tell it to go on.
- `session-wrapup` cannot listen to audio: make a transcript first. Reading a photo of handwritten notes has not been tested. It can distort a small detail, so read the entry before you add it to your log.
- `player-recap` can only keep out what your notes show to be secret or private. It can shade a detail differently from your account, more often on smaller models, so read the text before you send it. It sends nothing itself.
- `thread-audit` finds only what your log says. It can overlook a thread or give one the wrong session, in most reports on smaller models, and it has not been tried on a long log.
- `rumor-mill` can label a rumor wrongly, use one line of your notes twice, or quote a habit that makes players look at someone with a secret. Smaller models do so in about half of the lists, so read them before you use them.
- `handout-writer` proposes new material. It can let an author know something they shouldn't, or miss a new fact in its list, more often on smaller models, so read the text before your players do. Say "handout" in your request, or your agent may not load the skill. It makes no pictures or maps, and all its printed pages look alike.
- `continuity-check`, `session-prep` and `thread-audit` write no content of their own. No skill here judges game rules, balance or writing quality, or runs the game.

## Privacy and support

- **What it is:** nine sets of written instructions for your AI agent. The plugin has no server, no account and no tracking, and it sends nothing to the authors.
- **Your notes:** your agent reads them, so they go to the AI service you use, under that service's terms.
- **What it runs:** a word count of your notes, such as `wc -w`. It writes a file only if you ask it to save something, and then as a new file.
- **Help and bugs:** [open an issue](https://github.com/candlewright/gm-prep-skills/issues/new/choose). Leave out private notes. For a security problem, follow [SECURITY.md](SECURITY.md).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) to propose a skill.

## License

[MIT](LICENSE), except the second test campaign. The folders `samples/post-calamity`, `samples/post-calamity-session-13` and `evals/post-calamity` are under [CC BY-SA 4.0](samples/post-calamity/LICENSE.md), because they are made from the notes of [Aspirant](https://github.com/bombasticSlacks/Aspirant). The skills use nothing from them.
