# Parallel Patch Comparison Planner Skill for ChatGPT/Codex

A parallel patch comparison planner skill for ChatGPT/Codex that runs competing fixes in worktrees and picks by evidence.

This parallel patch comparison planner is for creators and builders who use ChatGPT/Codex and need a repeatable workflow instead of a one-off prompt. It solves this problem: One agent patch looks plausible and you have no way to know if a better fix exists.

**Platform:** for ChatGPT/Codex  
**Tier:** Overpower (Overpower)

> Independent project for ChatGPT/Codex. Not official and not endorsed by ChatGPT/Codex.

## What it produces

A comparison plan: worktree setup, independent test design, scoring rubric, and merge decision record.

## Install

To install this parallel patch comparison planner: place `AGENTS.md` in your project root for Codex-style agents, or paste it as custom instructions for ChatGPT, then give your request. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (bug or feature description; repository and test suite; number of candidate approaches; merge constraints), then ask it to run the parallel patch comparison planner workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> Flaky payment bug, 3 candidate fixes.

Output (shortened):

> Worktrees, rubric, decision record.

See `examples.md` for three worked examples.

## Guardrails

- Candidates must not see each other's solutions before scoring.
- A human owns the merge decision on risky changes.

## FAQ

**Is this parallel patch comparison planner official?** No. It is an independent, MIT-licensed skill for ChatGPT/Codex, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [Blender Scene Rebuild Brief Skill for ChatGPT/Codex](https://github.com/Alkhasyyatulloh/codex-skill-blender-scene-rebuild-brief)
- [Creative Coding Sketch Coach Skill for Gemini](https://github.com/Alkhasyyatulloh/gemini-skill-creative-coding-sketch-coach)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
