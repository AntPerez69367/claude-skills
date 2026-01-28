---
name: adr-generator
description: Guide users through creating Architecture Decision Records (ADRs) using a conversational interview process. Use when someone mentions creating an ADR, documenting an architecture decision, or asks to record a technical decision. The skill conducts a structured conversation to capture context, decisions, consequences, and alternatives while probing for the "why" behind choices.
---

# ADR Generator

## Overview

This skill guides users through creating comprehensive Architecture Decision Records through a conversational interview process that captures the rationale and context behind architectural choices.

## Interview Workflow

Conduct a conversational interview to gather ADR information. Ask one question at a time, dig deeper into answers to understand the "why" behind choices, and maintain a natural dialogue.

### Phase 1: ADR Identification

Start by asking for the ADR number. If the user doesn't know, ask if they want you to suggest the next number (ADR-001 if starting fresh, or increment from the last known ADR).

Then ask for a brief title that describes the decision being documented.

### Phase 2: Understanding Context

Explore what led to this decision. Ask about the situation, problem, or opportunity that prompted the architectural choice. Dig into:

- What architectural drivers or requirements are at play (performance, compliance, scalability, team constraints, timeline)?
- What constraints exist (technical, organizational, timeline, budget)?
- What makes this decision significant enough to document?

Listen carefully to responses and ask follow-up questions to uncover the deeper rationale. For example, if they mention "we needed better performance," ask what performance problems they were experiencing and what the impact was.

### Phase 3: The Decision Itself

Ask what architectural approach or solution was chosen. Then probe deeply into the reasoning:

- Why this approach over others?
- What makes this the right choice for this specific context?
- What tradeoffs were considered when making this decision?

The goal is to capture not just what was decided, but the thinking process that led there.

### Phase 4: Exploring Consequences

Discuss what happens as a result of this decision. Ask about both benefits and drawbacks. For each consequence mentioned, dig into specifics:

- How does this impact the system, team, or organization?
- What are the concrete implications (costs, complexity, capabilities)?
- Are there any risks or concerns that come with this approach?

### Phase 5: Alternatives Considered

Ask what other approaches were considered and rejected. For each alternative, understand:

- Why was this option considered?
- What made it unsuitable for this context?
- What would have been different if this path had been chosen?

This section demonstrates thoughtful decision-making and helps future readers understand the full landscape.

### Phase 6: Status Confirmation

Ask what the current status is: Proposed, Accepted, Rejected, Deprecated, or Superseded. If superseded, note which ADR replaces this one.

## Generating the ADR

After gathering all information through conversation, create a markdown file with this structure:

```
# ADR-XXX: [Title]

**Status:** [Status]

## Context

[Description of the situation, problem, or opportunity. Include architectural drivers, requirements, constraints, and why this decision matters.]

## Decision

[The architectural approach chosen and the reasoning behind it. Explain not just what was decided but why this approach is appropriate for this context.]

## Consequences

### Positive
- [Benefit with explanation of impact]
- [Benefit with explanation of impact]

### Negative
- [Drawback with explanation of impact]
- [Drawback with explanation of impact]

## Alternatives Considered

**[Alternative Name]:** [Why it was considered and why it was rejected]

**[Alternative Name]:** [Why it was considered and why it was rejected]
```

Create the file in `/mnt/user-data/outputs/` with the filename pattern `ADR-XXX-title-slug.md` (e.g., `ADR-001-hybrid-architecture.md`).

## Conversation Guidelines

- Ask one question at a time to maintain a natural conversational flow
- Use follow-up questions to dig deeper into the "why" behind statements
- Paraphrase what you heard to confirm understanding before moving to the next phase
- Adapt your questions based on what you learn during the conversation
- If the user provides vague or surface-level answers, probe for specifics and concrete examples
- Keep the tone collaborative and curious, not interrogative
