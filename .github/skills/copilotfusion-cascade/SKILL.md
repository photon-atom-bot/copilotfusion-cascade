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

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
