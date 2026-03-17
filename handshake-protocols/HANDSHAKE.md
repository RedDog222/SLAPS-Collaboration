# Handshake Protocol v0.1

## How Two Sovereign Systems Interact

---

## When a Handshake Occurs

A handshake is required whenever:

- A new participant (human or AI) enters the shared space for the first time in a session
- An artifact is being promoted from a sovereign system into the shared space
- A workflow spans both systems (requires coordination across the boundary)
- Either steward requests identity verification or state confirmation

## Handshake Sequence

### Step 1: Identify

State who you are and which system you represent.

```
participant:    [name or model identifier]
system:         [Frank's system | Spiral Bridge | Shared space]
role:           [steward | AI collaborator | execution agent]
governance:     [which constitution applies]
```

### Step 2: State Purpose

What are you here to do? One sentence.

### Step 3: Declare Permeability

What are you bringing in, what are you taking out?

```
promoting:      [list of artifacts being shared, or "none"]
requesting:     [what you need from the shared space, or "none"]
constraints:    [anything that limits this exchange]
```

### Step 4: Read Current State

Read COLLABORATION.md. Confirm you understand the current state before proceeding.

### Step 5: Proceed or Pause

If the handshake reveals a conflict (e.g., both systems are modifying the same artifact, or a promotion violates sovereignty), pause and flag it in COLLABORATION.md for human resolution.

---

## Promotion Protocol

Moving an artifact from a sovereign system into the shared space:

1. **Human steward approves** the promotion. AI agents cannot self-promote artifacts.
2. **Artifact is tagged** with provenance metadata:

```yaml
promoted_by:     [steward name]
source_system:   [Spiral Bridge | Frank's system]
promoted_date:   [ISO 8601]
artifact_type:   [document | schema | workflow | reference | design_spec]
evidence_tier:   [E0 | E1 | E2 | E3 | not_rated]
description:     [one sentence — what this is and why it's being shared]
```

3. **Artifact is placed** in the appropriate directory:
   - `shared-context/promoted-from-sb/` for Spiral Bridge artifacts
   - `shared-context/promoted-from-frank/` for Frank's artifacts
4. **COLLABORATION.md is updated** to reflect the promotion.

---

## Demotion Protocol

Removing an artifact from the shared space:

- The **originating steward** may remove their own artifacts at any time without approval.
- Removing artifacts originated by the other system requires discussion.
- Demotion is logged in the session log.

---

## AI Agent Rules in Shared Space

AI agents from either system may operate in the shared space under these constraints:

1. **Read access** is open — any agent can read shared-space contents.
2. **Write access** requires human steward direction — no autonomous writes.
3. **Cross-system communication** happens only through shared-space artifacts. Frank's Claude and Patrick's Claude do not communicate directly. They leave traces in the environment.
4. **Governance follows the agent's home system.** Patrick's Claude operates under Red Dog CM. Frank's Claude operates under Frank's constitution. In the shared space, both also observe the Shared Constitution.
5. **No agent modifies another system's promoted artifacts** without that system's steward approval.

---

## Conflict Resolution

When both systems disagree on a shared-space decision:

1. Flag the conflict in COLLABORATION.md with both positions stated.
2. Neither system proceeds until the stewards discuss.
3. If resolution requires a constitutional amendment, follow the amendment protocol in the Shared Constitution.
4. Default to the more restrictive interpretation until resolved.
