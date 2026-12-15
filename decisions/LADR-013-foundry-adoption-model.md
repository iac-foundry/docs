# LADR-013: Foundry Adoption Model

**Status:** Accepted
**Date:** 15 December 2026
**Owner:** Platform Engineering
**Supersedes:** N/A
**Superseded By:** N/A
**Related:** [LADR-001](LADR-001-blueprints-composable-collections.md) · [LADR-002](LADR-002-integrations-separated-from-core.md) · [LADR-012](LADR-012-standard-platform-stack.md) · [standards/REPO_VISIBILITY_AND_PROTECTION.md](../standards/REPO_VISIBILITY_AND_PROTECTION.md)

---

## 1. Context

- **Existing situation:** The foundry was designed as a product for any organisation before a second
  customer used it: a component, integration and platform layer model, separate integration
  collections, and eight design principles. No paying customer consumes it. Two customers each built
  their own copy of the same automation, so each fix is made once per customer.
- **Licences today:** The collections state MIT in `galaxy.yml` but have no LICENSE file. The
  Packer and Terraform templates carry an "Internal Use License" for "Customers of ICS" only, so a
  customer that leaves arguably loses the right to its own build templates.
- **Ownership:** No customer has a written agreement on who owns the code ICS writes for it.
- **Drivers:** A new customer is onboarding. Shared collections make onboarding faster (for example a
  PostgreSQL server with backups).

### Criteria

| # | Criterion | Test |
|---|---|---|
| F1 | Onboarding is fast | A new customer reaches the baseline stack (LADR-012) in a set number of days |
| F2 | Fixes reach every customer | A security fix reaches every customer as a pin bump within 14 days |
| F3 | The customer can leave | Without ICS, the customer can legally and technically run, change and rebuild everything, with nothing fetched from an ICS-only source |
| F4 | Complexity stays capped | No customer value in shared code; no role switch that exists for one customer only |
| F5 | Ownership is clear | This record states who owns each repo |

---

## 2. Decision

**We will run a thin, open foundry that customers mirror and pin.**

1. **Rule of two.** A role or module moves into the foundry when a second customer needs it. Until
   then it lives in the customer's repo.
2. **Community first.** Where a maintained community collection fits, use it and keep only the
   configuration in the foundry.
3. **One collection per service domain** (for example `blueprints.postgresql`). New domains get no
   separate integration collection. The roadmap reviews LADR-001 and LADR-002 against this rule.
4. **Licence.** Every foundry repo carries an Apache-2.0 LICENSE file. It replaces the Internal Use
   License, and `galaxy.yml` states the same licence.
5. **Ownership.** ICS owns the foundry and licenses it to each customer under Apache-2.0. The customer
   owns its own repos: inventory, variables, customer-only roles and its documentation.
6. **Distribution.** Each customer mirrors the released foundry repos into its own code host and pins
   tags. No customer host fetches from an ICS-only source at run time.
7. **Existing customer code.** Code written for one customer moves into the foundry at its next
   change. The customer keeps an Apache-2.0 right to it.
8. **Requirements name their source.** A requirement in foundry docs names a finding, a contract term,
   a law or standard, or a named person. Industry practice with no source is a recommendation.

---

## 3. Rationale

- **Benefits:** F1 and F2 from shared, tested code. F3 from the open licence and the mirror. F4 from
  the rule of two, which stops design for customers that do not exist yet.
- **Tradeoffs accepted:** ICS maintains release discipline for each collection. Customers pin and
  bump versions.
- **Security considerations:** The foundry repos stay private (REPO_VISIBILITY_AND_PROTECTION). The
  Apache-2.0 licence grants rights to customers and does not make the code public.

---

## 4. Alternatives Considered

### Option A — Fully customer-owned code, copied in at onboarding

| | |
|---|---|
| Pros | Simple ownership; no release coordination |
| Cons | Fixes do not flow (F2 fails); copies drift |
| Reason rejected | Customers already hold three diverged copies of the same services |

### Option B — The foundry as first designed

| | |
|---|---|
| Pros | Shared code |
| Cons | Layers and integration collections for customers that do not exist (F4 fails); unclear licence (F3, F5) |
| Reason rejected | It was walked back for its complexity |

### Option D — Templates (`copier`) that generate code into the customer repo

| | |
|---|---|
| Pros | Full customer ownership; fast start |
| Cons | Each update is a three-way merge per customer, so F2 is partial |
| Reason rejected | Kept as a tool for consumer repo scaffolding, not for service logic |

---

## 5. Consequences

- **Positive:** New customers start from tested code. Customers keep the right to everything they use.
- **Negative / tradeoffs:** Customers pin and bump foundry versions.
- **Migration impact:** Each customer moves a role to the foundry release at that role's next change.

---

## 6. Implementation Notes

- **Rollout:** Stage 0 of [roadmap/BLUEPRINTS_STANDARD_STACK.md](../roadmap/BLUEPRINTS_STANDARD_STACK.md).
- **Validation:** F1–F5, checked at the first new customer's onboarding.
- **Review trigger:** A customer asks to leave, or a role needs a switch for one customer only.
