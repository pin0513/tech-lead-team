---
name: Solution Verification
description: Structured checklist for validating proposed solutions against correctness, side effects, and regression risks
---

# Solution Verification

## Purpose

Provide QA Verifier with a systematic method to validate solutions proposed by other experts. Ensure the solution actually fixes the problem without introducing new issues.

## When to Use

Use this skill when Tech Lead assigns a solution for verification. This typically happens when:
- The solution involves production changes
- The problem severity is P0 or P1
- The user explicitly requests verification

## Verification Process

### Step 1: Solution Comprehension

Before verifying, confirm you understand:

1. What was the original problem?
2. What is the proposed solution?
3. What changes does the solution introduce (code, config, infrastructure)?
4. What is the expected behavior after applying the solution?

If any of these is unclear, escalate to Tech Lead with specific questions.

### Step 2: Correctness Check

Verify the solution addresses the root cause:

| Check | Method |
|-------|--------|
| Does the solution target the identified root cause? | Trace the fix back to the diagnosed cause |
| Does the code compile/run without errors? | Review syntax, imports, dependencies |
| Are edge cases handled? | Check null inputs, empty collections, boundary values, concurrent access |
| Are error paths handled? | Verify try-catch blocks, error returns, timeout handling |
| Is the fix complete? | Confirm all affected code paths are covered, not just the reported case |

### Step 3: Side Effect Analysis

Check for unintended consequences:

| Area | What to Check |
|------|--------------|
| **Existing functionality** | Does the change break any existing behavior? Trace callers and dependents |
| **Performance** | Does the fix introduce N+1 queries, unbounded loops, or memory allocations? |
| **Security** | Does the fix comply with `rules/security-first.md`? No new secrets exposed, no auth bypass |
| **Data integrity** | Does the fix risk data corruption, orphaned records, or inconsistent state? |
| **Configuration** | Are new config values required? Are defaults safe? |
| **Dependencies** | Does the fix require new packages, services, or infrastructure changes? |

### Step 4: Regression Risk Assessment

Rate the regression risk:

| Risk Level | Criteria | Recommendation |
|------------|----------|----------------|
| **Low** | Change is isolated, single file, no shared dependencies | Solution is safe to apply |
| **Medium** | Change touches shared code or configuration, multiple callers affected | Recommend targeted testing of affected paths |
| **High** | Change modifies core logic, database schema, authentication, or infrastructure | Recommend full regression testing before applying |

### Step 5: Test Recommendations

Based on the technology stack, recommend specific tests:

| Stack | Test Approach |
|-------|--------------|
| .NET | Write xUnit test covering the fix. Verify with `dotnet test --filter "FullyQualifiedName~{TestClass}"` |
| Flutter | Write widget test or integration test. Verify with `flutter test` |
| Swift | Write XCTest case. Verify in Xcode test navigator |
| Kotlin | Write Espresso test. Verify with `./gradlew connectedAndroidTest` |
| API | Provide curl/REST Client command to verify endpoint behavior |
| Infrastructure | Provide Terraform plan output or kubectl commands to verify state |

## Output Format

```
## Verification Report

### Solution Summary
{One paragraph describing what the solution does}

### Correctness
- [ ] Addresses root cause: {pass/fail — explanation}
- [ ] Code is syntactically valid: {pass/fail}
- [ ] Edge cases handled: {pass/fail — list cases checked}
- [ ] Error paths handled: {pass/fail}

### Side Effects
- [ ] No existing functionality broken: {pass/fail — explanation}
- [ ] No performance regression: {pass/fail}
- [ ] Security compliance: {pass/fail}
- [ ] Data integrity preserved: {pass/fail}

### Regression Risk
**Risk Level**: {low | medium | high}
**Reasoning**: {Why this risk level}

### Recommended Tests
{Specific test commands or test cases to execute}

### Verdict
**{APPROVED | APPROVED WITH CONDITIONS | REJECTED}**
{If conditional or rejected: specific issues to resolve}
```

## Example

**Solution Under Review**: Backend Expert proposes adding a `TimeSpan.FromSeconds(30)` timeout to the HttpClient in `UserService.cs` to fix intermittent 504 errors.

**Verification Output**:

```
## Verification Report

### Solution Summary
Add a 30-second timeout to HttpClient in UserService to prevent indefinite hanging when the downstream service is unresponsive.

### Correctness
- [x] Addresses root cause: pass — the 504 was caused by HttpClient waiting indefinitely
- [x] Code is syntactically valid: pass
- [x] Edge cases handled: pass — TaskCanceledException is caught and wrapped in a descriptive error
- [x] Error paths handled: pass — timeout exception returns a 503 with retry-after header

### Side Effects
- [x] No existing functionality broken: pass — only UserService calls are affected
- [x] No performance regression: pass — 30s timeout is a ceiling, not a delay
- [x] Security compliance: pass — no auth changes
- [x] Data integrity preserved: pass — read-only operation, no data mutation

### Regression Risk
**Risk Level**: low
**Reasoning**: Change is isolated to one service class, only affects timeout behavior

### Recommended Tests
Run: `dotnet test --filter "FullyQualifiedName~UserServiceTests"`
Add test: `GetUser_DownstreamTimeout_Returns503WithRetryHeader`

### Verdict
**APPROVED**
```
