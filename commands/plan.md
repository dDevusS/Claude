name: plan <description>
description: Read CLAUDE.md and key files of the project to understand the architecture. Then generate a plan of realization for the task which the user has described.

## Plan format

**Task:** (One sentence description of the task and its purpose)

**Components:** (List of components involved in the task)
- files/packages/modules which should be modified or created

**Realization steps:**
1. (The step with the description of the realization and the name of the file)
2. ...

**Possible problems:** (List of possible problems which may occur during the realization)
- (edge cases, not obvious dependencies, risks)

**Questions:** (List of questions which should be answered before the realization)
- (what should be clear by the user before the realization)

## Rules

- Suggest simple solutions - don't make it complicated if it's not necessary.
- Text about files and functions, not about abstract concepts.
- If the task is not clear, first ask the user then plan.
- After the plan is written, ask the user: "May I start realizing it?"