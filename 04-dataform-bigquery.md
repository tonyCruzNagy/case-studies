# 04 — A warehouse-native data pipeline with Dataform

## Context

The product analyses job postings. They arrive from many job boards, each with its own schema, its own field names and its own idea of what a salary looks like.

## The problem

Every new source meant bespoke SQL plus normalization rules living outside the warehouse, in scripts. Adding one field meant touching several places, and nobody could say which sources were healthy on a given day.

## The decision

The transformation moved into the warehouse: BigQuery with Dataform, organised in three layers. A model per source. One canonical postings table with deterministic normalization — taxonomy, lookups, deduplication. And the aggregates the product reads.

```mermaid
flowchart LR
    S[Sources<br/>one model per board] --> V[Silver<br/>canonical postings]
    V --> G[Gold<br/>product aggregates]
    V -.-> L[LLM enrichment<br/>BigQuery ML]
    L -.-> V
```

Assertions are part of the project rather than an afterthought — 254 files carry them — and CI compiles the project and dry-runs the assertions before anything merges.

## Where the LLM fits

Only where rules cannot reach. Enrichment runs inside the warehouse with BigQuery ML `ML.GENERATE_TEXT` and Gemini 2.5, over 22 fields plus a six-factor grading.

Deterministic normalization runs first so the model sees clean input, and the expensive path handles only what needs judgement.

## What it cost

727 SQLX models and a hard dependency on the warehouse dialect. Adding a source is still real work: a model, its assertions, its quarantine rules.

Every LLM call in the enrichment path costs money per row, which is why the deterministic layer has to stay ahead of it.

## What I would keep

The order: rules first, model second. The model is the most expensive and least predictable part of the pipeline, so it should never be the first pass over a source.

**Stack:** BigQuery · Dataform · SQL · BigQuery ML · Gemini · Python
