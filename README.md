# Lean Agentic Development

Lean Agentic Development, or LAD, is the code-development workflow lineage that led to Millrace.
 
LAD turns naive vibe coding into a repeatable agentic engineering process that follows multiple best practices for agent-driven software development. It separates implementation from QA, planning from execution, and declared completion from actual closure. 
 
What's considered "best practices" regarding the cutting edge of agent-driven development has changed substantially since this was initially conceived of in November, but most of the core principles remain the same. This repo documents and articulates this methodology, including the current iteration and the previous versions.

## Origin of LAD

Millrace began in November as a basic AI coding workflow that Tim called [LAD](https://github.com/tim-osterhus/lad-framework). The public archive dates matter here: `lad-framework` was first created on January 2, and `olad-framework` followed on January 24. Those repos establish dated evidence for the LAD/OLAD lineage before this narrative repo was created in June.

After several weeks, with the release of GPT-5.2 and the step-change increase in model capabilities, LAD evolved into Orchestrative LAD, or OLAD. [OLAD](https://github.com/tim-osterhus/olad-framework) used a single Orchestrator agent to automate the LAD workflow via delegation using `exec` style commands. 
 
One day, the Orchestrator agent randomly began refusing to orchestrate "until there were no more tasks." It claimed that it did not possess this ability, despite it having run for multiple hours on many occasions prior to this. It suggested instead writing a bash script that could perform the exact same orchestration function, but entirely deterministically. 10 minutes and two iterations later, the first true precursor of Millrace was born.
 
This bash version of Millrace continued to grow for about a month and a half. It was extremely fragile, maintenance was nearly impossible, and only ran on Windows, but the general shape was conceptually strong and did not have a clear parallel: sequential orchestration of agents automated by a governed loop that deterministically changed the next agent prompt depending on, among other variables, the results of the previous one.
 
In March, it was rewritten from scratch in Python. Twice. It ended up turning into something much bigger than how it began, and you can read more about that [here](https://github.com/tim-osterhus/millrace). But the core methodology of LAD stayed roughly the same, and that's what this repo documents in full.

## Read The Lineage

- [What is LAD?](docs/00-what-is-lad.md)
- [The code-development loop](docs/01-the-code-development-loop.md)
- [From LAD to OLAD to Millrace](docs/02-from-lad-to-olad-to-millrace.md)
- [Why prompt frameworks were not enough](docs/03-why-prompt-frameworks-were-not-enough.md)
- [Loop engineering and Millrace](docs/04-loop-engineering-and-millrace.md)
- [Current Millrace workflow](docs/05-current-millrace-workflow.md)
- [Similar frameworks and comparisons](docs/06-similar-frameworks-and-comparisons.md)

The final public versions of the older frameworks live in their own archive repositories:

- [tim-osterhus/lad-framework](https://github.com/tim-osterhus/lad-framework)
- [tim-osterhus/olad-framework](https://github.com/tim-osterhus/olad-framework)

This repo links to those projects as provenance instead of copying their documentation into the tracked tree.

## Current Millrace Snapshot

The `millrace/` directory mirrors the current Millrace stage entrypoint prompts as Markdown reference files:

| Plane | Snapshot |
| --- | --- |
| Planning | `millrace/planning/` |
| Execution | `millrace/execution/` |
| Learning | `millrace/learning/` |

Those files are documentation artifacts. They show the prompt-level shape of the current LAD-derived software-development loop: Planning frames the work, Execution changes and verifies the code, and Learning improves the workflow around it.

For runtime truth, inspect the Millrace source checkout at `../../source/millrace/`.

## Boundary

LAD is the workflow lineage. Millrace is the loop engineering framework that can govern workflows like LAD through runtime state, queues, stages, evidence, recovery, and closure.

- LAD explains the code-development loop.
- OLAD records the orchestration experiment that came after the original prompt framework.
- Millrace is the runtime direction that grew out of those experiments.

This repo exists to showcase the core workflow around which Millrace grew, and eventually separated from.

## License

Apache-2.0. See `LICENSE`.
