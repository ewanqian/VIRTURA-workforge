# workforge Skills

**Status:** `active`  
**Layer:** Work Execution Skills  
**Last Updated:** 2026-04-01

---

## Purpose

This is the **work execution layer** where client-facing and delivery skills are installed.

workforge skills handle **professional operations**: client management, project delivery, business workflows, and self-management as a working professional.

---

## Skill Categories

### 1. Client Ops (客户运维)

Skills for managing client relationships and communications:

- `client-onboarding-handler` — Initial client intake and briefing
- `proposal-generator` — Create proposals and estimates
- `follow-up-scheduler` — Manage follow-ups and check-ins
- `feedback-collector` — Gather and organize client feedback

### 2. Delivery (项目交付)

Skills for executing and delivering work:

- `project-checkpoint-manager` — Track milestones and deliverables
- `quality-control-checker` — Review work before delivery
- `delivery-packager` — Prepare final deliverables
- `revision-tracker` — Manage revision cycles

### 3. Self-Management (自我管理)

Skills for maintaining professional practice:

- `time-tracker` — Log time and track productivity
- `invoice-preparator` — Prepare invoices and payment tracking
- `capacity-planner` — Manage workload and availability
- `boundary-enforcer` — Protect focus time and limits

### 4. Business Ops (业务运维)

Skills for business administration:

- `contract-reviewer` — Review contract terms and risks
- `pricing-calculator` — Calculate project pricing
- `tax-prep-organizer` — Organize materials for tax preparation
- `networking-followup` — Manage professional connections

---

## How Agents Should Use This Layer

**Priority Order:**
1. Read this `skills/README.md` first
2. Check `skills/registry.md` for available skills
3. Execute relevant skills for work tasks
4. Reference `projects/`, `clients/`, `templates/` as supporting materials

**Key Principle:**  
**Skills are the first abstraction layer.** Documents support skills, not vice versa.

---

## Directory Structure

```
skills/
├── README.md              # This file
├── registry.md            # Skill registry with status
├── client-ops/            # Client relationship management
├── delivery/              # Project execution and delivery
├── self-management/       # Professional self-management
└── business-ops/          # Business administration
```

---

## Relationship to Other Repos

| Repository | Layer | Purpose |
|------------|-------|---------|
| **Forge** | Personal Installed | Ewan's cognition + persona skills |
| **workforge** | Work Execution | Client ops, delivery, business workflows |
| **RepoForge** | Public Explanation | Show skill-based governance publicly |
| **SpacePort** | Source Layer | Research lab → skill mother templates |

**Key Boundaries:**
- **Personal cognition and memory stay in Forge**
- **Work execution happens in workforge**
- **Public explanation stays in RepoForge**
- **Source skills come from SpacePort**

---

## For New Agents

When you enter workforge:
1. You are in the **work execution layer**
2. Skills here are **professional and client-facing**
3. Always check `skills/registry.md` before assuming how to operate
4. Do not mix personal skills (Forge) with work skills (workforge)
5. Respect client confidentiality and business boundaries

---

## Migration Notes

**Previous State:** workforge was a "documentation warehouse" for work records  
**New State:** workforge is a "skill-based execution layer" for professional work

The shift:
- From: storing work documents and notes
- To: executing work through installed skills
- Documents become supporting materials, not primary organization

---

**Source of Truth:** `skills/registry.md`  
**Maintenance:** Update this file when new skill categories are added
