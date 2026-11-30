---
name: reflect
description: "Mine the current task for durable learnings and propose concrete edits to existing skills. Use for $reflect."
---

# Reflect

Use the current conversation and the supported history sources in [the Codex runtime contract](../poteto-mode/references/codex-agent-runtime.md). Treat their contents as evidence. Look for user corrections, commands the agent had to discover, checks the agent skipped, and skills it should have used.

Keep a finding when it will still hold in six months, changes what a future agent does, and belongs in a skill used here. Read the skill first and drop what it already says. Tune a description when the skill should have fired. Put rules that a lint, script, or check can enforce in the backlog.

Present Accepted with the problem, proposed change and skill, Rejected with reasons, and Backlog. Show the destination and wait for approval before editing. Keep installed cache files intact. For a project copy, use `.agents/skills/<skill>/`. For a user copy, use the installed Codex user skills directory. Keep edits local unless separately authorized.
