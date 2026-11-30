---
name: architect
description: "Sketch types, signatures, and module structure before code, then stay in the loop while implementation fills in. Use for $architect, 'architect this', or a non-trivial design."
---

# Architect

Delegation and optional capabilities follow [the Codex runtime contract](../poteto-mode/references/codex-agent-runtime.md).

Before writing code, trace each system the change touches. Sketch two distinct shapes, including the caller's usage, types, signatures, and module boundaries. Choose the one with a single owner for each piece of state and the smallest contract callers need to understand. For a large or contested design, use **arena** and give each viable design the same constraints.

Use **why** when the design changes existing ownership or layering. Implement against the chosen sketch. If workarounds repeat, revisit the design before adding another. Pause for a design checkpoint when the user requests one.
