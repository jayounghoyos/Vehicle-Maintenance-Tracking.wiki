# AI usage

How AI assistants were used on MTS, what was done to keep their output honest, and where it failed.

The team used **Claude Code, Claude Opus and Gemini** across the project, for features, fixes and the tests that came with them.

## How the work was actually done

An assistant was never asked to build a feature from a one-line request. Each task started from what the repository already contained: the files it should copy the pattern from, the rules it must not break, and the decisions it was not allowed to make on its own. The assistant wrote the code; the branch, the commits and the pull request followed the same conventions a person would use.

Decisions that were not the team's to make were pushed back as issues rather than resolved in code. #50, one of the four questions currently waiting on the client, exists because an assistant proposed a behaviour — refusing to delete a schedule that already had history — that nobody had agreed to. It was easier to see that in review than it would have been six weeks later.

## Context engineering

Two artefacts in the repository do this work, and both exist because of mistakes made without them.

**[`AGENTS.md`](https://github.com/jayounghoyos/Vehicle-Maintenance-Tracking/blob/main/AGENTS.md)** holds the conventions an assistant has to follow: every query goes through the tenant repository, permissions are checked on both sides, commits are conventional with a scope, no command that does not exit, no attribution lines. Most of these lines were written after something went wrong once.

**[`docs/ai/prompts/`](https://github.com/jayounghoyos/Vehicle-Maintenance-Tracking/tree/main/docs/ai/prompts)** holds three reusable prompt templates — one for adding an API module, one for a web screen, one for a bug fix — so a task starts from the shape that has already worked rather than from scratch.

### Where it failed, and what it cost

**Stale context produced a confident wrong answer.** An assistant working from a local checkout that had not been fetched reported that a whole module did not exist in `main`, and that a test file it had been told to copy had no precedent anywhere in the repository. Both were false; the branch had been merged days earlier. It asked before inventing a convention, which is what kept the mistake cheap — but nothing in its context told it that its own view might be out of date. Fetching at the start of a session is now part of the workflow.

**A tenant leak passed human review.** A duplicate-name lookup in the schedules module used `.where(...)` on a query builder that already carried the organization condition. `.where` replaces that condition rather than adding to it, so the search read every client's task catalog at once. It was written by an assistant, reviewed by a person, merged, and only caught afterwards. The fix was one word. The lasting change was not the fix: the rule is now stated in `AGENTS.md`, and the test mock no longer accepts `.where` at all, so the same mistake fails the suite instead of shipping.

The second case is the argument for this page. AI output that looks idiomatic is exactly the output a human reviewer skims, so the defence cannot be review alone — it has to be a rule the machine checks.

## Review and quality control

Every branch runs `pnpm check` in CI: formatting, linters, build and tests, the same four commands the team runs locally. Nothing merges red.

Pull requests were reviewed by another member when the change was a feature. Small fixes and documentation were merged by their author without review. This was a deliberate trade for speed, and the tenant leak above came through a reviewed pull request rather than an unreviewed one, so the split is not what let it through.

Unit tests mock their repositories and live beside the code; integration tests use the real database through `test/harness.ts` and cover the fleet workflow, permissions and tenant isolation. Tests written by an assistant were read as carefully as the code, because a test that mocks too permissively passes while the code is wrong — which is precisely what happened with `.where`.

## What is ours

Every line in this repository was reviewed and is owned by the team, whatever wrote it first. Commits carry no AI attribution, not to hide the tooling — this page exists — but because authorship of the decision sits with the person who accepted it.