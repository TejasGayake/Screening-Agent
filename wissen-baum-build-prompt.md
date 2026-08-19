# BUILD PROMPT — Wissen Baum LLP Screening Assessment System

This is an execution-ready prompt, organized by phase. Copy the relevant phase's block
and hand it to Claude (with n8n MCP tools connected) to execute. Read
`wissen-baum-memory.md` first for full context — this file assumes that context.

---

## Global context (applies to every phase)

```
Project: Wissen Baum LLP candidate screening/assessment system.
n8n workflow: "v10.11 (screening folder) Wissen Baum - Unified Assessment System (v6)"
Workflow ID: proYCNW94qUTvsO8
n8n instance: https://tg3142v2.app.n8n.cloud

The workflow's MCQ Agent (LLM, node "2o. MCQ Agent") runs in strict relay mode —
outputs pre-written question text verbatim, does not generate/reason. This is
intentional, reserved for a future phase. NEVER remove, "simplify", or repurpose this
node without being explicitly asked to.

The frontend will be a CUSTOM BUILD, not n8n's default chat widget. Any earlier
Netlify-hosted prototype using @n8n/chat was test-only and must not be treated as
production work or reused as-is.
```

---

## Phase 1 — Safe backend hardening

```
Modify the n8n workflow "v10.11 (screening folder) Wissen Baum - Unified Assessment
System (v6)" (ID: proYCNW94qUTvsO8) as follows. These changes are additive and must
not break the currently-active workflow.

1. SINGLE ACTIVE SESSION PER TOKEN
   - Add an "ActiveSessionId" column to the Candidates Google Sheet.
   - Locate the candidate validation step (node "2f. Validate Candidate" or
     equivalent, right after candidate lookup).
   - On first successful authentication for a token (ActiveSessionId empty/unset):
     write the incoming sessionId into ActiveSessionId for that candidate's row, then
     proceed normally.
   - On every subsequent turn: compare the incoming sessionId to the stored
     ActiveSessionId.
       - Match -> proceed normally.
       - Mismatch -> reject the turn with a clear message, e.g. "This assessment is
         already in progress in another session. Please continue from your original
         tab, or contact recruiting if you believe this is an error." Do not advance
         question state or record any answer on a rejected turn.

2. RETRY-ON-FAIL FOR GOOGLE SHEETS NODES
   - Add retryOnFail: true (with a small number of retries, e.g. 3, and reasonable
     wait-between-tries) to all Google Sheets nodes in the workflow, especially:
       - The intake/trigger node that reads new form submissions
       - Candidate lookup nodes
       - Answer-recording nodes
       - Score-writing nodes
   - Rationale: execution #19 in this workflow's history failed with a transient
     "503 - service unavailable" from the Sheets API with no retry configured,
     silently dropping a candidate's form submission.

3. ERROR WORKFLOW
   - Create or attach an n8n error workflow to this workflow (via workflow settings)
     so that any failed execution triggers a notification (e.g. Slack message or
     email to the recruiting/ops team) rather than failing silently.

Do not touch the Chat Trigger, the MCQ Agent, or any question/scoring logic in this
phase — those are out of scope here (see Phase 3 and later).
```

---

## Phase 3 — Webhook swap

```
Modify the n8n workflow "v10.11 (screening folder) Wissen Baum - Unified Assessment
System (v6)" (ID: proYCNW94qUTvsO8) as follows:

1. TRIGGER SWAP
   Replace the "2a. Chat Trigger" node (@n8n/n8n-nodes-langchain.chatTrigger) with a
   Webhook trigger node. Add a "Respond to Webhook" node at the end of the flow.
   Keep the MCQ Agent (LLM) node and its model node exactly as-is — do not remove or
   modify them.

2. REQUEST CONTRACT
   The webhook must accept a JSON body shaped as:
     { "sessionId": "<string>", "token": "<string>", "message": "<string>" }
   Update "2b. Extract Token" (and any other node reading the old chatInput/sessionId
   shape) to read from this new body shape instead.

3. RESPONSE CONTRACT
   Add a Code node immediately before "Respond to Webhook" that packages the final
   output as:
     - Normal turn (not the last question):
       { "output": "<question text>", "questionNumber": <int>,
         "totalQuestions": <int>, "questionTimeoutSeconds": 30, "isFinal": false }
     - Completion turn (after the last question is answered):
       { "output": "<closing message text>", "isFinal": true,
         "closeAfterSeconds": 10 }
   Source questionNumber/totalQuestions from the existing candidate/progress-tracking
   nodes (e.g. "2f. Validate Candidate", "2q. Advance & Check Completion") — these
   values should already be computed somewhere in the flow; thread them through to the
   final response rather than recomputing them.

4. NO SCORING/SKIP LOGIC CHANGES
   Do not change how answers are scored. A "SKIP" message value should continue to be
   treated exactly as it is today (scored as 0/unattempted) — this will be sent
   automatically by the frontend on question timeout in Phase 4, reusing this same
   code path.

Test this phase's changes with a manual webhook call (e.g. via curl or Postman) before
considering it complete, confirming both the normal-turn and completion-turn response
shapes are correct.
```

---

## Phase 4 — Functional frontend build

```
Build a custom single-page web app for the Wissen Baum LLP candidate assessment,
calling the webhook built in Phase 3. Use the exported Google Stitch design (provided
separately) as the visual/styling reference — replicate its branding: green diamond
logo with white bodhi-leaf motif and red triangle accents above a blue "W" chevron,
green/blue/red color roles as primary/accent/warning respectively, light logo
watermark in the background, clean corporate card-based layout.

SCREENS / STATES (single-page app, state transitions, not page reloads):

1. Authenticating
   - On load, read a `token` query param from the URL.
   - Automatically send { sessionId: <generated or persisted client-side>, token,
     message: token } to the webhook (or a dedicated auth-check call if the backend
     contract supports one) — no manual entry by the candidate.
   - Show a brief loading/spinner state.
   - If the backend indicates the candidate's Status is "Completed", transition
     directly to the "Already Completed" state below instead of Instructions.

1b. Already Completed
   - Static message: assessment already submitted, no further action needed.
   - No inputs.

2. Instructions
   - Shown after successful auth, if not yet started.
   - Test info + a "Proceed" button. Clicking Proceed sends the first "start" message
     to the webhook and transitions to the Question state with question 1's data.

3. Question (repeats per question)
   - Show questionNumber/totalQuestions as a progress indicator.
   - Show a 30-second countdown timer (questionTimeoutSeconds from the response),
     restarting fresh on every new question.
   - Render 4 options as selectable cards — clicking selects/highlights only, does
     NOT auto-submit.
   - A button below the cards: label "Save" for all questions except the last,
     "Submit" for the last question (questionNumber === totalQuestions). Clicking
     either sends the selected option's answer to the webhook IMMEDIATELY — same
     action, just relabeled. No review step, no client-side batching.
   - If the 30-second timer expires with no answer selected/sent: automatically send
     "SKIP" as the answer to the webhook (same code path as a manual answer), then
     load the next question's response with a fresh timer.
   - On receiving a response with isFinal: true, transition to the Closing state
     instead of rendering another question.

4. Closing
   - Show the closing message text (output field) from the isFinal response.
   - Disable all input immediately.
   - Start a countdown using closeAfterSeconds (10s) from the response; on reaching
     zero, end the session client-side (e.g. show a final "session closed" state,
     disable/unmount the chat interface, or redirect).

GENERAL REQUIREMENTS
   - Keep the token exchange invisible to the candidate — do not render it as a
     visible chat bubble/message; it should feel like the page just loads straight
     into instructions or the first question.
   - Handle webhook errors gracefully (e.g. network failure) with a clear retry
     option, not a silent hang.
   - Once built and tested, this frontend needs real production hosting (not a
     throwaway/demo host) and the final URL must be used to update the
     "1e. Send Assessment Email" node in n8n (workflow ID proYCNW94qUTvsO8) so
     candidate emails link to it, replacing whatever test-only link is there now.
```

---

## Phase 5 — Backlog (not scheduled; use only if explicitly requested)

```
These are known-deferred improvements. Do NOT implement any of these unless
specifically asked to in a given session:

1. Token expiry — reject tokens older than a configurable window based on when the
   assessment email was sent.
2. Reminder emails for candidates who received a link but haven't started after N
   days.
3. When an invalid/malformed answer is given, restate the current question in the
   response rather than just saying "invalid answer, try again."
4. Evolve the "2o. MCQ Agent" LLM node from strict relay mode into actually
   generating/selecting questions dynamically, rather than relaying pre-written text.
5. Reduce the number of sequential Google Sheets calls per candidate turn (candidate
   lookup, cached test-data fetch, answer recording, index advancement, and
   end-of-test scoring all currently happen as separate sequential round-trips,
   contributing to ~7-10s per-turn latency even though the LLM call itself is fast).
6. Recruiter-facing alerts: notify someone when "1c2. Unknown Test Type" is hit (a
   candidate's JD code doesn't map to a known test type), or when candidate-row
   creation / assessment-email sending fails.
```
