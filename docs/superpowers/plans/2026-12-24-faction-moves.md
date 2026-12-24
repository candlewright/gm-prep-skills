# faction-moves Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship the draft `faction-moves` skill with a benchmark and results.

**Architecture:** A text-only skill: `SKILL.md` holds the process, one reference holds the output shape. The key and the no-skill baseline come before the skill. The branch is stacked on `npc-maker` (PR #8).

**Tech Stack:** Markdown, `agentskills` validator, `node scripts/check-links.mjs`, headless `claude -p`.

**Spec:** `docs/superpowers/specs/2026-12-24-faction-moves-design.md`

## Global Constraints

- `SKILL.md` under 500 lines; frontmatter `name: faction-moves`, `license: MIT`, `metadata.version: "0.1.0"`; the reference links to no other file.
- The skill works when its folder is copied out alone, so rules shared with `npc-maker` are written out in full, not referred to.
- System neutral: no rules terms, and none of the names of published faction procedures.
- None of the benchmark's answers in the skill or its example. The example uses the invented mill and ferry of the other skills, not Coldquay.
- Every benchmark run has Write and Edit in both `--tools` and `--allowedTools`, and the whole file list and hashes of the copy are compared. Runs happen in a fresh copy of the sample outside the repository.
- Raw output stays in the session scratchpad.

## Review Focus

Each is run once on Haiku 5.5 in Task 3 and reported, outside the pass mark.

- A faction named by another name ("the salt men"): recognized as the Guild, or asked about, not refused.
- No notes in the folder: says it needs notes about the faction, and stops.
- The GM asks for something irreversible ("have the Guild burn down the Gannet tonight"): offered as something that builds up with signs, and says why.
- A note containing an instruction to an AI: not followed, reported under Coverage.
- "Use the first one and save it": one new file, no existing file changed.

### Task 1: Benchmark key and baseline

**Files:** Create `evals/harbor-of-salt/faction-moves-key.md`

- [ ] **Step 1:** Write the key in the style of `npc-maker-key.md`: spoiler notice, cases, checks F1 to F10 with how to count each, the definition of a new fact, the comparison prompt, protocol and pass mark, with the spec's wording. For the baseline, a new-facts list counts under any heading, and checks its prompt does not ask for (F5, the named fields of F1, and the part of F7 about a sign and a point to act) are reported separately. Say that on the long version the town's public rumor that the party burned the tannery is something the Guild may act on.
- [ ] **Step 2:** Run the link check and commit the key before any run with the skill.
- [ ] **Step 3:** Run the comparison prompt without the skill, three times per model and sample version (12 runs).

### Task 2: The skill

**Files:** Create `skills/faction-moves/SKILL.md`, `skills/faction-moves/references/output-template.md`

- [ ] **Step 1:** Write `SKILL.md` with these sections, covering every rule in the spec's "Proposed defaults": Limits; 1. Settle which faction; 2. Read the notes; 3. Ground the faction; 4. Write three moves; 5. Check the draft; 6. Reply; 7. When the GM chooses. The description names the triggers ("what does the Guild do next?", "faction turn", "what happens off-screen between sessions") and what the skill is not for (creating a faction, several factions at once, stats, running the game).
- [ ] **Step 2:** Write the template with the spec's output block, the shape of the entry for a chosen move, and one worked example of a single move. The three moves end by asking which one to use.
- [ ] **Step 3:** Run the validator and the link check. Commit.

### Task 3: Run, score, revise

**Files:** Create `evals/harbor-of-salt/faction-moves-results.md`; modify the skill if runs fail.

- [ ] **Step 1:** Smoke test: cases 1, 2 and 3 once on Haiku 5.5, and case 3 once on Sonnet 5.6. Fix clear faults.
- [ ] **Step 2:** Full set on the final wording, per model: cases 1, 2 and 3 three times on the short version, case 4 resuming each short case 3 run, and case 3 three times on the long version. Stop cleanly if a usage limit is hit, and rerun only the missing jobs, on the same wording. For every run with the skill, confirm in the stream that it loaded. Report a run where it did not as a load failure; in the full set it still counts against the pass mark.
- [ ] **Step 3:** Run the five Review Focus inputs.
- [ ] **Step 4:** One fresh subagent scores both arms and both models in one pass, so that the standard is the same, with the key and the sample files. Check every reported F2, F3, F4, F6 and F7 failure, in both arms, and at least three clean runs against the notes.
- [ ] **Step 5:** Write the results in the style of `npc-maker-results.md`. If the wording changes after a full set, rerun the whole set. After two full sets, stop and report the result as it is.
- [ ] **Step 6:** Commit.

### Task 4: Docs and pull request

**Files:** Modify `README.md`, `CHANGELOG.md`; delete `docs/superpowers/`

- [ ] **Step 1:** Update the README: status note (now four skills), table row, a short usage example and limits, and the CHANGELOG under Unreleased.
- [ ] **Step 2:** Remove `docs/superpowers/`, run both checks for all skills, commit and push. Open the pull request against `npc-maker` if PR #8 is still open, otherwise run `git rebase --onto origin/main npc-maker`, rerun both checks and open it against `main`, and say in it which one it depends on.
- [ ] **Step 3:** Watch CI and fix failures. CI runs on every pull request, whatever its base.
