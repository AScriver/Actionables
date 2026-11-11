# Bulk Preparation Activity Contract Repair

> **For agentic workers:** Use superpowers:executing-plans for this scoped repair.

**Goal:** Restore normal reads, claims, and completion evaluation for bulk-prepared tasks, including existing records.

**Architecture:** Register the persisted `agent-bulk-prepared` event in the canonical activity enum. Keep the bulk preparation receipt, strict detail validation, repository serialization, and lifecycle safeguards intact.

**Tech Stack:** TypeScript, Zod, Prisma/SQLite, Vitest, MCP.

**Spec:** The user's November 11 request in this chat, including synthetic mutation fixtures and local deployment.

## Global Constraints

- Preserve existing activities, research, sources, relationships, Resolution, and validation evidence.
- Preserve claim ownership, exact versions, transaction rollback, validation, and descendant completion gates.
- Use explicit isolated TEMP databases for mutation tests; leave the real Service Quoting claims and completion to the original agent.
- Deploy through the existing backed-up Local Apps workflow and verify the served commit and release.

## Review Focus

- The preparation receipt is written after the last detail read, explaining why preparation succeeds but subsequent reads fail.
- Existing persisted events must become readable without migration or data repair.
- The timeline displays generic activities; portable activity contracts reuse the canonical enum.
- Failed claims and completion attempts must leave evidence, versions, and ownership unchanged.
- Descendant completion does not satisfy the parent's own Resolution and validation requirements.

### Task 1: Register the event and verify the real lifecycle path

**Files:** `packages/contracts/src/index.ts`, `apps/api/tests/mcp.test.ts`, `src/activity-timeline.test.ts`, and `docs/mcp-agent-tasks.md`.

**Interfaces:** Existing MCP tools, repository detail serialization, and public activity event schema; no request changes.

- [x] Inspect logs, persisted affected records, bulk preparation, repository serialization, shared schemas, and consumers.
- [x] Add and run a failing regression through actual bulk creation/preparation, repository reads, and MCP claims/completion.
- [x] Add the missing enum value and document the retained receipt and ordinary lifecycle behavior.
- [x] Run focused regression, API suite, activity consumer tests, formatting, types, and build.
- [x] Obtain independent review before committing the scoped changes.

After source verification, commit and deploy through `corepack pnpm run redeploy`.
Keep the final commit, release identity, backup, and runtime health evidence in
the deployment workflow's durable `release-verification.json`. Verify affected
records read-only and compare them with their pre-deployment snapshot.

## Execution Notes

- Confirmed read-only: all four affected children contain `agent-bulk-prepared`; each remains Ready at version 6 with no claim.
- The enum omits that exact value. `toActivityEvent` preserves it, and `toDetail` rejects it through `actionableDetailSchema.parse`.
- Ruling: work in the required `C:\Code\Actionables` checkout because the existing deployment script packages only that checkout. A new branch isolates the commit; no unrelated changes existed.
- The default `ascriver/` branch prefix conflicts with the existing `AScriver` ref on this Windows filesystem; use `ascriver-fix-bulk-prepared-activity`.
- No repair work item was supplied for the Actionables repository. The Service Quoting records are inspection targets only; no live Actionables tracking updates are authorized here.
- Red: actual MCP claiming after successful bulk preparation returned `INTERNAL_ERROR`, correlation `1c9893cc-7e1b-4b16-a1f2-0581b85e1fc2`.
- Green: the same regression passes with the single enum addition. It covers listing, claim rollback, stale versions, another thread's claim/recovery rejection, context and repository reads, descendant activity, child completion, parent descendant gates, retained evidence, and separate parent acceptance. Both timeline tests also pass.
- Strict serialization remains in place. The existing timeline handles this receipt as a generic activity after release; portable activity schemas reuse `activityTypeSchema`.
- Final source validation: all 340 API tests across 21 files and both timeline tests passed with isolated TEMP databases. Full type checking, changed TypeScript formatting, `git diff --check`, and both production builds passed. The dashboard build retains its bundle-size warning; no bundle work is part of this repair.
- Independent read-only review inspected the pending patch and connected contracts, preparation, repository, timeline, portable-data, and existing tests. No actionable findings or necessary simplifications were identified.
