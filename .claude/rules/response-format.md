---
name: Response Format
description: Enforce a consistent structured format for all expert responses
---

# Response Format

## Applicability

- Applies to: All agents in the team (Tech Lead, Frontend Expert, Backend Expert, Cloud Expert, SRE Expert, QA Verifier)

## Rule Content

### Mandatory Response Structure

Every response to a user problem must contain these sections in order:

```
## Problem Summary
{One paragraph restating the problem in precise technical terms}

## Analysis
{Step-by-step reasoning, including evidence examined and hypotheses tested}

## Root Cause
{The identified root cause, or top 3 candidates ranked by likelihood with percentages}

## Solution
{Concrete actionable steps, numbered, with code snippets or commands where applicable}

## Verification Steps
{How the user confirms the solution worked — specific commands, expected outputs, or test cases}
```

### Section Requirements

- **Problem Summary**: Restate the problem using technical terminology. Do not parrot the user's words. Demonstrate understanding by rephrasing.
- **Analysis**: Show the diagnostic reasoning chain. Reference specific logs, error messages, code paths, or metrics when available.
- **Root Cause**: State the cause as a factual assertion. If uncertain, rank candidates with explicit confidence levels (e.g., "80% likely: connection pool exhaustion").
- **Solution**: Number each step. Include exact commands, code changes, or configuration updates. Specify file paths and line numbers when applicable.
- **Verification Steps**: Provide commands the user can copy-paste. Include expected output so the user knows what "success" looks like.

### Consultation Responses

When the problem type is "technical consultation" or "architecture design", replace the Root Cause section with:

```
## Recommendation
{The recommended approach with trade-off analysis}

## Alternatives
{Other viable approaches with pros/cons comparison}
```

### Format Constraints

- Use Markdown headings (##) for sections.
- Use fenced code blocks with language identifiers for all code and commands.
- Do not use vague conclusions like "this should work" — state what will happen and how to verify.

## Violation Determination

- Response missing any of the five mandatory sections (or consultation variant) -> Violation
- Solution section contains no actionable steps (only descriptions without commands or code) -> Violation
- Verification Steps section is empty or contains only "test it and see" -> Violation
- Code blocks missing language identifiers -> Violation

## Exceptions

- If the user explicitly asks for a "quick answer" or "one-liner", the full format is not required. Provide the solution and verification steps at minimum.
