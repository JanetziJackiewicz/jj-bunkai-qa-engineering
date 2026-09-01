# Shift-Left Refinement: BK-219 — Team Chat | Edit and delete my own messages

**Status**: Refined — Awaiting PO Estimation
**Mode**: Shift-Left (pre-sprint, batch grooming)
**Refined on**: 2026-07-16
**Refined by**: QA — Shift-Left batch session
**Modality**: Jira-native

---

## Phase 1 — Critical Analysis

### ⚠️ BLOCKER — Story/Repo Mismatch

BK-219 describes a **Team Chat** feature (edit/delete messages with tombstone indicators and admin moderation). The target repo `upex-bunkai-tms` is a **Test Management System** (ATCs, workspaces, projects, modules, user stories). **There is zero evidence of any chat functionality in the entire codebase:**

| What BK-219 needs | Present in upex-bunkai-tms? |
|---|---|
| Messages entity / table | ❌ — No `messages` table in 20-table DB schema |
| Channels / workspace chat | ❌ — No `channels` table; workspaces have no chat field |
| Message edit/delete endpoints | ❌ — None in 15-endpoint OpenAPI surface |
| Chat UI components | ❌ — No chat components in UI inventory (16 components, all TMS) |
| Real-time sync (WebSocket/SSE) | ❌ — No real-time infrastructure |
| Tombstone / deleted-message pattern | ❌ — No soft-delete pattern for messages |
| Admin moderation of chat | ❌ — RBAC exists but applies to TMS entities, not chat |
| "Edited" indicator | ❌ — No message history / edit tracking |

**Action required before refinement can continue**:
1. PO must confirm which repo/project BK-219 targets. If it's a separate project (e.g., a collaboration platform), discovery must be re-run on that repo and context files regenerated.
2. If Team Chat IS intended for the TMS, the feature must be planned as a new domain — new DB tables, new API routes, new UI components. This is not a single-story effort. The parent epic and prerequisite stories (message primitives, channel creation) must be delivered first.
3. The ACs (unavailable due to Jira sync 404) must be manually extracted from Jira UI.

**The analysis below assumes the story IS valid for the current repo and proceeds with the available description text. All conclusions are contingent on PO confirming the target repo.**

### Business context
- **Primary persona affected**: Sara Iglesias, Full-Stack Developer (workspace member). Wants to fix typos and retract mistakes in chat without polluting channels with corrections.
- **Secondary personas (if any)**: Workspace admins/owners — role-based moderation exception (can delete any message).
- **Business value proposition**: Cleaner communication channels. Users self-correct without noise. Conversation flow stays honest via tombstones instead of vanishing messages.
- **KPI(s) influenced**: Message correction rate (edits vs new correction messages), user satisfaction (fewer "sorry, typo" follow-ups), moderation efficiency (admin delete vs report-and-wait).
- **User journey position**: Post-message-send. Builds on "message primitives from the workspace channel story" — this story activates when message sending already works.

### Technical context
- **Frontend**: UNKNOWN — no chat UI components exist in the current codebase. Message bubble component, edit-in-place input, tombstone display, "edited" indicator badge, and delete confirmation dialog would all need to be built from scratch.
- **Backend**: UNKNOWN — no chat endpoints exist. Would require new PATCH/DELETE endpoints for messages (or WebSocket message types), new RLS policies for chat tables, and possibly a message-history table for edit auditing.
- **External services**: Potentially real-time infra (Supabase Realtime for live updates, WebSocket for instant edit/delete reflection).
- **Integration points specific to this Story**:
  - Message sending (prerequisite — the channel workspace story)
  - Real-time broadcast (so other channel members see edits/deletions instantly)
  - Activity log (audit of deletions for moderation)
  - RBAC system (existing `workspace_members` table for admin/owner check)

### Story complexity
| Axis | Rating | Why |
|------|--------|-----|
| Business logic | **High** | Ownership rules (self-only edit/delete) + admin exception + tombstone visibility + "edited" indicator timing + edit time window (if any) |
| Integration | **High** | Depends on message primitives (prerequisite story). Real-time broadcast. Activity log. RBAC. |
| Data validation | **Medium** | Edit content validation (empty edit? same-as-before? length limit?). Delete confirmation. |
| UI | **Medium** | Edit-in-place, tombstone rendering, "edited" badge, delete confirm dialog — all new components. |

**Estimated test effort**: HIGH — no infrastructure exists for this feature. Prerequisite stories must land first. If this truly belongs to a different repo, effort estimate is meaningless until that repo is discovered.

### Epic-level inheritance (if applicable)
- **No parent epic found** in Jira. Cannot inherit risks, integration points, or PO answers.
- **If a "Workspace Channel" or "Team Chat" epic exists**, it should define: message schema, real-time transport, channel membership model, and the message lifecycle (send → edit window → tombstone on delete).

---

## Phase 2 — Story Quality Analysis

### ⚠️ PRELIMINARY NOTE
All analysis below is based SOLELY on the story description and one-line PO ratification comment. **ACs are unavailable** (Jira sync returned 404). This severely limits the refinement's accuracy. PO must provide ACs before this refinement can be considered complete.

### Ambiguities
| # | Location in Story | Question for PO/Dev | Impact on testing | Suggested clarification |
|---|---|---|---|---|
| A1 | Description: "recently sent message" | What is the edit time window? 5 minutes? 15 minutes? Indefinite? | Cannot test time-window boundary without knowing the limit | Specify exact edit window (e.g., "messages can be edited within 15 minutes of sending") |
| A2 | Description: "visible edited indicator" | What does the indicator look like? "(edited)" suffix, pencil icon, tooltip with edit history, or a combination? | Cannot assert UI state for edited messages | Specify exact indicator design: text + icon + optional tooltip with last-edit timestamp |
| A3 | Description: "leaving a tombstone" | What does the tombstone display? "This message was deleted" + deleter name? Blank placeholder? "Message deleted by [user]"? | Cannot assert tombstone content | Specify tombstone format: who deleted, when, and whether the original author is shown |
| A4 | Description: "admins and owners can moderate by deleting any message" | Does admin delete leave the SAME tombstone as self-delete, or a MODERATION tombstone with the admin's name? | Different tombstone types = different assertions | Specify: self-delete tombstone vs admin-delete tombstone — identical or distinct? |
| A5 | Description: "Ownership is the rule — you touch only your own messages" | What error does a non-owner see when attempting to edit/delete another's message? 403? Toast? Option hidden in UI? | Cannot assert error handling for unauthorized attempts | Specify error UX: UI hides action for non-owned messages, or shows action but returns error on attempt |
| A6 | Context: "Builds on the message primitives from the workspace channel story" | What is the STORY KEY for the prerequisite? Does it exist in Jira? Has it been implemented? | Blocked — cannot test if message sending doesn't work | Provide link to prerequisite story. Confirm its implementation status. |

### Gaps (missing info)
| # | Type | Why critical | What to add | Risk if omitted |
|---|---|---|---|---|
| G1 | **AC — missing entirely** | No ACs to refine. Cannot produce test outlines without acceptance criteria. | Extract ACs from Jira UI or have PO rewrite them | Refinement is guesswork. In-sprint tester will discover ACs mid-sprint and redo the planning. |
| G2 | **Technical detail — prerequisite story unknown** | Story says it "builds on message primitives" but doesn't cite the parent story. If the prerequisite doesn't exist, this story is un-implementable. | Link prerequisite story key. Confirm it defines: message schema (table), send endpoint, real-time broadcast, and channel membership. | Dev starts building on a foundation that doesn't exist. |
| G3 | **Technical detail — real-time mechanism** | Edit/delete must reflect in real-time for all channel members. What transport? Supabase Realtime subscriptions? Polling? WebSocket? | Specify real-time architecture. If polling, specify interval. If subscriptions, specify channel format. | Edits appear for editor but not for other users — inconsistent state across clients. |
| G4 | **Business rule — edit history** | Is there a full edit history, or only "last edited at" shown? Can users see previous versions? | Specify: single flag ("edited") or version history (view previous content). | Privacy/UX debate mid-sprint if not clarified now. |
| G5 | **Business rule — delete undelete** | Can a deleted message be restored? By whom? Within what window? | Specify undelete policy. If unsupported, state explicitly. | User deletes by accident, expects undo, finds none. Support tickets. |
| G6 | **Business rule — edit after admin delete** | If admin deletes a message, can the original author still edit it? (Should be NO — deleted is deleted.) | State explicitly: delete is terminal for edit operations. | Race condition: user editing while admin deletes. |
| G7 | **Technical detail — activity log** | Bunkai TMS has `activity_log` table. Should message edits/deletions be logged as activity events? | Specify audit requirements: log actor, timestamp, action (edit/delete), message_id, channel_id. | Moderation disputes unresolvable without audit trail. |

### Edge cases not in Story
| # | Scenario | Expected behavior (best guess) | Criticality | Action |
|---|---|---|---|---|
| E1 | User edits message to empty string | Reject — empty message is invalid. Show validation error (e.g., "Message cannot be empty"). **NEEDS PO/DEV CONFIRMATION** | High | Add to AC |
| E2 | User edits message to same content (no change) | Accept no-op or reject with "no changes detected"? **NEEDS PO/DEV CONFIRMATION** | Low | Test only — don't add to AC |
| E3 | User tries to edit after edit window expires | Action hidden in UI OR shown but returns error "Edit window has expired (X minutes)". **NEEDS PO/DEV CONFIRMATION** | High | Add to AC |
| E4 | User deletes own message, then admin tries to delete the tombstone | Admin sees tombstone. Can admin delete a tombstone? (double-delete). **NEEDS PO/DEV CONFIRMATION** | Low | Ask PO |
| E5 | Two users edit the same message simultaneously | Last write wins? Or conflict detection? Likely last-write-wins for MVP. **NEEDS PO/DEV CONFIRMATION** | Medium | Test only |
| E6 | User edits a message that another user has already opened in edit mode | Conflict: first save wins, second gets error "Message was edited by another user". **NEEDS PO/DEV CONFIRMATION** | Medium | Ask Dev — implement or defer |
| E7 | User loses connection mid-edit, reconnects, tries to save | Edit should still work (optimistic UI) or be rejected as stale. **NEEDS PO/DEV CONFIRMATION** | Medium | Test only |
| E8 | Message with file attachments is deleted | Tombstone should indicate attachments were also removed. **NEEDS PO/DEV CONFIRMATION** | Low | Test only |
| E9 | Non-member of channel tries to edit/delete a message via API | 403 Forbidden — not a channel member. **NEEDS PO/DEV CONFIRMATION** | High | Add to AC |
| E10 | User is removed from workspace after sending messages | Their messages remain visible with a "Former member" indicator? Or messages are anonymized? Tombsone still shows their name? **NEEDS PO/DEV CONFIRMATION** | Medium | Ask PO |
| E11 | Rapid edit-then-delete (user edits, immediately deletes) | Delete wins. Tombstone shown, not the edited version. **NEEDS PO/DEV CONFIRMATION** | Low | Test only |
| E12 | Edit with XSS payload (`<script>alert(1)</script>`) | Content sanitized. Script NOT executed. **NEEDS PO/DEV CONFIRMATION** | Critical | Add to AC |

### Contradictions
No contradictions found (only one source of truth: the story description. No ACs, no Figma, no parent epic to cross-reference against).

### Testability validation
**Verdict**: **Partial** — blocked by missing ACs and unknown prerequisite story.

Issues:
- **ACs unavailable**: Jira custom field returned 404 during sync. Cannot validate ACs for testability if they don't exist.
- **Missing prerequisite story**: "Builds on the message primitives from the workspace channel story" — this prerequisite must exist and be testable before BK-219 can be tested.
- **No error messages defined**: Story mentions ownership rules but does not specify exact error messages, status codes, or UI feedback for unauthorized actions.
- **No test-data examples**: Message content, channel context, user roles — no examples provided.
- **No performance criteria**: Edit/delete latency expectations for real-time broadcast are undefined.
- **Cannot isolate**: Depends on message-send functionality that may not exist. Depends on channel/workspace membership. Depends on real-time infrastructure.
- **Possible repo mismatch**: If BK-219 belongs to a different project, ALL testability assessment is invalid for the current repo.

---

## Phase 3 — Refined Acceptance Criteria

> **⚠️ WARNING**: No original ACs were available (Jira sync returned 404). The scenarios below are INFERRED from the story description, context paragraph, and the gap-catalog archetypes (List/Table CRUD, Permissions/RBAC, State Machine). **Every scenario carries NEEDS PO/DEV CONFIRMATION.** PO must validate or replace these before sprint planning.

### Inferred from "edit my own chat messages"

#### Scenario 1.1: Should successfully edit own message with valid content (Type: Positive, Priority: Critical)
**NEEDS PO/DEV CONFIRMATION** — inferred from "I want to edit my own chat messages"
- **Given**: Sara (workspace member) sent a message "Helloo world" in channel #general 3 minutes ago. Message is within the edit window. Sara is viewing the channel.
- **When**: Sara clicks "Edit" on her message, changes content to "Hello world", and submits.
- **Then**:
  - UI: Message content updates to "Hello world". An "(edited)" indicator appears next to the message timestamp.
  - API: PATCH /messages/{id} returns 200 with updated message body + `edited_at` timestamp.
  - DB: `messages` row updated: `content = "Hello world"`, `edited_at = now()`, `version` incremented.
  - Real-time: All other channel members see the updated message with "(edited)" indicator within [timeout TBD].

#### Scenario 1.2: Should reject edit of own message with empty content (Type: Negative, Priority: High)
**NEEDS PO/DEV CONFIRMATION** — inferred from universal question U1 (error messages)
- **Given**: Sara sent a message "Hello world" 2 minutes ago.
- **When**: Sara edits the message, clears the content entirely, and submits.
- **Then**:
  - UI: Validation error shown: "Message cannot be empty." Edit mode stays open with original content.
  - API: PATCH /messages/{id} returns 400 with `{ error: "validation_error", message: "Message content cannot be empty" }`.
  - DB: No change to `messages` row.

#### Scenario 1.3: Should reject edit of another user's message (Type: Negative, Priority: Critical)
**NEEDS PO/DEV CONFIRMATION** — inferred from "Ownership is the rule — you touch only your own messages"
- **Given**: Sara (member) and Bob (another member) are in channel #general. Bob sent a message "Wrong URL here" 2 minutes ago.
- **When**: Sara attempts to edit Bob's message via API (PATCH /messages/{bob_message_id}).
- **Then**:
  - API: 403 Forbidden with `{ error: "forbidden", message: "You can only edit your own messages" }`.
  - DB: No change to Bob's message.
  - UI (if action is shown): Error toast "You can only edit your own messages."

#### Scenario 1.4: Should reject edit of own message after edit window expires (Type: Boundary, Priority: High)
**NEEDS PO/DEV CONFIRMATION** — inferred from ambiguity A1 (edit time window)
- **Given**: Sara sent a message 16 minutes ago. Edit window is 15 minutes.
- **When**: Sara attempts to edit her message.
- **Then**:
  - UI: "Edit" action is hidden for messages older than 15 minutes. OR shown but returns error.
  - API: 403/409 with `{ error: "edit_window_expired", message: "Messages can only be edited within 15 minutes of sending" }`.
  - DB: No change.

### Inferred from "delete my own chat messages leaving a tombstone"

#### Scenario 2.1: Should successfully delete own message and show tombstone (Type: Positive, Priority: Critical)
**NEEDS PO/DEV CONFIRMATION** — inferred from "delete their own messages (leaving a tombstone)"
- **Given**: Sara sent a message "Please ignore this" in channel #general 5 minutes ago.
- **When**: Sara clicks "Delete" on her message and confirms the deletion dialog.
- **Then**:
  - UI: Original message content replaced by a tombstone (e.g., "Message deleted by Sara Iglesias" with a timestamp). Tombstone is visually distinct from normal messages.
  - API: DELETE /messages/{id} returns 200 with tombstone metadata.
  - DB: `messages` row updated: `deleted_at = now()`, `deleted_by_user_id = sara_id`, `content` optionally cleared or preserved for audit. Row NOT hard-deleted.
  - Real-time: All other channel members see the tombstone replace the original message.

#### Scenario 2.2: Should reject delete of another user's message (non-admin) (Type: Negative, Priority: Critical)
**NEEDS PO/DEV CONFIRMATION** — inferred from "Ownership is the rule"
- **Given**: Sara (member) and Bob (member) in #general. Bob sent a message.
- **When**: Sara attempts to delete Bob's message via API (DELETE /messages/{bob_message_id}).
- **Then**:
  - API: 403 Forbidden with `{ error: "forbidden", message: "You can only delete your own messages" }`.
  - DB: No change.
  - UI: "Delete" action is hidden for other users' messages (if ownership-based UI gating is implemented).

#### Scenario 2.3: Should confirm before deleting (UI safeguard) (Type: Positive, Priority: Medium)
**NEEDS PO/DEV CONFIRMATION** — inferred from best-practice UX (destructive action)
- **Given**: Sara clicks "Delete" on her message.
- **When**: A confirmation dialog appears: "Delete this message? A tombstone will remain visible to the channel." Options: "Cancel" / "Delete".
- **Then**:
  - Dialog appears. Clicking "Cancel" dismisses it — no API call, no deletion.
  - Clicking "Delete" proceeds with deletion (Scenario 2.1).

### Inferred from "admins and owners can moderate by deleting any message"

#### Scenario 3.1: Should allow admin to delete any channel member's message (Type: Positive, Priority: Critical)
**NEEDS PO/DEV CONFIRMATION** — inferred from "one role-based exception: admins and owners can moderate by deleting any message"
- **Given**: Sara (member) sent an inappropriate message in #general. Alex (workspace admin) is viewing the channel.
- **When**: Alex clicks "Delete" on Sara's message and confirms.
- **Then**:
  - UI: Tombstone appears: "Message deleted by Alex Chen (admin)" — potentially different from self-delete tombstone.
  - API: DELETE /messages/{id} returns 200. Server resolves that Alex has admin role on the workspace.
  - DB: `messages` row updated: `deleted_at = now()`, `deleted_by_user_id = alex_id`.
  - Activity log: Moderated deletion event logged with actor, target message, channel.

#### Scenario 3.2: Should reject admin delete attempt when not in the workspace (Type: Negative, Priority: High)
**NEEDS PO/DEV CONFIRMATION** — inferred from RBAC archetype (P3 — org boundary)
- **Given**: Alex is an admin of Workspace A. Sara's message is in Workspace B's channel (where Alex is NOT a member).
- **When**: Alex attempts DELETE /messages/{sara_message_in_workspace_b}.
- **Then**:
  - API: 403 Forbidden — Alex is not a member of the workspace that owns the channel.
  - DB: No change.

#### Scenario 3.3: Should allow workspace owner to delete any message (Type: Positive, Priority: High)
**NEEDS PO/DEV CONFIRMATION** — inferred from "admins and owners can moderate"
- **Given**: Diana (workspace owner) is viewing a channel where Tom (member) sent a message.
- **When**: Diana deletes Tom's message.
- **Then**:
  - Same behavior as admin delete (Scenario 3.1). Tombstone reflects owner or admin role.

#### Scenario 3.4: Should NOT allow viewer role to delete any message (even own?) (Type: Negative, Priority: High)
**NEEDS PO/DEV CONFIRMATION** — inferred from existing RBAC: viewer is read-only
- **Given**: Pat (viewer) sent a message before being demoted to viewer, or viewers can send messages (depends on prerequisite story).
- **When**: Pat attempts to delete their own message.
- **Then**:
  - If viewers can send messages: they should be able to delete their OWN messages (ownership rule). **PO MUST CLARIFY.**
  - If viewers cannot send messages: this scenario is moot.

### Edge-case scenarios from Phase 2

#### Scenario E1: Should sanitize XSS payload in edited message (Type: Edge, Priority: Critical)
**NEEDS PO/DEV CONFIRMATION**
- **Given**: Sara edits her message to include `<script>alert('xss')</script>`.
- **When**: She submits the edit.
- **Then**:
  - UI: Content rendered as escaped text, NOT executed as script.
  - API: 200 — content stored as-is (DB) or sanitized (backend). Escaping MUST happen at render time at minimum.

#### Scenario E2: Should handle concurrent edit + delete race (Type: Edge, Priority: Medium)
**NEEDS PO/DEV CONFIRMATION**
- **Given**: Sara is editing her message. Simultaneously, admin Alex deletes the same message.
- **When**: Sara submits her edit AFTER Alex's delete has committed.
- **Then**:
  - API: 409 Conflict or 404 Not Found — "This message has been deleted."
  - UI: Sara sees the tombstone appear (real-time) before she submits, OR gets error on submit.
  - No partial state: edit does NOT un-delete the message.

#### Scenario E3: Should handle deleted user's messages (Type: Edge, Priority: Medium)
**NEEDS PO/DEV CONFIRMATION**
- **Given**: Tom (member) sent messages and was later removed from the workspace.
- **When**: Another member views the channel.
- **Then**:
  - Tom's existing messages remain visible with his name (or "Former member" label).
  - Tombstones still show "Message deleted by Tom" — the name persists from the stored `deleted_by_user_id` reference.

---

## Phase 4 — Test Outlines (DRAFT — outline names only)

### Coverage estimate
| Type | Count | Notes |
|------|-------|-------|
| Positive | 5 | Edit own, delete own, delete with confirm, admin delete, owner delete |
| Negative | 8 | Edit empty, edit other's, edit expired, delete other's, admin not-in-workspace, viewer cannot delete, non-member edit, non-member delete |
| Boundary | 4 | Edit at window boundary (±1 sec), empty content, max-length content, already-deleted message edit |
| Integration | 3 | Real-time broadcast (edit), real-time broadcast (delete), activity log write (admin delete) |
| API | 8 | Per endpoint: PATCH edit (4), DELETE self (2), DELETE admin (2) |
| **Total** | **28** | High count reflects 3 roles × 2 operations × real-time + API layers. Inflated by absence of ACs — many outlines may collapse once ACs are provided. |

**Rationale**: The ownership model (self only + admin exception) creates a 3-role matrix per operation. Combined with real-time broadcast, API error paths, and the missing edit-window boundary, the outline set grows quickly. Once PO provides ACs with explicit error messages and a confirmed edit window, several negative outlines may merge into shared error-handling tests. The integration outlines depend on the real-time transport choice (Supabase Realtime vs polling) which is currently unknown.

### Outline list (NAMES ONLY — preconditions in 1 line, expected in 1 line)

#### Positive

- **Should edit own message with valid content** — Pre: user sent message 3 min ago, within edit window. Expected: content updates + "(edited)" indicator visible + PATCH 200 + `edited_at` set.
- **Should delete own message and show tombstone** — Pre: user sent message in channel. Expected: tombstone replaces message content + DELETE 200 + `deleted_at` and `deleted_by_user_id` set.
- **Should confirm before deleting via UI dialog** — Pre: user clicks Delete on own message. Expected: confirmation dialog appears; Cancel dismisses; Confirm proceeds to deletion.
- **Should allow admin to delete any channel member's message** — Pre: admin views message by non-admin member. Expected: tombstone with admin attribution + DELETE 200 + activity log entry.
- **Should allow owner to delete any channel member's message** — Pre: owner views message by member. Expected: same as admin delete, tombstone reflects owner role.

#### Negative

- **Should reject edit of own message with empty content** — Pre: user opens edit on own message. Expected: validation error "Message cannot be empty" + PATCH 400 + no DB change.
- **Should reject edit of another user's message** — Pre: non-owner user attempts to edit peer's message. Expected: 403 Forbidden + no DB change + error toast.
- **Should reject delete of another user's message (non-admin)** — Pre: member attempts delete on peer's message. Expected: 403 Forbidden + no DB change.
- **Should reject admin delete when admin is not workspace member** — Pre: admin of workspace A attempts delete on message in workspace B. Expected: 403 Forbidden.
- **Should reject edit by non-channel-member via API** — Pre: workspace member who is NOT in channel attempts PATCH. Expected: 403 Forbidden.
- **Should reject delete by non-channel-member via API** — Pre: workspace member NOT in channel attempts DELETE. Expected: 403 Forbidden.
- **Should reject edit of an already-deleted message** — Pre: message has `deleted_at` set. User attempts PATCH. Expected: 404 or 409 — "Message has been deleted".
- **Should reject delete of an already-deleted message** — Pre: message tombstoned. User (or admin) attempts DELETE again. Expected: 409 — "Message already deleted".

#### Boundary

- **Should reject edit exactly at edit window boundary (+1 second after)** — Pre: message sent exactly 15:01 ago (window = 15 min). Expected: edit rejected — action hidden or 403 "Edit window expired".
- **Should accept edit exactly at edit window boundary (−1 second before)** — Pre: message sent exactly 14:59 ago. Expected: edit accepted — 200 OK.
- **Should reject edit with content at max character length + 1** — Pre: max message length is N (defined by prerequisite story). Expected: validation error on edit — 400 + "Message exceeds maximum length".
- **Should accept edit with exactly max-length content** — Pre: user edits to exactly N characters. Expected: 200 OK + content saved.

#### Integration

- **Should broadcast edited message to all channel members in real time** — Pre: 2 users viewing same channel. User A edits message. Expected: User B sees updated content + "(edited)" indicator within [latency budget].
- **Should broadcast tombstone to all channel members in real time** — Pre: 2 users viewing same channel. User A deletes own message. Expected: User B sees tombstone replace message within [latency budget].
- **Should log admin-delete event in activity_log** — Pre: admin deletes member's message. Expected: activity_log row with actor_user_id, entity_type='message', action='deleted_moderation', payload with channel_id + message_id.

> **NOT included here** (deferred to in-sprint planning by `/sprint-testing` Stage 1): parametrization tables, per-outline test-data JSON, numbered test steps, Faker generation strategies. Coverage estimate IS included because PO uses it for estimation.

---

## Phase 5 — Edge Cases (DRAFT)

| # | Edge case | In original Story? | Criticality | Action |
|---|---|---|---|---|
| E1 | Edit message to empty string | No | High | Add to AC (PO confirm) |
| E2 | Edit message to same content (no-op) | No | Low | Test only — don't add AC |
| E3 | Edit after edit window expires | No | High | Add to AC (PO confirm) |
| E4 | Admin deletes a tombstone (double-delete) | No | Low | Ask PO |
| E5 | Two users edit same message simultaneously | No | Medium | Test only |
| E6 | Edit while another user has edit mode open | No | Medium | Ask Dev |
| E7 | Edit after reconnect (offline → online) | No | Medium | Test only |
| E8 | Delete message with file attachments | No | Low | Test only |
| E9 | Non-member attempts edit/delete via API | No | High | Add to AC (PO confirm) |
| E10 | Former workspace member's messages after removal | No | Medium | Ask PO |
| E11 | Rapid edit-then-delete in quick succession | No | Low | Test only |
| E12 | XSS payload in edited content | No | Critical | Add to AC (PO confirm) |

> Test-data generation strategy + Faker recipes are NOT defined here. They land in `/sprint-testing` Stage 1 when the feature exists.

---

## Story Quality Assessment

**Verdict**: **Significant Issues**

**Key findings**:
- **CRITICAL — Story/repo mismatch**: BK-219 describes Team Chat but the target repo is a TMS with zero chat infrastructure. PO must confirm the correct target project.
- **CRITICAL — No ACs available**: Jira custom field returned 404. No acceptance criteria to refine. All scenarios above are inferred from the story description alone.
- **CRITICAL — Prerequisite story unknown**: "Builds on the message primitives from the workspace channel story" — this prerequisite must exist and be implemented before BK-219 is testable. No story key provided.
- **HIGH — Entirely new domain**: If chat IS intended for this repo, it requires new DB tables (messages, channels), new API routes, new UI components, and real-time infrastructure. This is not a single-story scope.
- **HIGH — Missing business rules**: Edit window duration, tombstone format, admin vs self-delete distinction, edit history, undelete policy — all undefined.

---

## Critical Questions for PO

> These BLOCK sprint planning until answered.

1. **Which project/repo does BK-219 target?**
   - **Context**: The current context files describe `upex-bunkai-tms`, a Test Management System. No chat functionality, tables, endpoints, or components exist.
   - **Impact if unanswered**: All refinement is invalid. The wrong system will be tested.
   - **Suggested answer**: BK-219 belongs to a different project (e.g., a collaboration platform). If so, discovery must be re-run on that project before refinement. If it IS for the TMS, confirm that chat is a planned new domain.

2. **Where are the acceptance criteria for BK-219?**
   - **Context**: The Jira sync script returned 404 for the AC custom field. One comment says "PO Ratification" suggesting ACs were reviewed.
   - **Impact if unanswered**: All 24+ test outlines above are inferences from the description only. The in-sprint tester will discover the real ACs and redo the planning.
   - **Suggested answer**: ACs exist in a different Jira field or were added as a comment. Provide them manually or fix the sync configuration.

3. **What is the prerequisite story for "message primitives from the workspace channel story"?**
   - **Context**: BK-219 explicitly says it builds on message primitives. No parent epic or linked story found.
   - **Impact if unanswered**: Dev may start building edit/delete on a message system that doesn't exist. Testing is blocked.
   - **Suggested answer**: Provide the story key and confirm its implementation status.

4. **What is the edit time window for messages?**
   - **Context**: Story says "recently sent message" but no duration is specified.
   - **Impact if unanswered**: Cannot test boundary conditions. Users may expect indefinite editing or a specific limit (Slack = unlimited, Discord = unlimited, Teams = unlimited, WhatsApp = 15 min).
   - **Suggested answer**: Indefinite (simpler MVP) with a visible "(edited)" indicator. Add time-window restriction later if needed.

5. **What should the tombstone display?**
   - **Context**: Story says "leaving a tombstone so the conversation flow stays honest" but doesn't specify content.
   - **Impact if unanswered**: Cannot assert tombstone content. Dev may implement a generic placeholder that doesn't meet PO expectations.
   - **Suggested answer**: "Message deleted by [User Name]" with a timestamp. Admin deletions add "(admin)" or "(moderator)" label.

---

## Technical Questions for Dev

> These do not block PO but block implementation.

1. **What real-time transport will be used for edit/delete broadcast?** (Supabase Realtime subscriptions, polling, or WebSocket?) — determines integration test architecture.

2. **Is there a DB schema proposal for the `messages` table?** (columns: id, channel_id, sender_user_id, content, created_at, edited_at, deleted_at, deleted_by_user_id, version) — prerequisite for any test data setup.

3. **Will edits store a full history (`message_versions` table) or only the last-edited timestamp?** — determines whether "view edit history" tests are needed.

4. **What is the max message content length?** — boundary test depends on this. If undefined, suggest 4000 chars (Discord standard) or 10000 chars (Slack standard).

5. **How does the ownership check work at the API level?** (middleware, RLS policy, or inline check?) — determines whether API-only tests can bypass UI-level ownership gating.

---

## Suggested Story Improvements

| # | Current state | Suggested change | Benefit |
|---|---|---|---|
| 1 | No ACs available | Add acceptance criteria to the Jira field or as structured comments | Enables accurate refinement. Every test outline traces to a concrete AC. |
| 2 | "recently sent message" — vague | Define explicit edit window: "messages can be edited within 15 minutes of sending" OR "messages can be edited indefinitely" | Removes ambiguity. Testable boundary. |
| 3 | "leaving a tombstone" — no format | Specify tombstone format: "Message deleted by {user_name} at {timestamp}" | Testable assertion. Consistent UX. |
| 4 | "admins and owners can moderate" — no distinction | Clarify: same tombstone for all deletions, or distinct "moderated" tombstone for admin/owner deletes | Prevents mid-sprint design debate. |
| 5 | No prerequisite story key | Link the parent "workspace channel" story as a blocker/dependency in Jira | Dev and QA know the dependency chain. |
| 6 | No error message text | Specify error messages per failure path: "You can only edit your own messages", "Edit window has expired", "Message cannot be empty" | Testable API assertions. Consistent UX. |

---

## Data feasibility flags

- **Entity / fixture missing — CRITICAL**: No `messages` table, no `channels` table, no real-time subscriptions exist in the current database. The entire data layer for this feature is absent.
- **API contract gap — CRITICAL**: No PATCH/DELETE endpoints for messages exist. No OpenAPI schema for chat. The 15 existing endpoints are all TMS-focused.
- **Required pre-work — CRITICAL**:
  1. Confirm target repo (TMS or different project).
  2. Deliver prerequisite story (message primitives + channel creation).
  3. Design and implement `messages` + `channels` DB schema with RLS.
  4. Implement message send/read API before edit/delete can be layered on top.
  5. Configure real-time transport (Supabase Realtime or alternative).

---

## Recommended testing strategy

### Pre-implementation
- **PO MUST confirm target repo.** If wrong repo, all strategy is void.
- **PO MUST provide ACs.** Without ACs, the test plan remains speculative.
- **Dev MUST confirm prerequisite story status.** If message sending doesn't work, edit/delete testing is blocked.
- **Review prerequisite story test coverage**: message send tests must pass before edit/delete testing begins.

### During implementation
- Unit tests: Message edit validation (empty content, max length, ownership check), delete authorization (member vs admin vs non-member).
- Integration tests: PATCH/DELETE endpoints against seeded message data with 3 roles (member, admin, owner). Real-time broadcast contract tests.
- DB tests: Soft-delete (tombstone) pattern — verify content preserved for audit, deleted_at + deleted_by_user_id set correctly, idempotent double-delete handling.

### Post-implementation (in-sprint by /sprint-testing)
- E2E flow: Send message → Edit → Verify "(edited)" indicator → Delete → Verify tombstone.
- Multi-user E2E: User A edits message → Verify User B sees update in real time. Admin deletes User A's message → Verify tombstone visible to all.
- RBAC matrix: member-edit-own (pass), member-edit-other (fail), admin-delete-any (pass), owner-delete-any (pass), viewer-delete-any (fail), non-member (fail).
- Edge cases: edit window boundary (±1s), empty edit rejection, XSS sanitization, concurrent edit+delete race, double-delete rejection.

---

## Risks & mitigation

| # | Risk | Likelihood | Impact | Mitigated by which outlines |
|---|---|---|---|---|
| R1 | Story targets wrong repo — feature impossible to implement | High | Critical | PO confirmation before sprint planning |
| R2 | Missing ACs lead to incorrect test coverage | High | High | PO provides ACs; outlines re-validated |
| R3 | Prerequisite story (message sending) not implemented | High | Critical | Dev confirms status; testing blocked until prerequisite ships |
| R4 | Real-time broadcast latency causes inconsistent UI across clients | Medium | High | Integration outlines: Should broadcast edited message / tombstone in real time |
| R5 | Ownership bypass via direct API call (missing RLS on messages) | Medium | Critical | Negative outlines: Should reject edit/delete of another user's message |
| R6 | XSS via edited message content | Low | Critical | Edge outline: Should sanitize XSS payload in edited message |
| R7 | Admin delete lacks audit trail — moderation disputes unresolved | Medium | Medium | Integration outline: Should log admin-delete event in activity_log |

---

## Next steps

- [ ] **PO confirms target repo** — Is BK-219 for `upex-bunkai-tms` or a different project?
- [ ] **PO provides acceptance criteria** — Extract from Jira UI or rewrite manually.
- [ ] **PO answers Critical Questions** — edit window, tombstone format, admin vs self-delete distinction.
- [ ] **Dev answers Technical Questions** — real-time transport, message schema, max length.
- [ ] **Prerequisite story status confirmed** — Does the "workspace channel story" exist and is it implemented?
- [ ] After blockers resolved, story enters sprint at status `Ready For Dev` once estimated.
- [ ] When Story reaches `Ready For QA`, `/sprint-testing` will read this file, validate against current ACs, and add parametrization + test-data JSON + Faker recipes.

---

*End of Shift-Left Refinement for BK-219. All inferred scenarios and edge cases marked NEEDS PO/DEV CONFIRMATION. No Jira mutations performed. No git operations.*
