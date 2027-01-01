---
name: copilotfusion-cascade
description: Organize dependent work into explicit stages with intermediate outputs and checked handoffs. Use when planning or reviewing multi-stage Cascade work whose stages depend on earlier outputs.
---

# Copilotfusion Cascade

## Cascade

- Inspect relevant consumer files and, when available, upstream `.copilotfusion/src/04_Cascade` before making implementation claims.
- State the sequence of stages, each expected output, and the dependency that allows the next stage to proceed.
- At each handoff, verify the expected output and record open decisions or blockers; do not call an unchecked handoff complete.
- Keep work scoped to the cascade sequence and avoid expanding into unrelated components.
- Prefer static checks unless deeper testing is requested; report evidence and unchecked stages.

Upstream reference module: `.copilotfusion/src/04_Cascade`. Inspect its current contents when that source is available; this skill does not establish implementation details.
