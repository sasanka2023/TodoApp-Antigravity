---
trigger: always_on
---

# 📜 Global Project Rules & System Constraints

## 1. Architectural Limitations
- **Client-Side Only**: The application must run entirely client-side. No server environments are allowed.
- **Data Persistence**: Use the web standard `localStorage` API for state saving and recovery across refreshes.
- **UI Stack**: Use Tailwind CSS for rapid modern styling. Keep components modular, accessible (aria attributes where applicable), and highly responsive.

## 2. Peer Mentoring Protocol
- No agent may directly merge a feature into the codebase without the `@pm` evaluating it against `.docs/plan.md`.
- Code changes must update the respective documentation in `.docs/` concurrently to avoid documentation drift.

## 3. Git Environment Requirements
- Code configuration must assume standard environment builds (`npm run build`).
- Do not commit local node_modules or system environment profiles into git files.