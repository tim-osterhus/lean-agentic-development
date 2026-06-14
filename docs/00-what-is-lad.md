# What is LAD?

Lean Agentic Development, or LAD, is a practical code-development methodology for turning loose AI coding sessions into a repeatable engineering loop.

The original problem was naive vibe coding: one big prompt, one eager implementation pass, and a completion claim that often arrived before the work had actually been inspected. LAD pushed against that by separating responsibilities that are easy for a single agentic session to blur:

- planning from execution;
- implementation from QA;
- remediation from fresh feature work;
- documentation from code changes;
- declared completion from closure.

The point was not to make a better prompt collection for its own sake. The point was to make AI-assisted software work easier to steer, inspect, repair, and continue. Each stage had a job. Each handoff forced the next agent to look at the work through a different lens.

That core idea still matters even though the toolchain has changed. Modern models are stronger than the models LAD was originally designed around, but stronger models do not remove the need for scoped tasks, adversarial checking, explicit evidence, and closure discipline.

The older public framework repos are preserved separately:

- [lad-framework](https://github.com/tim-osterhus/lad-framework)
- [olad-framework](https://github.com/tim-osterhus/olad-framework)

This repository explains the methodology, the versions that came before, and the current LAD-derived workflow that Millrace still uses for code-development work.
