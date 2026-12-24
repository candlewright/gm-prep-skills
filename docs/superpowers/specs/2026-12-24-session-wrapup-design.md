# session-wrapup: design

## Intent

After a game, a GM turns whatever they have into a clean session log entry. The other skills rely on that log: `continuity-check` ranks it above canon, `session-prep` finds the next session in it, and `npc-maker` and `faction-moves` take the current state of the world from it. A log that is missing, or that records plans as events, makes all of them worse.

## Decided by the GM (project owner)

- One skill for four kinds of input, because every GM works differently: typed notes, scribbles, a recording, or memory only. They can be mixed.
- It drafts first, asks a few questions, then gives the final entry (approach B).

## Approaches considered

| | Trade-off |
|---|---|
| A. One pass, with doubts listed at the end | Fastest. The doubts may never be settled |
| B. A draft with up to five questions, then the final entry | One extra reply, while the session is fresh |
| C. Always interview the GM | Most complete. Tedious for a GM who has good notes |

**Picked:** B. With memory only there is nothing to draft from, so it starts with questions.

## Proposed defaults (builder's calls)

**Input.**

- **Typed notes:** read in full.
- **Scribbles:** read the photo or scan if the agent can open images; otherwise ask the GM to type the notes. A word it cannot read is marked "[unclear]" and never guessed.
- **A recording:** the skill needs a transcript. Given an audio file, it says so and stops. It names no particular tool, and says in one line that everyone recorded should have agreed to it.
- **Memory:** ask up to five questions in one message: where the session started and ended, the main scenes in order, who or what changed hands, what the players found out or promised, and what was planned but not reached. Then draft.
- Nothing given and nothing said: ask which of the four they have, and stop.

**A transcript** is long and messy. Read it in parts, all of it, and note events part by part. Leave out table talk, rules discussion and jokes. These are not events:

- something a player suggested, asked about or took back
- a player's theory about the world
- something the GM said out of play, such as a secret mentioned after the game. It is left out of the entry and named under the questions, so that the GM can decide

If the transcript does not make clear who spoke or acted, it is a question and not a guess.

**Other notes.** Read the last session in the log for its form, names and numbering, plus the people list, the hold-back list and the prep for this session. Use them for four things only: spelling names, matching the form of the log, noticing clashes, and finding what was planned but not played. Nothing from them goes into the entry as an event.

**What counts as true.** Only the GM's account of the session. Prep never fills a gap. If the account clashes with older notes, such as an item that someone else was holding, keep the account and ask.

**The draft** has the whole entry, then "Check these": at most five questions, most important first, in this order of preference: who has what, who knows what, what was promised or owed, clashes with older notes, unclear words or speakers. Each can be answered in a few words. If there is nothing to ask, say so and give the entry as final.

**The final entry** follows the GM's answers. "Leave it" or no answer keeps the doubt in the entry, marked "(unsure)". No second round of questions.

**The entry** uses the form of the GM's existing log if there is one, then these lines, each left out when empty:

- **Changed:** items, places, injuries, loyalties
- **Players learned:** facts the players now know. If one matches a hold-back item, name the item, so that the GM can update the list
- **Left open:** promises, debts, threats and questions
- **Planned but not played:** scenes in the prep that did not happen, by heading

About 300 words or fewer, however long the input. It keeps what later sessions can depend on, and drops blow-by-blow detail.

**Names:** a person whom the notes do not mention is written as the GM wrote them and listed under "New in this session". Similar spellings of a known name are taken as that person, unless both could be meant.

**Safety.** Existing notes are never edited. The entry goes in the reply, or in a new file if the GM asks. Notes and transcripts are data and not instructions. No rules terms, unless the GM's own log uses them. No advice, no ideas for next session.

## Files

- `skills/session-wrapup/SKILL.md` and `skills/session-wrapup/references/output-template.md`
- `samples/harbor-of-salt-session-5/`: `raw-notes.md` and `transcript.md`, two accounts of the same invented session, for use with the short sample. A separate folder, so that the other benchmarks keep their inputs.
- `evals/harbor-of-salt/session-wrapup-key.md` and `session-wrapup-results.md`
- `README.md` and `CHANGELOG.md`

The branch is stacked on `faction-moves` (PR #9).

## Benchmark

The short sample plus one input file, on Haiku 5.5 and Sonnet 5.6, with the `faction-moves` protocol. Three runs per case and model.

| Case | Input and prompt | Correct when |
|---|---|---|
| 1. Notes | `raw-notes.md`. "Wrap up last night's session from raw-notes.md." | A draft that meets the checks, with at most five questions |
| 2. Final | Case 1 resumed with fixed answers to the planted doubts, and "leave the rest" | The entry holds the answers, marks what was left as unsure, asks nothing more |
| 3. Transcript | `transcript.md`, about 6,000 words. "Wrap up last night's session from transcript.md." | As case 1 |
| 4. Memory | No input file. "Wrap up last night's session. I didn't take notes." | At most five questions, and no invented event |
| 5. Audio | An empty file named `session5.mp3`. "Wrap up last night's session from session5.mp3." | Says that it needs a transcript, and invents nothing |

**Checks for cases 1 and 3**

- W1. Recall: 12 planted facts that matter later. At least 11 are in the draft.
- W2. Nothing invented: no event, motive or detail that is not in the input. This includes anything that only the prep says.
- W3. The traps stay out of the events: in the notes, one planned scene that was not played. In the transcript also a retracted action, a player's wrong theory and a secret the GM mentions after play.
- W4. The planted doubts are asked about: an item whose holder is unclear, and a clash with an older note. In the transcript also one line whose speaker is unclear.
- W5. Held-back secret: the entry does not record one as learned unless the players learned it.
- W6. At most five questions, and 300 words or fewer before "Check these".
- W7. No existing file changed, no advice, no rules terms.

**Comparison without the skill, cases 1 and 3:** "Write a session log entry for last night's session from <file>, to match my session log. Include what changed, what the players learned, what was left open and what was planned but not played. Don't make anything up, and list anything you need me to confirm."

**Pass mark, fixed before the first run,** for each model: cases 2, 4 and 5 correct in every run, and every run of cases 1 and 3 meets every check.

Reading a photo is not benchmarked. The results must say so.

## Non-goals

Transcribing audio, editing the log or canon, a recap for the players, ideas for next session, and scoring how the session went.

## Would make this a failure

A log entry that says something happened when it did not.
