# MEMORY FILE — Wissen Baum LLP Screening Assessment System

Paste this entire file as the first message to Claude in a new conversation to fully
resume this project — on another account, with a teammate, or after a long gap. It is
written for Claude to read as context, not just for a human to skim.

---

## 1. What this project is

An automated candidate screening/assessment pipeline for **Wissen Baum LLP**, built on
**n8n**, that will get a **custom-built frontend** (decision confirmed — not the n8n
default chat widget for the final product).

**End-to-end flow (target state):**
1. Candidate applies via a Google Form.
2. A row lands in a Google Sheet → triggers the n8n workflow.
3. Workflow generates a unique token for the candidate, writes a row to the
   `Candidates` sheet, and emails them an assessment link.
4. Candidate opens the link → **custom frontend** authenticates them automatically
   (no manual token typing) → shows instructions → candidate proceeds.
5. Candidate answers MCQ questions one at a time, 30 seconds per question, via the
   custom frontend, which calls an n8n **webhook** (not chat trigger) per turn.
6. On timeout, the question is auto-skipped and scored 0; frontend loads the next
   question with a fresh 30s timer.
7. After the last question, backend signals completion; frontend shows a closing
   message, waits 10 seconds, then ends the session client-side.
8. Backend scores everything and writes results to the `Responses`/`Candidates` sheets
   for recruiters.

## 2. Key identifiers

- **n8n workflow name:** `v10.11 (screening folder) Wissen Baum - Unified Assessment System (v6)`
- **n8n workflow ID:** `proYCNW94qUTvsO8`
- **n8n instance:** `https://tg3142v2.app.n8n.cloud`
- **Connector:** n8n MCP connector, already connected in this Claude account — check
  the tool list for `n8n:*` tools. If missing, search the MCP registry for "n8n" and
  connect it.
- **Important n8n MCP gotcha:** `get_workflow_details` will fail with "Workflow is not
  available in MCP" unless "Available in MCP" is toggled on from the workflow's card
  or settings inside the n8n UI itself. If this happens, ask the user to enable it.
- **Backend data store:** Google Sheets. Known tabs: `Candidates`, `Responses`,
  `AnswerKeys`, plus per-test-type question sheets (e.g. `MTBD`, `NVH`, `CRASH`,
  `CFD_Survey`).
- **LLM in the workflow:** Google Gemini (`gemini-3.1-flash-lite`), used in the
  "2o. MCQ Agent" node, currently in **strict relay mode** — it outputs pre-written
  question text verbatim and does not generate or reason about content. This is
  **intentional, not a bug**. It's being kept in place for a future phase (Phase 5)
  where it will dynamically generate/select questions. Do not remove or "simplify" it.

## 3. Branding (Wissen Baum LLP)

- Logo: a diamond-shaped emblem — green diamond containing a white bodhi-leaf/tree
  motif, flanked by two small red triangles, sitting above a wide blue "W" chevron
  shape formed from two downward triangles. (Original file: `favicon.png`, uploaded
  earlier in this project — re-upload if starting a fresh conversation and it's needed
  again for design work.)
- Palette: green = primary actions/success, deep blue = headers/accents, red =
  warnings/timer-critical only, off-white background, dark charcoal text.
- Style: clean corporate SaaS aesthetic, 12px rounded cards, thin borders, no heavy
  shadows, light logo watermark (5–8% opacity) in the background of every screen.
- This branding was used to generate a Stitch design (see Phase 0 below) and should be
  reused consistently in any further design or frontend build work.

## 4. IMPORTANT — what is test-only vs. what is real plan

**Explicitly test-only, NOT part of the production plan — do not treat as completed
work or reuse without rebuilding properly:**
- The Netlify-hosted prototype page (`wissen-baum-auto-auth-prototype.html`), deployed
  at a throwaway URL like `https://harmonious-sunshine-affc72.netlify.app/...`
- The auto-auth mechanism built on top of n8n's **default chat widget**
  (`@n8n/chat`), including the shadow-DOM auto-send script and the `i18n` header-text
  override
- The "1e. Send Assessment Email" link update that pointed to that Netlify test URL
  with `?token=` — this was wired into the **live workflow for testing purposes only**
  and must be replaced with the real production frontend's URL once Phase 4 is built.

These were used purely to validate: (a) that automatic token authentication is
technically feasible at all, and (b) that a candidate could visually see a working
auto-auth flow for a demo. None of the actual production frontend will be built this
way — the real frontend is a custom build (Phase 4), not the n8n widget.

**What IS real, confirmed plan:**
- Everything in the phase list below (Section 6).
- The Stitch visual designs (Phase 0) — these ARE meant to inform the real frontend.

## 5. Core decisions made (do not re-litigate unless the user asks)

1. **Frontend: custom-built**, not n8n's default chat widget. Confirmed explicitly.
2. **Trigger: Webhook**, not Chat Trigger, for the production backend — because the
   frontend is custom and needs full control over request/response shape and extra
   metadata (timers, completion flags) that the chat trigger doesn't support cleanly.
3. **Per-question timer:** 30 seconds per question. Timeout → auto-treated as "SKIP" →
   scored 0 → next question loads. Reuses the backend's existing skip-scoring logic
   unchanged (no new scoring logic needed).
4. **Completion flow:** backend signals `isFinal: true` + `closeAfterSeconds: 10`;
   frontend shows closing message, disables input, counts down 10s, ends session
   client-side. This is a **UX behavior, not a security boundary** — re-authentication
   is separately blocked once a candidate's status is `Completed`.
5. **Automatic token authentication (production version, to be built in Phase 4):**
   email link will carry the token as a URL query param; frontend reads it and
   auto-authenticates — no manual paste. **Explicit decision:** the visible plaintext
   token stays in the email body too, as a manual fallback — do not remove it.
6. **Token expiry:** explicitly deferred to Phase 5 backlog. Do not implement unless
   asked again.
7. **Single active session per token:** if the same token is opened in a second
   browser/device mid-assessment, the second session must be **blocked**, not allowed
   to resume in parallel. Plan: `ActiveSessionId` column on the Candidates sheet,
   stamped on first auth, mismatched sessionIds on later turns get rejected.
8. **Frontend architecture:** one single-page app (SPA) with state transitions, not
   separate page reloads (reloads would lose timer state). Screens:
   `Authenticating` → `Already Completed` (branch) / `Instructions` → `Question`
   (repeats) → `Closing`.
9. **Question screen — RESOLVED:** options are shown as selectable cards (click =
   highlight only, not auto-submit). Button below: **"Save"** on all questions except
   the last, **"Submit"** on the last question. **Confirmed semantics (Option A):**
   both buttons send the answer to the backend **immediately** — functionally
   identical, just relabeled. No review step, no client-side batching of answers. One
   webhook call per answer, matching the backend's existing per-answer design.
10. **Backend response contract (webhook), confirmed shape:**
    - Normal turn:
      ```json
      { "output": "<text>", "questionNumber": 4, "totalQuestions": 10,
        "questionTimeoutSeconds": 30, "isFinal": false }
      ```
    - Completion turn:
      ```json
      { "output": "<closing text>", "isFinal": true, "closeAfterSeconds": 10 }
      ```
11. **Design tool for the frontend visuals: Google Stitch** (stitch.withgoogle.com),
    used directly via its own web UI — not via Stitch's MCP server (which exists but is
    a Claude Code/Cursor/Gemini CLI integration, not available as a connector in this
    claude.ai chat interface).

## 6. Full phased plan (current state of truth — supersedes any earlier phase lists)

### Phase 0 — Visual design (Stitch) — mostly done
- [x] Branding gathered and given to Stitch (logo, palette, style)
- [x] 5 initial screens generated in Stitch: Authenticating, Already Completed,
      Instructions, Core Question (Save-button state), Closing State
- [x] Shared "Wissen Baum Core" design-system panel generated
- [ ] "Submit" button variant of the Core Question screen (final question) — prompt was
      given, not yet confirmed generated/reviewed
- [ ] Watermark consistency check across all screens — prompt given, not confirmed
- [ ] Countdown timer visibility/styling check on Core Question screen — prompt given,
      not confirmed
- [ ] Export final Stitch design as code (HTML/CSS or React/Tailwind) — **not yet done,
      this is the next concrete action for Phase 0/4 handoff**

### Phase 1 — Safe backend hardening (not started; safe, non-breaking, can be done
anytime, independent of frontend decisions)
- [ ] Add `ActiveSessionId` column to the `Candidates` sheet
- [ ] Implement single-active-session-per-token lock: stamp `ActiveSessionId` on first
      successful auth; on later turns, compare incoming sessionId, reject mismatches
      with a clear message
- [ ] Add retry-on-fail to Google Sheets nodes (`retryOnFail: true` + reasonable
      backoff), especially the ones proven to fail (see Section 7, real incident found)
- [ ] Add an n8n error workflow so failed executions notify someone instead of failing
      silently

### Phase 2 — Frontend decision — ✅ RESOLVED
Custom frontend confirmed. No further action needed on this phase; it exists in this
document only as a historical checkpoint.

### Phase 3 — Webhook swap (backend, not started)
- [ ] Replace "2a. Chat Trigger" (`@n8n/n8n-nodes-langchain.chatTrigger`) with a
      Webhook trigger node
- [ ] Add a "Respond to Webhook" node at the end of the flow
- [ ] Webhook must accept JSON body: `{ sessionId, token, message }`
- [ ] Update "2b. Extract Token" to read `token`/`message` from the new body shape
      instead of `chatInput`
- [ ] Keep the MCQ Agent + Gemini model nodes exactly as-is — untouched
- [ ] Add a Code node before "Respond to Webhook" that packages the final response per
      the contract in Section 5, item 10 — sourcing `questionNumber`/`totalQuestions`
      from existing nodes ("2f. Validate Candidate", "2q. Advance & Check Completion")

### Phase 4 — Functional frontend build (not started)
- [ ] Obtain the exported Stitch code (from Phase 0's last step) as the visual/styling
      reference
- [ ] Build the real SPA with 5 states/screens (Section 5, item 8)
- [ ] Real 30-second countdown timer per question; auto-send "SKIP" on timeout
- [ ] Option cards: select = highlight only; Save/Submit button sends immediately
      (Section 5, item 9)
- [ ] Wire all calls to the new webhook contract from Phase 3
- [ ] 10-second auto-close countdown after `isFinal: true`
- [ ] "Already completed" branch handling if backend reports `Status: Completed`
- [ ] Real production hosting (NOT the Netlify test link from Section 4 — that was
      throwaway)
- [ ] Update "1e. Send Assessment Email" with the real, final production URL — this
      will REPLACE the test-only link currently in that node

### Phase 5 — Backlog / explicitly deferred (not started, not scheduled)
- [ ] Token expiry
- [ ] Reminder emails for candidates who haven't started after N days
- [ ] Restate-the-current-question messaging when an invalid answer is given
- [ ] LLM-driven dynamic question generation (the future use of "2o. MCQ Agent" —
      already architecturally reserved for this, per Section 2)
- [ ] Reduce sequential Google Sheets round-trips per candidate turn (see Section 7 —
      real latency finding, not the LLM's fault)
- [ ] Recruiter alerts for unknown JD/test-type codes ("1c2. Unknown Test Type" node
      currently notifies no one)
- [ ] Recruiter alerts for failed candidate-row creation or email sending

## 7. Evidence-based findings from real execution log review

Pulled directly from n8n execution logs (`search_workflow_executions` /
`get_workflow_execution`) on `proYCNW94qUTvsO8`:

- **Confirmed real production failure:** execution #19 (the Google Sheets form-intake
  trigger) failed with a `503 - The service is currently unavailable` error from the
  Sheets API. Because the trigger has no retry-on-fail configured, this candidate's
  form submission was **silently dropped** — no token generated, no email sent, no
  alert to anyone. This directly motivates Phase 1's retry-on-fail + error workflow
  items.
- **Latency finding:** across successful executions (~18 sampled), each candidate chat
  turn took roughly **7–10 seconds** end-to-end. Contrary to earlier assumption, the
  Gemini LLM call itself ("2o. MCQ Agent") is fast (~440ms in the sampled execution).
  The actual bottleneck is **sequential Google Sheets round-trips** per turn (candidate
  lookup ~1.2s, cached test-data fetch ~671ms, plus additional writes for recording
  answers, advancing index, and — on the final question — reading all responses for
  scoring). This reframes the earlier "switch away from chat trigger for latency"
  reasoning: the webhook swap is still correct, but primarily for response-contract
  control and injection-surface reasons, not raw speed. Sheets round-trip reduction is
  a separate Phase 5 backlog item.

## 8. How to resume this project in a new conversation

1. Confirm n8n MCP access: search for the workflow, call `get_workflow_details` on
   `proYCNW94qUTvsO8`. If it errors with "not available in MCP," ask the user to
   enable it from the workflow's settings/card in the n8n UI.
2. Ask the user which phase they're currently working on / pick up from Section 6's
   checklists (this document is the source of truth for status — check boxes reflect
   the state as of this write-up; ask the user if anything has moved since).
3. Do NOT assume the Netlify prototype or its email-link wiring are part of the real
   build — see Section 4. If asked to continue "the frontend," that means Phase 4's
   custom build, not that prototype.
4. Reference the companion prompt file `wissen-baum-build-prompt.md` (same session)
   for ready-to-execute, copy-pasteable instructions per phase.
