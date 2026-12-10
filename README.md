# PQC AO Demo

Post-quantum cryptography (PQC) discovery, AI triage, and governed remediation, built as an Ansible Automation Orchestrator (AO) demo.

Built on Nuno Martins' [pqc.ansible](https://github.com/nmartins0611/pqc.ansible) collection and his AAP demo (discovery, CFF and CBOM reporting, validated remediation, fleet score 28.6% to 57%), expanded for Orchestrator with:

- **Estate understanding first**: the AI step opens with a plain-language read of what the scan found and where the weakness concentrates, so a security manager knows their PQC exposure before any change is proposed
- **Task Agent (AI step) triage** that turns Common Findings Format output into a priority-ordered remediation backlog, grounded in infrastructure context (environment, service role) and rule metadata (severity, disruption, AAP impact)
- **Blast-radius analysis**: for every proposed crypto change, what breaks, which services are affected, what must be true before the change is safe, and how to roll back
- **Governance and audit trail**: caution-class changes (SSH KEX, crypto-policy, network management planes) wait for an approval card carrying the AI-written risk summary; safe fixes apply immediately; the run history is the compliance artifact
- **Verified remediation**: every change is validated (sshd -t, nginx -t) before it is kept, a rescan proves the score moved, and an AI-written executive summary closes the loop
- **Mixed estate coverage**: RHEL fleet plus network devices (SSH KEX and management TLS on network OS)

News hook: on December 2, 2026, Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle published a joint statement backing U.S. government guidance to adopt NIST PQC algorithms as soon as possible. Harvest-now-decrypt-later makes "as soon as possible" literal.

## Demo shape

One hero workflow (V2, AI-triaged remediation with blast radius) plus a no-AI pipeline version (V1, discovery and compliance report). The V3 Loop fleet engine and V4 event-driven variants were scoped out on 2026-12-04; see the plan for the decision record.

## Status

Phase 1 content built and locally tested (discovery and remediation wrappers, notify playbook, fleet seeding, AAP resources as code, EE definition, V1 and V2 workflow exports). Pending: demo environment access for EE build, AAP apply, workflow import, and the 28-to-57 score verification. Full plan: [docs/plan/pqc-ao-demo-plan.md](docs/plan/pqc-ao-demo-plan.md). Setup instructions: [setup/README.md](setup/README.md).

## Repository layout

```
docs/plan/     the demo plan (canonical)
workflows/     exported AO workflow JSON definitions (V1, V2)
setup/         discovery, remediation, notify, seeding, AAP config, EE
tests/         local tests, no managed hosts needed
.claude/       Claude Code project rules
```

## Reference material

- [pqc.ansible collection](https://github.com/nmartins0611/pqc.ansible) (upstream automation content)
- [AO demos catalog](https://ansible-tmm.github.io/aap-orchestrator-demos/) (demo conventions this follows)
- AO node contracts and data flow: `~/work/src/ao-learning-path/reference/` (local)
