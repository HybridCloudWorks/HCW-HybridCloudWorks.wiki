# Documentation Index

Central documentation hub for Hybrid Cloud Works. All filenames follow the convention
`<domain>-<topic>[-<detail>].md`, lowercase kebab-case.

The docs here are the current living references for the active site, admin tooling, Firebase
architecture, security, testing, and platform roadmap. Older or superseded material is archived
under `../archive/docs/` *(historical target unavailable)*.

## Getting Started

- [Project Status (Current)](project-status-current) - latest project status.
- [Admin Portal Guide](admin-portal-guide) - admin CMS guide.
- [Admin Portal Upgrade](admin-portal-upgrade) - May 2026 sidebar/AI Engine/Plaud/Publer upgrade
  notes.
- [Admin API Patterns](admin-api-patterns) - API decision matrix for admin mutations.
- [Admin Operations Runbook](admin-operations-runbook) - production gates, deploy and smoke
  steps.
- [Admin Verification Workflows](admin-verification-workflows) - verification tiers for admin
  changes.

## Frontend & Design

- [Frontend Firebase Architecture](frontend-firebase-architecture) - React + Firebase overview.
- [Frontend Pages Guide](frontend-pages-guide) - provider page matrix + Firestore-driven
  architecture.
- [Frontend Component Library](frontend-component-library) - animation, accessibility, and
  performance components.
- [Frontend Theming Guide](frontend-theming-guide) - light/dark contract, contrast, CSS vars.
- [Frontend Routing Guide](frontend-routing-guide) - routing factory + standalone tools.
- [Frontend UI/UX Reference](frontend-uiux-reference) - UI/UX patterns by provider.
- [Frontend News System](frontend-news-system) - RSS curation, scoring algorithm, live timeline.
- [Design Typography System](design-typography-system) - fonts and provider brands.
- [Design Visual Validation](design-visual-validation) - pre-deployment visual QA checklist.
- [Mobile First Guide](mobile-first-guide) - responsive redesign guide.
- [Performance Optimization](performance-frontend-optimization) - frontend optimization notes.

## Architecture & Backend

- [System Overview](architecture-system-overview) - system diagram + component hierarchy.
- [Folder Structure](architecture-folder-structure) - top-level folder + root-file reference map.
- [Infrastructure Complete](architecture-infrastructure-complete) - frontend + serverless
  blueprint.
- [API Mapping](architecture-api-mapping) - active API integration journal.
- [AI Abstraction](architecture-ai-abstraction) - provider-agnostic AI router.
- [Agents Architecture](agents-architecture-reference) - agents reference.
- [Labs Platform Guide](labs-platform-guide) - Hostinger VPS labs backend and pull-based runner.

## Database & Storage

- [Firestore Collections](database-firestore-collections) - schema reference + Rowy/BuildShip UI
  config.
- [Firestore Population](database-firestore-population) - initial data seeding.
- [Model Roadmap](database-model-roadmap) - P3 roadmap to converge `content`.
- [Rollback Checklist](database-rollback-checklist) - fast rollback sequence and schema-lock
  contract.

## AI & Automation

- [AI Stack Report](ai-stack-report) - cost-first AI stack baseline.
- [AI Integration Inventory](ai-integration-inventory) - reference catalog of all AI call sites.
- [AI Recommendations](ai-recommendations) - Stage 6 recommendations.
- [Firebase & GCP Cost Inventory](firebase-gcp-cost-inventory) - Firebase cost audit.
- [ContentForge Capability](contentforge-capability-complete) - capability assessment.
- [Streamlined Content Creator](pipeline-streamlined-contentcreator) - Gemini 2.0 + Imagen-4
  article pipeline.
- [Curated Article Fallback Strategy](curated-article-fallback-strategy) - og:image-first cover
  strategy.
- [Scraping Upgrade](pipeline-scraping-upgrade) - scraping fallback envelope, telemetry, optional
  headless.
- [Stage 1 Features](pipeline-stage1-features) - publishedDate extraction, cloudProvider
  override, skipImageGeneration.

## Security & Secrets

- [Security Secrets Guide](security-secrets-guide) - 3-tier secrets architecture.
- [Security Backend Audit](security-backend-audit) - backend PII security audit.
- [Security Pipeline Audit](security-pipeline-audit) - pipeline PII security audit.
- [Security Firebase Auth Guide](security-firebase-auth-guide) - Firebase Auth + custom domain
  setup.
- [Terraform Notion Secrets Audit](terraform-notion-secrets-audit) - Terraform vs Notion audit.
- [Notion SOPS](notion-sops) - Notion-to-SOPS sync tool.

## Pipelines & DevOps

- [CI/CD Workflows](pipeline-cicd-workflows) - workflows reference.
- [Deployment Guide](pipeline-deployment-guide) - two-tier strategy + GitOps.
- [Handover Guide](process-handover-guide) - handover steps and Firebase deployment steps.
- [AI Deployment](pipeline-ai-deployment) - AI deployment runbook.
- [Dependencies Manifest](pipeline-deps-manifest) - dependency audit.
- [Dependency Notes](dependency-notes) - npm overrides, CVE rationale, vulnerabilities.
- [Terraform Cloud Setup](terraform-cloud-setup) - Terraform Cloud workspace config.

## Testing & Quality

- [Quality Guide](testing-quality-guide) - ContentForge + frontend testing.
- [Accessibility Compliance Audit](accessibility-compliance-audit) - WCAG 2.1 AA audit.
- [Verification Content Creator](testing-verification-content-creator) - editor/blog/architecture
  verification.
- [Lighthouse Guide](run-lighthouse-locally) - local Lighthouse audit setup.

## Planning & Process

- [Content Architecture](planning-content-architecture) - client-side data fetching architecture.
- [Ownership Matrix](planning-ownership-matrix) - P0-P3 ownership map.
- [Personas Reference](planning-personas-reference) - AI persona definitions.
- [Commit Standards](process-commit-standards) - Conventional Commits via commitlint.
- [Documentation Standards](process-documentation-standards) - KCS v6 standards.
- [Issues Tracking](process-issues-tracking) - issue template collection.
- [Issue Templates](issue-templates) - combined issue templates reference.
- [Repo Cleanup](process-repo-cleanup) - cleanup policy + protected docs.

## Integrations

- [External Data Sources](integration-external-datasources) - Sessionize, Nominatim.
- [BuildShip Firestore](integration-buildship-firestore) - Buildship low-code setup.
- [Vendor News Feeds](integration-vendor-news-feeds) - RSS + Firecrawl + AI enrichment.
- [Speaking Events Workflow](buildship-speaking-events-workflow) - BuildShip event-image workflow.
- [Stitch Integration](frontend-stitch-integration) - design-to-code mapping.
- [Bulk Processing](bulk-processing-workflow) - cost-optimized bulk URL processing.
- [Notion MCP Setup](notion-mcp-setup) - Notion MCP server setup.

## Live Smoke Tests

- [`live-smoke-tests/`](https://github.com/saulpatinojr/HCW-HybridCloudWorks/tree/main/frontend/documentation/live-smoke-tests) - `SMOKE-TEST.md` + `SMOKE-TEST-SIGNOFF.md`.

## Reports

- `reports/` *(historical target unavailable)* - generated reports.

## Archive

Files no longer current are moved to `../archive/docs/` *(historical target unavailable)*. See
[`CHANGELOG.md`](Legacy-Frontend-CHANGELOG) for the full list and rationale.

---

_Last updated: June 12, 2026. Naming convention: lowercase kebab-case
`<domain>-<topic>[-<detail>].md`._
