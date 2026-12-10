# PQC AO Demo Setup

Everything needed to go from an empty environment to a working demo of PQC
discovery, AI triage, and governed remediation on Ansible Automation
Orchestrator. Follow top to bottom.

Canonical plan: `docs/plan/pqc-ao-demo-plan.md`.

## What gets built

| Piece | Where |
|---|---|
| Execution environment (pqc.ansible + network collections) | `setup/ee/` |
| AAP resources as code (project, inventory, job templates) | `setup/aap_configuration.yml` + `setup/aap_configuration/` |
| Demo fleet inventory (groups carry environment context) | `setup/inventory/hosts.yml` |
| Vulnerable fleet seeding | `setup/seed_fleet.yml` |
| Discovery wrapper publishing set_stats artifacts | `setup/playbooks/pqc_discover.yml` |
| Remediation wrapper with dry-run and risk-class scope control | `setup/playbooks/pqc_remediate.yml` |
| Mattermost notification playbook | `setup/playbooks/notify_mattermost.yml` |
| Workflow exports (V1 pipeline, V2 hero) | `workflows/` |
| Local tests (no managed hosts needed) | `tests/` |

## Prerequisites

- An AAP / Automation Orchestrator instance the demo fleet can reach.
- 4 to 6 RHEL 9 hosts (seeded vulnerable) plus one RHEL 10.1+ host (healthy).
  The network phase adds two Arista cEOS containers; not needed for V1.
- A Mattermost instance, bot token, and channel for notifications.
- Podman and ansible-builder on your build machine.
- Ansible core 2.18 or newer for local tests (a venv works:
  `python3.12 -m venv .venv && .venv/bin/pip install 'ansible-core>=2.18'`).

## 1. Build and push the execution environment

```bash
ansible-builder build -f setup/ee/execution-environment.yml -t pqc-ao-ee:latest -v 3
podman tag pqc-ao-ee:latest <your-registry>/pqc-ao-ee:latest
podman push <your-registry>/pqc-ao-ee:latest
```

Adjust the image reference in `setup/aap_configuration/execution_environments.yml`
to match your registry.

The EE pins `pqc.ansible` to a specific upstream commit for reproducibility
(`setup/ee/requirements.yml`). When upstream publishes a release, pin the
version instead.

## 2. Create the credentials

Create these in the AAP UI (they hold secrets, so they are not committed):

- `PQC Demo Machine Credential`: Machine type, SSH access to the demo fleet,
  become enabled.
- `PQC Demo Network Credential` (network phase): Machine type, SSH access to
  the cEOS devices.

If you use different names, update `setup/aap_configuration/job_templates.yml`.

## 3. Configure AAP as code

Point the project at your copy of this repository first
(`setup/aap_configuration/projects.yml`, `scm_url`), then:

```bash
ansible-galaxy collection install infra.aap_configuration ansible.platform ansible.controller
ansible-playbook setup/aap_configuration.yml \
  -e aap_hostname=https://<your-aap> \
  -e aap_username=admin \
  -e aap_password='<password>'
```

This creates the project, the `PQC Demo Inventory` with a project-backed
inventory source on `setup/inventory/hosts.yml`, the EE record, and the job
templates. Edit `setup/inventory/hosts.yml` with your fleet addresses and
sync the project when done.

## 4. Seed the vulnerable fleet

```bash
ansible-playbook setup/seed_fleet.yml -i setup/inventory/hosts.yml
```

Seeds per host (idempotent, rerunnable):

- Classical RSA self-signed certificate in `/etc/pki/tls/certs` and an nginx
  vhost allowing TLS 1.2
- sshd drop-in with classical-only KexAlgorithms
- crypto-policy DEFAULT
- RPM multisig plugin absent

The healthy host (`pqc_seed_profile: healthy` in the inventory) is excluded.
After seeding, run the `PQC Discovery (Servers)` job template and confirm the
fleet score lands near 28 percent. Tune the number of failing rules per host
if your fleet differs from the plan's shape (plan section 8.4).

## 5. Import and run the workflows

### V1, discovery and compliance report

1. In the AO UI, import `workflows/v1-discovery-report.json`.
2. Replace the placeholders in the two notify nodes:
   `mattermost_instance`, `mattermost_channel_id`, `mattermost_token`.
3. Run it. Expected: discovery job completes, the Switch routes on
   `${discover.artifacts.pqc_compliance_decision}`, and the report lands in
   Mattermost.

### V2, the hero: AI triage with blast radius and governed remediation

Prerequisites beyond V1:

- An LLM credential configured in AO for Task Agent (agentic) nodes; assign
  it to the `prioritizer` and `exec_summary` nodes after import.
- An approver user or group for the `Apply PQC Hardening` approval node. Set
  a short decision window with a deny fallback so an unattended run cannot
  hang.

Steps:

1. Import `workflows/v2-ai-triage.json`.
2. Replace the Mattermost placeholders in the three notify nodes.
3. Wire the LLM credential into the two agentic nodes.
4. Run it against the seeded fleet. Expected flow: discovery artifacts feed
   the prioritizer; safe-class fixes (nginx TLS) apply immediately without
   approval; the caution-class changes (sshd KEX, crypto-policy) run as a
   dry run first, and the approval card shows the staged change counts from
   that dry run plus the estate overview and risk summary; approving
   applies the caution fixes and the rescan shows the score move toward 57
   percent; the executive summary (with per-profile compliance statement)
   lands in Mattermost. Denying posts the deferred notification, which
   notes that safe fixes were already applied.

Flow detail (see `workflows/v2-ai-triage.json`):

- `route_switch` sends compliant runs straight to notification and safe
  runs to `apply_safe` (`pqc_scope: safe`).
- `caution_switch` gates the approval path on `has_caution`.
- `preflight` runs the remediation wrapper with `pqc_dry_run: true` and
  `pqc_scope: caution`; it publishes `pqc_staged_changes` and
  `pqc_staged_hosts`, which the approval card quotes.
- `apply_caution` runs with `pqc_scope: caution`, so the run history proves
  the approval gated exactly the caution-class changes.
- `exec_summary` produces `compliance_statement`: one sentence per profile
  (CNSA 2.0, NIST IR 8547, NIST IR 8547 high impact, PCI DSS 12.3.3, EU
  PQC high risk, BSI TR-02102-1) this run moved. The prioritizer maps
  items to those six identifiers only; DORA and NYDFS appear as business
  context. When the collection's `discover_and_qualify` playbook (profile
  scoring, added 2026-12-04) is pulled in, the discovery wrapper will also
  publish measured `pqc_profile_scores`.

Both workflows use a manual trigger. Switch to a schedule trigger in the UI
when the demo runs unattended; the rest of each workflow is
trigger-agnostic.

## Artifact contract

The discovery job publishes these set_stats artifacts; every workflow
version builds on them:

| Artifact | Meaning |
|---|---|
| `pqc_fleet_score` | Fleet compliance score, float |
| `pqc_compliance_decision` | `compliant` or `action_required` (score at or above threshold, default 80) |
| `pqc_host_count` | Hosts scanned |
| `pqc_findings` | Failing findings with rule metadata (severity, disruption, aap_impact, aap_impact_reason, automation, role) |
| `pqc_host_context` | Per-host environment and service role, derived from inventory groups |
| `pqc_summary_counts` | Failing counts by severity, impact, automation |
| `pqc_top_findings` | Top failing rules with host counts, text |
| `pqc_severity_high` / `pqc_severity_medium` / `pqc_severity_low` | Flattened severity counts |
| `pqc_manual_count` | Flattened manual remediation count |
| `pqc_cbom_component_count` | CBOM components across the fleet |

## Design note: no Script nodes

The AO Script node is not GA (security hold as of 2026-12-04). All
deterministic reshaping (fleet summary, context enrichment) runs inside the
wrapper playbooks and flows through set_stats, so every workflow also runs
on deployments where Script is disabled. See the build decision note in
plan section 6. Scope note: V3 (Loop fleet engine) and V4 (event-driven)
were dropped from the demo on the same date; V2 is the hero.

## Local tests

Without any managed host, using the venv:

```bash
.venv/bin/ansible-playbook tests/test_pqc_publish.yml -i tests/inventory.yml
```

Covers: fleet score math, failing-only filtering, automation classification,
context derivation from groups, severity counts, routing decision string,
top findings text, and CBOM file output.

Mattermost notification can be tested against the local mock:

```bash
python3 tests/mock_mattermost.py 18654 &
.venv/bin/ansible-playbook setup/playbooks/notify_mattermost.yml \
  -e notify_mode=report \
  -e mattermost_instance=http://127.0.0.1:18654 \
  -e mattermost_token=mocktoken \
  -e mattermost_channel_id=test \
  --extra-vars '{"pqc_fleet_score": 28.6}'
cat tests/mock_mattermost_received.json
```

Note: pass values containing spaces as JSON (`--extra-vars '{...}'`); the
key=value form truncates at the first space.

## Verification status

| Item | Status |
|---|---|
| Discovery wrapper aggregation logic | Tested locally, `tests/test_pqc_publish.yml` |
| CBOM generation | Tested locally with synthetic reports |
| Notify playbook, all five modes | Tested locally against `tests/mock_mattermost.py` |
| Seed playbook | Syntax checked; needs real RHEL hosts |
| EE build | Not built yet; needs build machine |
| AAP configuration | Not run yet; needs demo AAP instance |
| V1 workflow import and run | Not run yet; needs demo AO instance |
| V2 workflow import and run (AI triage, approval, both paths) | Not run yet; needs demo AO instance with LLM credential |
| Prioritizer prompt against a real LLM | Not run yet; needs LLM credential |
| 28 to 57 score movement | Not verified yet; needs seeded fleet |

Anything marked "needs" is pending environment access, not pending design.
