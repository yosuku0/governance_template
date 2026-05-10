# Governance Template

A public, generic governance scaffold for AI-assisted research and implementation projects.

This template is intentionally docs-first. It provides boundaries, approval records, redaction workflow, task templates, issue templates, and JSON schemas. It does not include runtime code, provider integrations, secret storage, deployment logic, wallet logic, or production execution workflows.

## Use This For

- Defining source-of-truth artifact policy.
- Separating raw local work from reviewed repository artifacts.
- Creating Human approval gates for sensitive project decisions.
- Scoping AI coding tasks with explicit allowed and forbidden files.
- Maintaining ADRs, ledgers, and review checklists.

## Do Not Use This For

- Storing secrets or local secret paths.
- Granting AI systems signing, deployment, production write, or approval authority.
- Publishing raw prompts, raw model outputs, raw runtime logs, or incident evidence.

## Getting Started

1. Copy this template into a private project repository.
2. Replace placeholder owner and project names.
3. Fill in product boundary and approval flow.
4. Define allowed and forbidden files for each task.
5. Keep raw inputs outside the repository and promote redacted summaries only.
