# ASFDK C# Governance

---

## Original Vision

This repository is part of the **NeuroLift Technologies** ecosystem. The original vision is recorded in the NeuroLift Project Hub (Notion) and is reproduced here so that every repository states and shows the intent it was built from.

> **Mission:** Transforming neurodivergent support through privacy-first AI technology.
>
> **Core Vision:** To create a world where neurodivergent professionals are not just accommodated, but empowered, with ADHD viewed not as a limitation but as a unique cognitive advantage waiting to be unleashed.

**Guiding commitments:**

- **Privacy-first architecture:** 100% local processing, zero data exposure, military-grade encryption, complete user control.
- **TOI-OTOI Framework:** humans define their Terms of Interaction; orchestrated agents honor them.
- **Avatar to Aide to Advocate:** AI that develops genuine understanding through lived experience before it assists.
- **Nothing About Us Without Us:** neurodivergent community-driven development.

**Source:** [NeuroLift Technologies Project Hub (Notion)](https://app.notion.com/p/273555e42dea816daedbe67a639d308d), with the Complete AI-Fusion Framework Vision analysis (TOI/OTOI Communication Sprint, 2025-09-18).


**ASFDK Solidarity Framework port to C#/.NET** — providing TOI/OTOI/ASFDK compliance for .NET ecosystems.

## Repository Overview

This is the C#/.NET port of the NeuroLift Technologies ASFDK (Solidarity Framework Development Kit), enabling governance-aware AI systems in the .NET ecosystem.

**Document ID:** ORG-DEV-OTOI-1.0.3  
**Governed by:** Solidarity Framework | HAIEF  
**Related repositories:**
- `NeuroLift-Technologies/asfdk` — Original ASFDK (Python/TypeScript)
- `NeuroLift-Technologies/asfdk-kotlin` — Kotlin port
- `NeuroLift-Technologies/asfdk-cplus` — C/C++ port
- `NeuroLift-Technologies/asfdk-harness` — ASFDK harness/runtime

## Structure

```
asfdk-csharp/
├── AGENTS.md              # Agent registry
├── CLAUDE.md              # Agent session directives
├── NLT-DEV-OTOI.md        # Org-level governance contract
├── nltotoi.json           # Discovery manifest
├── templates/             # OTOI Section 3 formats
│   ├── agent-registration.json
│   ├── handoff-record.json
│   ├── escalation.md
│   └── intent-log.md
├── ISSUE_TEMPLATE/        # GitHub issue forms
├── PULL_REQUEST_TEMPLATE/ # PR checklist
├── SOPs/                  # Standard operating procedures
├── .github/workflows/     # CI governance validation
│   └── validate-governance.yml
└── .nltotoi/              # Namespace structure
    ├── README.md
    ├── index/
    │   └── governance-files.md
    ├── agent-registration.json
    └── scripts/
        └── validate-governance.sh
```

## Quick Start

```bash
# Validate governance compliance
bash .nltotoi/scripts/validate-governance.sh

# All 22 checks pass when properly configured
```

## Agent Registration

All agents must self-register per OTOI Section 3. Store registration in `docs/agent-log/registrations/` or log to the active thread record.

See `templates/agent-registration.json` for the registration format.

## Governance Validation

Run the validation script to verify all governance files are present and valid:

```bash
bash .nltotoi/scripts/validate-governance.sh
```

Expected output: `✅ Governance validation PASSED — all 22 checks OK`

## Related Projects

- **asfdk** — Original ASFDK (Python/TypeScript)
- **asfdk-kotlin** — Kotlin port
- **asfdk-cplus** — C/C++ port (sister repo)
- **asfdk-csharp** — This repo: C#/.NET port
- **asfdk-harness** — ASFDK runtime/control plane

## License

Internal use only — NeuroLift Technologies organization.