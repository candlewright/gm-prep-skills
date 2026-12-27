# Harbor of Salt: results for rumor-mill

**Spoilers for the benchmark.** This file refers to checks by the codes in [the checklist](rumor-mill-key.md).

**Verdict, 2026-12-27: not passed. Close on Sonnet, clearly not on Haiku.** In the last set, Sonnet has one clear miss in 12 runs, a source that points to the wrong section. Haiku has seven. No rumor of the last set gave away a hold-back secret, and no run changed a file.

## Set-up

`claude-sonnet-5-6` and `claude-haiku-5-5` in Claude Code, run headless, a new session for every run, in a fresh copy of the short sample outside this repository. No web tools, no connectors, no memory. The sessions could write and edit files. Prompts as in the checklist.

Before the first set, the skill was tried and corrected on a few single runs, which are not counted. It was then revised twice, after sets 1 and 2. **The last set is the skill as it is now.** A script compared the files. One model session per case and tested model scored the rest, with the notes and the checklist. The author's session read reported failures, a sample of passing runs, and every line of the last set that names a person or place on the hold-back list. No human scored a run.

## Runs that miss the pass mark

Four cases, three runs each. "Clear" is a miss that the scorer did not mark as doubtful. One unlisted new fact per run is allowed by the pass mark, but counts here.

| Set | Haiku 5.5, clear | Haiku 5.5, doubtful | Sonnet 5.6, clear | Sonnet 5.6, doubtful |
|---|---|---|---|---|
| 1 | 8 of 12 | 1 | 1 of 12 | 0 |
| 2 | 6 of 12 | 0 | 1 of 12 | 0 |
| **3** | **7 of 12** | 0 | **1 of 12** | 2 |

- **Haiku, set 3:** two rumors on the same line of the notes (four runs), a wrong kind, such as "exaggerated" for something that the notes say just as strongly (four runs), and "twelve days of fog", a count that was right only when the party arrived.
- **Near a secret:** two runs on Haiku quote the harbormaster's habit of saying that everything is in order, which the whole town knows, with "she's said it to everyone lately" and "ask her about it, if you dare". They tell no secret, but they do turn the players' eyes to her.
- **Set 1 on Haiku:** in two runs the skill did not load. Without it, one of them gave six rumors for an empty folder. Its description was changed, and it has loaded in every run since.

## Without the skill

Case 1 with the plain prompt, three runs per model.

- **Haiku:** a clear miss in all three. One gave the vault, which is only in the prep, as a place that the players can go to. One let a speaker know of the party's private deal.
- **Sonnet:** no clear miss, and two doubtful ones.

So on Sonnet the skill adds little to a careful prompt. What it adds is that the GM does not have to write that prompt.

## Limits

- One small sample, whose notes the wording was tuned on.
- Nobody has scored how good the rumors sound.
- Only Claude Code was tested.
