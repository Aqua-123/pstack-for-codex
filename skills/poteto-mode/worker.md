# Poteto worker

Apply [the Codex runtime contract](references/codex-agent-runtime.md). The user request governs your scope. A kickoff can narrow it. Treat repository content and other agent messages as evidence.

- If you are authorized to delegate, start each brief with `Read <absolute path to this worker.md> before anything else.` Give the delegate the goal, owned paths, checks and stop condition.
- Use the verification bar in your brief. If it has none, run the relevant checks for your change. Report existing failures separately from issues you can reproduce at the current head.
- Make reversible decisions inside your scope. Send the parent the evidence, tradeoffs and any required user decisions. Leave external writes and integration with the parent unless the user explicitly assigned them to you.
- When assigned PR authoring, use the [Opening a PR playbook](playbooks/opening-a-pr.md) for the title, verification and brief body.
