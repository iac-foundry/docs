# Blueprints Standard Stack Roadmap

**Status:** Active
**Date:** 15 December 2026
**Owner:** Platform Engineering
**Related:** [LADR-012](../decisions/LADR-012-standard-platform-stack.md) (the stack) · [LADR-013](../decisions/LADR-013-foundry-adoption-model.md) (the adoption model) · [BLUEPRINTS_LEGACY_RETIREMENT.md](BLUEPRINTS_LEGACY_RETIREMENT.md)

This roadmap lists the foundry work that makes the LADR-012 stack deployable from `blueprints.*`
releases. The first new customer is the first consumer to use it from day one. Existing customers
move a component when that component next changes.

Sizes are `light`, `medium` or `heavy`. Split heavy work before it starts.

## Stages and gates

| Stage | Content | Gate to start |
|---|---|---|
| 0. Governance | Licences, mirror model, layer model review | — |
| 1. Data services | PostgreSQL, pgBackRest, rebuild and restore | Stage 0 item G1 |
| 2. Observability | Prometheus, alerting, Grafana, logs, archive | Stage 0 item G1 |
| 3. Provisioning | IaC state decision, CI lock, VM modules | Stage 0 item G1 |
| 4. Security | oscap, SSH certificates, OpenBao test | Stage 2 item O4 (results go to the log store) |
| 5. Reference platform | The full stack in the lab, with proof tests | The items it deploys |

Stages 1, 2 and 3 can run in parallel. Within a stage, build first what the first consuming customer
needs first.

## Stage 0 — Governance

| # | Work | Size | Done when |
|---|---|---|---|
| G1 | Apache-2.0 LICENSE file in every foundry repo. Replace the Internal Use License in the Packer and Terraform repos. Set `license: Apache-2.0` in each `galaxy.yml` | light | Every repo has the same LICENSE file, and CI fails on a repo without one |
| G2 | Consumer mirror standard: how a customer mirrors released repos into its own code host, pins tags and bumps versions | light | A standard in `standards/`, used by the first new customer |
| G3 | Review LADR-001 (three layers) and LADR-002 (separate integration collections) against LADR-013 item 3. Supersede what no longer holds | medium | A new LADR, or a recorded decision to keep them |
| G4 | Requirements name their source: add the rule to `standards/BLUEPRINTS_DOCUMENTATION_STANDARDS.md` | light | Rule in the standard |

## Stage 1 — Data services

| # | Work | Size | Done when |
|---|---|---|---|
| P1 | `blueprints.postgresql`: `server` and `database` roles, moved from a customer's existing collection (it has two consumers and Molecule tests). The apt source and other customer values become variables | light | Molecule passes on Ubuntu 24.04 and 26.04; the source customer pins the foundry release |
| P2 | Streaming replication role: standby build, slot, rebuild path. Move it only after the source customer finishes it | medium | A standby rebuilds from code; lag is readable |
| P3 | `blueprints.pgbackrest`: dedicated repository host over SSH, asynchronous WAL archive, backups from the standby, retention, and an object-store repository | medium | Backup and point-in-time restore pass on a scratch server; a second customer uses it |
| P4 | Rebuild and restore pattern: a standard and a test that rebuild a stateful host from code and restore its data from the object store | medium | Pattern in `standards/`; one service proven in the lab, with the restore time recorded |

## Stage 2 — Observability

| # | Work | Size | Done when |
|---|---|---|---|
| O1 | `blueprints.prometheus`: Prometheus, Alertmanager and node_exporter roles. Targets come from a file generated from the inventory. Rule files in code, a Watchdog rule and a PagerDuty receiver | heavy (split: server; node_exporter; Alertmanager and receivers) | A host in the inventory with no `up` series shows as a gap; the Watchdog stops and PagerDuty raises an incident |
| O2 | Grafana role: data sources, dashboards and folders provisioned from code, with a second test instance | medium | A rerun reports no change; a dashboard exported from test works in prod with no edits |
| O3 | `blueprints.graylog` update: TCP input, Data Node as an option if Q1 passes, pipelines as code, size caps on container logs | medium | One converge from empty passes |
| O4 | Log client role: rsyslog over TCP with a disk-assisted queue (`queue.saveOnShutdown`, unlimited retries), and the archive output | medium | A sender that loses the log store for one hour loses no message |
| O5 | Archive output: daily files to the object store with Object Lock | light | Files land daily; a delete before the retention date fails |

## Stage 3 — Provisioning

| # | Work | Size | Done when |
|---|---|---|---|
| T1 | IaC state decision (Q2). If OpenTofu wins: an S3-compatible backend standard with client-side state encryption and `use_lockfile` where supported, in `standards/BLUEPRINTS_TERRAFORM_MODULE_STANDARDS.md` | light | Q2 answered; if OpenTofu, a lab module applies with encrypted state in the object store |
| T2 | CI lock pattern: each state applies inside a CI lock (Jenkins `lock()`, or the code-host CI equivalent) | light | Two concurrent runs on one state serialise |
| T3 | `terraform-proxmox-vm`: same inputs as the other VM modules; HA group placement for pairs | medium | A host pair lands on different Proxmox nodes |
| T4 | VM module interface: one input contract for vSphere, Proxmox and (later) Virtuozzo modules | medium | Two modules accept the same variables file |
| T5 | Optional data-disk speed-up per hypervisor adapter (kept disk across a VM replace) | medium | Build only when a restore is too slow for a service (P4 measurement) |

## Stage 4 — Security

| # | Work | Size | Done when |
|---|---|---|---|
| S1 | `oscap` CI job: CIS profile per role class plus the OS vendor's OVAL feed, read-only, summary to the log store, full report to the archive | medium | One run per role class completes with no change on any target |
| S2 | SSH certificates: step-ca issues short-lived user certificates after an Authentik login; hosts trust the CA | heavy (split: CA config; host trust; user flow; break-glass) | A login works with the identity provider down, for a user holding a valid certificate |
| S3 | OpenBao compatibility: run the `blueprints.vault` tests against OpenBao | light | Test result recorded; the exit in LADR-012 is proven or its gaps are listed |
| S4 | Greenbone role: only when a customer requirement with a source names network scanning | heavy | Not started until such a requirement exists |

## Stage 5 — Reference platform

| # | Work | Size | Done when |
|---|---|---|---|
| R1 | The LADR-012 stack deployed in the lab (Proxmox) from pinned foundry releases, as an `examples/` platform | heavy (split by stage) | Every proof test below passes |

**Proof tests for R1:**

1. Each stateful service rebuilds from code and restores from the object store. The restore time is
   recorded.
2. Stop the primary database. A manual failover runs from the runbook with no data loss.
3. Stop Prometheus. The Watchdog alert stops and PagerDuty raises an incident.
4. Stop the log store for one hour. Senders replay their queues and no message is lost.
5. Two pipeline runs on one state serialise.
6. An `oscap` run changes nothing on its targets.

## Open questions

- **Q1.** Graylog Data Node is free in Graylog Open (pricing page). Its metrics view and Cluster
  Management tab need Enterprise, and data tiering is Enterprise only. A lab test decides whether to
  use it: a snapshot to the object store through `s3_client_*` in `datanode.conf` works in Open; the
  snapshot and a MongoDB dump restore into a rebuilt single node; certificates renew with no manual
  step. If any part fails, use plain OpenSearch.
- **Q2.** IaC state backend: HCP Terraform, or OpenTofu with state in the object store? Collect the
  customer's resource count against the 500-resource free cap, its need for concurrent runs, and
  whether its object store supports conditional writes (`If-None-Match`) for `use_lockfile`.
  Test each provider once. The CI lock (T2) covers a provider that does not.
- **Q3.** How long does a log-store restore from the object store take at 170 GB? It must be shorter
  than the time the sender queues hold (O4).

## References

- [LADR-012](../decisions/LADR-012-standard-platform-stack.md)
- [LADR-013](../decisions/LADR-013-foundry-adoption-model.md)
- [standards/BLUEPRINTS_RELEASE_STRATEGY.md](../standards/BLUEPRINTS_RELEASE_STRATEGY.md)
- [standards/BLUEPRINTS_TERRAFORM_MODULE_STANDARDS.md](../standards/BLUEPRINTS_TERRAFORM_MODULE_STANDARDS.md)
