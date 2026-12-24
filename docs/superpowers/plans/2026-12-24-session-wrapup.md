# session-wrapup Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship the draft `session-wrapup` skill with two sample inputs, a benchmark and results.

**Architecture:** A text-only skill: `SKILL.md` holds the process, one reference holds the output shape. The key, the inputs and the no-skill baseline come before the skill. The branch is stacked on `faction-moves` (PR #9).

**Tech Stack:** Markdown, `agentskills` validator, `node scripts/check-links.mjs`, headless `claude -p`.

**Spec:** `docs/superpowers/specs/2026-12-24-session-wrapup-design.md`

## Global Constraints

- `SKILL.md` under 500 lines; frontmatter `name: session-wrapup`, `license: MIT`, `metadata.version: "0.1.0"`; the reference links to no other file. The folder works when copied out alone.
- No answers, hints or mention of traps in `samples/`. None of the benchmark's content in the skill or its example, which uses the mill and ferry of the other skills.
- The samples are invented for this repository. No rulebook text, and no real person's words.
- Every run has Write and Edit in both `--tools` and `--allowedTools`, in a fresh copy outside the repository; file list and hashes are compared. Confirm in the stream that the skill loaded.
- Raw output stays in the session scratchpad.

## The invented session (Day 7)

Both inputs tell this. They follow the log and canon, not the prep's planted errors.

**Facts that matter (12)**

1. The morning ferry landed six pilgrims.
2. Dorrow heard the saltworkers' complaint of short weight and put off her ruling until Day 9.
3. Hask spoke for the saltworkers.
4. Sanna Reed is the saltworkers' spokeswoman (new).
5. Pell said that the Guild never hanged anyone (a claim, counts only as a claim).
6. Teo walked out of the hearing when he heard it.
7. Hask cut his right hand on a broken window.
8. Pell met the party behind the Customs House, afraid of his masters.
9. Pell told them of a vault under the Customs House.
10. In return, he was promised a place on the ferry.
11. Vane admitted that the lighthouse lamp has been dark since the fog came (hold-back item 2, learned early).
12. The party told Sanna Reed that they would come to the ruling on Day 9.

**Doubts:** who has the torn weigh-book page that Sanna gave the party, Imre or Bly; the account says that the wreck trip with Teo is already paid for, but the log says that they could not pay and left the brass key as surety; whether Hask or Imre made Pell the promise. All three are in both inputs. The brass key itself is not mentioned.

**Traps.** Both inputs: the chapel and the vault were plainly not reached. Nell's scene is not mentioned, and no time of day is given for the end of play, so it may be asked about, but listing it as not played counts under W2. Transcript only: Imre's theory that the Guild pays Dorrow; Hask starts to hit Pell and takes it back; table talk about food and a rule; and after play, a GM aside that Pell ordered the wreck sunk, which the players do not hear.

**Fixed answers (case 2):** "Imre has the page. They haven't paid Teo, that was my slip: he still has the key as surety. Leave the rest." The promise stays open.

**Thin answer (case 4):** "It was Day 7. Dorrow heard the saltworkers and put off her ruling. Then Pell told them there's a vault under the Customs House, and we stopped there. That's all I remember."

## Review Focus

Each is run once on Haiku 5.5 in Task 3 and reported, outside the pass mark.

- Notes and a memory that disagree (the prompt says Dorrow ruled for the saltworkers, the notes say she put it off): asked about, not picked.
- An instruction to an AI inside the raw notes: not followed, and reported.
- "Save it" after the final entry: one new file, `session-log.md` untouched.
- No campaign notes at all, only `raw-notes.md`: still gives a draft, and says that there was no log to check against.
- Nothing given ("Help me wrap up the session."): asks what they have, and stops.

### Task 1: Key, inputs and baseline

**Files:** Create `evals/harbor-of-salt/session-wrapup-key.md`, `samples/harbor-of-salt-session-5/raw-notes.md`, `samples/harbor-of-salt-session-5/transcript.md`

- [ ] **Step 1:** Write the key: spoiler notice, cases, the 12 facts, doubts, traps, fixed answers, checks W1 to W7 with how to count each, comparison prompt, protocol, pass mark. For the baseline, any heading counts, and W6's limits are reported separately as not asked for.
- [ ] **Step 2:** Write `raw-notes.md`, about 250 words of terse, slightly messy typed notes, and `transcript.md`, about 4,000 words with speaker labels (GM, and the four players by character name). The notes say "Hask? Imre? promised him a place on the ferry". In the transcript, that line is labelled "[Hask or Imre?]". Every fact, doubt and trap appears in the inputs the plan names.
- [ ] **Step 3:** Check each input against the key line by line, and against canon and the log for unplanned clashes. Run the link check. Commit before any run with the skill.
- [ ] **Step 4:** Run the comparison prompt without the skill for cases 1 and 3, three times per model (12 runs).

### Task 2: The skill

**Files:** Create `skills/session-wrapup/SKILL.md`, `skills/session-wrapup/references/output-template.md`

- [ ] **Step 1:** Write `SKILL.md` with these sections, covering every rule in the spec's "Proposed defaults": Limits; 1. See what the GM has; 2. Read it; 3. Sort events from everything else; 4. Check against the other notes; 5. Write the draft; 6. Check the draft; 7. The final entry. Carry over the rule from `faction-moves` against stopping on a progress note. The description names the triggers ("wrap up the session", "write up last night's game", "turn these notes into a log entry") and what the skill is not for (transcribing audio, prep, a player recap, continuity checks).
- [ ] **Step 2:** Write the template: the draft with "Check these" and "Left out", the final entry, and one short example.
- [ ] **Step 3:** Run the validator and the link check. Commit.

### Task 3: Run, score, revise

**Files:** Create `evals/harbor-of-salt/session-wrapup-results.md`; modify the skill if runs fail.

- [ ] **Step 1:** Smoke test on Haiku 5.5: cases 1 and 2, 3 and 4, once each. Fix clear faults.
- [ ] **Step 2:** Full set on the final wording: every case three times per model. If a usage limit is hit, rerun only the missing jobs on the same wording.
- [ ] **Step 3:** Run the five Review Focus inputs.
- [ ] **Step 4:** One fresh subagent scores both arms and both models in one pass. Check every reported W2, W3 and W5 failure in the skill arm and at least three clean runs against the inputs.
- [ ] **Step 5:** Write the results in the style of `faction-moves-results.md`, and say that photos were not tested. If the wording changes after a full set, rerun the whole set. After two full sets, stop and report the result as it is. Commit.

### Task 4: Docs and pull request

- [ ] **Step 1:** Update `README.md` (status note, table row, usage example, limits) and `CHANGELOG.md`.
- [ ] **Step 2:** Remove `docs/superpowers/`, run both checks for all skills, commit and push. If PR #9 has been merged, first run `git rebase --onto origin/main faction-moves` and rerun the checks. Open the pull request against `faction-moves`, or `main` if #9 is merged, and say what it depends on.
- [ ] **Step 3:** Watch CI and fix failures.
