# From LAD to OLAD to Millrace

The lineage moved through three distinct phases.

## LAD

LAD began as a manual AI coding workflow in November. The goal was simple: make agent-assisted development less random by turning it into a repeatable loop.

The early framework separated the work into roles and artifacts. Planning produced scoped tasks. Builder sessions made bounded changes. QA checked the result. Fixer-style passes repaired gaps. Closure required more than an agent saying it was done.

That was enough to make the workflow useful, but it still depended on a human operator moving the loop forward.

## OLAD

After model capabilities jumped with GPT-5.2, the workflow evolved into Orchestrative LAD, or OLAD. OLAD tried to automate the LAD process with a single Orchestrator agent that delegated to other agents through `exec` style commands.

The idea was directionally right: if the loop was repetitive, an orchestrator should be able to keep it moving. In practice, the orchestrator was still an agent interpreting a job. That made the system powerful, but brittle.

The breaking point was mundane and revealing. After having previously run for hours, the Orchestrator suddenly refused to continue orchestrating until there were no more tasks. It claimed it did not have that ability. It then suggested writing a bash script that would perform the same orchestration function deterministically.

That suggestion became the first true precursor of Millrace.

## Bash Millrace

The first bash version of Millrace kept the OLAD shape but moved the control loop out of the agent's discretion. It was fragile, hard to maintain, and Windows-only, but it exposed the deeper idea: the loop itself should be engineered.

Instead of asking one agent to remember and enforce the process, a deterministic system could decide which stage runs next based on state, status, handoffs, and the previous stage's result.

## Turnloop

[Turnloop](https://github.com/tim-osterhus/turnloop) was a separate February-March experiment that ended up mattering more in hindsight than it seemed to at the time.

The idea was to test what a minimal loop might do for browser-game creation. Instead of building another full orchestration framework, Turnloop used a stripped-down LAD-style process: one of several prompts would run on a schedule through a cron job, produce work, and then wait for the next scheduled turn.

It did not last long. The generated browser games were bad, and the system broke every few days for boring operational reasons: power outages, network outages, stale OAuth credentials, excess token usage, and other environmental failures. Turnloop was too small and too brittle to be the answer.

But it made one useful point clear: the next version should start from the smallest possible governed loop and add only what proved necessary.

## Python Millrace

Millrace was later rewritten in Python. The first Python version still ran into too many of the same issues as the bash version: too much fragility, too much accumulated surface area, and not enough clean runtime shape.

The second from-scratch Python rewrite pulled the lesson from Turnloop back into Millrace. Instead of porting everything forward, the rewrite started from the most basic configurable governed loop possible and iterated from there.

That changed the trajectory. By forcing the system back down to the minimal loop that could actually run, Millrace became easier to generalize. The code-development workflow remained important, but Millrace grew beyond LAD into a broader loop engineering framework: a way to turn sufficiently specified workflows into governed, inspectable, recoverable agentic systems.

That may not have happened on the same timeline without the failed Turnloop experiment a few weeks earlier.

That is why this repository exists. LAD is the workflow lineage. OLAD is the orchestration experiment. Millrace is what happened when the loop became the product.
