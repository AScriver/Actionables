# Archived Worktrees Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Hide archived worktrees from the sidebar and restore them in Settings.

**Architecture:** Filter the existing scope tree when rendering the sidebar. Use the existing scope query, archive confirmation dialog, and restore endpoint for the Settings list. Clear a selected worktree filter after archive.

**Tech Stack:** React, TypeScript, TanStack Query, Playwright.

**Spec:** `docs/superpowers/specs/2026-12-03-archived-worktrees-design.md`

## Global Constraints

- Preserve archive persistence and Actionable archive results.
- Use the existing Settings route and archive API; add no dependency.
- Run Playwright only through the shared launcher with an isolated database.

## Review Focus

- Archiving a selected worktree clears only the worktree scope; preserve other filters.
- A directly archived worktree stays out of the sidebar on Archive and after reload.
- Settings lists a directly archived worktree with its project and repository context.
- A worktree under an archived repository or project cannot be restored first.
- Restoring a worktree removes it from Settings and returns it to the sidebar.
- Returning to Actionables after restoration clears the archived-only filter.

---

### Task 1: Worktree archive navigation and restoration

**Files:**
- Modify: `src/App.tsx`
- Modify: `src/styles.css`
- Modify: `docs/how-to.md`
- Test: `tests/e2e/sidebar-navigation.spec.ts`

**Interfaces:**
- Consume: `fetchScopeOptions`, `setScopeArchived`, `ArchiveDialogTarget`, `ArchiveDialog`.
- Produce: `ArchivedWorktreesSection({ onRestore }: { onRestore: (id: string, name: string, version: number) => void })`.

- [x] **Step 1: Write the failing browser test**

Add `archiving a selected worktree hides its sidebar row until restored in Settings` to `tests/e2e/sidebar-navigation.spec.ts`. Create an isolated scoped fixture; select its worktree with an unrelated query filter; archive via the row button and confirmation. Assert the worktree query clears, the other filter remains, and the row is absent on Actionables, Archive, and reload. Open Settings, assert the project/repository/worktree names and Restore control, restore through the dialog, then assert the Settings entry disappears, the sidebar row returns, and Actionables clears the archived-only filter.

Add a scoped fixture whose repository is archived after its worktree is archived. Assert Settings explains that the repository must be restored first and disables the worktree Restore control.

- [x] **Step 2: Run the focused test to verify failure**

Use the shared Playwright launcher with a fresh TEMP run. Expect the new assertions to fail because the archived row remains visible and Settings lacks restoration.

- [x] **Step 3: Implement the UI**

Filter `repository.worktrees` by `!worktree.archivedAt` in the sidebar render. In `confirmArchive`, clear `query.worktree` after successfully archiving its selected worktree and keep other filters. Clear the archived-only filter when the Actionables navigation button is used. Add `ArchivedWorktreesSection` to the existing Settings page. Use the shared scope query, `openArchive`, and `ArchiveDialog` for restoration. Show parent scope names and disable restoration while a parent is archived. Add only the styles needed for the Settings list.

- [x] **Step 4: Verify behavior**

Run the focused Playwright test through the shared launcher, then `pnpm run typecheck` and changed-file Prettier checks. Check the archived row, selected filter, Settings state, and restored row against the spec.

- [x] **Step 5: Commit the reviewed change**

Stage the spec, plan, how-to guide, UI, and test. Commit with a substantive body describing the behavior and scope. Read back the stored commit message.
