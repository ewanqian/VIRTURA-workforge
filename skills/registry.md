# workforge Skill Registry

**Status:** `active`  
**Layer:** Work Execution Skills  
**Last Updated:** 2026-04-01

---

## Registry Format

| Skill | Category | Status | Source of Truth | Best For | Output |
|-------|----------|--------|-----------------|----------|--------|
| [skill-name](path/) | category | status | source | use case | output format |

---

## Client Ops (客户运维)

| Skill | Category | Status | Source of Truth | Best For | Output |
|-------|----------|--------|-----------------|----------|--------|
| [client-onboarding-handler](client-ops/client-onboarding-handler/) | client-ops | proposed | clients/ + briefing templates | Initial client intake, requirement gathering, expectation setting | onboarding summary |
| [proposal-generator](client-ops/proposal-generator/) | client-ops | proposed | past proposals + pricing guidelines | Create proposals, estimates, scope documents | proposal draft |
| [follow-up-scheduler](client-ops/follow-up-scheduler/) | client-ops | proposed | client list + communication log | Schedule follow-ups, check-ins, nurture relationships | follow-up plan |
| [feedback-collector](client-ops/feedback-collector/) | client-ops | proposed | project completions + feedback forms | Gather and organize client feedback, testimonials | feedback summary |

---

## Delivery (项目交付)

| Skill | Category | Status | Source of Truth | Best For | Output |
|-------|----------|--------|-----------------|----------|--------|
| [project-checkpoint-manager](delivery/project-checkpoint-manager/) | delivery | proposed | project plans + milestone definitions | Track milestones, deliverables, timeline adherence | checkpoint report |
| [quality-control-checker](delivery/quality-control-checker/) | delivery | proposed | quality standards + delivery checklists | Review work before delivery, catch errors | QC checklist |
| [delivery-packager](delivery/delivery-packager/) | delivery | proposed | project files + delivery requirements | Prepare final deliverables, organize assets | delivery package |
| [revision-tracker](delivery/revision-tracker/) | delivery | proposed | revision history + client feedback | Manage revision cycles, track changes | revision log |

---

## Self-Management (自我管理)

| Skill | Category | Status | Source of Truth | Best For | Output |
|-------|----------|--------|-----------------|----------|--------|
| [time-tracker](self-management/time-tracker/) | self-management | proposed | time logs + project records | Log time, track productivity, analyze patterns | time report |
| [invoice-preparator](self-management/invoice-preparator/) | self-management | proposed | completed work + payment terms | Prepare invoices, track payments | invoice draft |
| [capacity-planner](self-management/capacity-planner/) | self-management | proposed | calendar + current workload | Manage workload, availability, prevent overcommitment | capacity plan |
| [boundary-enforcer](self-management/boundary-enforcer/) | self-management | proposed | working hours + priority list | Protect focus time, enforce limits, say no gracefully | boundary note |

---

## Business Ops (业务运维)

| Skill | Category | Status | Source of Truth | Best For | Output |
|-------|----------|--------|-----------------|----------|--------|
| [contract-reviewer](business-ops/contract-reviewer/) | business-ops | proposed | contract templates + legal guidelines | Review contract terms, identify risks, suggest modifications | contract review |
| [pricing-calculator](business-ops/pricing-calculator/) | business-ops | proposed | pricing model + cost data | Calculate project pricing, estimate profitability | pricing breakdown |
| [tax-prep-organizer](business-ops/tax-prep-organizer/) | business-ops | proposed | financial records + expense logs | Organize materials for tax preparation | tax prep checklist |
| [networking-followup](business-ops/networking-followup/) | business-ops | proposed | contact list + event notes | Manage professional connections, event follow-ups | networking plan |

---

## Status Legend

| Status | Meaning |
|--------|---------|
| `active` | Currently in use, primary operating skill |
| `proposed` | Defined but not yet implemented |
| `experimental` | Being tested, may change |
| `legacy` | Superseded by newer skill, kept for reference |
| `deprecated` | Should not be used, will be removed |

---

## How to Add New Skills

1. Create skill directory under appropriate category folder
2. Write `SKILL.md` following the standard template
3. Add entry to this registry
4. Update `skills/README.md` if adding new category
5. Commit with clear message: `feat(skill): add [skill-name] for [purpose]`

---

## Standard SKILL.md Template

```markdown
# skill-name

## Purpose
What problem this skill solves.

## Best For
List of applicable tasks.

## Not For
What this skill should not be used for.

## Inputs
Required input materials.

## Source of Truth
Which repositories/pages/docs to trust.

## Operating Rules
Judgment rules that must be followed during execution.

## Output Format
Required output structure.

## Failure Modes
Most common errors to avoid.

## Escalation
When to stop and ask for human judgment.
```

---

## Migration Notes

**Previous State:** workforge was organized around documentation and records  
**New State:** workforge is organized around executable skills

**What Changes:**
- Skills become the primary abstraction
- Documents support skill execution
- Workflows are encoded in skills, not just described in docs
- Agents execute skills rather than "figure things out from docs"

**What Stays:**
- All existing project records, client notes, templates remain valuable
- They become **supporting materials** for skills
- Historical data is preserved, just recontextualized

---

**Maintenance:** Update this file whenever a skill is added, modified, or status changes  
**Source of Truth:** This file is the canonical registry for all workforge skills
