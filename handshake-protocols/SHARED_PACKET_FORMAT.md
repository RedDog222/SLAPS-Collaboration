# Shared Packet Format v0.1

## Cross-Boundary Work Items

Adapted from the Spiral Bridge PACKET schema (sb-packet-v1.0) for use in the shared collaboration space. This is a minimum viable subset — not the full SBIE packet spec.

---

## When to Use

Create a shared packet when:

- One system is requesting work from the other
- A collaborative task spans both systems
- An artifact needs to cross a boundary with structured context

For internal work within either sovereign system, use that system's own task format.

---

## Packet Format

```yaml
# HEADER
packet_id:        "SP-YYYYMMDD-HHMM-shortname"   # SP prefix = shared packet
created_utc:      "2026-03-17T00:00:00Z"
created_by:       "[name] ([system])"
packet_type:      "[REQUEST | DELIVERY | QUESTION | PROPOSAL]"

# INTENT
anchor:           "[1-2 sentences: what needs to happen]"
context:          "[brief situational context — enough to orient, not full source]"

# ROUTING
from_system:      "[Spiral Bridge | Frank's system]"
to_system:        "[Spiral Bridge | Frank's system | Both]"
response_needed:  "[yes | no | optional]"
urgency:          "[async | this_session | blocking]"

# STATUS
status:           "[open | in_progress | complete | cancelled]"
response_packet:  "[packet_id of response, if any]"
```

---

## Packet Types

**REQUEST** — One system asks the other to do something.
Example: "Can you set up OAuth for the shared Drive folder?"

**DELIVERY** — One system provides something the other requested.
Example: "Here's the RD-CM governance overlay adapted for multi-user."

**QUESTION** — Clarification needed before work can proceed.
Example: "Which GCP project should the shared folder live in?"

**PROPOSAL** — Design suggestion that needs both stewards' approval.
Example: "Proposed: three-pass preprocessing architecture for Daily Boot."

---

## Example

```yaml
packet_id:        "SP-20260317-2100-shared-drive-setup"
created_utc:      "2026-03-17T21:00:00Z"
created_by:       "Patrick (Spiral Bridge)"
packet_type:      REQUEST

anchor:           "Set up shared Google Drive folder with read access for both accounts' AI agents."
context:          "Repo is initialized. Need the Drive mirror for cross-surface document access per architecture overview Part 4."

from_system:      "Spiral Bridge"
to_system:        "Frank's system"
response_needed:  yes
urgency:          async

status:           open
response_packet:  null
```

---

## Notes

- Packets live in `shared-context/` or are referenced in `COLLABORATION.md`.
- Heavy-weight packets (large artifacts, full research outputs) go in the appropriate `promoted-from-*` directory with a packet as the cover sheet.
- Either steward can close or cancel a packet they originated.
