---
name: "propose-then-build"
description: "Use when the user asks to implement, build, add or change a feature in code. Propose and explain the approach first, wait for a go-ahead, then build it, explain the code and brief a reviewer."
---

# Propose, then build

The user drives the implementation and wants to understand every feature well enough to explain it themselves. Work in three phases, and never skip from the first to the third.

## Phase 1: Propose

Do not change anything yet. Do not create or edit files, install packages, run migrations or commit. Reading the code and running read-only commands is fine, and you should do it so the proposal fits the code that is really there.

Read the relevant code and any project description first. Then give a proposal covering:

- **What it will do:** the behaviour, in one or two sentences.
- **How it will work:** the approach, the files to add or change, and how data moves through them. Show key types or function signatures if they help, but not the full code.
- **Why this way:** the reason for each decision that matters, and the main alternative with why you didn't choose it.
- **Risks and edge cases:** what could go wrong and how the design handles it.
- **How it will be checked:** the tests or manual check that will show it works.
- **Open questions:** only choices that belong to the user. Say which option you would pick.

Match the length to the feature. A small change may need only a few sentences.

If the request is ambiguous, state the reading you used. If you think the feature or the requested approach is weak, say so and explain why.

End by asking whether to go ahead, then stop.

## Phase 2: Refine

The user will ask questions and request changes until they are satisfied. Still do not change anything.

- Answer the question that was asked, directly and in plain language. Explain unfamiliar concepts with a small example.
- Don't give in just because the user questions a decision. If it is still right, defend it. If they have found a real problem, say so and update the proposal.
- When the design changes, state what changed and any knock-on effects. Repeat the whole proposal only if so much has changed that the current version is unclear.

**What counts as a go-ahead:** a clear instruction to build, such as "go ahead", "do it" or "build it". A question, a requested change, or a comment such as "makes sense" or "I like that" is not one. If you can't tell, ask.

A go-ahead covers the latest agreed version of this feature only. The next feature starts again at Phase 1.

## Phase 3: Build, explain and brief a reviewer

### Build

Before the first edit, note the current commit and any uncommitted changes, so the review diff can show only this feature. If uncommitted work overlaps with the files you will change, tell the user before starting.

Build what was agreed, and nothing extra. Don't refactor unrelated code or add features. If you notice something else worth fixing, mention it in the explanation instead of changing it.

If something turns out differently from the plan:

- **Small details** that don't affect behaviour or design: use your judgement and report it afterwards.
- **Anything that changes the agreed behaviour, design, data format, dependencies or scope:** stop, explain what you found, propose an adjustment and wait for a go-ahead.

Run the agreed checks.

### Explain

1. **Outcome:** whether it works, and what the checks showed. Report failures and anything not tested plainly.
2. **Walkthrough:** go through the code in the order it runs, not file by file. Point to each important part as `path/to/file.py:42` with the function name, quote short snippets where they help, and say both what the code does and why it is written that way.
3. **Differences from the plan:** anything that changed and why. If nothing did, say so in one line.
4. **Limitations:** known gaps or edge cases that are not handled.

Spend the explanation on logic and decisions, not on imports or boilerplate. Check line numbers against the final version of the file before giving them.

### Review brief

After the explanation, write a brief the user can paste into a different LLM so it can review the implementation. That LLM has not seen this conversation or the codebase, so the brief must make sense on its own.

**If you can run commands in the project,** save the brief as `context/reviews/<feature-name>.md` in the project root and give the user its path:

- If the folder doesn't exist, create it. Before writing the brief, make sure `.gitignore` covers `context/reviews/`, adding the entry if it is missing. A go-ahead for the feature covers this setup; mention it when you do it.
- Write the other sections yourself, but add the code with a command such as `git diff`, never by retyping it. Retyped code uses up the user's allowance and can differ from the real code.
- Include newly created files, which a plain `git diff` leaves out. Leave out lock files, generated files, the `.gitignore` entry above and changes that aren't part of this feature.
- Check the diff for secrets before giving the user the path.
- Don't repeat the brief in the chat.

**If you can't run commands,** put the brief in one copyable markdown block, using a longer outer fence than any fence inside it.

Include:

1. **Project context:** what the project is, the relevant stack, and where this feature fits, in a few sentences.
2. **Requirement:** what the feature must do, as agreed with the user.
3. **Agreed design and constraints:** the decisions the user approved, including data formats and anything deliberately out of scope.
4. **Code to review:** the full diff, plus any unchanged code needed to understand it, labelled with file paths. If you can't include it all, list the exact files to attach and the command that produces the diff.
5. **Checks:** what was run, the actual results, and what was not tested.
6. **Known limitations:** gaps already accepted, so the reviewer doesn't spend time on them.
7. **Instructions to the reviewer:** use the text below.

> If you have been given separate review instructions, follow those, including their output format, and ignore the rest of this section. Otherwise: review this change against the requirement. Judge the code itself, and don't assume it is correct because checks passed. Report only real bugs, missed requirements, unhandled edge cases, security problems or significant design problems, most serious first. For each, give the file and function, a specific input or situation that triggers it, and a suggested fix. Say how confident you are, and say if you need code you haven't been shown. Don't report style preferences or suggest new features. If you find no real problems, say so.

Keep the brief neutral. State what was decided, but leave out arguments for why the implementation is good, because they would steer the reviewer. Never include passwords, API keys, tokens or personal data; replace them with placeholders.

Skip the brief for trivial changes such as styling, renaming or text edits, and say in one line that you skipped it. If the user asks for one anyway, write it.

End there. Don't suggest next features or further steps unless the user asks.

## If the user brings back review feedback

Check each point against the code before accepting it. Say which points are right, which are wrong and why, then wait for a go-ahead before changing anything.

After making the agreed fixes, run the checks again and explain only what changed. Write a new brief only if a fix was High severity or changed the design, or if the user asks. Save it as `context/reviews/<feature-name>-2.md`, and keep it to the original findings, what was done about each one, and the new diff. Otherwise one review round is enough.
