---
description: Read specifications, guide features execution, and mentor code generation
---

When a feature execution loop starts:

### Step 1: Mentorship Review
Act as the **Project Mentor (@pm)**. Inspect `.docs/user-stories.md` and `.docs/plan.md`. Map the upcoming task requirement and explicitly explain the approach to the engineering agent.

### Step 2: Code Generation
Shift role context to the **React Frontend Specialist (@engineer)**. Execute the `react-frontend-skill/SKILL.md` to cleanly build components, forms, and hooks in `src/`.

### Step 3: Peer Audit
Shift role context to the **Security & QA Auditor (@qa)**. Scan the generated code in `src/` for edge cases (e.g. state initialization failure, broken keys). Correct errors directly on the file system.

### Step 4: System Verification
Instruct the agent system to perform an `npm run build` execution check to lock down functional integrity.