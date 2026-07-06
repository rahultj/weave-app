# Weave — Code Review & Improvement Plan

> **Date:** July 2026
> **Scope:** Architecture, AI/evals, and product features. Review only — nothing here has been implemented.
> **How to use:** Each item has a priority (P0 = fix soon, P1 = next, P2 = when convenient) and file references. Phases at the bottom suggest an order of attack.

---

## 1. Executive summary

Weave is in good shape for a solo-built product: clean separation of Supabase clients per context, RLS on user data, pattern caching to control AI spend, CI with branch protection, and thoughtful prompts (the entity-extraction prompt's "no meta-descriptions" rule is genuinely good prompt engineering).

The biggest risks right now:

1. **A likely-broken code path:** chat history saving from the server API route uses the *browser* Supabase client, which has no session server-side — RLS almost certainly rejects those writes silently (§2.1).
2. **Two security holes:** a `SECURITY DEFINER` RPC that lets any authenticated user write any other user's chat history, and a public debug endpoint (§2.2).
3. **No AI abstraction layer:** the Anthropic client, model ID, prompts, and JSON-parsing hacks are copy-pasted across four routes, which makes the eval work in §3 impossible until it's consolidated (§2.3).
4. **Zero evals:** four distinct LLM tasks (chat, pattern detection, entity extraction, recommendation extraction) with no way to know if a prompt change makes them better or worse (§3).
5. **Legacy duplication:** two parallel content systems (scraps vs. artifacts), two chat UIs, and duplicate config files add drag to every change (§2.4).

---

## 2. Architecture

### 2.1 Correctness bugs (P0)

**Server-side chat history save is likely a no-op.**
`app/api/chat/route.ts:384` calls `saveChatHistory()`, but `lib/chat-history.ts:1` imports the singleton from `lib/supabase.ts`, which is `createBrowserClient`. On the server there are no auth cookies, so `auth.uid()` is null and the RLS `WITH CHECK (auth.uid() = user_id)` policy on `chat_history` rejects the insert. The error is caught and logged (`route.ts:387`), so it fails silently.
- **Verify:** check whether reflection-mode chats actually persist in production.
- **Fix:** pass the route's authenticated `supabase` client into `saveChatHistory` (same pattern already used in `lib/knowledge-graph.ts`, which accepts an optional `supabaseClient` param).

**Rate limiting doesn't work on Vercel.**
`app/api/chat/route.ts:30` uses an in-memory `Map`. Serverless functions get a fresh instance per cold start and don't share memory across concurrent instances, so the 10-req/min limit is per-instance at best, nonexistent at worst.
- **Fix options:** Upstash Redis ratelimit (the standard on Vercel), a Postgres-based counter in Supabase, or Vercel's WAF rate limiting. A Supabase table keyed on `(user_id, window)` is the zero-new-dependency option.

**Pattern cache invalidation misses same-count changes.**
`app/api/detect-patterns/route.ts:85` invalidates only when `artifact_count_at_compute !== artifacts.length`. Delete one artifact and add another → stale patterns forever.
- **Fix:** store a hash of sorted artifact IDs + max `updated_at` instead of a count.

**Force-refresh wipes `explored` flags.**
`detect-patterns/route.ts:239-262` deletes all cached patterns then inserts fresh rows with `explored: false`. A user who explored a pattern loses that state on every refresh, even when the same pattern (same `pattern_hash`) comes back.
- **Fix:** upsert on `pattern_hash` and preserve `explored`, or carry forward flags for matching hashes before the delete.

**Image messages drop all context.**
In `app/api/chat/route.ts:299-343`, when an image is attached, `messageContent` is replaced with the image prompt only — the mode prompt, collection context, and conversation history built earlier are all discarded. A user mid-conversation who sends a photo gets a Bobbin with amnesia.

### 2.2 Security (P0)

**`upsert_chat_history` RPC is exploitable.**
`sql/chat_history_rls.sql:41-79`: the function is `SECURITY DEFINER` (bypasses RLS), takes `p_user_id` as a parameter, never checks it against `auth.uid()`, and is granted to `authenticated`. Any signed-in user can overwrite any other user's chat history by calling the RPC directly with a victim's user ID.
- **Fix:** drop the function if unused (the app now uses standard upsert, `lib/chat-history.ts:129`), or add `IF p_user_id::uuid != auth.uid() THEN RAISE EXCEPTION` at the top. Audit `create_conversation_scrap` (called from `app/api/save-conversation/route.ts:58`) for the same pattern.

**Remove the debug endpoint.**
`app/api/debug-env/route.ts` publicly returns the Supabase URL. It's a `NEXT_PUBLIC_` value so the leak is minor, but debug endpoints in production are a habit worth killing — delete it.

**Server trusts client-supplied context wholesale.**
`app/api/chat/route.ts:85`: `scrap`, `chatHistory`, and `image` come straight from the request body with no validation. Mode selection hinges on magic strings the client controls (`scrap.title === 'Pattern Exploration'`, `route.ts:111-112`), the full chat history is client-editable (prompt-injection-friendly and unbounded in size), and image size is only checked client-side.
- **Fix:** validate bodies with zod; look up the scrap server-side by ID instead of trusting the posted object; make mode an explicit enum field; cap history length/tokens server-side.

### 2.3 AI layer (P1) — prerequisite for evals

**Consolidate into `lib/ai/`.**
`getAnthropicClient()` is copy-pasted in four routes; the model ID `claude-sonnet-4-20250514` is hardcoded in four places; JSON extraction is done three different ways (regex `\{[\s\S]*\}` match, markdown-fence stripping, raw parse). Proposed structure:

```
lib/ai/
  client.ts        // singleton client, model constants per task
  prompts/
    chat.ts        // system prompts for the 3 chat modes + image, versioned
    patterns.ts
    extraction.ts
    recommendations.ts
  schemas.ts       // zod schemas for every structured output
  structured.ts    // one helper: call w/ tool-use, validate, retry-once
```

**Use the Messages API properly.**
`app/api/chat/route.ts:152-286` builds a single giant string with `Human:`/`H:`/`A:` markers — the legacy text-completion style. Instead:
- Put the persona/instructions in the `system` parameter.
- Send history as alternating `user`/`assistant` messages.
- This gets you correct turn semantics, makes user content injectable-but-contained rather than concatenated into instructions, and enables **prompt caching** on the system prompt + collection context (meaningful savings since the collection context is resent every turn).

**Use tool-use (forced tool choice) for structured outputs.**
The three JSON-producing routes (`detect-patterns`, `extract-entities`, `extract-recommendations`) all parse free-text and silently return empty results on parse failure (`detect-patterns/route.ts:196-204` even returns `success: true` with a hidden message). Defining a tool with the output schema and setting `tool_choice` guarantees parseable JSON, and zod validation catches the rest. Track parse-failure rate before/after — it's your first eval metric for free.

**Add streaming to chat.**
The chat route buffers the whole completion. Bobbin's perceived latency is the single biggest UX lever here — stream via SSE (the SDK supports it directly) and render tokens as they arrive in `app/weave-chat/page.tsx`.

**Centralize and update model choice.**
Sonnet 4 (May 2025 snapshot) is now two generations old. Suggested split, defined once in `lib/ai/client.ts`:
- **Chat / pattern exploration:** `claude-sonnet-5` — quality matters, it's the product.
- **Entity & recommendation extraction:** `claude-haiku-4-5-20251001` — mechanical tasks; faster and much cheaper. Validate with the eval suite from §3 before switching (this is exactly what evals are for).

**Fix title-matching for patterns.**
`detect-patterns/route.ts:215-220` matches AI-returned titles to artifacts via bidirectional substring `includes()` — "It" would match half a library. Ask the model to return artifact **IDs** (they're already in the prompt payload) and validate them against the input set.

### 2.4 Codebase hygiene (P1–P2)

**Retire the legacy scrap system.** Two parallel content models coexist: `lib/scraps.ts` + `app/chat/page.tsx` + `ChatModal`/`BobinChatDialog` (scraps era) vs. `lib/knowledge-graph.ts` + `app/weave-chat/` (artifacts era). `save-conversation/route.ts` still writes conversations into the `scraps` table via an RPC labeled "bypass PostgREST cache". Decide the artifact model is canonical, migrate remaining scrap data, and delete the old surface. This is the highest-leverage cleanup — every future feature currently has to answer "which system?"

**Delete duplicate/dead files:** `next.config.js` **and** `next.config.ts` (Next uses one; having both is a landmine), `tailwind.config.js` + `.ts`, `postcss.config.js` + `.mjs`, `components/compact-artifact-card-final.jsx` (design artifact), `lib/mock-data.ts`, `app/demo/page.tsx` if unused, and the unused Bobbin icon variants (`BobbinIcon4`, etc.).

**Strip the 61 `console.log`s** in `app/`/`lib`/`components` (heaviest in `lib/chat-history.ts` and `save-conversation/route.ts`). Replace with a tiny logger that no-ops in production client builds, and add **Sentry** (or similar) — right now production AI failures vanish into `console.error`.

**Re-enable linting in CI.** The `next lint` bug (noted in CONTEXT.md) doesn't block you: Next 16 deprecated `next lint` anyway — run `eslint .` directly with the existing flat config and put it back in `.github/workflows/test.yml`.

**Break up `app/weave-chat/page.tsx` (810 lines).** Extract a `useChat` hook (send/stream/error state), a `useArtifactExtraction` hook, and presentational components. This is also what makes the chat UI unit-testable.

**Chat storage model (P2).** `chat_history.messages` is a JSONB array rewritten wholesale on every turn — O(n²) writes over a conversation's life and no per-message querying. When you touch this area next, move to a `messages` table (one row per message, FK to conversation). This also unblocks features like "search my conversations."

**Test coverage is thin:** one component test + two E2E specs, and E2E only runs post-deploy with a `sleep 60` for Vercel. Priorities: unit tests for the API routes' non-AI logic (mode detection, cache validity, title matching — extract these into pure functions first), and use Vercel's deployment URL from the GitHub integration instead of sleeping.

---

## 3. Evals

You have four LLM tasks and no way to measure any of them. You don't need a platform — start with fixtures + assertions in the test runner you already have.

### 3.1 Foundations (do with the §2.3 refactor)

- **Prompt registry:** prompts live in `lib/ai/prompts/` as exported constants with a `PROMPT_VERSION` string. Every eval result and (later) every logged trace records the version.
- **Trace logging:** log per AI call — task, prompt version, model, latency, input/output tokens, parse success — to a Supabase `ai_traces` table (server-side only). This is both your cost dashboard and your future eval-set mining source.

### 3.2 Eval harness

`evals/` directory, run via `npm run evals` (vitest, but a separate config so it never blocks CI unit tests), hitting the real API with a small model budget. Nightly or manual GitHub Action with `ANTHROPIC_API_KEY` secret; **not** on every PR (cost, flakiness) — on PRs, only run the deterministic/schema layers against recorded fixtures.

Three assertion tiers, cheapest first:

1. **Schema checks (free, deterministic):** zod-validate every structured output. Metric: parse+validation pass rate. Target ~100% once tool-use lands.
2. **Programmatic content checks (free):** task-specific rules, e.g. regexes and set membership — see below.
3. **LLM-as-judge (cheap, use sparingly):** Haiku grading against a short rubric, only for qualities rules can't capture (voice, insightfulness).

### 3.3 Per-task eval suites

**Entity extraction** (most testable — start here):
- Golden set: 20–30 real or synthetic conversation transcripts with hand-labeled expected artifacts (title, creator, type).
- Metrics: precision/recall on titles; creator accuracy; type accuracy.
- Programmatic check for the prompt's own "forbidden patterns" rule: assert no `context` field matches `/^(discussion|user (asked|discussed)|conversation|mentioned)/i` — the prompt legislates this (`extract-entities/route.ts:102-108`), so test it.
- Edge cases: conversations with zero artifacts (over-extraction check), misspelled titles, very recent works the model can't know.

**Pattern detection:**
- Fixture collections (5, 10, 30 artifacts) with known plausible clusters.
- Programmatic: every returned artifact reference exists in the input (grounding — catches hallucinated titles); ≥2 artifacts per pattern; confidence bounds respected.
- Judge rubric: "Is this pattern specific to these works, or would it apply to any collection?" (guards against horoscope-quality patterns like "you enjoy thought-provoking works").

**Recommendation extraction:**
- Programmatic: no recommended title already in the user's collection fixture (the prompt demands this; currently unenforced).
- Judge/spot-check: does the work actually exist with that creator? (Hallucinated recommendations are the most trust-destroying failure this app can have.)

**Bobbin chat (persona):**
- ~15 scripted single-turn and multi-turn scenarios per mode.
- Judge rubric from the prompts' own rules: length limits (2–3 paragraphs discovery / 1–2 reflection), warm-but-not-sycophantic tone, unknown-work handling (pivots to user's experience instead of apologizing — there's an explicit spec for this at `chat/route.ts:216-228`), references collection context when relevant.
- The scripted "unknown recent work" scenario is the single most valuable chat eval — it's a behavior you explicitly engineered.

### 3.4 Using evals

- Any prompt or model change → run the affected suite, compare to the last baseline, record both numbers in the PR description.
- This is the gate for the model swaps proposed in §2.3 (Sonnet 5 for chat, Haiku for extraction).
- Once real traces accumulate, periodically pull failed/weird traces into the golden sets.

---

## 4. Product features

Ordered by (my read of) leverage for a reflection-first cultural journal. The theme: **deepen the loop you have** (chat → extract → collect → patterns → explore) before widening it.

### 4.1 Core loop (P1)

- **Streaming responses** (§2.3) — biggest perceived-quality win per unit of effort.
- **Conversation history for general chats.** Today an unsaved Bobbin conversation is guarded by `SaveBeforeLeavingModal` and otherwise lost. Auto-persist every conversation (per-message storage from §2.4 makes this cheap), list them somewhere reachable, and make "save artifact" a lightweight action *within* a conversation rather than an exit ritual. Journals don't ask permission to remember.
- **Collection search & filtering.** Beyond a handful of artifacts, `/feed` needs text search plus type/status filters. Postgres `ilike`/FTS is enough; no vector DB needed yet.
- **Artifact enrichment.** On save, fetch cover art + canonical metadata from free APIs (Open Library for books, TMDB for film, MusicBrainz/Cover Art Archive for music). The feed becomes dramatically more attractive, and canonical IDs solve your dedup/title-matching problems as a side effect.

### 4.2 Differentiators (P1–P2)

- **Make patterns feel alive.** Currently a static cached list. Ideas, in order of effort: notify when a *new* pattern emerges after saving an artifact ("this is the third work about memory and place you've saved"); track pattern history over time ("your taste this year vs. last year"); let the explored flag actually gate a journey UI (explored → recommendations tried → reflections written).
- **Surface the knowledge graph.** The `connections` schema and suggestion plumbing exist (`lib/knowledge-graph.ts:348`) but there's little UI. Even a simple "related in your collection" strip on an artifact view — no fancy graph viz needed — would differentiate Weave from a list-keeping app.
- **Reflection prompts / journaling nudges.** Weekly Bobbin-initiated prompt grounded in the collection ("You saved *Stalker* three weeks ago — did you ever watch it?"). Fits the journal positioning; a Vercel cron + email (Resend) is a weekend of work.

### 4.3 Growth & onboarding (P2)

- **Solve the cold start.** Patterns need ≥3 artifacts; a new user sees empty pages. Options: an onboarding chat where Bobbin asks about 3 favorite works and extracts them (reuses your existing extraction pipeline — cheapest and most on-brand), or CSV import from Goodreads/Letterboxd.
- **Shareable taste artifacts.** A public, pretty "pattern card" or year-in-review page is the natural viral loop for a taste product.
- **PWA polish.** `next-pwa` is installed and `InstallPrompt`/`OfflineIndicator` exist; verify offline reads of the collection actually work and that the install prompt behaves on iOS.

### 4.4 Explicit non-recommendations

- No vector database / embeddings yet — collection sizes are small enough for full-context prompts, and the pattern cache already controls cost.
- No multi-model routing framework — a constants file is sufficient at this scale.
- No graph database — Postgres joins over `connections` are fine for a long time.

---

## 5. Suggested sequencing

| Phase | Contents | Why this order |
|-------|----------|----------------|
| **0 — Stop the bleeding** (days) | §2.1 chat-save bug, §2.2 RPC + debug endpoint, real rate limiting, delete duplicate configs, re-enable lint | Correctness + security first; all small, independent fixes |
| **1 — AI layer** (1–2 wks) | `lib/ai/` consolidation, system+messages structure, tool-use JSON, prompt caching, streaming, zod on routes | Everything in phases 2–4 builds on this |
| **2 — Evals** (1 wk initial) | Harness, extraction golden set, schema + programmatic tiers, trace logging | Do immediately after phase 1 while prompts are being moved anyway; gates model upgrades |
| **3 — Data model** (1–2 wks) | Scraps → artifacts consolidation, per-message chat storage, cache-invalidation fix, pattern IDs | Unblocks conversation history & search |
| **4 — Product** (ongoing) | §4 in listed order: streaming UX polish, conversation history, search, enrichment, living patterns, onboarding | Now on solid ground |

---

## Appendix: what's already good

Worth preserving through the refactors: the per-context Supabase client discipline (`lib/supabase/{server,route,middleware}.ts`), RLS-by-default on user tables, the pattern cache concept (AI cost control), branch-protected deploys with staging, lazy API-key validation with actionable errors, the mode-specific max-token budgets, and the unknown-work handling spec in the discovery prompt — that last one is the kind of behavioral detail most AI products never bother to design.
