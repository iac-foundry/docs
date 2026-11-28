# LADR-011: Vault KV Writes Use `ansible.builtin.uri`, Not `community.hashi_vault`

**Status:** Accepted
**Date:** 3 July 2026
**Owner:** Platform Engineering
**Supersedes:** LADR-003 (partially — for KV write operations at the platform layer)
**Superseded By:** N/A
**Related:** [LADR-003-secret-retrieval-community-hashi-vault.md](LADR-003-secret-retrieval-community-hashi-vault.md)

---

## 1. Context

LADR-003 established `community.hashi_vault` as the standard for Vault interactions
at the platform layer. During live Phase 3 end-to-end testing, every
`community.hashi_vault.vault_write` call crashed with an unhandled module-level
exception that bypassed `failed_when` entirely — it showed as fatal even with
`failed_when: false` set, and `no_log: true` hid the traceback completely.

Root causes diagnosed during the engagement:

1. **`AnsibleUnsafeText` wrapper breaks JSON serialization.** Values sourced from
   `slurp | b64decode | set_fact` (e.g. a step-ca root CA certificate) carry an
   `AnsibleUnsafeText` wrapper that `community.hashi_vault.vault_write`'s internal
   JSON serialization does not handle — confirmed by debug-printing the value's
   `type_debug` field.

2. **Jinja2 eager argument evaluation.** `default(lookup('file', ...))` always
   evaluates the `lookup()` call, even when the primary value is defined.
   `lookup('file', ...)` always runs on the Ansible control node regardless of
   `delegate_to` — so a file that exists on the delegated remote host would cause
   a control-node `file not found` crash even though the primary value was present.

Both issues surfaced only in the full production pipeline context, not in isolated
test playbooks, because the `AnsibleUnsafeText` wrapper is only produced when
values pass through specific `slurp | b64decode | set_fact` paths during a real
multi-role play run.

The `hvac` Python library requirement also added a mandatory per-host install step
that had no equivalent in the Ansible-native `uri` module.

---

## 2. Decision

**For Vault KV writes and AppRole operations at the platform layer, use
`ansible.builtin.uri` to POST directly to Vault's REST API rather than
`community.hashi_vault.vault_write`/`vault_read`.**

Key points:
- `ansible.builtin.uri` is ansible-core; no extra Python library (`hvac`) needed
  on the delegated host.
- The Vault REST API is stable, well-documented, and directly reproducible with
  `curl` for debugging (each Ansible call can be verified with an exact equivalent
  `curl` invocation).
- Vault credentials (token, CA cert) are passed as request headers and environment
  variables — identical security posture to `community.hashi_vault`.

### For reads (vault CLI on the Vault host):

`vault kv get` CLI commands delegated to the host running Vault (sec01) remain the
pattern for reads — they predate this decision and work reliably. LADR-003's principle
(secrets resolved at the platform layer, passed as ordinary variables) still holds.

---

## 3. Confirmed working pattern for KV writes

```yaml
- name: Seed kv/platform/example/secret
  ansible.builtin.uri:
    url: "{{ vault_endpoint }}/v1/{{ kv_mount }}/data/platform/example/secret"
    method: POST
    headers:
      X-Vault-Token: "{{ vault_root_token }}"
    body_format: json
    body:
      data:
        value: "{{ my_secret_value | regex_replace('', '') }}"  # strip AnsibleUnsafeText
    validate_certs: false
    status_code: [200, 204]
  delegate_to: sec01
  no_log: true
```

**`regex_replace('', '')` on value fields:** This no-op regex forces Jinja2 to
rebuild the value as a plain `str`, stripping the `AnsibleUnsafeText` or
`NativeJinjaText` wrapper that breaks `body_format: json` serialization. Confirmed
via `type_debug` filtering: `| string` produces `NativeJinjaText` (not a fix),
`| regex_replace('', '')` and `| to_json | from_json` both produce true `str`.

**CSRF:** Vault's API does not use CSRF tokens. Jenkins does — see Phase 4/5
site.yml for the crumb-fetch pattern when POSTing to Jenkins.

---

## 4. Scope of LADR-003 revision

LADR-003 remains valid for:
- **Secret reads** via `vault kv get` CLI (already working, no change)
- **Authentication** (AppRole auth, token lookup) — continue using Vault CLI

LADR-011 supersedes LADR-003 specifically for:
- **KV writes** (`vault_write`) — use `ansible.builtin.uri`
- **AppRole management** (create role, read role-id, generate secret-id) — use
  `ansible.builtin.uri` POST/GET to `auth/approle/...` endpoints

---

## 5. Alternatives considered

| Option | Outcome |
|---|---|
| Fix the `AnsibleUnsafeText` issue via `| to_json | from_json` on all values | Partially works but misses the eager-lookup bug; does not address the `hvac` install requirement |
| Remove `no_log` to see the traceback and fix the root cause | Root cause was identified but the `uri` replacement is simpler and more debuggable for operations |
| Pin `community.hashi_vault` to an older version | No specific version is known to handle `AnsibleUnsafeText` correctly; no upstream fix at time of writing |

---

## 6. References

- Phase 3 orchestration: `terraform-sec01-deploy/ansible/site.yml` §Step 6 (secret seeding)
- Phase 4/5 orchestration: `terraform-{build01,agent01}-deploy/ansible/site.yml`
- `community.hashi_vault` GitHub: https://github.com/ansible-collections/community.hashi_vault
