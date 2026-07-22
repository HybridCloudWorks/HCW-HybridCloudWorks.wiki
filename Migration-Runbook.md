# HCW Migration and Cutover Runbook

**Status:** Draft framework; commands and tenant-specific values are intentionally absent

This runbook defines approval and evidence boundaries. It does not authorize Azure deployment, DNS
changes, external API mutations, Firebase deletion, or repository archival.

## Roles

| Role | Responsibility |
| --- | --- |
| Workload owner | Accepts architecture, user impact, cost, cutover and decommission decisions |
| Infrastructure operator | Reviews Terraform plan, state, RBAC and resource impact |
| Application operator | Verifies frontend, API, worker, integrations and labs |
| Incident lead | Owns go/no-go, rollback and communications during cutover |

One person can hold multiple roles, but the production GitHub environment should prevent a change
author from approving their own apply where repository plan/licensing permits.

## Pre-cutover entry criteria

- Architecture and infrastructure plan are approved.
- Terraform and application validations are green.
- Data/media full copy and incremental reconciliation are complete.
- Admin authentication and authorization matrices pass.
- Editorial, async, integration and labs acceptance gates pass.
- Restore and artifact rollback exercises pass.
- Cloudflare DNS, TLS, cache, WAF and origin settings are staged.
- Current Firebase/GCP export is retained.
- Azure burn-rate forecast remains below the USD 150 threshold.
- Incident owner, approver and rollback decision time are recorded.

## Cutover sequence

1. Announce change window and freeze nonessential editorial mutations.
2. Record source counts, latest timestamps, deployment SHAs, DNS state and active secrets.
3. Run final Firestore and Storage delta migration.
4. Reconcile critical counts, content samples, media checksums and scheduled items.
5. Deploy the approved immutable Azure application artifacts.
6. Run Azure-origin smoke checks before changing public traffic.
7. Obtain the final DNS approval.
8. Change Cloudflare origins/records without deleting Firebase configuration.
9. Verify certificates, redirects, cache headers, public routes and error pages.
10. Verify Entra admin login, dashboard, queue, edit and read-only operations.
11. Verify workers, queues, schedules, poison handling, alerts and labs health.
12. Monitor error rate, latency, queue age, Cosmos RU/429, Functions execution and log ingestion.
13. End the mutation freeze or initiate rollback.

## Immediate rollback triggers

- public route or certificate failure beyond the agreed window;
- administrator lockout without a tested break-glass path;
- data loss, invalid state transition or unreconciled writes;
- repeated duplicate external side effects;
- sustained API failure, queue growth or dependency timeouts;
- unexpected privilege/public exposure;
- unbounded AI, telemetry, Functions or Cosmos consumption;
- inability to observe the system well enough to decide safely.

## Rollback sequence

1. Stop or disable Azure workers that can create external side effects.
2. Preserve logs, queue state, deployment IDs and failed operation records.
3. Restore Cloudflare routing to the known-good Firebase origin.
4. Re-enable the source mutation path if it was frozen.
5. Reconcile Azure-only writes back to the agreed source of truth.
6. Validate public and admin source behavior.
7. Record the incident, root cause, data impact and prerequisites for another attempt.

Do not destroy Azure resources during rollback. Preserve evidence and recoverable state until the
owner approves cleanup.

## Stabilization exit criteria

- no production client or worker depends on Firebase/GCP;
- scheduled jobs have completed through at least one full operating cycle;
- external integrations reconcile successfully;
- backup/restore and application rollback remain usable;
- actual Azure cost trajectory is accepted;
- no critical/high-severity migration defect remains open;
- the workload owner approves decommission planning.

## Decommission and archive

Decommissioning is a new change with its own plan and approval. It must inventory every Firebase/GCP
resource, identity, secret, scheduler, storage bucket, data export, billing dependency and DNS record.
Prefer disabling/revoking in recoverable stages before deletion. After the final evidence bundle is
retained, tag and archive the old repository only with explicit owner approval.
