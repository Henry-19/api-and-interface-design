---
name: api-and-interface-design
description: >-
  Designs durable APIs and module interfaces using Hyrum's Law, the One-Version Rule,
  explicit error semantics, and boundary validation. Use when designing public REST/RPC
  APIs, SDK interfaces, or shared module boundaries.
license: MIT
compatibility: REST, GraphQL, gRPC, TypeScript, Python, Rust, Go interfaces
metadata:
  author: Henry
  version: "1.1.0"
  category: systems-and-backend
allowed-tools: read_file write_file edit_file run_command
---

# API & Interface Design

## Overview

Creates clean, predictable, backward-compatible APIs and library boundaries that minimize breaking changes and client guesswork.

Follow `references/shared/git-policy.md` for commits, and see [eval-cases.md](references/eval-cases.md).

## When to Use

- **Use when:** Designing a new REST/GraphQL/RPC API, library/SDK surface, or refactoring shared module interfaces.
- **NOT for:** Emitting project-specific `.specs/04_API_CONTRACTS.ts` boilerplate alone (use `backend-contract-engineer`).

## Core Process

1. **Respect Hyrum's Law:** Any observable behavior (field order, error codes, pagination defaults) will be depended on by callers—keep public surfaces minimal and explicit.
2. **Validate at the Boundary:** Parse and validate all external inputs (`Zod`/`Pydantic`/`Serde`) at the edge; reject unknown/malformed fields cleanly (`400`/`422`).
3. **Standardize Error & Pagination Semantics:** Return structured `{ error: { code, message, details? } }` with accurate HTTP status codes (`400/401/403/404/409/422/429/5xx`), and enforce cursor/limit pagination on every list endpoint.
4. **Apply One-Version & Additive Evolution:** Prefer additive non-breaking changes (optional fields, new endpoints) over maintaining fragmented `v1`/`v2` forks; use `deprecation-and-migration` when retiring fields.
5. **Lock Contract Tests:** Add contract assertions for request/response schemas and error shapes before shipping.

## Common Rationalizations

| Excuse | Rebuttal |
| :--- | :--- |
| "Expose internal DB columns directly; clients can ignore extras." | Hyrum's Law guarantees clients will couple to internal fields, blocking future refactors. |
| "Return `200 OK` with `{ ok: false }` for errors." | Breaking HTTP semantics confuses caches, monitoring, and client retry logic. |

## Red Flags

- Unbounded list endpoints missing `limit`/cursor pagination.
- Breaking field renames or silent type changes on live endpoints.

## Verification

- [ ] Interface contract covers validation, pagination, additive evolution, and explicit error codes ([eval-cases.md](references/eval-cases.md)).
