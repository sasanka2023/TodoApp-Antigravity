---
description: Automatically scans source directories to update architectural markdown documents and prevent documentation drift.
---

# Skill: Automated Architecture Documentation

## Rules of Engagement
- **Scope Limit**: Only update files inside the `.docs/` directory. 
- **Consistency**: Do not invent new structures; match the existing codebase exactly.

## Instructions
1. **Source Discovery**: Scan the contents of `src/` and read recent component definitions, state structures, or hooks.
2. **Update Artifacts**:
   - Write UI composition hierarchies and dependency structures to `.docs/architecture.md`.
   - Update data structures or local storage schemas inside `.docs/api.md`.
   - Check off completed features or mark current milestones inside `.docs/plan.md`.
3. **Summary Generation**: Output a clean technical summary directly to the user to highlight what documentation updates were performed.