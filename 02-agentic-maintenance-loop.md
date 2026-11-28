# 02 — An agent that opens its own pull requests

## Context

A production SaaS of mine accumulated a growing stream of runtime errors in Sentry. The team was small, and triage could not keep up.

## The problem

The loop from "an error happens in production" to "a fix is reviewed" was entirely manual, and the queue only grew.

## What was built

A daily loop that runs on top of the product's own MCP server.

1. An agent collects the day's Sentry issues.
2. It opens a pull request with a proposed fix.
3. The pull request goes through four automated reviews: risk, resilience, readability and reliability.
4. CI labels the pull request with the verdict, and that label gates publication.

```mermaid
flowchart LR
    S[Sentry issues] --> A[Agent]
    A --> P[Pull request]
    P --> R1[Risk]
    P --> R2[Resilience]
    P --> R3[Readability]
    P --> R4[Reliability]
    R1 --> L{CI label}
    R2 --> L
    R3 --> L
    R4 --> L
    L -->|pass| M[Publication]
    L -->|fail| H[Human review]
```

## Why it is built this way

The design decision that matters is that the agent is not trusted to merge. It is trusted to propose. Four independent lenses plus a label are the gate, which means a bad fix fails at review time instead of in production. The MCP server is the same surface external clients use, so the agent has no privileged path into the codebase.

## What it cost

Every automated review costs tokens and CI minutes per pull request, and the four lenses occasionally disagree, which needs a human to break the tie.

## What it would take to generalize

Nothing in the loop is specific to this product except the review lenses. The same shape works for any repository with a CI gate.

**Stack:** MCP · Sentry · GitHub Actions · LLM agents
