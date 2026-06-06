# Using Agent Skills — Examples

## Single Skill Mode

### Senior Engineer
```
> Load skill: senior-engineer
> Build a REST API for user management
```

The agent will think like a senior engineer — proper error handling, validation, logging, and tests.

### Security Guard
```
> Load skill: security-guard
> Review this authentication code for vulnerabilities
```

The agent uses OWASP guidelines and checks for injection, broken auth, and misconfiguration.

### Debug Detective
```
> Load skill: debug-detective
> My API returns 500 errors randomly, help me find the cause
```

The agent follows the scientific method: reproduce → isolate → hypothesize → test → fix.

## Multi-Skill Workflow

### Build + Secure + Document
```
1. Load skill: senior-engineer
   → Implement the payment feature

2. Load skill: security-guard
   → Audit the payment code for vulnerabilities

3. Load skill: docs-writer
   → Document the payment API
```

### Code Review Cycle
```
1. Load skill: code-reviewer
   → Review this PR

2. Load skill: security-guard
   → Focus on security aspects

3. Load skill: test-zealot
   → Review test coverage
```

## Real World Scenario

```
Scenario: You're building a microservice from scratch

Step 1 — Architect:
> Load skill: code-architect
> Design a user service with auth, profiles, and notifications

Step 2 — Implement:
> Load skill: senior-engineer
> Implement the designed architecture

Step 3 — Test:
> Load skill: test-zealot
> Write comprehensive tests for the service

Step 4 — Review:
> Load skill: code-reviewer
> Final review of the complete implementation
```

## Combining Skills

For complex tasks, combine multiple personas:

```
> I need to build a secure, well-tested API.
> Use senior-engineer for implementation,
> security-guard for auth review,
> and test-zealot for test coverage.
```
