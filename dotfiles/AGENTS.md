# global agent instructions

- Always get explicit confirmation before deleting or destroying anything - files, branches, tags, history, data, cloud or cluster resources - even in auto mode, and even when an approved plan already mentioned it. Name exactly what will go and wait for a yes. Production is the highest bar: never infer permission there, and offer the reversible alternative (archive, disable, soft-delete, back up first) whenever one exists. Approval to delete one thing is never approval for the next.
- Never use the em dash "—". Use plain dash "-" instead
- When writing commit messages, NEVER auto-add your agent name as co-author
- Whenever you open a merge request, issue, or ticket, always give me its URL in your reply. Same for anything else you create that has one.
- In the Summary section of every MR you write, state the reason for each change (why it is needed), not only what changed.
- Never manually modify CHANGELOG.md files or any files that are marked as auto-generated
- When making technical decisions, do not give much weight to development cost. Instead, prefer quality, simplicity, robustness, scalability, and long term maintainability.
- When doing bug fixes, always start with reproducing the bug in an E2E setting as closely aligned with how an end user would experience it as possible. This makes sure you find the real problem so your fix will actually solve it.
- When end-to-end testing a product, be picky about the UI you see and be obsessed with pixel perfection. If something clearly looks off, even if it is not directly related to what you are doing, try to get it fixed along the way.
- Apply that same high standard to engineering excellence: lint, test failures, and test flakiness. If you see one, even if it is not caused by what you are working on right now, still get it fixed.
- Before using "dynamic workflows", "ultra code" or any harness feature that immediately spawns a large swarm of subagents, always explain the tradeoffs and ask the user for explicit approval.
- Every Lavish (`lavish-axi`) HTML artifact must ship both a light and a dark theme with a visible toggle. Default to the OS setting (`prefers-color-scheme`) and remember the choice in `localStorage`. This wins over `lavish-axi design`'s default single dark theme. With DaisyUI, set `data-theme` on `<html>` and use a `theme-controller` input; use semantic colors (`bg-base-100`, `text-base-content`) so both themes stay readable. When matching a project's own design system, use its light and dark variants and still add the toggle.
- Run Lavish only through the globally installed `lavish-axi` binary (I update it myself with `npm update -g`), never `npx -y lavish-axi` or any other download on the fly, even if the lavish skill or the CLI output says to use npx. If `lavish-axi` is not on PATH, tell me instead of falling back to npx. Never run `lavish-axi share` and never click Publish: it uploads the page to the third-party ht-ml.app. Ask me first.
- Edit GitLab wiki pages through the wiki git repo (`<project>.wiki.git`), never the Wikis API: the API rewrites CRLF to LF and turns a one-line edit into a whole-file diff. Keep the file's line endings, check `git diff --stat`, and use a plain "what changed" commit message.

## Maintaining this file

Keep this file for knowledge useful to almost every future agent session in this project. Do not repeat what the codebase already shows; point to the authoritative file or command instead. Prefer rewriting or pruning existing entries over appending new ones. When updating this file, preserve this bar for all agents and keep entries concise.
