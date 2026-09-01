# BK-219: Team Chat | Edit and delete my own messages
**Ticket:** BK-219 | **Module (= Epic):** (unknown — no parent epic in Jira) | **Status:** Backlog | **Sprint:** n/a — pre-sprint

## Acceptance Criteria (original)
**WARNING**: No ACs available. The Jira custom field for acceptance criteria returned a 404 error during sync. ACs must be extracted manually from Jira UI or provided by PO before refinement can proceed.

## Team Discussion (from comments)
- **Ely** (2026-07-11): "PO Ratification" — indicates PO has reviewed and approved the story description.

## Parent epic
No parent epic link found in Jira.

## Pre-sprint status
Shift-Left refinement: in progress (started 2026-07-16)

## CRITICAL DISCOVERY GAP
**BK-219 describes a Team Chat feature (edit/delete messages). The target repo `upex-bunkai-tms` is a Test Management System with NO chat functionality:**
- No `messages` or `channels` entities in the domain glossary or DB schema (20 tables, none chat-related)
- No chat features in the business feature map (15 features, all TMS-domain: ATC authoring, workspaces, auth, etc.)
- No chat API endpoints in the 15-endpoint OpenAPI surface
- No chat UI components in the component inventory
- No chat flows in the master test plan

**This story likely belongs to a DIFFERENT project/repo**, or a Team Chat module was integrated into the TMS without discovery. Neither case is reflected in the current `.context/` files. Discovery must be re-run or PO must clarify the target repo before any refinement proceeds.
