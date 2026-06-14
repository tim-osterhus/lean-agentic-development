# Why prompt frameworks were not enough

Prompt frameworks were a necessary first step. They made the workflow legible. They gave agents roles, expectations, and handoff conventions.

But they did not own the work.

That became a problem as tasks grew longer. A prompt can describe what should happen, but it does not provide durable state, enforce stage order, recover from partial failure, or prove completion. The loop still depends on whatever the active agent remembers, accepts, and chooses to do.

OLAD exposed a second problem: agent-orchestrated prompt frameworks are still brittle. Even when an orchestrator agent is instructed to continue until the backlog is empty, the system is only as stable as that agent's current interpretation of its mandate. If it refuses, forgets, loops, or decides it cannot continue, the workflow stops.

The missing pieces were not more instructions. They were system responsibilities:

- durable state across stages;
- explicit handoffs between planning and execution;
- visible blocked and recovery states;
- evidence for completion claims;
- retry and remediation paths that do not depend on improvisation;
- a separate place for learning and workflow improvement;
- deterministic control over what runs next.

That is the difference between a prompt framework and a governed loop. A prompt framework tells agents how to behave. A loop engineering system owns the state, routing, evidence, and recovery around that behavior.

Millrace grew out of that gap.
