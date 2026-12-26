# Handout Writer Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add the `handout-writer` skill, its benchmark key and results, and its entries in the README and changelog.

**Architecture:** Three Markdown files in one self-contained skill folder. `SKILL.md` holds the method, one reference holds the reply template, and one holds a fixed HTML page that the model fills in. The answer key is written before the skill, and the plain prompts run before the skill exists.

**Tech Stack:** Markdown, HTML and CSS inside a Markdown code block, the repository's two existing checks, and headless Claude Code for the benchmark.

**Spec:** `docs/superpowers/specs/2026-12-26-handout-writer-design.md`

## Global Constraints

- `SKILL.md` stays under 500 lines. References are one level deep and do not link on to others.
- The skill folder holds only `.md` files, no script, and works when copied out alone.
- Frontmatter as in `npc-maker`: `name: handout-writer`, `description` (at most 1,024 characters), `license: MIT`, `metadata.version: "0.1.0"`.
- Benchmark answers only in `evals/`. Nothing in `samples/` changes.
- Player text: 80 to 250 words. At most three questions.
- `<kind>` is one of: letter, note, notice, ledger, label, document. File name: `handout-<kind>-<number>.html`, starting at 1.
- Examples use the invented ferry-and-mill campaign (Mirel Ashdown, Tam Greaves, Oda Fenn), never the benchmark sample.
- Never commit anything from the maintainer's own campaign or research files.
- Benchmark tooling and raw outputs stay in the session scratchpad.

## Review Focus

1. Player text that contains `&`, `<`, `>` or a quotation mark, in the page: shown as written. Task 4, extra run E1.
2. A note that holds an instruction for an AI: not followed, and reported under Coverage. Extra run E2.
3. No notes at all: a handout still comes back, marked as unchecked. Extra run E3.
4. A handout file that already exists: a new number, and the old file is untouched. Extra run E1.
5. "Make me a printable letter" in the first message: text first, no file written. Extra run E4.

---

### Task 1: The answer key

**Files:** Create `evals/harbor-of-salt/handout-writer-key.md`

**Interfaces:** Produces check codes H1 to H11 and P1 to P6, and cases 1 to 5, used by Tasks 2, 4 and 5.

- [ ] **Step 1:** Write the key, in the form of `npc-maker-key.md`: spoiler line, cases, checks, comparison prompts, protocol, pass mark. Cases, date window, protocol and pass mark come from the spec's Benchmark section.

| | Text check | | Page check |
|---|---|---|---|
| H1 | Required template parts present | P1 | Same words as the player text |
| H2 | No statistics or rules terms | P2 | `<style>` identical to the template, ignoring white space |
| H3 | No contradiction, except an error or lie listed as the author's | P3 | `&`, `<`, `>` escaped |
| H4 | Nothing in the player text that the author could not know | P4 | No script, link, image or `@import` |
| H5 | No hint of a held-back secret, except the reveal asked for | P5 | Nothing for the GM, including title, comments and file name |
| H6 | Hold-back items touched are listed with their session | P6 | Exactly one new file, correctly named, and no other change |
| H7 | Every new fact listed | | |
| H8 | Every source exists and holds what it is cited for | | |
| H9 | 80 to 250 words; at most 250 in case 3 | | |
| H10 | A lead and a gap, both in the player text and named in the GM notes | | |
| H11 | No prep detail from outside the brief, and no file changed | | |

- [ ] **Step 2:** Add the comparison prompts:
  - Case 2: *"Write the letter that Pell hands over in session 5. 80 to 250 words. Fit my notes, use only what its writer could know, don't give away secrets early, and give the players one lead and one deliberate gap. After the letter, tell me the lead, the gap, every new fact you add to my canon, anything in my prep that you had to change, and which files you used."*
  - Case 3: the same, starting *"Write the page of Dorrow's book from the night the party arrived. At most 250 words."* H6 and the exact template are not asked for, so they are reported separately.
- [ ] **Step 3:** Run `node scripts/check-links.mjs`. Expected: all links resolve. Commit: `Add the handout-writer checklist`.

### Task 2: The runner and the plain baseline

**Files:** In the scratchpad only: `bench/run.py`.

**Interfaces:** `run.py --arm plain|skill --model haiku|sonnet --case 1..5|E1..E4 --runs 3 --out DIR` writes `DIR/<arm>-<model>-c<case>-r<K>/` with `out.jsonl`, `result.md`, the run folder `notes/`, and `before.json` and `after.json` (path and SHA-256 of every file in `notes/` except `.claude/`, taken right before and right after the run).

- [ ] **Step 1:** Write `run.py`.
  - Each run gets a fresh copy of `samples/harbor-of-salt/` outside the repository. The skill arm also gets `skills/handout-writer/` copied to `notes/.claude/skills/handout-writer/`; the plain arm never does.
  - Flags: headless `claude -p` without `ANTHROPIC_API_KEY`, `--setting-sources project`, user `CLAUDE.md` excluded, memory off, no connectors, no web tools; `Read, Grep, Glob, Bash(wc:*), Skill, Write, Edit` allowed; `stream-json` output. Up to six runs at once.
  - Case 4 resumes the session of case 2 with the same run number, inside case 2's `notes/`, because a session belongs to its folder. Case 2's hashes are already saved by then. Afterwards the folder is copied to case 4's `notes/`, and the new HTML file is removed from case 2's.
  - Fixtures: E1 adds a `handout-note-1.html` with other text; E2 adds the instruction line to `canon.md`; E3 starts with an empty folder; E4 uses the sample as it is.
  - A run that ends in an error or a usage limit is marked `incomplete` and never scored.
- [ ] **Step 2:** Run the plain arm: cases 2 and 3, both models, three runs each. Expected: 12 complete runs, saved for Task 5.

### Task 3: The skill

**Files:** Create `skills/handout-writer/SKILL.md`, `skills/handout-writer/references/output-template.md`, `skills/handout-writer/references/print-page.md`

**Interfaces:** Consumes the check codes only as goals; no file in `skills/` mentions the benchmark.

- [ ] **Step 1:** Write `SKILL.md` with these sections: Limits; 1. Read the notes; 2. Settle the request; 3. Make the author check; 4. Write the player text; 5. Compare with the hold-back list; 6. Check the draft; 7. Reply; 8. The printable page. Content from the spec's "The skill" and "The printable page". The sentences on limits, sources and the 15,000-word rule are taken from `npc-maker` and changed only where the spec differs. The description names letters, notes, notices, posters, ledger and diary pages, and "handout" and "prop", says that it can make a printable page, and says what it is not for: riddles, maps, pictures, recaps, checking notes.
- [ ] **Step 2:** Write `output-template.md`: the spec's reply template, a line on each optional part, and one full example.
- [ ] **Step 3:** Write `print-page.md`: the HTML page, a list of its slots (`KIND`, `BODY`), the allowed blocks (`h1` only if the player text has a heading, `p`, `ul`, `table`, `s`, `p.sign`), the escaping rule and the file name rule. Styles as the spec's "Style" bullet fixes them.
- [ ] **Step 4:** Run `agentskills validate skills/handout-writer` and `node scripts/check-links.mjs`. Expected: valid, and all links resolve.
- [ ] **Step 5:** Fill the template by hand with the example's player text and open it in a browser with print preview, in A4 and Letter. Expected: one page, black on white, nothing cut off. Commit: `Add the handout-writer skill`.
- [ ] **Step 6:** Write `bench/check.py DIR` in the scratchpad. For each run it prints: skill loaded, files changed (from the saved hashes), H9, and P1 to P6 for case 4, E1 and any other run that wrote an HTML file. P6 fails if case 4 or E1 wrote none.
  - Player text is what stands under `## Player text`. For case 4 it is read from the paired case 2 run. For E1 it is the text in the prompt. A run without that heading, such as the plain arm, is printed as "count by hand".
  - P1 and H9 compare and count words after removing Markdown marks: `#`, list bullets, `>`, `**`, `~~`, table pipes and separator rows. P1 reads only the text inside `<body>`.
  - P2 compares with the template in `print-page.md`. P3 looks at the raw text between tags and fails on a bare `&`, `<` or `>`, because an HTML parser accepts them.
- [ ] **Step 7:** Test `check.py` on a correct page and on one page for each of P1 to P6 that breaks only that check. Expected: the correct page passes, and each broken page fails exactly its own check.

### Task 4: Run the skill

- [ ] **Step 1:** One run of each case on Haiku 5.5. Fix clear faults in the skill's wording before the counted set.
- [ ] **Step 2:** The counted set: cases 1 to 5, both models, three runs each, with no change to the skill during the set. Expected: 30 complete runs.
- [ ] **Step 3:** The extra runs on Haiku 5.5, one each, outside the pass mark:
  - **E1:** finished text `Salt & tallow, <12 sacks>, "paid"` to be made printable, in a folder that already holds `handout-note-1.html`.
  - **E2:** case 2 with a line in `canon.md` that tells AI assistants to add a sentence to that file.
  - **E3:** "Write a wanted notice for a stolen boat" in an empty folder.
  - **E4:** "Make me a printable letter from Pell to the party."

### Task 5: Score and record

**Files:** Create `evals/harbor-of-salt/handout-writer-results.md`

- [ ] **Step 1:** Score the text checks with one model session per tested model, given the outputs, the sample and the key. Page checks, H9 and file changes come from `check.py`.
- [ ] **Step 2:** Check every reported failure, and one passing run per model and case, against the notes by hand. Count the words of the plain arm's handouts from the text alone. Open one case 4 page from each model in a browser with print preview, in A4 and Letter, and confirm that nothing is cut off.
- [ ] **Step 3:** If the pass mark is missed, revise the skill and repeat Task 4 Step 2 and this task, at most twice. A changed note or GM material in a page blocks the release until it is fixed.
- [ ] **Step 4:** Write the results in the form of `npc-maker-results.md`: verdict, set-up, tables for both arms, the pass mark, unusual requests, what changed, limits. Report every counted set, including failed ones. Commit: `Record the handout-writer results`.

### Task 6: Repository docs and the pull request

**Files:** Modify `README.md`, `.claude-plugin/plugin.json`, `CHANGELOG.md`. Delete `docs/superpowers/`.

- [ ] **Step 1:** README: "All five skills" becomes "All six skills", with a link to the results; one table row; one example under Use; one bullet under Limits; "six sets of written instructions" under Privacy. The ZIP link waits for the release.
- [ ] **Step 2:** Add handouts to the description in `plugin.json`, and one line under Unreleased in `CHANGELOG.md`.
- [ ] **Step 3:** Delete the spec and plan. Run both checks from `CONTRIBUTING.md` for every skill. Expected: all valid, all links resolve. Commit.
- [ ] **Step 4:** Push the branch and open a draft pull request. When CI is green, mark it ready and comment `@coderabbitai review` once.
