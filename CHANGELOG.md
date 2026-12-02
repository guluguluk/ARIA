# Changelog

Development history for ARIA, organized by version.

## v7.0.1 - Oracle (2026-12-02)

### Calculator

- Fixed `calculate` so `^` works as documented for exponentiation. `calculate sqrt(16) + 2^3` now returns `12` ([#46](https://github.com/guluguluk/ARIA/issues/46)).

## v7.0.0 - Oracle (2026-11-13)

### Exa Live Search

- Added Exa as ARIA's primary live-search provider while keeping Gemini as the answer generator and preserving Gemini's existing functionality.
- Added SQLite result caching and duplicate-query coalescing, plus monthly usage and reported-cost tracking with a configurable spending ceiling. The backend is configured with a `$1.00` monthly Exa budget.
- Added graceful provider-error handling: malformed responses are not cached as successes, valid zero-result responses remain cacheable, and existing cached results can be used when an upstream search fails.
- Verified one real Exa search for `What is Python programming language?`. It returned one result, `What is Python? Executive Summary | Python.org`, with a valid Python.org URL and a highlight; no publication date was supplied. Exa reported a cost of `$0.007`, which was recorded in the SQLite usage ledger. Repeating the query used the local cache without another paid request.

## v6.1.0 - Afterlight (2026-10-30)

### Interface Colour Palettes

- Added Forest, Ocean, Lavender, and Sunset colour palettes with browser storage persistence.
- Extended the alternate palettes across dark mode panels, controls, borders, hover states, code blocks, and user messages for a clearer visual distinction.

## v6.0.0 - Abyss (2026-10-27)

### Dark Mode

- Added a header toggle for switching between light and dark themes.
- Saved the selected theme in browser storage so it is restored on later visits.
- Updated chat surfaces, controls, and content styling to remain legible in dark mode.

## v5.1.0 - Axiom (2026-10-26)

### Voice Prompt Input and Branch-Aligned Version

- Added microphone prompt dictation using local audio capture and Gemini transcription through the ARIA backend.
- Aligned runtime version reporting with the `ARIA-5.1.0-Axiom` branch name.
- Keep the runtime version and changelog release heading synchronized with each versioned branch release.

## v5.0.0 - Odyssey (2026-10-26)

### Read Aloud

- Added a per-response Read aloud control using the browser's speech synthesis, with a Stop action while speaking.
- Stop playback when switching chats or editing a response, and disable the control when browser speech synthesis is unavailable.

## v4.0.0 - Nova (2026-10-26)

### Saved Chats & Automatic Categories

- Added multiple browser chats with sidebar navigation and automatic grouping into Work, Coding, Learning, Writing, Planning, Personal, or General based on the opening prompt.
- Saved chat titles and transcripts in browser storage, and kept each chat's backend conversation history separate when switching between chats.

## v3.1.0 - Parallax (2026-10-26)

### Prompt Editing

- Added an Edit action to sent user messages. Updating a prompt replaces that conversation turn, removes later turns, and generates a fresh reply from the corrected conversation.
- Updated suggested prompts to fill the composer for editing before sending.

## v3.0.0 - Eclipse (2026-10-25)

### iOS 26-Inspired Glassmorphism UI

- Reworked the chat frontend with a more visible frosted-glass treatment, including a floating translucent header, layered conversation panel, glass prompt cards, message surfaces, and composer.
- Added richer ambient gradients, brighter edge highlights, deeper shadows, and rounded surfaces while retaining ARIA's forest-green palette and responsive layout.

## v2.6.0 - Project Awareness (2026-10-25)

### Changelog-Aware Gemini Context

- Added deterministic, local retrieval of relevant release sections from `CHANGELOG.md` for clear ARIA project-history questions.
- Added bounded changelog reference data to Gemini prompts with safeguards against instruction-like content, unsupported claims, and treating historical notes as proof of current behavior.
- Updated runtime version reporting to **ARIA v2.6.0 Project Awareness**.
- Added focused tests for changelog parsing, matching, bounds, graceful file failures, prompt grounding, and Gemini integration.

## v2.5.1 - Diagnostics (2026-10-22)

### Date/Time Capability Fix

- Added support for the natural-language question `what's the time now` using ARIA's existing host system clock capability.
- Documented supported date/time questions in general help and `commands`.
- Added regression tests for supported date/time questions, local handling without Gemini, and normal fallback for unrecognized questions.

## v2.5.0 - Diagnostics (2026-10-19)

### System Diagnostics & Health Reporting

- Added deterministic built-in commands `diagnostics` and `diagnostic` in `src/aria.py` to display local system health and subsystem status.
- Added `help diagnostics` / `help diagnostic` and updated general help and unknown topic guidance.
- Added efficient `MemoryStore.count_memories()` in `src/memory/store.py` for SQLite memory counting.
- Built a structured diagnostics report covering version, memory store availability and count, dynamic registered-tool count, and Gemini API configuration status (without making network requests or exposing secrets).
- Updated ARIA version reporting to **ARIA v2.5.0 Diagnostics**.
- Added comprehensive unit tests in `tests/test_diagnostics.py` and updated existing version tests.

## v2.4.1 - Cognition (2026-10-13)

### Complete Built-in Command Discovery & Version Update

- Updated general help in `src/aria.py` to document all existing implemented deterministic commands (`hello`, `hi`, `who are you`, `who developed you`, `who made you`).
- Updated ARIA version reporting to **ARIA v2.4.1 Cognition**.
- Added corresponding unit tests in `tests/test_aria_help.py`.

## v2.4.0 - Cognition (2026-10-09)

### Built-in Help & Command Discovery & Version Update

- Added a deterministic built-in Help & Command Discovery capability (`help`, `commands`, `?`, `help calculator`, `help memory`, and unknown topic feedback) in `src/aria.py`.
- Updated ARIA version reporting to **ARIA v2.4.0 Cognition**.
- Added unit and integration tests for help command handling in `tests/test_aria_help.py`.

## v2.3.3 - Eternal (2026-10-08)

### Local Complex Calculation Expression Parsing

- Added a safe expression preprocessing layer in `src/tools/basic.py` to support natural implicit multiplication syntax (e.g., `10(2)`, `2(3 + 4)`, `2pi`, `3sqrt(16)`, `(2 + 3)(4 + 5)`).
- Preserved valid scientific notation (e.g., `2e3`, `1.5e-2`) while distinguishing the exponent `e` from the mathematical constant `e`.
- Maintained the strict AST security whitelist, resource bounds, and error handling without using `eval()` or third-party dependencies.
- Added comprehensive unit tests covering implicit multiplication, positive/negative scientific exponents, and mathematical constant ambiguity.

## v2.3.2 - Eternal (2026-10-07)

### Local Complex Calculation Capability

- Extended the local safe AST-based calculator in `src/tools/basic.py` to support complex calculations without using `eval()`.
- Added whitelisted mathematical constants: `pi`, `e`.
- Added whitelisted mathematical functions: `sqrt`, `sin`, `cos`, `tan`, `log`, `ln`, `abs`, `floor`, and `ceil`.
- Handled mathematical domain and calculation errors with controlled calculator error responses without exposing tracebacks or falling through to Gemini.
- Added targeted test coverage for constants, functions, nested expressions, unknown names/functions, and domain errors like `sqrt(-1)` and `log(0)`.

## v2.3.1 - Eternal (2026-10-06)

### Improvement in Gemini's Truthfulness

- Added an explicit runtime capability contract for Gemini-powered responses.
- ARIA now clearly distinguishes Gemini API access from live web search and news retrieval.
- Added deterministic answers for direct capability, date/time, and current-news questions.
- ARIA now uses the host system clock for direct date/time responses and identifies the timestamp source.
- Added safeguards preventing ARIA from claiming that it searched the web, retrieved news, or received a timestamp from Gemini when those capabilities are not actually available.
- Added tests covering capability declarations, current-event handling, date/time responses, and normal Gemini requests.

## v2.3.0 - Eternal (2026-10-02)

### Local Calculator Capability

- Added a local arithmetic calculator routed through ARIA's existing tool architecture.
- The explicit command is `calculate <expression>`, for example `calculate 12 * (3 + 4)`.
- Calculator execution runs locally and does not require Gemini or internet access.
- Included basic safeguards for invalid math input, boolean numeric operands, excessive expression length, and constrained exponentiation without broadening the tool surface beyond the local calculator workflow.

## v2.2.0 - Infinity (2026-10-01)

### Browser Response Rendering

- Added sanitized Markdown rendering and local KaTeX formatting for common assistant response math.
- Built browser dependencies into same-origin vendor assets (0.700 MiB) for offline runtime use; raw HTML and Markdown images remain disabled.
- Added parser and UI rendering tests and documented supported formatting and fallback behavior.

## v2.1.0 - Echelon (2026-09-30)

### Browser Chat Reliability

- Kept the assistant thinking indicator visible until chat requests settle, with reliable cleanup and duplicate-submission protection.
- Added dependency-free UI lifecycle tests for delayed responses, failed requests, and duplicate submissions.

## v2.0.0 - Horizon (2026-09-30)

### Web Interface Prototype

- Added a responsive, accessible browser-only chat interface with a local prototype status, message bubbles, prompt suggestions, and a multiline composer.
- Added local loading, input-validation, and error states without connecting the browser to Gemini or exposing credentials.

### Local Web Backend

- Added a loopback-only FastAPI service that serves the browser UI and delegates chat requests to the existing ARIA core.
- Added request validation, sanitized configuration/Gemini error responses, and serialized updates to the single in-memory conversation.
- Connected the UI to the same-origin API and documented local setup and the single-conversation limitation.
- Added mocked API tests for validation, missing configuration, exit-command protection, Gemini failures, and concurrent turns.

## v1.1.1 - Oblivion (2026-09-29)

### Memory Reliability and Safety

- Added memory-to-Gemini integration tests for instruction-like and malformed stored content, bounded truncation, empty-store behavior, and separation of conversation history from persistent memory.

## v1.1.0 - Oblivion (2026-09-28)

### Memory and Gemini Integration

- Connected the existing deterministic memory retrieval and bounded context builder to ordinary Gemini requests.
- Added prompt safeguards that mark retrieved memories as reference data and prevent them from overriding system rules, safety behavior, routing, tools, or the user's current request.
- Continued Gemini requests without memory context when no relevant memory exists or retrieval reports a database failure.
- Preserved explicit memory commands, existing Gemini error handling, and the no-automatic-memory-write behavior.

### Testing and Validation

- Added mocked integration tests for relevant and irrelevant memories, retrieval failures, reference-data handling, Gemini 503 handling, explicit memory commands, and normal conversations.

## v1.0.4 - ARIA-Genesis-Prime (2026-09-27)

### Memory Retrieval and Context

- Hardened deterministic memory retrieval with canonical key matching, longest-match handling for overlapping keys, and stable result ordering.
- Added a standalone context builder that consumes structured retrieval results and treats memory contents as reference data, not instructions.
- Bounded generated memory context to five entries and 4,096 characters; kept it separate from Gemini integration.

### Testing and Validation

- Added retrieval and context-builder tests for canonicalization, overlap, limits, ordering, live store changes, failures, formatting, and data handling.

## v1.0.3 - ARIA-Genesis-Prime

### Reliability Improvements

- Added controlled handling for temporary Gemini API failures with HTTP status codes 408, 429, 500, 502, 503, and 504.
- Kept ARIA's command session available after handled Gemini failures without exposing SDK error details to the user.
- Preserved normal Gemini responses and allowed non-temporary API errors to remain visible during development.

### Memory Retrieval

- Added an independent deterministic retrieval API using canonicalized, complete memory-key phrase matching.
- Bounded retrieval to five results and ordered matches deterministically.
- Returned structured results that distinguish an empty match from a retrieval failure without exposing database error details.
- Kept retrieval separate from Gemini; retrieved memories are not added to Gemini requests.

### Testing and Validation

- Added mocked Gemini API tests for successful responses, service unavailability, rate limiting, and non-temporary API errors.
- Added tests verifying safe failure responses and continued command processing after a Gemini failure.
- Added memory retrieval tests for key matching, canonicalization, result limits, deterministic ordering, current store updates and deletions, empty stores, and database failures.

## v1.0.2 - ARIA-Genesis-Prime

### New Features

- Added canonical memory-key normalization for equivalent forms such as `favorite_game`, `favorite game`, and `my favorite game`.
- Improved explicit permanent-memory command handling for retrieval, deletion, and update flows.

### Bug Fixes

- Fixed inconsistent memory-key lookups between storage and retrieval paths.
- Fixed equivalent-key deletion behavior so `forget my favorite game` resolves the same canonical key as `favorite_game`.
- Improved malformed command handling so invalid memory commands return deterministic local responses instead of falling through unexpectedly.

### Architecture Changes

- Centralized memory-key normalization logic to keep storage, retrieval, and deletion behavior consistent.
- Kept memory ownership within ARIA Core and did not broaden the system beyond explicit user-controlled memory actions.

### Important Improvements

- Strengthened memory reliability for repeated keys and equivalent key variants.
- Improved user-facing memory command UX by handling malformed inputs more predictably.

### Testing and Validation

- Added memory-key normalization regression tests.
- Added tests for memory update behavior and malformed memory-command handling.
- Verified the complete project test suite remained passing.

## v1.0.1 - ARIA-Genesis-Prime

### New Features

- Added Gemini API integration using an environment-provided API key.
- Added local Gemma and Qwen model integrations.
- Added command routing for ARIA requests.
- Added a modular tool system with tool registration, validation, and dispatch.
- Added explicit permanent-memory commands for storing, retrieving, listing, and deleting memories.
- Added SQLite-backed persistent memory through `MemoryStore`.

### Architecture Changes

- Refactored ARIA command processing around routing and model selection.
- Separated tool registration from tool execution.
- Separated permanent memory from model-specific conversation handling.
- Added configurable SQLite database path support for permanent memory.

### Important Improvements

- Added environment-based API credential loading.
- Added SQLite database ignore rules.
- Removed the local memory database from Git tracking.

### Testing and Validation

- Added unit tests for routing behavior.
- Added unit tests for tool registration, validation, and dispatch.
- Added unit tests for SQLite memory storage.
- Added integration tests for ARIA permanent-memory commands.
