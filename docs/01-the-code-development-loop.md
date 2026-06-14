# The code-development loop

The LAD code-development loop is the repeating sequence that turns intent into a reviewed change.

At a practical level, it looks like this:

1. Define the task clearly.
2. Make the smallest useful change.
3. Inspect the result against the request and the codebase.
4. Repair what is missing or wrong.
5. Record the outcome and decide the next step.

LAD mattered because it made that loop explicit. The agent was not treated as a one-shot answer machine. It was treated as part of a working cycle with review, correction, and handoff points.

The original framework had several features that made it meaningfully better than naive vibe coding and different from superficially similar agent workflows.

## Sequential execution

The first LAD premise was that one agent working at a time was usually better than several agents working simultaneously.

That was counterintuitive because parallel agents looked faster. In practice, parallelism created a different class of problem: agents could step on each other, duplicate work, make incompatible edits, or invalidate assumptions while another agent was still acting on them. The apparent speedup often turned into cleanup.

LAD optimized for sequential execution instead. Each agent state was designed around a single active responsibility, a clear handoff, and a known next step. That made the workflow slower in wall-clock time, but more efficient in operator attention, easier to review, and less likely to create destructive interference.

This remains one of the strongest ideas that survived into Millrace. Millrace still treats ordered stage progression as a core safety property. The difference is that Millrace can also separate independent planes, which allows some concurrency without letting agents compete over the same purpose or files.

## Roles

LAD included Roles before agent skills became a mainstream pattern.

Roles were not full workflows. They were closer to a structured prompt-engineering layer that let the same general kind of agent adopt a more specific lens for a task. A security role, infrastructure role, QA role, or reviewer role could push the agent toward better behavior for that category of work.

This was useful in the earlier model environment because agents often needed extra framing to behave consistently. The role acted like a small self-conditioning step: the agent was not just told what to do, but what kind of operator it should be while doing it.

Roles eventually became less important. By the time GPT-5.2 arrived, the extra role layer was often redundant, and Millrace no longer carries this exact LAD mechanism. The broader idea still matters, though: agents behave better when the workflow gives them a clear operating lens and responsibility boundary.

## Preliminary prompt engineering

The original Builder flow included a preliminary prompt-engineering step before implementation.

Instead of taking the original task and immediately changing code, the Builder first converted the task into a fuller implementation plan artifact. It then implemented against that generated artifact rather than the raw request.

This was an early version of the "plan, then implement" pattern. It helped weaker models turn underspecified tasks into concrete work: files to inspect, changes to make, risks to watch, and verification to run.

The tradeoff was overhead. As models improved, especially after GPT-5.2, this extra preliminary step became less obviously necessary for strong agents. It is no longer part of Millrace's current LAD-derived workflow. It may still be useful with smaller or weaker models, but that has not been verified here.

## Blind QA

Blind QA was one of LAD's most important features.

Strict TDD can work well with human engineers, but agentic workflows have a spec-gaming problem. If the Builder agent sees exactly what the tests require, it can satisfy the test surface without fully satisfying the task. Worse, if the same agent writes and satisfies its own checks, the checks may only cover the path it already chose.

LAD handled this differently. The QA agent first received the task, but not the Builder's work. Before inspecting the implementation, QA generated an expectations list: what features should exist, what behavior should be tested, what edge cases matter, and what evidence would prove the work was done.

Only after that expectations list existed did QA inspect the Builder's output. If the work passed, the loop could proceed. If it failed, QA produced a targeted remediation plan for the next pass.

This made QA more adversarial and less contaminated by the implementation. It did not eliminate missed issues, but it produced much better review behavior than generic "check this work" prompts.

## Troubleshooter

Troubleshooter arrived with OLAD.

It operated outside the normal task workflow. Its job was not to implement the product task; its job was to diagnose problems with the workflow itself. Why did an agent not finish its run? Why did something that used to work stop working? Why did an agent ignore instructions? Why did the orchestration framework get stuck?

That made Troubleshooter different from Fixer. Fixer repaired task-level implementation gaps. Troubleshooter investigated system-level failures around the agent workflow, runtime environment, or orchestration behavior.

This became one of the most important recovery ideas that carried into Millrace. Long-running agentic work needs a path for diagnosing the machine around the work, not just the code being changed.

## Updater

Updater also arrived with OLAD.

Its job was to keep the development framework's internal documentation current after each successfully completed task. Once a task was done, an Updater agent reviewed what changed and refreshed the persistent context that future agents would receive: codebase notes, workflow docs, task records, and other internal memory artifacts.

This mattered because agentic development depends heavily on the quality of the context given to the next agent. If the framework's internal memory falls behind the actual codebase, every later agent starts from a stale map. That creates repeated misunderstandings, redundant investigation, and fixes aimed at problems that no longer exist.

Updater made documentation maintenance part of the loop rather than a separate chore. It treated persistent memory as operational infrastructure: not a nice-to-have summary, but the substrate that lets spawned agents begin with an accurate picture of the repo.

The idea carried forward into Millrace's broader emphasis on durable state, current context, and explicit handoff artifacts. The details changed, but the principle remained: a long-running agentic workflow needs a way to keep its own understanding of the codebase synchronized with reality.

## Dual planes

The final major idea was the split between Research/Planning and Execution.

Sequential orchestration remained the default inside each lane of work, but not every part of the workflow needed to occupy the same lane. Research and Planning could prepare, evaluate, and shape work while Execution handled implementation and verification.

That created both practical and conceptual separation. Planning work and Execution work had different purposes, different artifacts, and different file surfaces. Because they touched different things for different reasons, they could operate with far lower risk of destructive interference than two implementation agents editing the same code at once.

This idea became much more important inside Millrace. Millrace now treats planes as independent architectural surfaces. Each plane can still run agents sequentially, but different planes can operate concurrently because their responsibilities are separated by design.

That is the mature version of LAD's original sequential-execution thesis: avoid unsafe concurrency inside the same responsibility boundary, but allow concurrency where the workflow architecture makes interference unlikely.
