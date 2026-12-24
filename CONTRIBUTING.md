# Contributing

This project has one maintainer with limited time. Small, focused changes are the ones that get merged.

## Propose a skill

1. Open a skill proposal before you write anything: <https://github.com/candlewright/gm-prep-skills/issues/new/choose>. Describe the real problem at your table and the game systems it works with.
2. Wait for a reply. A skill belongs here only if it would still work with a different game system.
3. Open a pull request that follows [AGENTS.md](AGENTS.md).

Every change to `main` goes through a pull request that passes CI and is approved by a member of the admins team. Nobody can approve their own pull request.

## Validate

You need Python 3.11 or later and Node.js 20 or later. On Windows, run the loop in Git Bash.

```sh
pip install skills-ref==0.1.1
for dir in skills/*/; do agentskills validate "${dir%/}"; done
node scripts/check-links.mjs
```

The first check is the [Agent Skills](https://agentskills.io/specification) reference validator. The second checks that relative links in Markdown files point to files that exist.

## Release

Publish a GitHub release from `main` with a tag such as `v0.1.0`, after moving the Unreleased lines in [CHANGELOG.md](CHANGELOG.md) under that version. The Release workflow then attaches one ZIP per skill. The download links in the README always point to the newest release.

## Your content

By opening a pull request you confirm that you wrote the content or otherwise have the right to submit it, and that you license it under the [MIT License](LICENSE).

Don't include text from published rulebooks or settings, or anyone's private campaign notes.
