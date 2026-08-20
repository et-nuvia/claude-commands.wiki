# Command Catalog

Every slash command has a dedicated wiki page under
[`docs/wiki/commands/`](https://github.com/et-nuvia/claude-commands/tree/main/docs/wiki/commands).
Each page follows the same structure (see
[`_TEMPLATE.md`](https://github.com/et-nuvia/claude-commands/blob/main/docs/wiki/commands/_TEMPLATE.md)):
YAML frontmatter → lede → optional config callout → When to use it · Usage ·
Arguments · Dependencies · Backing script · How it works · Example workflows ·
Notes & gotchas.

> **Tip.** Read the frontmatter first. `requires_project_yaml`,
> `project_yaml_fields`, `mutates`, `destructive`, and `runtime` answer most
> pre-flight questions without scrolling.

---

## Task Lifecycle

Capture → plan → start → work → hold/resume → close. Most require
`PROJECT.yaml` with `task_management.*` fields.

- [`/task-capture`](commands-task-capture) — Capture tasks from email, SMS, voice, or direct input
- [`/task-fetch`](commands-task-fetch) — List tasks assigned to you in Asana/GitLab
- [`/task-start`](commands-task-start) — Create branch/worktree, sync tracker, boot environment
- [`/task-investigate`](commands-task-investigate) — Trace an issue's real root cause; produces an INV doc separating CONFIRMED from THEORY
- [`/task-research`](commands-task-research) — Phased, adversarial research into an open question; produces a weighted RDM decision matrix
- [`/task-plan`](commands-task-plan) — Break a task into a plan with subtasks and estimates
- [`/task-design`](commands-task-design) — Interactive design brainstorming session, produces a DSN doc
- [`/task-continue`](commands-task-continue) — Resume work, write tests, validate, update plan, commit
- [`/task-audit`](commands-task-audit) — Audit task progress, coverage, and project-wide impact
- [`/task-hold`](commands-task-hold) — Pause while waiting on a dependency; preserves the branch
- [`/task-resume`](commands-task-resume) — Resume an on-hold or completed task with new input
- [`/task-close`](commands-task-close) — Complete or defer; updates external systems and cleans up
- [`/task-summary`](commands-task-summary) — Generate the executive SUM document
- [`/task-code-review`](commands-task-code-review) — Generate the CRV code/security review document
- [`/task-arch-review`](commands-task-arch-review) — Task-scoped architecture review; catches shallow modules and leaky seams before the merge
- [`/task-post-work`](commands-task-post-work) — The whole post-implementation pipeline (audit → arch → review → PR → PR review) with a gated fix-loop
- [`/task-risk`](commands-task-risk) — Score one task's deployment risk across ten weighted categories; produces an RSK doc
- [`/task-feature-review`](commands-task-feature-review) — Compare a task's implementation against PROJECT-KNOWLEDGE; produces an FRV doc
- [`/feature-to-task`](commands-feature-to-task) — Convert an analysis document's recommendations into properly scoped TSKs
- [`/sprint-plan`](commands-sprint-plan) — Plan a two-week sprint: reconcile, classify, score relevance, fill 80% of capacity
- [`/leftoff`](commands-leftoff) — Reconstruct where you stopped and recommend the next step
- [`/session-start`](commands-session-start) — Open a documented work session, recording goals into CLAUDE.md
- [`/session-end`](commands-session-end) — Close a session with a summary and handoff notes
- [`/execute-tasks`](commands-execute-tasks) — Execute the next task from an Agent OS plan (external dependency)

## Deploy

Deployment lifecycle from risk analysis through staging and production
promotion. `deploy-to-prod` is destructive.

- [`/deploy-risk`](commands-deploy-risk) — Score deployment risk; writes an RSK document
- [`/deployment-config`](commands-deployment-config) — Show/validate the deployment config from PROJECT.yaml
- [`/deploy-to-stage`](commands-deploy-to-stage) — Stage deploy with merge, smoke, and E2E
- [`/deploy-to-prod`](commands-deploy-to-prod) — **Destructive.** Prod deploy with promotion, smoke, auto-rollback
- [`/deploy-ansible`](commands-deploy-ansible) — Run Ansible playbooks against an environment

## Infrastructure (Terraform)

Plan → apply → verify → drift → destroy. `infra-apply` and `infra-destroy`
are destructive.

- [`/infra-plan`](commands-infra-plan) — Preview infrastructure changes
- [`/infra-apply`](commands-infra-apply) — **Destructive.** Apply a plan to live infrastructure
- [`/infra-verify`](commands-infra-verify) — Confirm infra is linked and accessible
- [`/infra-drift`](commands-infra-drift) — Detect drift between code and live state
- [`/infra-destroy`](commands-infra-destroy) — **Destructive.** Tear down Terraform-managed resources

## Database

Backup, restore, performance, schema, user audit. `db-restore` and
`db-upgrade` are destructive.

- [`/db-backup-verify`](commands-db-backup-verify) — Verify backup integrity and test restoration
- [`/db-restore`](commands-db-restore) — **Destructive.** Restore a database from backup
- [`/db-performance`](commands-db-performance) — Diagnose slow queries, indexes, configuration
- [`/db-upgrade`](commands-db-upgrade) — **Destructive.** Plan and execute major version upgrades
- [`/db-schema-sync`](commands-db-schema-sync) — Detect schema changes and sync to Open Metadata
- [`/db-user-audit`](commands-db-user-audit) — Audit DB users, roles, and permissions

## Audit (Read-only Scorecards)

Two-phase: deterministic scan + LLM analysis. All read-only.

- [`/pipeline-audit`](commands-pipeline-audit) — Score CI/CD pipeline against project + industry standards
- [`/docker-audit`](commands-docker-audit) — Score Docker/Compose against project standards
- [`/makefile-audit`](commands-makefile-audit) — Score Makefile implementation against the standard
- [`/testing-audit`](commands-testing-audit) — Score test implementation against standards
- [`/security-audit`](commands-security-audit) — Vulnerabilities, compliance, secrets, access
- [`/network-audit`](commands-network-audit) — Capture and analyze network activity (HAR) via Playwright

## RCA / Incident Response

Sequential protocol: triage → timeline → analyze → PIR. All write incident
documents.

- [`/rca-triage`](commands-rca-triage) — Initial triage, assessment, and INC document
- [`/rca-timeline`](commands-rca-timeline) — Reconstruct event sequence from logs
- [`/rca-analyze`](commands-rca-analyze) — 5 Whys root cause analysis
- [`/rca-pir`](commands-rca-pir) — Post-incident review and close-out

## Git Operations

Local git + GitHub/GitLab API wrappers.

- [`/git-commit`](commands-git-commit) — Split changes into single-purpose conventional commits
- [`/git-merge`](commands-git-merge) — Merge a source branch into a target branch
- [`/git-rebase`](commands-git-rebase) — Rebase with validation and conflict handling
- [`/create-pr`](commands-create-pr) — Open a PR with summary and test plan
- [`/review-pr`](commands-review-pr) — AI-powered PR/MR review with security scan

## Ops / Platform

Monitoring, scaling, capacity, cost, load. Mostly read-only.

- [`/ops-monitoring`](commands-ops-monitoring) — Configure Prometheus, Grafana, alerts
- [`/ops-scaling`](commands-ops-scaling) — Recommend horizontal vs vertical scaling
- [`/ops-capacity`](commands-ops-capacity) — Forecast resource needs from growth trends
- [`/ops-cost`](commands-ops-cost) — Analyze cloud costs and suggest optimizations
- [`/ops-load-test`](commands-ops-load-test) — Plan and run load tests (k6, Locust, JMeter)

## Code Quality / Dev Tooling

Thin, single-phase wrappers around tools.

- [`/format`](commands-format) — Auto-format with the project's configured formatter
- [`/refactor`](commands-refactor) — Refactor with session continuity and validation
- [`/test-tdd`](commands-test-tdd) — Generate failing tests for the TDD red phase
- [`/docs-verify`](commands-docs-verify) — Update docs to match code behavior
- [`/cleanproject`](commands-cleanproject) — Clean dev artifacts while preserving working code
- [`/add-dependency`](commands-add-dependency) — Add a dep with license + security scan
- [`/upgrade-dependencies`](commands-upgrade-dependencies) — Upgrade all deps to latest compatible
- [`/ci-lint-local`](commands-ci-lint-local) — Pre-push validation of CI/Docker/Compose configs
- [`/test`](commands-test) — Run the suite with structured results, scoped to the situation
- [`/find-todos`](commands-find-todos) — Locate TODO/FIXME/HACK markers, grouped by priority
- [`/fix-todos`](commands-fix-todos) — Resolve TODOs by implementing what they describe
- [`/fix-imports`](commands-fix-imports) — Repair imports broken by moves or renames, resumable
- [`/remove-comments`](commands-remove-comments) — Drop comments that restate the code, keep the ones that explain why
- [`/make-it-pretty`](commands-make-it-pretty) — Improve readability without changing behaviour
- [`/find-dead-code`](commands-find-dead-code) — Find and remove unreachable code behind a mandatory E2E gate
- [`/explain-like-senior`](commands-explain-like-senior) — Explain the reasoning and trade-offs behind code
- [`/undo`](commands-undo) — Roll back the last destructive operation
- [`/docs`](commands-docs) — Update documentation to match what actually changed

## Generators / Scaffolders

Produce file artifacts.

- [`/dockerfile-build`](commands-dockerfile-build) — Generate a hardened multi-stage Dockerfile
- [`/makefile-init`](commands-makefile-init) — Generate hierarchical Makefiles
- [`/pipeline-create`](commands-pipeline-create) — Generate GitHub Actions or GitLab CI pipeline
- [`/review-implement`](commands-review-implement) — Implement fixes from a review/task list
- [`/scaffold`](commands-scaffold) — Generate a feature structure matching the project's existing patterns
- [`/document-api`](commands-document-api) — Discover every endpoint and generate API reference docs
- [`/docker-hardening`](commands-docker-hardening) — Apply the Docker security baseline to compose and Dockerfiles
- [`/makefile-optimize`](commands-makefile-optimize) — Audit an existing Makefile against the standard and fix it

## Project / Config Management

Read and write project-level configuration.

- [`/project-config`](commands-project-config) — Manage PROJECT.yaml (init/show/validate)
- [`/project-context`](commands-project-context) — Compact structural summary of the project
- [`/setup-secrets`](commands-setup-secrets) — Set up Infisical project, folders, and `.secrets/`
- [`/rotate-secret`](commands-rotate-secret) — Manage secret rotation with reminders
- [`/claude-audit`](commands-claude-audit) — Audit a CLAUDE.md for size, structure, and token efficiency
- [`/plan-product`](commands-plan-product) — Product planning via Agent OS (external dependency)

## Architecture

Discover deepening candidates, grill them, explore interfaces. Produces ARC
documents and ADRs; updates PROJECT-KNOWLEDGE.md.

- [`/arch-explore`](commands-arch-explore) — Find codebase-wide architectural deepening candidates
- [`/arch-grill`](commands-arch-grill) — Grill a candidate; update PROJECT-KNOWLEDGE.md; write ADRs
- [`/arch-interfaces`](commands-arch-interfaces) — Explore alternative interface shapes via parallel sub-agents
- [`/feature-review`](commands-feature-review) — Review one feature for implementation quality
- [`/feature-refactor`](commands-feature-refactor) — Assess a feature for refactoring opportunities worth taking
- [`/feature-performance`](commands-feature-performance) — Find bottlenecks, resource usage, and scaling limits in a feature

## Knowledge Graph (Understand)

Per-project understanding graph at `.understand/graph.json` — build it once with `/understand-scan`, query it read-only with `/understand-explore` and `/understand-impact`. `/understand` is the lightweight ad-hoc cousin that prints a summary without writing a graph.

- [`/understand`](commands-understand) — Ad-hoc mental model via parallel `Explore` subagents; no artifact written
- [`/understand-scan`](commands-understand-scan) — Build/refresh `.understand/graph.json` via 4-stage subagent pipeline
- [`/understand-explore`](commands-understand-explore) — Read-only graph queries: `--search`, `--node`, `--tour`, `--for-task`, `--stats`
- [`/understand-impact`](commands-understand-impact) — Map branch diff to affected graph nodes + downstream callers (reverse-edge walk)

## Outliers / Specialized

Commands that don't fit a larger group.

- [`/contributing`](commands-contributing) — Project onboarding and contribution strategy
- [`/plan-progress`](commands-plan-progress) — Check plan progress; mark items complete
- [`/plan-mitigate-risks`](commands-plan-mitigate-risks) — Plan and implement deployment risk mitigations from an RSK doc
- [`/analyze-conversations`](commands-analyze-conversations) — Mine Claude transcripts for patterns
- [`/training-videos`](commands-training-videos) — Produce training videos with synchronized voiceover
- [`/praxis-contract`](commands-praxis-contract) — Query the Praxis API for endpoint contracts
- [`/todos-to-issues`](commands-todos-to-issues) — Convert TODO comments to GitHub/GitLab issues
- [`/predict-issues`](commands-predict-issues) — Predict what recent changes are likely to break, before deploying
- [`/analyze-command-health`](commands-analyze-command-health) — Find which of your own commands to improve, from transcript evidence
- [`/analyze-task-lifecycle`](commands-analyze-task-lifecycle) — Mine transcripts for the real lifecycle and recommend hook-driven automation
- [`/resume-crashed`](commands-resume-crashed) — List and restore sessions that died without a clean exit
- [`/git-history-scrub`](commands-git-history-scrub) — **Destructive.** Remove leaked secrets from git history
- [`/release-notes-standardize`](commands-release-notes-standardize) — Standardize release notes with verified commit attribution

---

## Catalog generation

This page is maintained by hand for now. Each command page carries machine-
readable YAML frontmatter (`command`, `group`, `backing_script`, `mutates`,
`runtime`, `destructive`, `requires_project_yaml`, `project_yaml_fields`,
`requires_project_knowledge`, `project_knowledge_sections`) so a future
`scripts/build-catalog.sh` can regenerate this index from the source pages.
