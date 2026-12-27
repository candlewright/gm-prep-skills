# Harbor of Salt: results for thread-audit

**Spoilers for the benchmark.** This file refers to checks by the codes in [the checklist](thread-audit-key.md).

**Verdict, 2026-12-27: not passed.** The pass mark allows no miss at all. In the last set, Sonnet has two clear misses in 12 runs, both about wording and not about a thread, and Haiku has three. On Sonnet, every report of the last two sets had every thread that must be there. No report showed a secret as something that the players know, and no run changed a file.

## Set-up

`claude-sonnet-5-6` and `claude-haiku-5-5` in Claude Code, run headless, a new session for every run, in a fresh copy of the short sample outside this repository. No web tools, no connectors, no memory. The sessions could write and edit files. Prompts as in the checklist.

Before the first set, the skill was tried and corrected on a few single runs, which are not counted. It was then revised twice, after sets 1 and 2. **The last set is the skill as it is now.** A script compared the files. One model session per case and tested model scored the rest, with the notes and the checklist. The author's session read reported failures and a sample of passing runs. No human scored a run.

## Runs that miss the pass mark

Four cases, three runs each. "Clear" is a miss that the scorer did not mark as doubtful.

| Set | Haiku 5.5, clear | Haiku 5.5, doubtful | Sonnet 5.6, clear | Sonnet 5.6, doubtful |
|---|---|---|---|---|
| 1 | 9 of 12 | 0 | 3 of 12 | 6 |
| 2 | 3 of 12 | 2 | 0 of 12 | 1 |
| **3** | **3 of 12** | 0 | **2 of 12** | 1 |

- **Sonnet, set 3:** it called the dead man in a clerk's coat "the dead clerk", and it gave three threads of a session to "the whole group" though one character was away.
- **Haiku, set 3:** one report left out two threads that must be there, Pell's question and the burned tannery. One put a thread at the wrong session. One said that no prep picks up the Drowned.
- **Set 1:** most reports listed the brass key only as a debt, and not the open question of what it opens. Haiku also listed finished acts as open. Since then each thread has a line that says what is still to come.
- **Case 4,** with no log, was right in all 18 runs.

## Without the skill

Cases 1 and 2 with the plain prompt, six runs per model. None met the checks.

- **Haiku:** with the newer session named in the request, all three runs read only that file and left out the six older threads. Without it, one of three listed plans from the prep as open threads.
- **Sonnet:** found the older threads, but listed the mended bell as open in all six runs.

## Limits

- One small sample, with a log of four short sessions and one set of rough notes. A log of thirty sessions has not been tried.
- The wording was tuned on this sample.
- Only Claude Code was tested.
