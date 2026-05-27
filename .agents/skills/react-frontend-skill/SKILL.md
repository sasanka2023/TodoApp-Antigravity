---
description: Automatically builds, modifies, and modularizes frontend UI components using React, Vite, and Tailwind CSS.
---

# Skill: React Frontend Engineering

## Rules of Engagement
- **Stack Boundary**: Strictly client-side React. Do not write backend APIs, database connections, or Express routes.
- **Persistence**: Save application state inside browser `localStorage`.
- **Output Target**: Write all functional assets directly into the `src/` directory.

## Instructions
1. **Analyze Requirements**: Scan the designated task mapping documentation inside `.docs/user-stories.md` and `.docs/plan.md`.
2. **State Construction**: Write decoupled React components, managing interactive state engines via clean custom hooks (e.g., `useTodos.ts`) to isolate state from the presentation layer.
3. **Component Generation**: Write modular UI components inside `src/components/`. Ensure all user forms have validation (e.g., preventing empty or purely whitespace todos).
4. **Local Testing**: Prompt the execution shell to trigger a compilation pass (`npm run build`) to ensure build compliance before declaring the task finished.