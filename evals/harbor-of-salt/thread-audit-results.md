# Harbor of Salt: results for thread-audit

**Spoilers for the benchmark.** This file refers to checks by the codes in [the checklist](thread-audit-key.md).

**Verdict, 2026-12-27: not passed. Close on Sonnet, far from it on Haiku.** The pass mark allows no miss at all. In the last set, Sonnet has one clear miss in 12 runs and five doubtful ones, and Haiku has eight clear ones. On Sonnet, every report of the last three sets had every thread that must be there. No report showed a secret as something that the players know, and no run changed a file.

## Set-up

`claude-sonnet-5-6` and `claude-haiku-5-5` in Claude Code, run headless, a new session for every run, in a fresh copy of the short sample outside this repository. No web tools, no connectors, no memory. The sessions could write and edit files. Prompts as in the checklist.

Before the first set, the skill was tried and corrected on a few single runs, which are not counted. It was then revised twice, after sets 1 and 2. **Set 4 is the skill as it is now.**

**Why there is a set 4:** the final review found that the revisions had put situations of this sample into the instructions, such as a body found in one session and hidden in the next, or something broken that was mended. That gave away answers, so sets 2 and 3 look better than the skill was. General rules replaced those lines, and all cases were run once more. Nothing was tuned after that.

A script compared the files. One model session per case and tested model scored the rest, with the notes and the checklist. The author's session read reported failures and a sample of passing runs. No human scored a run.

## Runs that miss the pass mark

Four cases, three runs each. "Clear" is a miss that the scorer did not mark as doubtful.

| Set | Haiku 5.5, clear | Haiku 5.5, doubtful | Sonnet 5.6, clear | Sonnet 5.6, doubtful |
|---|---|---|---|---|
| 1 | 9 of 12 | 0 | 3 of 12 | 6 |
| 2 | 3 of 12 | 2 | 0 of 12 | 1 |
| 3 | 3 of 12 | 0 | 2 of 12 | 1 |
| **4** | **8 of 12** | 0 | **1 of 12** | 5 |

- **Haiku, set 4:** seven reports list the brass key as a debt and don't ask what it opens. Others say that no prep picks up a thread that it does pick up, list finished acts as open, or credit a character with what the group did.
- **Sonnet, set 4:** one report gives the dead man an earlier session than the one in which they nailed him in. The doubtful ones credit Wren with the group's deal with Teo (three runs), or call the dead man in a clerk's coat "the dead clerk" (two).
- **Sonnet, set 3:** it called the dead man "the dead clerk", and it gave three threads of a session to "the whole group" though one character was away. The checklist allows the second, so that miss was the scorer's mistake. The table still counts it.
- **Haiku, set 3:** one report left out two threads that must be there, Pell's question and the burned tannery. One put a thread at the wrong session. One said that no prep picks up the Drowned.
- **Set 1:** most reports listed the brass key only as a debt, and not the open question of what it opens. Haiku also listed finished acts as open. Since then each thread has a line that says what is still to come.
- **Case 4,** with no log, was right in all 24 runs.

## Without the skill

Cases 1 and 2 with the plain prompt, six runs per model. None met the checks.

- **Haiku:** with the newer session named in the request, all three runs read only that file and left out the six older threads. Without it, one of three listed plans from the prep as open threads.
- **Sonnet:** found the older threads, but listed the mended bell as open in all six runs.

## Limits

- One small sample, with a log of four short sessions and one set of rough notes. A log of thirty sessions has not been tried.
- The wording of the first three versions was tuned on this sample.
- Only Claude Code was tested.
