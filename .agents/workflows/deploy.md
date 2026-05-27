---
description: Build out and test the static GitHub actions deployment architecture
---

When the deployment process runs:

1. Shift context to the **CI/CD Git Master (@devops)**.
2. Read the frontend structural parameters and execute the **deployment-skill/SKILL.md**.
3. Create the required automated build file inside `.github/workflows/deploy.yml`.
4. Provide a customized message guide outlining instructions for pushing code to GitHub to trigger the action.