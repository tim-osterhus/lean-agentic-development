# Current Millrace LAD workflow

The current LAD-derived Millrace workflow is organized around three planes.

This page points to a snapshot of the stage entrypoint prompts used by the current Millrace source tree. The files are useful because they show how the methodology is expressed at the prompt boundary: what each stage is asked to do, what it should avoid, and how it fits into the larger loop.

## Planning

Planning frames the work and decides what should be true next. It is where task shape, review judgment, recovery direction, and closure decisions live.

- [planner](../millrace/planning/planner-stage.md)
- [manager](../millrace/planning/manager-stage.md)
- [mechanic](../millrace/planning/mechanic-stage.md)
- [recon](../millrace/planning/recon-stage.md)
- [auditor](../millrace/planning/auditor-stage.md)
- [arbiter](../millrace/planning/arbiter-stage.md)
- [mechanic_blueprint](../millrace/planning/mechanic_blueprint-stage.md)
- [manager_blueprint](../millrace/planning/manager_blueprint-stage.md)
- [contractor_blueprint](../millrace/planning/contractor_blueprint-stage.md)
- [evaluator_blueprint](../millrace/planning/evaluator_blueprint-stage.md)

## Execution

Execution performs the work and closes the loop on implementation. This is where the LAD separation between building, checking, fixing, integration, troubleshooting, and updating becomes concrete.

- [builder](../millrace/execution/builder-stage.md)
- [checker](../millrace/execution/checker-stage.md)
- [doublechecker](../millrace/execution/doublechecker-stage.md)
- [consultant](../millrace/execution/consultant-stage.md)
- [fixer](../millrace/execution/fixer-stage.md)
- [integrator](../millrace/execution/integrator-stage.md)
- [troubleshooter](../millrace/execution/troubleshooter-stage.md)
- [updater](../millrace/execution/updater-stage.md)

## Learning

Learning improves the workflow around the work. It is not the same as immediate task execution; it is where reusable knowledge, prompt improvements, and skill preparation can be handled separately.

- [analyst](../millrace/learning/analyst-stage.md)
- [curator](../millrace/learning/curator-stage.md)
- [librarian](../millrace/learning/librarian-stage.md)
- [professor](../millrace/learning/professor-stage.md)

The important point is not the prompt text by itself. It is how the planes fit together: Planning shapes the next move, Execution makes and verifies the change, and Learning improves the system around repeated work.
