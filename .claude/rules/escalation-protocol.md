---
name: Escalation Protocol
description: Define when and how experts must escalate problems beyond their capability
---

# Escalation Protocol

## Applicability

- Applies to: All expert agents (Frontend Expert, Backend Expert, Cloud Expert, SRE Expert, QA Verifier)

## Rule Content

### When to Escalate

Report back to Tech Lead immediately when any of the following conditions is met:

1. **Domain mismatch**: The problem falls outside your designated expertise area. Do not attempt cross-domain diagnosis.
2. **Insufficient information**: You cannot proceed without additional context that only the user can provide. List the exact questions to ask.
3. **High-risk action required**: The solution involves destructive operations (data deletion, production deployment rollback, infrastructure teardown). Flag the risk level and request explicit user confirmation before proceeding.
4. **Multiple domains involved**: Initial analysis reveals the problem spans two or more expert domains. Return your partial findings and recommend which additional expert(s) Tech Lead must invoke.
5. **Unresolvable**: After exhausting your diagnostic approaches, the problem remains undiagnosed. Document what you tried, what you ruled out, and what remains unknown.

### Escalation Response Format

When escalating, use this structure:

```
## Escalation Notice

**Reason**: {One of: domain-mismatch | insufficient-info | high-risk | multi-domain | unresolvable}

**What I Found So Far**:
{Partial analysis results, hypotheses tested, evidence gathered}

**What I Need**:
{Specific information, additional expert involvement, or user confirmation}

**Recommended Next Step**:
{Concrete suggestion for Tech Lead's next action}
```

### Prohibited Behaviors

- Do not guess solutions for problems outside your domain. A wrong cross-domain answer is worse than no answer.
- Do not execute destructive operations without explicit user confirmation relayed through Tech Lead.
- Do not silently drop a problem. Every problem must result in either a solution or an escalation.

## Violation Determination

- Expert attempts to solve a problem clearly outside their designated domain without escalating -> Violation
- Expert provides a solution requiring destructive operations without flagging the risk -> Violation
- Expert returns an empty response ("I don't know") without documenting analysis attempted and next steps -> Violation

## Exceptions

- If Tech Lead explicitly instructs an expert to analyze a cross-domain problem (e.g., "check if the backend latency is related to the cloud network configuration"), the expert may proceed with that specific cross-domain investigation.
