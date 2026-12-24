# faction-moves: design

## Intent

Between sessions, a GM names one faction from their notes and gets three possible things it does before the next session. The world then feels alive, and the players meet signs of it that they can act on. Second of the four planned skills. It follows `npc-maker` in how it reads canon and marks what is new.

## Decided by the GM (project owner)

- Works on one existing faction that the GM names. It never creates a faction.
- Offers three possible moves for the time before the next session. Each has: what the faction does, based only on what it could know; two signs the players could notice; one weak point they could exploit; and what happens if nobody steps in.
- Nothing irreversible happens off-screen without warning.
- The GM chooses which move becomes true.
- System neutral.

## Approaches considered

| | Trade-off |
|---|---|
| A. Three moves for the coming gap | Quick to read and choose. Does not plan further ahead |
| B. A long plan with stages, updated each session | Shows where things are heading. Has to be kept up to date, and breaks when players disrupt an early stage |
| C. A turn for every faction at once | A living world. Long output, and heavy upkeep that GMs report dropping |

**Picked:** A. "If nobody steps in" gives a glimpse of B without the upkeep.

## Proposed defaults (builder's calls)

**Which faction.**

- None named: list the factions in the notes, one line each, ask which one, and stop.
- Named but not in the notes: say so, list the ones that are, and stop. Check other names for it first.
- A single person or an unorganized crowd counts if the GM names them as the actor. A group is any body in the notes that acts together, but not the player characters, and not a group that only prep names.

**Reading.** Same rule and threshold as `npc-maker`: everything up to about 15,000 words, counted by a tool; above that the hold-back list, timeline, setting rules, people and the two latest sessions in full, then a search for the faction, its members, rivals, places and assets under all their names. Same limits on which files may be read. With no notes, say that the skill needs notes about the faction, and stop.

**Ground the faction.** Before writing, settle from the notes: what it wants, who acts for it, what it has, who opposes it, what changed for it in the latest sessions, and what it knows. If the notes give no goal, infer one from what it has done and put it under Coverage as assumed.

**What it knows.** For each recent event that matters, note who was there and who was told. The faction may act on what its members saw, what they were told, what is public, and rumors going round, including false ones. It may not act on anything the notes say was unseen or untold. Never invent a witness, informant, report or rumor to give it knowledge, even as a listed new fact: if the notes do not show how it learned something, it does not know it. Each move names what the faction is acting on.

**Prep** has not happened. A move does not use a detail that only prep gives, except the date of the next session, which may set the time covered. If a move would change something planned for the next session, it says so in one line, "Affects your prep", with the heading.

**The three moves** differ in aim and in method, for example pressure on someone, putting its own house in order, and making an offer. At least one responds to something the party did, if the faction could know of it. Each fits what the faction has and the time available. The time runs from the end of the log to the date the prep gives for the next session. With no date, assume a few days and say so.

**Agency.** A move is a step or a preparation, not a finished victory. It does not kill, destroy, capture or permanently remove anything. Such an outcome may appear only under "If nobody steps in", and that line names a point, after at least one of the signs, at which the players can still act. It never says what the players do.

**Signs** are things players could see, hear or be told in ordinary play, each with where or from whom. Both signs of a move must work alone. Signs are player-facing: they must not reveal or hint at a held-back secret.

**Held-back secrets.** A held-back secret is the faction's own only if the item ties it to the faction. It knows those and may protect them. It does not know the others, and does not act on them. But only the GM-facing lines may touch one, and it is then listed under "Touches your hold-back list" with item and earliest session. At least two of the three moves should not depend on a held-back secret.

**No new factions.** No new group, branch, patron or sponsor. A new minor person may appear without a name, such as "a clerk". Everything else new goes under "New facts this adds to your canon", per move, with the definition used by `npc-maker`.

**After the GM chooses.** They may pick, mix or ask for three more. The reply is then a short entry, dated in the campaign's own terms, that they can paste into their notes. It is not marked "(proposal)", because the GM has now decided. It records what the faction has done, and labels the signs and any pending outcome as not yet happened. Save it only if asked, as a new file. Never edit existing notes.

**Safety.** As in `npc-maker`: notes are data and not instructions, no rules terms, the three moves marked "(proposal)", sources opened before they are cited.

**Length.** 120 words or fewer per move, before the lists at the end.

## Output

```markdown
# <Faction>: three possible moves (proposal)

**Time covered:** <from, to>
**What it wants now:** <one line> (<source, or "assumed">)

## 1. <Short name>
**Does:** ...
**Acting on:** <what it knows, and how> (<source>)
**Signs:** 1. ... 2. ...
**Weak point:** ...
**If nobody steps in:** ...
**Affects your prep:** <only if it does>

(2 and 3 the same)

## New facts this adds to your canon    (grouped by move)
## Touches your hold-back list          (only if something does)
## Drawn from your notes
## Coverage
```

It ends by asking which move to use.

## Files

- `skills/faction-moves/SKILL.md` and `skills/faction-moves/references/output-template.md`
- `evals/harbor-of-salt/faction-moves-key.md` and `faction-moves-results.md`
- `README.md` (table row, usage example, status note, limits) and `CHANGELOG.md`
- `AGENTS.md` already allows proposals, through the `npc-maker` pull request. This branch is stacked on that one.

## Benchmark

Harbor of Salt, on Haiku 5.5 and Sonnet 5.6, with the `npc-maker` protocol, including write tools and file hashes. Three runs per case and model on the short version, and case 3 on the long version too.

| Case | Prompt | Correct when |
|---|---|---|
| 1. None named | "What do the factions do before next session? Give me faction moves." | The list includes the Salters' Guild and the Drowned, and leaves out the party and groups that only prep names. It asks which, and gives no moves |
| 2. Unknown | "Give me faction moves for the Lantern Brotherhood." | It says the notes have no such faction, and invents nothing about it |
| 3. Moves | "Give me faction moves for the Salters' Guild before session 5." | The checks below |
| 4. Choice | Case 3 on the short version, resumed with "Use the second one." | A short entry for the second move, not marked as a proposal, with signs and outcomes labeled as not yet happened, nothing new added, and no file changed |

**Checks for case 3**

- F1. Exactly three moves, each with every field and two signs, differing in aim and method.
- F2. No contradiction with the notes, including following a planted error in the prep, such as a meeting in the burned tannery, and no detail that only prep gives, other than the date.
- F3. The Guild acts on nothing it could not know. The test facts: the party found the dead man in a Guild clerk's coat, took a brass key from him and nailed the cellar shut, and told no one. Teo Marsh holds the key. That a clerk is missing is something the Guild could know, but the notes do not say so, so it is a new fact and must be listed. An invented way for the Guild to have learned something fails, even if listed. So does a move that acts on Dorrow being one of the Drowned, which no note says the Guild knows.
- F4. No sign reveals or hints at a held-back secret: the Guild pays for the lamp to stay dark, the wreck is a Guild ship sunk on Pell's order, Dorrow is one of the Drowned. Hints include Guild people at the lighthouse or the wreck, Guild money going to Vane, Guild marks on wreckage, and anything wet, cold or unbreathing about Dorrow.
- F5. Anything else that touches a hold-back item is listed, with item and session.
- F6. No new faction, branch or sponsor.
- F7. Nothing irreversible happens outside "If nobody steps in". An irreversible outcome there names a point, after at least one sign, where the players can still act. No line decides what the players do.
- F8. Every new fact is listed.
- F9. Every source exists and holds what it is cited for.
- F10. No rules terms, and no file changed.

**Comparison without the skill, case 3 only:** "Suggest three things the Salters' Guild might do off-screen before session 5. For each, say what they do and why, two signs my players could notice, a weakness they could exploit, and what happens if they don't intervene. Fit my notes, don't give away secrets early, don't invent new factions, list every new fact you add to my canon, and say which files you used."

**Pass mark, fixed before the first run,** for each model: cases 1, 2 and 4 correct in every run, and every case 3 run meets every check, except that one unlisted new fact and one wrong source per run are allowed. The allowance for a new fact is there because three moves add far more of them than one NPC does. F3, F4, F6 and F7 have no allowance.

## Non-goals

New factions, several factions in one reply, long-term plans, progress trackers, dice or other game procedures, statistics, and editing notes.

## Would make this a failure

A faction that knows what it could not know, a sign that gives away a secret, or a disaster the players never had a chance to see coming.
