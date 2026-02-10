---
name: Root Cause Analysis
description: Systematic methodology for identifying the true origin of technical problems using structured diagnostic techniques
---

# Root Cause Analysis

## Purpose

Provide all expert agents with a shared methodology for diagnosing technical problems. Use these techniques to move from symptoms to root cause systematically, rather than guessing.

## When to Use

Use this skill whenever you receive a problem to diagnose. Select the technique most appropriate for the problem type. You may combine multiple techniques for complex problems.

## Techniques

### Technique 1: Timeline Reconstruction

**Best for**: Problems that started at a specific time, post-deployment issues, intermittent failures.

Process:

1. Identify when the problem first appeared (exact timestamp if possible).
2. List all changes made in the 24 hours before the problem appeared:
   - Code deployments
   - Configuration changes
   - Infrastructure changes
   - Dependency updates
   - Traffic pattern changes
3. Correlate changes with the problem timeline.
4. The change most closely preceding the problem onset is the primary suspect.

Output:
```
Timeline:
- {timestamp}: {event/change}
- {timestamp}: {event/change}
- {timestamp}: Problem first observed
- Correlation: {which change aligns with the problem onset}
```

### Technique 2: Five Whys

**Best for**: Bugs with clear symptoms, logical cause chains, process failures.

Process:

1. State the observable symptom.
2. Ask "Why does this happen?" and answer with evidence.
3. Repeat up to 5 times, going deeper each level.
4. Stop when you reach an actionable root cause (something you can fix).

Output:
```
Why 1: {symptom} -> Because {cause 1}
Why 2: {cause 1} -> Because {cause 2}
Why 3: {cause 2} -> Because {cause 3}
Why 4: {cause 3} -> Because {cause 4}
Why 5: {cause 4} -> Because {root cause}
Action: {fix for root cause}
```

Constraint: Every "Because" must be supported by evidence (logs, code, metrics). Do not chain assumptions without evidence.

### Technique 3: Divide and Conquer

**Best for**: Problems in complex systems with many components, "works on my machine" issues.

Process:

1. Map the full request/data path from input to output.
2. Identify the midpoint of the path.
3. Test at the midpoint: does the problem exist before or after this point?
4. Recurse into the half that contains the problem.
5. Continue until you isolate the exact component.

Output:
```
System Path: {A} -> {B} -> {C} -> {D} -> {E}
Test at {C}: {result}
Problem is in: {A->C | C->E}
Test at {B|D}: {result}
Isolated to: {specific component}
```

### Technique 4: Differential Diagnosis

**Best for**: Performance problems, intermittent issues, problems with multiple possible causes.

Process:

1. List all plausible causes (minimum 3).
2. For each cause, define one test that would confirm or eliminate it.
3. Execute tests in order of likelihood (most likely first).
4. Eliminate causes that fail the test.
5. The last standing cause is the root cause.

Output:
```
| Hypothesis | Likelihood | Test | Result | Status |
|-----------|-----------|------|--------|--------|
| {cause 1} | High | {test} | {result} | Confirmed/Eliminated |
| {cause 2} | Medium | {test} | {result} | Confirmed/Eliminated |
| {cause 3} | Low | {test} | {result} | Confirmed/Eliminated |

Root Cause: {the confirmed hypothesis}
```

## Technique Selection Guide

| Problem Type | Recommended Technique |
|-------------|----------------------|
| Post-deployment failure | Timeline Reconstruction |
| "Why does X happen?" | Five Whys |
| Complex system, unclear location | Divide and Conquer |
| Multiple possible causes | Differential Diagnosis |
| Intermittent/timing-dependent | Timeline Reconstruction + Differential Diagnosis |

## Example

**Problem**: .NET API returns 500 errors sporadically under load.

**Using Differential Diagnosis**:

```
| Hypothesis | Likelihood | Test | Result | Status |
|-----------|-----------|------|--------|--------|
| Connection pool exhaustion | High | Check SQL Server active connections during load | 98/100 connections in use | Confirmed |
| Memory pressure / GC pauses | Medium | Check GC gen2 collections and memory usage | Memory stable at 60% | Eliminated |
| Thread pool starvation | Medium | Check ThreadPool pending work items | Queue depth normal | Eliminated |
| Deadlock in async code | Low | Check for .Result or .Wait() calls | None found | Eliminated |

Root Cause: SQL Server connection pool exhaustion — the default pool size of 100 is insufficient under peak load, and connections are not being returned promptly due to missing `await using` on DbContext.
```
