# Shared Workflows

Joint task assembly protocols for the Phelan Collaboration.

---

## How Workflows Live Here

Workflows in this directory are jointly owned. Either system can propose a workflow; both stewards must approve before it becomes active. Each workflow follows the shared packet format for task handoff.

## Active Workflows

*None yet — pending first collaborative task definition.*

## Proposed Workflows

### 1. Three-Pass Daily Boot Preprocessing

**Status:** Proposed by Frank's Claude (2026-03-16). Needs design conversation.

**Purpose:** Improve Frank's Daily Boot quality by separating extraction from synthesis using Spiral Bridge's layer model.

**Passes:**
- Pass 1: Domain extractors (parallel, lightweight) — Layer 1 equivalent
- Pass 2: Cross-domain signal filter — Layer 3 equivalent
- Pass 3: Boot synthesis on pre-filtered input — Layer 4 equivalent

**Next step:** Define the contract between passes before writing code.

**Owner:** Frank (implementation), Patrick (methodology review)

---

## Workflow Template

When adding a new shared workflow:

```markdown
### [Workflow Name]

**Status:** [Proposed | Under review | Active | Retired]
**Purpose:** [One sentence]
**Owner:** [Who drives it]
**Systems involved:** [Frank's | SB | Both]
**Handoff format:** [How work crosses between systems]
**Gate:** [Human approval points]
```
