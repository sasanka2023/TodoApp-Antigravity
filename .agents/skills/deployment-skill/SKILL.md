---
description: Constructs, verifies, and packages CI/CD pipelines targeting GitHub Actions for automated static frontend hosting.
---

# Skill: GitHub Actions Pipeline Deployment

## Rules of Engagement
- **Cloud Limitation**: Do not generate cloud-provider instructions (GCP, AWS, Azure). Only target GitHub standard automation setups.
- **Target Output**: Write exclusively to the `.github/workflows/` path.

## Instructions
1. **Verify Configs**: Read `package.json` to extract structural scripts (`npm run build` configurations).
2. **Generate GitHub Action**: Create or replace `.github/workflows/deploy.yml` using a production-grade static deployment workflow:
   - **Triggers**: On a code `push` to the `main` or `master` branch.
   - **Environment Steps**: Setup Node.js, cache dependencies, run clean installation (`npm ci`), run testing setups, and output build production scripts (`npm run build`).
   - **Deployment Integration**: Configure static web hosting deployment steps (e.g., target `actions/upload-pages-artifact` or specific GitHub Pages deployment tokens).
3. **Validation**: Check YAML indentation integrity to ensure GitHub actions parsing engines read the configuration file without errors.