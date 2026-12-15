# LADR-012: Standard Platform Stack

**Status:** Accepted
**Date:** 15 December 2026
**Owner:** Platform Engineering
**Supersedes:** N/A
**Superseded By:** N/A
**Related:** [LADR-013](LADR-013-foundry-adoption-model.md) · [roadmap/BLUEPRINTS_STANDARD_STACK.md](../roadmap/BLUEPRINTS_STANDARD_STACK.md)

---

## 1. Context

- **Existing situation:** ICS builds and runs the core platform for several customers. Each customer
  has its own stack. Two customers run Graphite with different collectors, both run Graylog, one has
  no CI and one has no secrets server. The tools were chosen mostly because the engineer knew them and
  because Grafana can read them.
- **Constraints:** Small operations teams (two people). Fleets of 50 to 120 VMs. Customers run
  different hypervisors (vSphere, Proxmox, Virtuozzo). Some customers cannot use AWS. The plan
  horizon is five years or more.
- **Drivers:** A new customer is onboarding. One customer leaves vSphere when its contract ends.
  Several tools have changed owner or licence (HashiCorp under IBM, MinIO archived, Opsgenie and
  Grafana OnCall OSS ending).
- **Risks of inaction:** Each customer keeps its own copy of the same automation, fixes do not
  reach all customers, and the stack ages without a review.

Engineer experience no longer separates the options: an agent knows all the tools. The people who fix
the platform at 2am are customer staff, vendors and later contractors, so the test is what the market
knows. "Grafana can read it" does not separate the options either: Grafana reads all of them.

### Criteria

| # | Criterion | Test |
|---|---|---|
| C1 | Hosts send data in open formats | A backend change touches the core hosts only, not the fleet hosts |
| C2 | No single vendor can change the terms | OSI licence, or foundation governance, or a fork with the same API exists |
| C3 | The project is alive | A release in the last 6 months, and many maintainers |
| C4 | Two people can operate it | Few stateful parts; the restore has passed a test |
| C5 | People can be hired for it | Job adverts; CNCF Tech Radar placement |

---

## 2. Decision

**We will deploy the stack below for every customer, with its contracts.** Each row has a named exit
and the trigger that starts it.

### Contracts (MUST, no tool named)

1. Hosts send metrics, logs and audit data in open formats: Prometheus exposition, syslog or OTLP.
2. Each customer has an off-site, S3-compatible object store. Backups, archives and IaC state use it.
3. Each stateful service rebuilds from code and then restores its data from the object store
   (rebuild and restore). A kept data disk is an optional speed-up in a hypervisor adapter. A cluster
   replica is not a backup.
4. Each stateful service has an off-host backup and a restore test less than 90 days old. A rebuild
   that restores counts as a test.
5. Placement:
   - A host that runs pipeline code does not run a secrets, identity or CA service, the log store,
     the scanner or a network entry point.
   - The remote access path and CI do not depend on the same host.
   - A service that holds secrets or signing keys shares its host only with services of the same kind.
   - The two hosts of a pair run on different hypervisor hosts.
   - A compliance scan is read-only. The layer that owns a setting fixes it.
6. Changes are contained to one service, file, unit or user. A global change needs a human risk call.
7. A requirement names its source: a finding, a contract term, a law or standard the customer must
   meet, or a named person. Industry practice with no source is a recommendation.

### Default stack

| Layer | Standard | Exit | Trigger for the exit |
|---|---|---|---|
| Hypervisor | Proxmox VE for new builds. vSphere and Virtuozzo through their own VM modules with the same inputs | — | — |
| OS | Ubuntu LTS. New customers start on 26.04 | Next LTS | Each LTS release |
| VM provisioning | Terraform HCL; only CI applies. The state backend is open: HCP Terraform, or OpenTofu with state in the S3-compatible store, encrypted on the client, applied inside a CI lock | — | Decided per the roadmap's Q2 |
| Configuration | Ansible, `blueprints.*` collections pinned by tag | — | — |
| Images | Packer | — | — |
| CI | The customer's code-host CI where it has one. Jenkins (JCasC) where it has none | — | — |
| Secrets | Vault. No Enterprise-only features | OpenBao (same API) | A Vault price or licence change that affects a customer |
| Internal certificates | step-ca where services need automatic issue and renewal. A private CA kept as files (`community.crypto`) for a small fixed set | — | — |
| Identity | Authentik. SSH certificates from step-ca after an Authentik login (roadmap) | Keycloak | Authentik stops meeting a requirement with a source |
| Metrics | Prometheus. node_exporter on every server. Targets generated from the inventory. An existing Telegraf agent MAY expose a Prometheus endpoint instead. Network devices are out of scope unless a customer contract names them | VictoriaMetrics (same query language) | Retention cost, or one node is not enough |
| Alerting | Prometheus rules and Alertmanager, in code. PagerDuty for pages, in an account the customer owns. Slack for the rest. A Watchdog alert that PagerDuty expects, so a dead monitoring stack pages | Another paging service with an Alertmanager receiver | PagerDuty price or terms |
| Dashboards | Grafana, provisioned from code | — | — |
| Logs | rsyslog over TCP with a disk-assisted queue, to Graylog with OpenSearch. Graylog Data Node replaces plain OpenSearch if the roadmap's Q1 test passes | Grafana Loki | OpenSearch work costs more than a move, or a Loki test at a store move fits |
| Log archive | A second rsyslog output writes daily files to the object store with Object Lock | — | — |
| Compliance and CVE checks | `oscap` with a CIS profile and the OS vendor's OVAL feed (Canonical for Ubuntu), run from CI, read-only | — | — |
| Network exposure scan | Greenbone Community Edition, only when a requirement with a source names network scanning | — | — |
| Containers | Docker Engine, one runtime per host | Podman with quadlets | The customer's main vendors support Podman |
| Packages | Aptly mirror | — | — |
| PostgreSQL | `blueprints.postgresql`: streaming replication with manual failover. pgBackRest to a repository host and the object store | Autobase (MIT, Patroni) | A requirement with a source asks for automatic failover |
| Object store | An off-site S3-compatible service. Garage on a second site where a customer cannot use cloud storage | Another S3-compatible service | Price, or a missing feature (Object Lock, conditional writes) |

---

## 3. Rationale

- **Metrics.** Graphite is in maintenance mode. Prometheus and OpenTelemetry are both "Adopt" on the
  CNCF Tech Radar, and Prometheus 3 takes OTLP directly. SNMP for Linux servers still needs `snmpd` on
  every host, so it was never agentless, and it gives 5-minute data with no systemd or per-filesystem
  detail. Inventory-generated targets make coverage measurable: a host in the inventory with no `up`
  series is a gap.
- **Paging.** Atlassian ends Opsgenie support on 5 April 2027. Grafana archived OnCall OSS on
  24 March 2026. PagerDuty is the market default.
- **Logs.** Graylog indexes every word, so full-text search is fast, and its pipelines parse, enrich
  and redact at ingest. Loki indexes labels only and has fewer stateful parts, but a word search across
  all hosts reads every chunk. Customers already run Graylog, so a move doubles the cost. Data Node
  is free in Graylog Open and manages OpenSearch versions and certificates, but its snapshot path is
  not yet tested. Graylog Open has no archive, so the archive is a second rsyslog
  output.
- **VM provisioning.** Not decided. For OpenTofu: the S3 backend uses the S3 API, not AWS; OpenTofu
  encrypts state on the client (since 1.7), and state holds secrets. For HCP Terraform: it is in use
  today, and it gives run history and managed locking. Its free tier is capped at 500 managed resources
  and one run at a time.
- **Containers.** Vendors publish Docker Compose files and support Docker. Two runtimes mean two sets
  of roles and two ways to debug. Neither runtime clusters usefully. High availability comes from host
  pairs and rebuild patterns.
- **PostgreSQL.** The customers' requirement is streaming replication with manual failover. The
  Patroni model adds etcd and three nodes for a requirement nobody has stated.
- **Rebuild and restore.** It needs nothing from the hypervisor, so it works on every customer's
  platform, including one with no automation. Each rebuild tests the restore.

---

## 4. Alternatives Considered

### Option A — Keep Graphite and SNMP for server metrics

| | |
|---|---|
| Pros | Already deployed; no migration |
| Cons | Graphite ecosystem no longer grows; SNMP data is coarse; fleet coverage was not reached |
| Reason rejected | Fails C3 and C5 |

### Option B — Grafana Loki as the log store

| | |
|---|---|
| Pros | One binary; object storage with Object Lock gives the archive |
| Cons | Slow full-text search; processing moves to the collector; every customer migrates |
| Reason rejected | Deferred. It is the named exit for logs |

### Option C — HCP Terraform (Terraform Cloud)

| | |
|---|---|
| Pros | Run history UI; managed locking |
| Cons | SaaS dependency; free tier capped at 500 resources and one run; agents to run |
| Reason rejected | Not rejected. Open (roadmap Q2) |

### Option D — A clustered OpenSearch, so the log store rebuilds without downtime

| | |
|---|---|
| Pros | No log store outage during a rebuild |
| Cons | Three nodes, TLS between nodes, rolling upgrades; a replica is not a backup; MongoDB stays single |
| Reason rejected | Sender disk queues cover a rebuild. Revisit when an outage stops an investigation |

### Option E — MinIO as the self-hosted object store

| | |
|---|---|
| Pros | Familiar |
| Cons | Binaries stopped in October 2025; repository archived in February 2026 |
| Reason rejected | Fails C3 |

### Option F — Kubernetes for the core services

| | |
|---|---|
| Pros | Scheduling, self-healing |
| Cons | Most core services are stateful; a control plane and storage drivers for about 15 services |
| Reason rejected | Fails C4 for a two-person team |

---

## 5. Consequences

- **Positive:** One stack to learn, test and fix. A backend can change without touching fleet hosts.
  The restore is tested on each rebuild.
- **Negative / tradeoffs:** Existing customers migrate metrics and IaC state. A restore-based rebuild
  has downtime equal to the restore time. ICS alone maintains the PostgreSQL automation.
- **Migration impact:** Each customer moves a component when that component next changes. New
  customers start on this stack.

---

## 6. Implementation Notes

- **Rollout:** [roadmap/BLUEPRINTS_STANDARD_STACK.md](../roadmap/BLUEPRINTS_STANDARD_STACK.md).
- **Validation:** The reference platform in the lab passes the roadmap's proof tests.
- **Review trigger:** Once a year, or when an exit trigger in §2 fires.

---

## 7. References

- [CNCF Tech Radar Q3 2026](https://www.cncf.io/wp-content/uploads/2026/11/CNCF-Tech-Radar-survey-W5-261020-3.pdf)
- [Prometheus 3 and OpenTelemetry](https://grafana.com/blog/prometheus-3-0-and-opentelemetry-a-practical-guide-to-storing-and-querying-otel-data/)
- [Atlassian: Opsgenie end of support](https://www.atlassian.com/blog/announcements/evolution-of-it-operations)
- [Grafana OnCall OSS archived](https://grafana.com/docs/oncall/latest/set-up/open-source/)
- [Graylog Data Node](https://go2docs.graylog.org/current/downloading_and_installing_graylog/install_graylog_data_node.htm)
- [OpenTofu S3 backend](https://opentofu.org/docs/language/settings/backends/s3/) · [OpenTofu state encryption](https://opentofu.org/docs/language/state/encryption)
- [HCP Terraform legacy free plan end of life](https://support.hashicorp.com/hc/en-us/articles/47520801288083-End-of-Life-Notice-for-HCP-Terraform-Legacy-Free-Plan)
- [InfoQ: MinIO and S3 API alternatives](https://www.infoq.com/news/2025/12/minio-s3-api-alternatives)
- [Autobase (MIT core)](https://github.com/autobase-tech/autobase)
- [Ubuntu 26.04 Podman package](https://packages.ubuntu.com/km/resolute/amd64/podman)
