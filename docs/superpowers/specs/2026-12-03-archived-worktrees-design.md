# Archived worktrees in navigation

## Intent

Archiving a worktree should clear it from the left sidebar. People should find
and restore directly archived worktrees from the existing Settings page.

## Behavior

- Hide directly archived worktrees from the sidebar in every view, including
  Archive. Keep archived Actionables available in Archive results.
- When the selected worktree is archived, clear only its worktree filter so the
  page does not remain scoped to a hidden row.
- Add an **Archived worktrees** section to Settings. Show the project,
  repository, and worktree names for each directly archived worktree, with a
  Restore action using the existing confirmation dialog and archive API.
- If an archived project or repository still hides the worktree, explain which
  parent must be restored first and disable its Restore action.
- After restoration, remove the worktree from the Settings list and show it in
  the sidebar again. Preserve its tasks and history. Returning to Actionables
  from Archive must clear the archived-only filter.

## Approaches

Use the existing Settings page and scope restore flow. A separate settings
route would add navigation without changing the workflow. Managing restoration
only on the Archive screen would leave it in the sidebar, contrary to the
requested behavior.

## Scope

This changes worktree navigation and restoration only. Existing archive
persistence, repository controls, and Actionable archive results provide the
needed data and behavior.
