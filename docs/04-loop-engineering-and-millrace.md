# Loop engineering and Millrace

Loop engineering is the practice of turning a repeated agentic workflow into a governed system.

LAD is one concrete loop: an agentic software-development process with planning, implementation, QA, remediation, documentation, and closure. Millrace began by automating that loop, but its purpose broadened as the runtime matured.

Millrace treats the workflow as the thing to engineer. A loop is not just a prompt sequence. It has state, stages, queues, evidence, recovery behavior, and rules for when work is actually complete.

That is why the current Millrace architecture separates the work into planes:

- Planning decides what should happen and what would count as progress.
- Execution changes the code, checks it, fixes it, and reports evidence.
- Learning improves the prompts, skills, and operating knowledge around the loop.

For LAD, those planes express a code-development methodology. For Millrace, they are part of a more general runtime pattern. Other sufficiently specified workflows can be modeled as governed loops too.

That separation is the key product shift. LAD explains the original development workflow. Millrace is the framework for making workflows like that durable, inspectable, and recoverable.
