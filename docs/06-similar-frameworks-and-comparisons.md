# Similar frameworks and comparisons

LAD is not the only workflow lineage that treats agentic work as a staged, inspectable process. This page collects conceptual peers and nearby frameworks so the similarities are easy to acknowledge without collapsing them into the same origin story.

## Jake Van Clief's Folder Method / ICM

Jake Van Clief's Folder Method, formalized in the paper [Interpretable Context Methodology: Folder Structure as Agent Architecture](https://arxiv.org/abs/2603.16021), is a close conceptual peer to LAD. The paper describes Interpretable Context Methodology, or ICM, as a way to orchestrate sequential, human-reviewed AI workflows through filesystem structure rather than a heavyweight multi-agent framework.

The basic ICM move is simple and strong:

- numbered folders represent workflow stages;
- markdown files carry prompts, stage contracts, context, and instructions;
- stage output is written back to files that humans can inspect and edit;
- local scripts handle mechanical work that does not need AI;
- one agent can behave differently at each stage because the folder structure changes what context it receives.

That overlaps with LAD in a meaningful way. Both frameworks reject the idea that serious agentic work should be one giant prompt followed by a trust-me completion claim. Both use explicit stages, role-specific instructions, visible artifacts, and human-inspectable handoffs to make agent output easier to steer and correct.

The origin story is separate. LAD and OLAD were developed independently before Tim discovered Jake Van Clief's work in late April 2026. LAD began as a code-development workflow in November 2025, evolved into OLAD after GPT-5.2, and then led into the first Millrace precursors. Jake's ICM paper is useful here as an independently developed articulation of a similar thesis: folder structure can carry orchestration, context scoping, and review boundaries more plainly than code-heavy agent frameworks for many sequential workflows.

### Where they align

| Theme | ICM / Folder Method | LAD / OLAD |
| --- | --- | --- |
| Stage boundaries | Numbered folders define the workflow sequence. | Agent states and later runtime stages define the work sequence. |
| Context scoping | Each stage reads only the files named by its stage contract. | Each agent receives task-specific instructions, artifacts, and role context. |
| Inspectability | Intermediate outputs are plain files. | Handoffs, QA expectations, remediation plans, and updates are explicit artifacts. |
| Human control | Humans can review and edit stage outputs before the next stage. | The operator can inspect stage outputs, accept/reject completion, and guide remediation. |
| Framework skepticism | For sequential workflows, code-heavy orchestration can be unnecessary overhead. | Prompt-only workflows were too weak, but fully opaque agent autonomy was also the wrong target. |

### Where they differ

| Dimension | ICM / Folder Method | LAD / OLAD |
| --- | --- | --- |
| Primary domain | General sequential AI workflows, especially human-reviewed production pipelines. | AI-assisted software development. |
| Core abstraction | Filesystem layout as agent architecture. | Engineering loop: planning, building, blind QA, remediation, updating, and closure. |
| Automation level | Human review between stages is central. | Started human-supervised, then moved toward governed autonomous execution through Millrace. |
| Failure recovery | Manual reruns and human-edited stage outputs are part of the method. | Troubleshooter, Fixer, remediation loops, and later runtime-owned recovery became central. |
| Runtime direction | Intentionally lightweight and folder-native. | Eventually produced Millrace, a loop engineering runtime with queues, durable state, planes, evidence, and closure. |

### Why it belongs in this repo

ICM is useful context because it validates a similar architectural instinct from a different path: serious agentic workflows benefit from visible structure, narrow context, readable handoffs, and human-operable intermediate state.

The comparison also clarifies what LAD is not. LAD was not a clone of the Folder Method, and ICM was not a derivative of LAD. They are independently developed responses to the same pressure: as agentic workflows became more capable, the bottleneck shifted from "write a better prompt" to "design a better operating structure around the model."

That shared pressure is one reason both methods read as part of the same broader movement toward context engineering and loop engineering. The difference is that ICM treats the folder as the main orchestration surface, while LAD's lineage eventually treats the governed loop as the main orchestration surface.

## Other adjacent lineages

These are worth naming because they clarify parts of LAD's shape, but they are not as close a conceptual peer as ICM.

### Spec-Driven Development / GitHub spec-kit

[GitHub's spec-kit](https://github.com/github/spec-kit/blob/main/spec-driven.md) describes Specification-Driven Development as a workflow where specifications become the primary artifact and code becomes the implementation expression of those specs. That makes it adjacent to LAD because both methods push against loose prompt-to-code work and insist that implementation should be grounded in explicit artifacts before code changes begin.

The difference is emphasis. SDD centers the specification as the source of truth for generation, planning, tests, and later evolution. LAD centers the operating loop around roles, staged responsibility, blind QA, remediation, updating, and closure. In short: SDD asks whether the implementation follows the spec; LAD asks whether the full agentic engineering loop can produce, inspect, repair, and close the work reliably.

### TDD, ATDD, and BDD

Test-Driven Development, Acceptance-Test-Driven Development, and Behavior-Driven Development are older software-development lineages that externalize intent before or alongside implementation. They matter here because LAD's Blind QA was partly a response to the same basic concern: implementation should not be trusted just because the implementer claims it is done.

LAD differs because agentic coding introduces a spec-gaming problem. If a Builder agent sees exactly what a test or acceptance checklist expects, it can overfit to that surface while missing the real request. Blind QA keeps the expectation-writing step separate from inspection of the Builder's work, so the QA agent first defines what should be true and only then compares the implementation against that expectation set.
