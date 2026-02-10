---
name: Problem Diagnosis
description: Systematic framework for classifying technical problems, assessing severity, and determining expert assignment
---

# Problem Diagnosis

## Purpose

Provide Tech Lead with a structured method to analyze incoming technical problems, classify them by type and domain, assess severity, and decide which expert(s) to assign.

## When to Use

Use this skill every time a user submits a new problem. Do not skip the classification step even if the problem appears obvious.

## Diagnosis Process

### Step 1: Problem Classification

Categorize the problem into exactly one primary type:

| Type | Indicators | Urgency |
|------|-----------|---------|
| **Incident** | System down, service unavailable, data loss, user-facing errors in production | Critical — address immediately |
| **Bug** | Incorrect behavior, unexpected output, reproducible error in development/staging | High — address within current session |
| **Consultation** | "How should I...", "What's the best approach for...", design questions | Normal — provide thorough analysis |
| **Architecture** | System design, tech stack selection, migration planning, scalability concerns | Normal — provide thorough analysis |
| **Performance** | Slow response times, high resource usage, memory leaks, throughput bottlenecks | High — include metrics in analysis |

### Step 2: Domain Identification

Map the problem to one or more expert domains:

| Domain | Expert | Signal Keywords |
|--------|--------|----------------|
| Frontend/Mobile | Frontend Expert | Flutter, Swift, Kotlin, UI, widget, layout, navigation, app crash, rendering |
| Backend | Backend Expert | API, .NET, ASP.NET Core, Go, Python, database, SQL, MongoDB, Redis, REST, Entity Framework, LINQ |
| Cloud | Cloud Expert | Azure, AWS, GCP, cloud architecture, service selection, multi-cloud, migration, networking, IAM |
| SRE | SRE Expert | CI/CD, pipeline, deployment, monitoring, alerting, Terraform, Docker, Kubernetes, performance tuning, cost optimization |
| Cross-domain | Multiple experts | Problem spans two or more domains — assign sequentially, starting with the most likely root cause domain |

### Step 3: Severity Assessment

| Severity | Criteria | Action |
|----------|----------|--------|
| **P0 — Critical** | Production down, data loss, security breach | Assign expert immediately, skip optional QA verification |
| **P1 — High** | Major feature broken, significant performance degradation | Assign expert with priority |
| **P2 — Normal** | Non-blocking bug, consultation, design review | Assign in normal order |
| **P3 — Low** | Minor UI issue, documentation question, best-practice inquiry | Assign when available |

### Step 4: Assignment Decision

Based on classification and domain:

1. **Single domain**: Assign to the one matching expert.
2. **Cross-domain (clear primary)**: Assign to the primary domain expert first. Based on findings, decide if a second expert is needed.
3. **Cross-domain (unclear)**: Assign to the domain most likely to contain the root cause. Instruct the expert to escalate if the problem is outside their domain.
4. **QA verification**: Include QA Verifier only when the user requests execution verification, or when the solution involves high-risk changes (P0/P1 with production impact).

## Output Format

After completing diagnosis, output:

```
## Diagnosis Result

**Problem Type**: {incident | bug | consultation | architecture | performance}
**Severity**: {P0 | P1 | P2 | P3}
**Primary Domain**: {frontend | backend | cloud | sre}
**Secondary Domain**: {none | frontend | backend | cloud | sre}
**Assigned Expert**: {agent name}
**QA Required**: {yes | no}
**Reasoning**: {One paragraph explaining the classification decision}
```

## Example

**User Input**: "Our Flutter app's API calls are timing out intermittently. The backend logs show 504 Gateway Timeout. It started after we deployed a new version of the .NET API to AKS yesterday."

**Diagnosis Output**:

```
## Diagnosis Result

**Problem Type**: bug
**Severity**: P1
**Primary Domain**: backend
**Secondary Domain**: sre
**Assigned Expert**: Backend Expert (primary), SRE Expert (secondary if needed)
**QA Required**: no
**Reasoning**: The 504 Gateway Timeout in backend logs after an AKS deployment points to a backend service issue — likely a configuration change, resource limit, or health check misconfiguration in the new deployment. Start with Backend Expert to analyze the .NET API changes. If the issue is not in the application code, escalate to SRE Expert to examine AKS deployment configuration, ingress settings, and resource quotas.
```
