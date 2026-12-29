# Project context

- Users and problem: Solo developers, small startups, and agencies who waste 30-45 minutes per production crash because existing tools are too expensive/noisy and AI agents cannot be trusted to touch production.
- First release: Read-only local CLI/runner that masks PII/secrets in crash logs and outputs a 30-second root-cause report, gated by a license/grace-period timer.
- Approved technologies: Python 3.11+, `pytest`, `typer` (see [tech stack](docs/TECH_STACK.md)).
- Current task: Execute Month 1 of [roadmap](docs/ROADMAP.md) (Core Log Parser & PII Masking).
- Out of scope: Autonomous code editing in production, enterprise SOC2 compliance, and multi-cloud cost optimization (deferred to Years 2-4).
- Open question: Which primary language/runtime to target first for log parsing (e.g., Node.js/TypeScript or Python).

Read [progress](docs/PROGRESS.md) and [requirements](docs/REQUIREMENTS.md). Before editing, restate the task and flag missing information. Refresh this brief when priorities change.
