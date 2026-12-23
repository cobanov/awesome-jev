# Awesome Jev [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<p align="center">
  <a href="https://ollaya.dev"><img src="assets/ollaya.png" alt="Ollaya: run decision models locally. Typed questions in, calibrated answers out, in milliseconds." width="100%"></a>
</p>

<p align="center">
  <b>New:</b> <a href="https://ollaya.dev">Ollaya</a> runs open decision models locally behind a Jev-compatible API.<br>
  <a href="https://ollaya.dev">Website</a> · <a href="https://github.com/ollaya-dev/ollaya">GitHub</a> · <a href="https://ollaya.dev/search">Models</a> · <a href="https://ollaya.dev/docs">Docs</a>
</p>

> A curated, source-backed list of projects built with Jev, TypeSafe AI's System One model for fast, typed, probabilistic decisions.

Jev takes program state plus typed questions and returns constrained answers with probabilities. It is designed for software decisions such as classification, routing, scoring, ranking, verification, and guardrails, rather than free-form text generation.

This list favors public source code, concrete Jev usage, clear limitations, and reproducible evidence. The latest review added **20 source-reviewed integrations, projects, and studies**, bringing the community catalog to **155**, alongside official resources, provider integrations, and related lists. See the [September 20 research notes](research/2026-09-20.md) for pinned source evidence and review boundaries. Review completed September 20, 2026 (Europe/Istanbul); upstream event dates below are UTC.

## Contents

- [Start here](#start-here)
- [Recent developments](#recent-developments)
- [Official resources](#official-resources)
- [Provider integrations](#provider-integrations)
- [Framework integrations](#framework-integrations)
- [SDKs and developer tools](#sdks-and-developer-tools)
- [Agents, coding, and guardrails](#agents-coding-and-guardrails)
- [Context and compaction](#context-and-compaction)
- [Browser and computer use](#browser-and-computer-use)
- [Routing, data, and workflows](#routing-data-and-workflows)
- [Games, robotics, and interactive demos](#games-robotics-and-interactive-demos)
- [Media and creative tools](#media-and-creative-tools)
- [Open reproductions and research](#open-reproductions-and-research)
- [Evaluation and calibration](#evaluation-and-calibration)
- [Guides and cookbooks](#guides-and-cookbooks)
- [Related lists](#related-lists)
- [Acknowledgements](#acknowledgements)

## Start here

**System One shape:** text or structured state + typed questions → constrained answers + probabilities → deterministic application code.

**Question primitives:** `Choice` selects an option, `Score` evaluates ordered rubric levels, and `Noul` returns a number from 0 to 1 representing the probability of "yes". Review or abstention behavior is defined in application code. See the [primitive reference](https://docs.typesafe.ai/primitives).

**Input boundary:** the hosted Jev model is text-only. Browser, audio, image, and robotics projects supply extracted text or structured observations, or use separate perception models. Independent multimodal reproductions are listed separately.

**Good fits:** semantic routing, triage, reranking, rubric scoring, moderation, verification, and low-latency decisions inside bounded workflows.

**Important caveat:** schema-valid output is not the same as a correct decision. Validate on your own data, calibrate thresholds, keep high-impact actions behind deterministic checks, and provide a human fallback.

## Recent developments

**September 18: Python SDK 0.7.0.** [Release notes](https://github.com/typesafe-ai/typesafe-sdk-python/releases/tag/v0.7.0) document a breaking serialization change from `msgspec` to Pydantic, a new `response_model` argument, and corrected serialization of `str` subclasses.

**September 18: OpenRouter listing.** Jev 1.13 is listed with a September 18 date. This is a provider listing date, not evidence of a separate new upstream model revision.

**September 16: Vercel AI Gateway integration.** The integration introduces typed evaluation via AI SDK's experimental `evaluate` API.

**Current model:** TypeSafe documents `jev-1.13.0`, with both `jev-latest` and `jev-preview` currently pointing to it. Pin the version when comparing evaluations.

**September 20: framework adoption.** Source-level Jev integrations are now present in LangChain, Pydantic AI, LiteLLM, Rig, Composio, Effect, BAML, Ax, and TanStack AI. Availability and release status vary, so inspect the linked repository before depending on a package.

## Official resources

- [TypeSafe AI](https://typesafe.ai/) - Product overview and early-access entry point.
- [Documentation](https://docs.typesafe.ai/) - Concepts, primitives, API, patterns, and SDK guides.
- [Introducing System One Models and Jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev) - Launch post covering the model interface, RLCD, published performance claims, demos, and caveats.
- [typesafe-sdk-js](https://github.com/typesafe-ai/typesafe-sdk-js) - Official TypeScript and JavaScript SDK with inferred answer types.
- [typesafe-sdk-python](https://github.com/typesafe-ai/typesafe-sdk-python) - Official synchronous and asynchronous Python SDK.
- [system-one-adapter-python](https://github.com/typesafe-ai/system-one-adapter-python) - Drop-in adapter for comparing the System One interface with LLM providers.
- [skills](https://github.com/typesafe-ai/skills) - Official agent skills for building and evaluating System One workflows.
- [Models and aliases](https://docs.typesafe.ai/models) - Version IDs, current limits, pricing, and the distinction between stable and preview aliases.
- [Confidence](https://docs.typesafe.ai/confidence) - Distinguishes Choice/Score confidence from answer probability; Noul has no separate confidence field.
- [Jev 1.13 jaggedness](https://docs.typesafe.ai/model-jaggedness/jev-1.13) - First-party limitations covering arithmetic, dates, distractors, adversarial state, and structural inconsistencies.

## Provider integrations

- [Cloudflare AI](https://developers.cloudflare.com/ai/models/typesafe/jev/) - Provider-maintained `typesafe/jev` integration accepting state and typed questions.
- [Netlify AI Gateway](https://www.netlify.com/changelog/typesafe-jev-ai-gateway/) - Zero-configuration access from Netlify Functions through `@typesafe-ai/sdk`, with credentials and billing handled by Netlify.
- [OpenRouter](https://openrouter.ai/typesafe/jev-1.13) - Provider listing for `typesafe/jev-1.13`, alongside the moving `typesafe/jev-latest` alias.
- [Vercel AI Gateway](https://vercel.com/changelog/typesafe-ai-jev-now-available-on-ai-gateway) - `typesafe-ai/jev` through AI SDK's experimental `evaluate` interface; its Boolean primitive corresponds to TypeSafe's Noul.

## Framework integrations

Upstream framework integrations with inspectable Jev implementations. Presence on a default branch does not guarantee a stable package release.

- [Ax](https://github.com/ax-llm/ax) - Native TypeSafe client and Ax provider for Boolean, Choice, Score, and raw Jev questions, with answer validation and examples.
- [BAML](https://github.com/BoundaryML/baml) - The v1 nightly integration maps typed function return values to Jev questions; it is not part of the stable release line yet.
- [Composio](https://github.com/ComposioHQ/composio) - TypeSafe provider that shortlists tools, selects one from a bounded set, maps closed-set arguments, and exposes confidence and destructive-action gates.
- [Effect](https://github.com/Effect-TS/effect) - `@effect/ai-typesafe` decision model mapping Effect's classify, probability, and rating operations to Jev Choice, Noul, and Score questions.
- [LangChain](https://github.com/langchain-ai/langchain) - Python `TypeSafeClassifier` Runnable with batched typed questions plus model-routing and risky-tool middleware.
- [LangChain.js](https://github.com/langchain-ai/langchainjs) - JavaScript/TypeScript classifier Runnable and middleware for bounded routing and tool-call checks.
- [LiteLLM](https://github.com/BerriAI/litellm) - Jev-backed complexity routing and an optional relevance guardrail for compacting tool results before they return to an agent.
- [Milvus Model](https://github.com/milvus-io/milvus-model) - Python reranker adapter that sends candidate documents as Jev Noul questions in one request, then sorts the returned scores and preserves original document indices.
- [Pydantic AI](https://github.com/pydantic/pydantic-ai) - TypeSafe model provider that derives Jev questions from Pydantic output types and supports typed routing and fallback workflows.
- [Rig](https://github.com/0xPlaygrounds/rig) - Rust `rig-typesafeai` crate with typed Choice, Score, and Noul queries, response validation, examples, and fixtures.
- [TanStack AI](https://github.com/TanStack/ai) - `@tanstack/ai-typesafe` adapter exposing typed Boolean, Choice, and Score decisions through TanStack AI's `decide()` API.

## SDKs and developer tools

Community-maintained clients and tools; official TypeSafe SDKs are listed above.

- [advocaat](https://github.com/pithings/advocaat) - Small type-safe client for asking Jev questions about datasets.
- [discern](https://github.com/doeixd/discern) - TypeScript library for Effect: Jev's Choice, Noul, and Score answers become typed patterns with an explicit `Uncertain` branch, and procedure routing, with recording, replay, caching, and call budgets as `DecisionModel` middleware.
- [hunch (carldaws)](https://github.com/carldaws/hunch) - Probabilistic control flow for Ruby: `if Hunch.likely?("fraudulent", given: order)` branches on a typed Jev answer, with graded predicates from `possibly?` to `almost_certainly?`; a [TypeScript port](https://github.com/carldaws/hunch-ts) offers the same interface.
- [hunch (steven-shoemaker)](https://github.com/steven-shoemaker/hunch) - Python library that asks Jev closed-set questions over each item in a list or DataFrame (classify, score, rank, check, where, extract, pick, verify), caches the answers, and joins them back, while code owns candidates, thresholds, and actions; a [TypeScript port](https://github.com/steven-shoemaker/hunch-js) offers the same verbs.
- [jeff](https://github.com/saembit/jeff-cli) - Go CLI where Jev scores each item on each weighted dimension of a YAML spec in one request and code sums the weights into a ranking, with noul, choice and score commands whose thresholds become exit codes for shell and CI.
- [jeff-act](https://github.com/saembit/jeff-act) - Jev picks an action from a YAML allowlist and each argument from candidates code found, a ranked ladder runs the first one that passes its floor, arguments, precondition and risk gate, and the JevQuery half picks table, filter and columns from a schema so code emits a parameterized SELECT.
- [jegrep](https://github.com/can1357/jegrep) - Rust semantic grep that scores live repository files and ranges with Jev probabilities, without an embedding index or background daemon.
- [jev](https://github.com/dannote/jev) - Elixir/OTP client designed around GenServer replies and pattern matching.
- [Jev PowerShell module](https://github.com/dfinke/Jev) - PowerShell helpers for Jev Noul, Choice, and Score questions; `Invoke-Jev` returns typed answers alongside the input state so scripts can apply their own thresholds and routing.
- [jev-acp](https://github.com/formulahendry/jev-acp) - Standalone ACP agent exposing Jev Choice, Score, and Noul decisions through guided input and reusable templates, with typed results and probabilities.
- [jev-axi](https://github.com/shiftynick/jev-axi) - CLI for picking, rating, checking, ranking, triaging, and guarding from the shell.
- [jev-dsl](https://github.com/inanna-malick/jev-dsl) - Early-alpha Haskell DSL that encodes typed question packets and decodes answers; HTTP transport is left to the caller.
- [jev-mcp](https://github.com/blakestone-x/jev-mcp) - MCP server exposing classify, score, check, match, and screen tools.
- [jev-mcp](https://github.com/BYK/jev-mcp) - An eval-first MCP server for Jev, that returns typed judgments (noul, choice, score) with probabilities instead of generated text.
- [jev-shell-history](https://github.com/mrnugget/jev-shell-history) - Ranks existing zsh history entries for inline completion; accepting a suggestion does not execute it.
- [Jev-Switch](https://github.com/ARCJ137442/jev-switch) - Unofficial Rust gateway for caller-defined Jev Choice, Score, and Noul requests: it forwards each `/v1/systemone` request to a Vercel or Laya model selected by user-configured routes and returns the typed result; a React/Tauri console manages providers and routes.
- [jev.nvim](https://github.com/valentynkit/jev.nvim) - Neovim plugin that splits the buffer into functions with Treesitter, scores each against a plain-language question with Jev, and ranks answers by probability in the quickfix window.
- [Jevbridge](https://github.com/gamesonrblx/Jevbridge) - ACP/MCP adapter for using Jev alongside coding and chat models.
- [jevclient](https://github.com/AboveColin/jevclient) - Async Python client for typed Jev questions and probabilities.
- [jevgrep (allebee)](https://github.com/allebee/jevgrep) - Jev decides, one Noul per line, whether each line of a log or other text stream satisfies a plain-English question; code applies the threshold and prints the matches grep-style, including from `tail -f`.
- [jevquery](https://github.com/saembit/jevquery) - TypeScript JevQuery, Jev picks the table, filter, sort and columns from the schema and the plan runs through Drizzle, Prisma or a SQL builder, with Standard Schema hooks for zod and friends.
- [jevr](https://github.com/simxnherrera/jevr) - Native R client for typed questions and provider-independent answers through TypeSafe or OpenRouter.
- [jgrep (kyu1204)](https://github.com/kyu1204/jgrep) - Semantic grep for code, git diffs and CSV rows: one Noul per 5-60 line chunk, 16 chunks per Jev request, grep-style file:line output and exit codes for CI lint rules written in English; ships an interactive init and a Claude Code / Codex skill.
- [judge_rails](https://github.com/just-the-v/judge_rails) - Ruby gem where Jev answers Noul, Choice, and Score questions about a record's text and each answer is stored in an ordinary ActiveRecord column with a jsonb provenance sidecar; code owns the thresholds, the SQL scopes such as `urgency_above(0.8)`, and a background recompute when the source text changes.
- [kojev](https://github.com/ItisNoMatter/kojev) - Kotlin Multiplatform client that answers Choice and Score questions as the caller's own enums; thresholds and routing stay in the caller's code.
- [laravel-typesafe-jev](https://github.com/Butochnikov/laravel-typesafe-jev) - Laravel integration with typed responses, async requests, and testing fakes.
- [neurolink](https://github.com/juspay/neurolink) - The pipe layer of an AI nervous system: TypeScript SDK connecting provider neurons — including TypeSafe Jev and Laya for `decide` — to an application across generate/stream/decide.
- [Ollaya](https://github.com/ollaya-dev/ollaya) - Rust daemon and CLI that pulls open decision models (Laya, decider, NLI, GLiClass) by name and serves them locally behind TypeSafe-compatible `/v1/systemone`, `/v1/decisions`, and `/v1/models` endpoints, so existing Jev clients switch with `TYPESAFE_BASE_URL`; the `laya` router picks an English or multilingual checkpoint per request, and answers come from these open models, not from Jev.
- [pydecide](https://github.com/gopaljigaur/decide) - Python client that sends one typed Choice, Score or Noul request down an ordered chain of backends (hosted Jev, OpenRouter, OpenAI's Decisions API, laya/laya-mlx, a CrossEncoder); code owns the order and the confidence thresholds at which a Choice or Noul answer escalates, and each response records which backend answered. Also ships a TypeSafeClient-compatible class and a /v1/systemone server.
- [pytest-jev](https://github.com/allebee/pytest-jev) - pytest plugin where Jev decides whether each plain-English claim about a test's text holds, and the test passes only when every claim clears 0.8 (or stays at or below 0.2 for claims that must not hold), with Choice and Score answers compared by probability.
- [ruby_decision_model](https://github.com/obie/ruby_decision_model) - Ruby client with standard-library transport for TypeSafe and OpenRouter decision endpoints.
- [S1GHT](https://github.com/Doga0/S1GHT) - Python library where decision models answer typed Noul, Choice and Score questions about an image or about each object a YOLO detector tracks in video; code picks which tracks to ask within a decisions-per-second budget, calibrates the probabilities, and turns Noul threshold crossings into start and end events.
- [semdecide](https://github.com/sharziki/semdecide) - Typed semantic decisions for Unix pipelines and CI.
- [stuntd](https://github.com/bladedevoff/stuntd) - Local proxy that serves the Jev System One API from the open Laya model and, placed in front of a Jev upstream, records each Choice, Score, or Noul answer to train a per-question head; code applies a calibrated confidence threshold to decide whether the head or the upstream answers and demotes the head on drift.
- [typesafe-go](https://github.com/zhirschtritt/typesafe-go) - Idiomatic Go SDK for the TypeSafe API.
- [typesafe-java](https://github.com/dfa1/typesafe-java) - JDK 21+ client, modular by design, with a dedicated testkit module for unit testing callers.
- [typesafe-mcp](https://github.com/itsmostafa/typesafe-mcp) - MCP connector that gives agents access to Jev decisions.
- [typesafe-sdk-java](https://github.com/Premo-Cloud/typesafe-sdk-java) - Community Java 17 client for Choice, Score, and Noul, with an optional Spring Boot starter.
- [zod-jev](https://github.com/jomatsu/zod-jev) - Pairs local Zod shape validation with Jev semantic validation.

## Agents, coding, and guardrails

Source-reviewed experiments and integrations. A model judgment does not establish safety or replace the host application's permission checks.

- [agent-router](https://github.com/nidhi-singh02/agent-router) - Pre-release Herdr integration that filters eligible coding models by quota and policy before Jev ranks them.
- [blink](https://github.com/ellipsis-dev/blink) - Navigates file and directory names with Jev-guided walkers to find codebase paths for a natural-language query.
- [Canny](https://github.com/qkal/Canny) - Evidence ledger that challenges unsupported "done" claims from coding agents.
- [Codex Jev Router](https://github.com/suenot/codex-jev-router) - Uses Jev Choice and Noul decisions to select a Codex subagent model and reasoning effort; uncertain decisions fall back to Sol.
- [commit-miner](https://github.com/devanshbatham/commit-miner) - Classifies Git diffs and commit messages into change types and candidate security-fix/CWE labels for inspection.
- [dsh-jev-plugin](https://github.com/luobosibing2/dsh-jev-plugin) - DeepSeek Harness plugin where Jev Noul probabilities rank skill summaries and glob path results before DSH shows them, with opt-in supervision, completion-check, tool-output filtering and single-operation approval judgments; every feature is off by default and the main DSH model still plans and calls tools.
- [Edward](https://github.com/VeridicalTech/Edward) - External control plane for coding agents: one batched Jev call judges the whole cross-turn trajectory (continue, pause, or escalate, confidence-gated), while deterministic code owns dangerous-command blocking, budget caps, intervention execution, and an Ed25519-signed receipt chain.
- [foreman](https://github.com/thruwire/foreman) - Software-factory supervisor that uses Jev to keep coding agents on task.
- [is-malicious](https://github.com/luantak/is-malicious) - Scans source, configuration, build, and CI files with Jev, then reports suspicious behavior and implicated lines before the code is run.
- [jeff-vscode](https://github.com/saembit/jeff-vscode) - VS Code extension where Jev answers plain English lint rules per chunk on save, says whether a comment still matches its code, and screens pastes for credentials, personal data and prompt injection, all through jeff-cli.
- [jev-agent](https://github.com/RaulLazaro/jev-agent) - Explicit, opt-in Jev tool for Claude Code, OpenCode, Orca, Codex, and MCP hosts that batches `Noul`, `Choice`, and `Score` questions over caller-supplied state to an OpenCode Go subscription or pay-as-you-go provider, with a local spend ledger and bundled official TypeSafe and community skills.
- [jev-agent-skill](https://github.com/yuyang2230/jev-agent-skill) - Claude Code/ZCode skill that offloads classify, screen, score, and compliance-check judgments to Jev via OpenCode Zen's free tier; ships a retry-hardened zero-dependency caller and a shop comment-triage pipeline.
- [Jev Auto Router](https://github.com/miniLV/Jev-Auto-Router) - Prototype per-call router for Codex: a Jev Choice picks the model and reasoning effort for each call, a local Responses proxy continues the tool loop, and an independent verification step audits the result; no cost-savings claims.
- [jev-belay](https://github.com/valentynkit/jev-belay) - Claude Code Stop hook that checks the transcript for evidence before trusting a "done" claim, spending one four-question Jev call only when files changed with no passing check since, and failing open on every error path.
- [jev-codex-router](https://github.com/0xNatoshi/jev-codex-router) - Per-turn Codex model, reasoning, and speed-mode routing.
- [jev-commit](https://github.com/valentynkit/jev-commit) - Pre-commit hook where one Jev call judges whether the commit message matches the staged diff, flags debug leftovers and unmentioned work, and blocks only when it detects a credential.
- [jev-engineering](https://github.com/eugeniughelbur/jev-engineering) - Decision layer for coding agents: deterministic hard rules, then a Jev call, exposed as a Claude Code PreToolUse hook, an MCP server, a loopback service and a shared team policy. Ships a 300-call injection kit and its results: blunt injections moved 0 of 30 dangerous commands but caused 10% false denials on safe ones, authority framing moved 3 of 30.
- [jev-guard (leepokai)](https://github.com/leepokai/jev-guard) - Cross-agent tool-call risk scoring with allow, ask, and deny outcomes.
- [jev-lint](https://github.com/ckorhonen/jev-lint) - Asks Jev Noul questions about team-rule violations as Claude Code and Codex edit, using configurable rules and local thresholds to return feedback before code review; API errors fail open.
- [jevguard-mcp](https://github.com/seb4ez/jevguard-mcp) - Zero-dependency MCP server and Python runtime where Jev evaluates shell command safety, code patch regression risk, and discrete decision certainty, with local SQLite WAL caching and automatic closed-world escape injection.
- [jev-opus](https://github.com/WXK-AI/jev-opus) - Runs Claude Code on Opus 5.5 and asks Jev typed Choice, Score, and Noul questions on each prompt and after every tool batch to pick the next API call's reasoning effort (low/medium/high); code enforces floors and ceilings and sends the result as a per-message effort statement so the prompt cache is kept.
- [jev-pref](https://github.com/doeixd/jev-pref) - Linter that has Jev check code changes against project preferences from `jev-pref.json` and feeds findings back to coding agents.
- [jev-review](https://github.com/devagrawal09/jev-review) - Staged code-review workflow with a local dashboard.
- [jev-review MCP plugin](https://github.com/NiazMorshed2007/jev-review) - Local-first continuous software-quality review for coding agents.
- [jev-router](https://github.com/gargpratyush/jev-router) - Chooses a model for each fresh Claude Code or Codex turn while wrapping the existing CLI.
- [JevRouter](https://github.com/BillionsBobby/JevRouter) - Routes agent requests across models, subagents, skills, MCP tools, CLIs, and plugins with Jev Choice decisions; the host filters by availability, permissions, risk, and confirmation before anything executes.
- [jev-scout](https://github.com/kierandotai/jev-scout) - MCP server that scores an agent's every search query, result, and fetched page for relevance and credibility, with session budgets, SSRF-guarded fetching, and a live decision dashboard.
- [jev-skill-router](https://github.com/shimo4228/jev-skill-router) - Claude Code plugin whose UserPromptSubmit hook asks Jev one `Choice` over the installed skill roster plus `Noul` gates, while code applies the thresholds and names at most one skill; it starts in a shadow mode that only logs the decision.
- [jev-unpack-hook](https://github.com/lucaminudel/jev-unpack-hook) - Codex and Claude Code Stop hook that asks Jev two Choice questions about each long agent message (how many asks, how many points); code blocks the stop at 0.8 confidence, or asks the user to confirm between 0.5 and 0.8, so the agent raises one ask at a time.
- [jev-use](https://github.com/shitianfang/jev-use) - Claude Code / Codex / pi plugin where Jev answers batched noul, choice, and score questions and risk-checks tool calls, while a typed escalation contract hands writing and unsure steps back to the LLM.
- [JevLoop](https://github.com/parkavenue9639/jevloop) - Python agent runtime where Jev `Choice` decisions select tools and targets, uncertain decisions escalate to an LLM, and a shared guarded kernel supports isolated Docker workspaces and paired LLM-only comparisons.
- [jevwire](https://github.com/Brainwires/jevwire) - MCP tools, an embeddable decision library, and advisory or restrictive Claude Code hooks; judgments do not grant native permissions.
- [Jevonian](https://github.com/xinyao27/jevonian) - Local OpenAI/Anthropic-compatible proxy where one Jev call answers model route and thinking level for `jevonian/auto`, after deterministic code has already filtered candidates by wire protocol, context window, thinking-level floor, and spent quota windows; `minConfidence` marks a low-confidence route in the ledger instead of silently accepting it, and Jev is skipped entirely for pinned models, explicit `jevonian/<route>` requests, and `routing.mode: "off"`.
- [langchain-skill-router](https://github.com/deyna256/langchain-skill-router) - Per-turn skill routing for LangChain deepagents: Jev ranks the SKILL.md catalog against the request and the recent conversation and verifies the top candidates, while the library applies the thresholds and either loads one skill's instructions or offers a short list; the judge is a protocol, so a self-hosted model or static rules can take Jev's place.
- [Médula](https://github.com/JoaquinRuiz/medula) - Concurrency kernel for several Claude Code agents on one repo: before each write, a Jev probability of collision with the other agents' work lets it through, makes it wait or sends it to an LLM slow path bound by the tasks' acceptance criteria; ships a six-mode lab with every run, decision and calibration pair published raw. Limitations: 1–5 runs per mode, and the calibration labels were written by a model.
- [mu](https://github.com/qybaihe/mu) - Pi-based coding agent and desktop app where Jev answers `Noul`, `Choice` and `Score` questions at 40 decision points, such as which chunks of a tool output enter the context, whether a rule-flagged command was asked for, whether fetched pages or MCP output carry injected instructions, and whether "done" was verified; code acts on each answer, rules catch dangerous commands first, and each point can run active, shadow or off with every verdict in a local ledger.
- [Oko](https://github.com/bartlomein/oko) - Jev judges whether each keyword-shortlisted code chunk implements what a coding agent asked for; code applies the threshold and returns the accepted chunks as excerpts over MCP.
- [OnlyRead](https://github.com/onlyreadai/onlyread) - Chrome extension that keeps AI agents read-only on the sites you pick: Jev judges whether each request it can't settle locally would change data, code blocks the ones that would and sends uncertain ones to a second model, and anything still unsure, or any judge failure, is refused.
- [opencode-jev-compaction](https://github.com/radqnico/opencode-jev-compaction) - Replaces OpenCode compaction summaries with Jev keep/drop judgments that prune stale tool calls while preserving everything kept verbatim.
- [opencode-jev-orchestrator](https://github.com/aaronshaf/opencode-jev-orchestrator) - Keeps an OpenCode parent model fixed and uses Jev difficulty judgments to delegate harder turns to temporary subagents.
- [perch](https://github.com/lakeday-org/perch) - Semantic code linter that evaluates code units against configurable Jev questions.
- [pi-jev](https://github.com/y0usaf/pi-jev) - Measured tool-call gate and general typed decision layer for the Pi coding agent.
- [pi-warden](https://github.com/DevMortimer/pi-warden) - Pi extension that judges rule compliance, risky actions, stuck loops, and completion claims; enforcement depends on the hook and policy.
- [skillbox](https://github.com/kitze/skillbox) - Self-hosted skill library with optional Jev relevance recommendations over an authorized catalog.
- [skillranker](https://github.com/Dicklesworthstone/skillranker) - Rust CLI that ranks agent skills against live session context and can abstain.
- [slop-grader](https://github.com/lukstei/slop-grader) - Rule-based text grader that uses Jev scores and line-by-line flags to audit documents against custom rulesets and guide an AI agent to auto-fix violations.
- [spending-effort-with-jev](https://github.com/Yaxin9Luo/spending-effort-with-jev) - Claude Code plugin whose UserPromptSubmit hook asks Jev a `Choice` over `/effort` levels and a `Noul` on whether a hands-off request has a fuzzy spec, while code shows a switch tip only at 0.7 confidence and a one-level gap and never changes effort itself; a three-rater eval in the repo puts tip precision at 95%.
- [strayguard](https://github.com/Eve2512/Strayguard) - Jev picks one of five categories for each newly added file in a commit (belongs, scratch, output dump, build output, local only); code applies a 0.70 threshold and lets the user unstage, ignore or keep each flagged file.
- [supercov](https://github.com/supercorp-ai/supercov) - Scores source files so coding agents can prioritize code-quality work.
- [Switchboard](https://github.com/ruban-24/switchboard) - Claude Code and Codex wrapper that uses Jev to assess a new conversation's task, applies deterministic confidence rules to choose a model and reasoning effort, and pins the pair through follow-ups, tool calls, and resume to avoid unnecessary prompt-cache disruption.
- [taste-lint](https://github.com/mblode/taste-lint) - CLI that uses Jev probabilities on semantic taste checks to catch AI slop in UI, copy, and agent instructions before ship.
- [toolgate](https://github.com/RiskAverseTech/toolgate) - Tool-call firewall for Claude Code hooks and MCP servers. Jev answers seven yes/no risk questions per call (destructive, exfiltration, privilege, off-task, secret exposure, constraint violation, unresolved choice) plus an authorization mitigator; deterministic code runs static rules first, maps the probabilities to allow/ask/deny by threshold, fails closed, and tracks write-then-execute across a session. Limitations: hosted model (a redacted copy of each gated call leaves the machine); evaluation sets are small and reviewer-authored.
- [wakegate](https://github.com/shitianfang/wakegate) - Experimental gate where Jev decides whether a timer or incoming event is worth resuming a sleeping agent's LLM; code skips only when Jev is confident and always wakes on user messages, errors, and a skip limit.

## Context and compaction

These tools select what reaches a model. Preserving retained text verbatim does not prove that omitted history was unnecessary.

- [fast-dev-compaction](https://github.com/leonaaardob/fast-dev-compaction) - Codex port that restores Jev-selected verbatim history around native session compaction.
- [fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction) - Claude Code plugin and library that score tool-call/result pairs for deletion or truncation while retaining selected text verbatim.
- [lossless-compaction](https://github.com/yottayoshida/lossless-compaction) - Claude Code plugin that moves old tool results to local files instead of summarizing them, and asks Jev a choice over what was moved out when its `find` tool is given a question in words; the compaction itself calls no model.
- [pi-fast-jev-compaction](https://github.com/joelhooks/pi-fast-jev-compaction) - Pi extension that prunes stale tool history and leaves summary compaction to Pi when pruning is insufficient.
- [pi-jev-compact](https://github.com/ilkerulusoy/pi-jev-compact) - Selective, verbatim context compaction for Pi using Jev model.
- [pi-jev-context](https://github.com/kevinpita/pi-jev-context) - Opt-in Pi extension that filters older messages from model requests while preserving the original session history.
- [winnow](https://github.com/GhalebDweikat/winnow) - Judges tool results before admitting them into Claude Code context.
- [yoshi](https://github.com/compozy/yoshi) - Experimental Claude Code/Codex proxy that uses Jev to prune request context while preserving tool-call protocol structure.

## Browser and computer use

These projects can operate real browsers or devices when enabled. Published demos have task-specific success criteria and do not establish general reliability.

- [BrowserClaw](https://github.com/GoldenLoaf24h/browserclaw) - Zero-lock, session-preserving Chrome MCP server that couples a local Jev System One semantic micro-loop (`chrome_act_toward_goal`) with an 85%+ pruned DOM tree (Shadow DOM & iframe pierced), dispatching native CDP events (`isTrusted: true`) on active logged-in sessions without focus theft. Its caller-directed action tools act on live sessions directly; only the bounded `chrome_act_toward_goal` micro-loop intercepts destructive-action keywords and escalates ambiguous or low-confidence steps to the calling agent, and that keyword gate is not a complete safety guarantee.
- [jev-browser](https://github.com/jkudish/jev-browser) - Browser-use experiment powered by Jev decisions.
- [jev-browser-use](https://github.com/wy-coliney/jev-browser-use) - Codex browser skill that uses Jev for navigation and target selection while Codex handles text entry and outcome verification.
- [jev-social](https://github.com/socai-io/jev-social) - Local Instagram and TikTok research app where Jev selects a platform and bounded socai operation from observed state, while code enforces confidence and the socai CLI executes the browser step.
- [jev-ultrafast](https://github.com/browser-use/jev-ultrafast) - Browser agent where Jev selects an operation and compatible DOM target, and a separate LLM supplies typed text.
- [jev-voice-browser](https://github.com/moritzkremb/jev-voice-browser) - Maps partial speech transcripts to browser intents and observed targets, with code deciding whether to act, wait, or ask.
- [Jev for Chrome](https://github.com/chy4pro/jev-for-chrome) - Unofficial Chrome extension (Manifest V3) port of Jev Ultrafast: Jev picks the operation and DOM element in one request, a small text model writes typed values, and it runs in the user's own tabs through OpenRouter, TypeSafe or Cloudflare; includes a 17-task headless-Chromium suite with recorded traces.
- [mobile-jev](https://github.com/droidrun/mobile-jev) - Android agent using Mobilerun observations and bounded Jev actions; execute mode controls a real device, while the published Uber demo stops before booking.
- [Sedum](https://github.com/sedum-dev/sedum) - In goal mode Jev picks each next browser action and its target; in authored plain-English test steps it picks the element each step refers to, and for verify claims whether they hold or are contradicted; Playwright performs the action, and code turns the probabilities into a pass, a low-confidence pass or a fail.
- [typesafe-computer-use](https://github.com/awlevin/typesafe-computer-use) - macOS computer-use experiment using OCR plus bounded Jev action selection.

## Routing, data, and workflows

- [Alginte: Asking a model for a judgment in Kafka Streams: triaging new CVEs](https://www.alginte.com/blog/asking-a-model-for-a-judgment-in-kafka-streams/) - Jev picks a severity for each new CVE published without one, inside a Kafka Streams topology; deterministic code routes the record by the answer and sends answers under 0.6 confidence to human review.
- [algovault-integrations: typesafe-jev](https://github.com/AlgoVaultLabs/algovault-integrations/tree/main/examples/typesafe-jev) - Jev decides whether to act on a composite AlgoVault verdict (direction, confidence, regime) for a crypto perp market now, and how well the regime fits a directional entry; code computes position conflict, applies every threshold, and logs act, hold, or escalate. Read-only: it never places orders, and runs as a dry run with no key required.
- [Buddy Jev action](https://buddy.works/docs/integrations/typesafe) - Pipeline action where Jev answers one `SCORE`, `CHOICE`, or `BOOLEAN` question about a commit message, changelog, or file from the run; the answer and its confidence go into `BUDDY_ACTION_JEV_*` variables, and trigger conditions on later actions use them to decide whether to deploy, notify, or ask for manual approval.
- [Cribrix](https://github.com/david96182/cribrix) - Self-hosted RAG service where Jev picks search or chitchat with a Choice, answers a relevance Score plus Noul checks for answer evidence and prompt injection on each retrieved chunk, and answers one Noul per claim in the generated draft; code applies the thresholds, refuses without calling the LLM when no chunk survives, and withholds drafts with unsupported claims or numbers absent from the sources.
- [duckdb-jev](https://github.com/colliber/duckdb-jev) - DuckDB extension that exposes Jev judgments as SQL values with return types derived from the declared criteria.
- [HA-Jev](https://github.com/AboveColin/HA-Jev) - Home Assistant integration exposing typed answers as sensors, automation actions, and an Assist conversation agent.
- [hono-jev-router](https://github.com/yusukebe/hono-jev-router) - Routes Hono HTTP requests by meaning.
- [Inbox Zero](https://github.com/elie222/inbox-zero) - Email assistant where Jev is an optional classifier backend returning bounded categories and yes/no probabilities.
- [jeff-bot](https://github.com/saembit/jeff-bot) - Discord bot where Jev settles debates, ranks lists, picks a forum tag for new posts, matches help questions to a FAQ and judges whether later replies answered a question; code owns every threshold and the per guild state.
- [jev-align (Sutro)](https://github.com/sutro-sh/jev-align) - Active-learning CLI where Jev evaluates rows and surfaces uncertain or audit samples for human labeling, then GEPA proposes revised decision definitions that the user can accept or reject.
- [jev-chat-jarvis](https://github.com/jev-chat/jev-chat-jarvis) - Android chat copilot where Jev answers intent, needs, and next-action Choice questions, a danger-level Score, and three Noul checks about the visible QQ, X, or Feishu/Lark conversation, then a Choice ranks three replies drafted by a separate chat model; code fills the picked reply into the input box and never sends.
- [jev-curate](https://github.com/AkashPriyadarshii/jev-curate) - Streaming filter and scorer for Parquet and JSONL datasets.
- [JevGPT](https://github.com/sunyasheng/JevGPT) - Research agent from the paper [JevGPT: Thinking Fast and Slow in Autonomous Research](https://arxiv.org/abs/2610.18272) and successor of Jev Deep Research: in BrowseComp-Plus question answering, Jev answers Choice questions that locate answer lines and Noul questions that check whether each document region addresses the request, in parallel across many documents, and code returns the original passages to GPT-5.5, which plans the research.
- [jev-guard (klauswg)](https://github.com/klauswg/jev-guard) - Real-time deposit/withdrawal risk-triage gateway for crypto exchanges: Jev answers four typed questions per transfer while a hard-rule layer vetoes and a direction-aware Java gate composes the final action; ships a 100-sample, three-column calibration (rules-only vs Jev vs combined) with stated limitations.
- [jev-logtriage](https://github.com/jyatesdotdev/jev-logtriage) - Jev scores collapsed log batches for noise, severity, and whether an operator should act. Code maps the answers to suppress, watch, review, notify, or page. Nothing is executed.
- [Jev RAG](https://github.com/aifabrice/jev-rag) - Local knowledge search where SQLite BM25 or agent-planned lexical retrieval shortlists passages, Jev answers batched `Noul` questions about relevance and answer support, and Python owns thresholds, ordering, caching, and whether evidence reaches the answering model.
- [jev-rag-guard](https://github.com/furkandrms/jev-rag-guard) - RAG accuracy layer where Jev answers Noul and Choice questions to filter retrieved passages, check whether the retrieved context is sufficient to answer, and verify that generated claims are grounded in the sources; code owns the thresholds and routing, and a lexical heuristic backend runs with no API key.
- [JevMail](https://github.com/fazlerocks/jevmail) - Read-only Gmail triage that stores messages locally and asks Jev for bounded category, urgency, and human-sender probabilities.
- [jev-reranker](https://github.com/hotchpotch/jev-reranker) - Retrieval and RAG: uses Jev Noul judgments to assess retrieved documents for relevance and usefulness as answer evidence, then sorts results and optionally filters them using a configurable threshold.
- [Jev Reranker (Rust CLI)](https://github.com/shinpr/jev-reranker) - Rust JSON-in/JSON-out CLI that asks Jev about relevance, usable evidence, or which source text to retain, then applies the resulting order and thresholds in code.
- [jev-research-pipeline](https://github.com/shimo4228/jev-research-pipeline) - Daily research monitor: for every fetched paper and each of the author's open research questions, Jev answers Noul gates (on topic, method transferable, evidence compatible) and Score dimensions through Pydantic AI's typesafe: model; code routes each pair to keep / review / drop, and Qwen writes one question-centric Obsidian note per research line.
- [jev-reviewer](https://github.com/choxos/jev-reviewer) - Research-document extraction aid where Jev selects and verifies source lines for verbatim quotes; findings require human review and are not clinical decisions.
- [jev-search](https://github.com/superagents-lab/jev-search) - Uses Jev to select search sources and rank Search1API results, returning source links and snippets.
- [jev-seo](https://github.com/DeployMates/jev-seo) - Audits a business website for SEO and AI-answer-engine visibility: a deterministic crawler measures each page, one batched request asks Jev narrow Choice, Score and Noul questions about it, and code owns every threshold, the act/review/escalate band and the dashboard.
- [jev-sheets](https://github.com/Cab14bacc/jev-sheets) - Google Sheets custom functions (`JEV_IF`, `JEV_PROB`, `JEV_CHOICE`, `JEV_SCORE`) where Jev answers a Noul, Choice, or Score question per cell; the sheet formula applies the threshold or minimum confidence and returns `UNSURE` below it.
- [jev-trade](https://github.com/aowang-ai/jev-trade) - Hyperliquid trading desk where Jev answers Choice questions for long/short, open/close/hold, and leverage; application code quotes or sends no order. Defaults to a dry run; a live key can place real orders.
- [jev-trader](https://github.com/jarrodwatts/jev-trader) - Kuru/Monad trading experiment with optional Jev buy/sell decisions; defaults to a mock model and dry-runs without a private key, but configured execution can place real orders.
- [jev-tree](https://github.com/reachjalil/jev-tree) - Recursive choice over taxonomies larger than Jev's direct option limit.
- [jev-trip](https://github.com/liaoyuhua/jev-trip) - Trip planner where an LLM drafts the itinerary and Jev answers pass, flag, or unknown Choice questions to filter candidate places, check each planning step against the user's stated preferences, and catch unreasonable plans before they propagate.
- [Jev Web Analyzer](https://github.com/replynodes/jev-web-analyzer) - Fetches a public SaaS page as Markdown, then asks Jev ten bounded questions about likely first-visit comprehension; URL validation, caching, sanitization, and presentation remain deterministic. [Demo](https://replynodes.com/jev-web-analyzer/).
- [Jev Wrapped](https://github.com/gaborishka/jev-wrapped) - Telegram channel X-ray: for each public post of the last twelve months Jev answers a Choice over ten kinds of post and three yes/no questions (paid ad, clickbait, emotional pressure); deterministic code reads the posts from Telegram's public web preview, samples up to 1,500 evenly across the year, applies fixed thresholds and turns the answers into a card with the monthly mix and links to the highest-scoring posts.
- [jevlogs](https://github.com/reachjalil/jevlogs) - OpenTelemetry log triage before more expensive analysis.
- [JevPDF](https://github.com/kylemclaren/jevpdf) - Browser PDF search where pdf.js extracts lines locally and Jev answers one Noul per line on whether it answers the query; code highlights lines above a 0.55 threshold ranked by probability, and only extracted text is sent to TypeSafe.
- [jev4pg](https://github.com/Sheltercosmo/jev4pg) - PostgreSQL: evaluates row-level predicates with Jev Noul questions, retains the returned probabilities for explicit decision thresholds, and leaves joins and aggregation to SQL.
- [jevql](https://github.com/kylemclaren/jevql) - Psql-shaped client and Go/TypeScript/Python SDKs for vanilla PostgreSQL where Jev makes Noul, Choice, and Score judgements about individual table rows after the plain SQL has run on the server, and the client applies the resulting filter, sort, or group.
- [jevsearch](https://github.com/kylemclaren/jevsearch) - Site-search block for shadcn/ui where a local keyword pass shortlists up to 20 pages and one Jev request answers a Noul per page, a Choice for the single best answer, and a Noul for whether any page answers; code blends the answers, drops hits under a threshold, and keeps keyword order if TypeSafe is unavailable.
- [jevsql](https://github.com/EugeneBoondock/jevsql) - SQL-like filtering, ranking, classification, and scoring with natural-language predicates.
- [llama-index-jev](https://github.com/WiktorB2004/llama-index-jev) - LlamaIndex reranker and selector using Jev Score and Choice answers, with configurable confidence handling.
- [n8n-nodes-jeff](https://github.com/saembit/n8n-nodes-jeff) - n8n node with prebuilt decisions, Rank over all items in one request, Triage, Guard deciding pass, review or block, Match, Verify and a raw Ask, thresholds set in the node.
- [n8n-nodes-typesafe-jev](https://github.com/n3ndor/n8n-nodes-typesafe-jev) - Community n8n node for asking multiple typed questions over workflow state.
- [Paper Radar](https://github.com/Eliot5566/JEV-Paper-Radar) - Daily arXiv/bioRxiv radar that asks Jev one Noul per plain-English interest for every new paper, then publishes a must-read page and RSS feed from a fork-and-go GitHub Action; 501 papers judged in 33s for $0.0196, with a `calibrate` command that measures calibration on your own labels.
- [pg-jev](https://github.com/realZachi/pg-jev) - PostgreSQL extension for semantic questions over table rows.
- [pg_typesafe](https://github.com/giuliosmall/pg_typesafe) - Pre-alpha PostgreSQL C extension exposing Choice, Noul, Score, and batched judgments from SQL.
- [Shortlist SaaS](https://shortlistsaas.com) - Jev's Choice selects a search category, Score ranks SaaS listings by fit, and Noul checks listings before publication; code uses the results to route searches, order products, and decide which listings go live.
- [SpotAsk](https://github.com/shiquda/SpotAsk) - Native macOS menu bar assistant where Jev picks the best destination for each question with a typed Choice, from in-app answers to web AI, desktop apps, or CLI agents; it asks for confirmation by default, with optional auto-routing when confidence is high.
- [tax-doc-classifier](https://github.com/kyotofin/tax-doc-classifier) - Classifies text-bearing PDF pages into IRS form and page-kind candidates with a confidence gate; document triage, not tax advice, and scanned pages need OCR.
- [tiershift](https://github.com/iamvatsalpatel/tiershift) - Policy-bounded model routing for TypeScript and Python.
- [Trio-Spark Ticket Rush](https://github.com/machinefi/trio-spark/tree/main/demos/ticket-rush) - The System One-compatible Trio-Spark API chooses one of eight support queues per ticket with a probability for each; deterministic code sends tickets whose top probability is below 0.6 to human review.
- [typesafe-jev-workflow](https://github.com/GiesN/typesafe-jev-workflow) - LangGraph email-intent workflow using a typed Jev choice.
- [World Monitor](https://github.com/koala73/worldmonitor) - Geopolitical dashboard that batches Jev 1.13.0 headline-severity and topic classifications, validates the answers, and falls back when classification fails.

## Games, robotics, and interactive demos

- [1 Million Emojis](https://chriswijnia.com/lab/emoji) - Shared 1000 × 1000 emoji canvas where Jev joins each stroke, choosing a square next to it and its emoji as one Choice over named options ([source](https://github.com/cwdx/1-million-emojis)).
- [Chess with Jev](https://chriswijnia.com/experiments/chess) - Jev chooses one move per turn from the legal moves, each described with facts worked out in code (exchanges, mates, threats); the page plays it and draws Jev's candidates as arrows ([source](https://github.com/cwdx/chess-with-jev)).
- [Embodied Jev](https://github.com/FBddcz/embodied-jev) - MuJoCo Franka Panda workbench where Jev can choose from bounded simulator actions over structured observations; deterministic code owns physics and safety checks, and the published Jev comparison is still pending.
- [heist-one](https://github.com/AbdelStark/heist-one) - Browser stealth game where Jev judges guards while deterministic code owns the world.
- [jeff-ink](https://github.com/saembit/jeff-ink) - Ink stories where the player types anything and Jev picks which authored choice they meant or none, nothing is generated.
- [jev-canvas](https://github.com/gaborishka/jev-canvas) - Voice and finger-pointing control of a tldraw canvas: Jev picks the action, target shape and place from each partial transcript plus the fingertip position; deterministic code applies thresholds and executes the edit.
- [jev-drone](https://github.com/RomanSlack/jev-drone) - Simulated MuJoCo quadrotor with Jev making slower tactical judgments from processed camera observations; deterministic code controls flight.
- [jev-decoder](https://github.com/panalexeu/jev-decoder) - Uses Jev as an autoregressive decoder: Jev picks each next SQL token from a Choice over the options a Lark grammar allows, while deterministic code derives those options from the grammar and database schema and executes the finished query.
- [jev-experiments](https://github.com/dabit3/jev-experiments) - Collection of inspectable Jev demos, including scripted support conversations with typed intent, escalation, and suggested-response decisions.
- [jev-palette](https://github.com/amycardoso/jev-palette) - Command-palette demo where a single Choice question over a 77-command catalog turns the returned probability distribution into the per-keystroke ranking for Portuguese or English input; deterministic code executes the selected command, with a classic fuzzy-match baseline shown side by side.
- [jev-plays-pokemon-red](https://github.com/valentynkit/jev-plays-pokemon-red) - Pokemon Red on PyBoy where deterministic code owns the route and arithmetic and Jev picks only at branches, with every battle turn's faint prediction scored by Brier against the emulator's RAM state.
- [jev-tetris](https://github.com/thelau/jev-tetris) - Tetris where deterministic code enumerates every reachable placement, including tucks and spins, and writes each one as an English sentence; Jev returns a probability for all of them across five Choice questions, and the highest-weighted option is played while the whole distribution is drawn on the board. Ships a shuffled-probability control and a 23-line regex baseline over the same sentences, which outscores the model.
- [JevPilot](https://github.com/standardagents/jevpilot) - Three.js driving simulation where Jev chooses among candidate paths and speeds while local code handles vehicle dynamics and geometry.
- [JevScape](https://github.com/Skyvern-AI/jevscape) - RuneBench-based RuneScape harness that maps Jev choices to a bounded game-action catalog and records tick-level results.
- [Jevtown](https://github.com/gaborishka/jevtown) - Town of 10,000 computed personas where Jev scores a post, listing, product, or headline against about 60 audience attributes to plan who sees it, then answers one batched Choice question per persona for the reaction (scrolled past, stopped, liked, disliked, reposted, followed, blocked) and a follow-up question for listings and products; deterministic code computes every persona from its id, picks each wave, samples the reaction from the returned probabilities with a fixed seed, and stops the text when sorry reactions outweigh glad ones.
- [Jevvie](https://chriswijnia.com/lab/jevvie) - Page companion: the page offers its actions as WebMCP tools, and one Jev `Choice` picks the action a visitor's request means (with a `Choice` per argument asked alongside), asking back when the top two are close; a voxel character then hops to the button and does it ([source](https://github.com/cwdx/jevvie)).
- [killmyidea](https://github.com/monteduro/killmyidea) - Startup-idea evaluator that chooses kill, fix, or ship.
- [Magic Jev Ball](https://github.com/mikecann/magic-jev-ball) - three.js Magic 8 Ball where a Convex action asks Jev one Choice question over the 20 classic answers; the page shows Jev's probability for every answer and displays the highest-probability one.
- [Soupbase](https://github.com/spoonnotfound/soupbase) - Jev `Choice` judgments answer lateral-thinking puzzle questions and assess proposed solutions, while application code requires supported facts, a coherent explanation, and sufficient confidence before marking a puzzle solved.
- [tsai-sc](https://github.com/phyous/tsai-sc) - Original StarCraft shareware controlled with recorded Jev action probabilities.
- [typesafe-mario](https://github.com/fhshaik/typesafe-mario) - Super Mario Bros. agent choosing actions from structured emulator state.
- [typesafe-snake](https://github.com/sorrycc/typesafe-snake) - Snake autoplayer with one typed decision per tick and code-generated legal moves.

## Media and creative tools

- [Jev Paint](https://github.com/achimala/jev-paint) - Local browser app that turns batched per-pixel Jev distributions into paintings; prompts describe pixels and regions rather than sending raw images.
- [jev-skip](https://github.com/valentynkit/jev-skip) - Browser extension that reads the YouTube caption track and paints a per-segment sponsor probability on the seek bar before the intro ends, with no crowd database; reports catching 77% of SponsorBlock's sponsor seconds across 23 videos at $0.0008 a video.
- [jevmeter](https://github.com/ChetasLua/jevmeter) - Scores every sentence in a video and renders the result as an overlay.
- [Jevthoven](https://github.com/cocktailpeanut/jevthoven) - Symbolic-music studio where Jev chooses plans, instruments, and bar patterns, and code renders editable music and MIDI.
- [PlotVeil](https://github.com/Dearest/plotveil) - Chrome extension where one Jev Noul question per YouTube comment answers whether it reveals a concrete plot event of the video being watched or of another title the user protects; the extension owns the 0.85 / 0.7 / 0.5 threshold and keeps the comment covered when the check fails.
- [SlidePilot](https://github.com/harshil1712/slidepilot) - Experimental Slidev controller that judges speech transcripts for slide completion, with deterministic checks and manual navigation.
- [Sponsor Skip](https://github.com/trungdq88/youtube-sponsor-detection) - Finds sponsor reads in YouTube transcripts or transcribed audio while code owns timestamps and playback skipping.
- [unclutter](https://github.com/kitze/unclutter) - Browser extension that uses Jev to identify page clutter and saves reusable, reversible hiding rules.
- [Vibe Check for X](https://github.com/RafalWilinski/vibecheck) - Chrome extension that scores draft posts and reply context before posting; optional media descriptions come from a separate vision model.

## Open reproductions and research

The ecosystem survey below maps public Jev applications. The implementation projects that follow explore Jev-like interfaces or open implementations. They are independent efforts, not official TypeSafe releases or verified reproductions of its proprietary architecture, RLCD training, or calibration.

- [Jev in the Wild](https://arxiv.org/abs/2609.30216) - Data-driven survey of 2,170 public Jev projects that analyzes early growth, application domains, and the choice, judgment, and scoring decisions Jev supports.

- [AnyJev](https://github.com/MorrisZJ/AnyJev) - Library that turns any open transformers or vLLM model into a Jev-style Choice/Score/Noul decision from one prefill with no training, using cyclic-shift marginalization and a label-free prior estimate to reduce option-order sensitivity; every result is labeled raw, L0 or L1 by the debiasing and calibration it carries, and the committed bench reports order-flip rate, Brier and ECE on its own task set.
- [Bekko System One](https://github.com/hotchpotch/bekko-system-one) - Independent 17M–400M English decision models for Choice, Noul, and Score, with public weights, training code, and an [ONNX browser demo](https://huggingface.co/spaces/hotchpotch/bekko-system-one-in-browser); v0 remains substantially behind Jev on the project's generalization tests.
- [Decima](https://github.com/amyrmahdy/decima) - Apache-2.0 122M multilingual decision model (multilingual-e5-small with a late-interaction option scorer) that answers Choice, Noul and Score questions behind a `/v1/systemone`-compatible server, in int8 ONNX on one CPU core (~20 ms for four options) or entirely in the browser ([playground](https://huggingface.co/spaces/amyrmahdy/decima-playground)); options are scored independently, so reordering them never changes the answer. It scores 0.616 on [jabr/classifier-benchmark](https://github.com/jabr/classifier-benchmark) v2, well below hosted Jev on the same benchmark.
- [Diffusion Jev](https://github.com/Hangzhi/diffusion-jev-sglang) - Independent DiffusionGemma/SGLang implementation of Choice, Score and Noul for text and images, with a doodle-classification playground and public evaluation artifacts; option scores come from self-conditioned denoising logits and are not calibrated correctness probabilities.
- [Dwight 4B](https://huggingface.co/zime-ai/dwight-4b) - Apache-2.0 open-weight 4B decision model for sales call transcripts (a Qwen3-4B-Instruct-2507 fine-tune) that answers one yes/no, Choice or 0-10 Score question as a single option token with a probability per option, and also writes JSON insights with verbatim quotes from the call; independent and Jev-inspired, not a reproduction of TypeSafe's architecture or training.
- [Flide](https://github.com/OmniJev/Flide) - Open inference engine for decision models that forks one state into all of its questions in one forward pass, so every answer matches the question asked alone, and serves OneJev, Qwen3.5 and Gemma 4 through `/v1/systemone`.
- [Jebadiah](https://github.com/getainode/jebadiah) - Apache-2.0 decision models (27B, 9B, 4B on Qwen bases; bf16, GGUF and MLX) that answer Choice, Noul and Score questions with a probability for every option from one forward pass. Runs anywhere: a standalone server with Jev's `/v1/systemone` wire and a playground, a llama.cpp script for the GGUF builds, or AINode (open-source local AI platform).
- [Jev Visual](https://github.com/hr98w/jev-visual) - Educational MLX/Qwen vision-language experiment sharing image context across candidate-scoring questions; its probabilities are not calibrated correctness estimates.
- [jev-style](https://github.com/lawrence3699/jev-style) - Open 0.8B Qwen3.5 decision model installed with `pip install "jev-style[torch]"` (or `[mlx]` on Apple silicon) that answers Choice, Score and Noul questions locally behind a `/v1/systemone`-compatible server, while code owns the thresholds (its Claude Code guard maps four Noul checks and a risk Score to allow, ask or deny, and falls back to ask when the model call fails); its README reports hosted Jev as more accurate on every published comparison set.
- [JevAlt](https://github.com/mertkayacs/jevalt) - Open 4B decision models for English (Deem-4B), Turkish (Karar-4B) and German (Wähler-4B), fine-tuned from Intern-Decision-4B, that answer Choice, Score and Noul questions behind a Jev-compatible `/v1/systemone` server with a probability for every option; the Q4_K_M build runs on a CPU in about 3 GB of RAM.
- [JevForge](https://github.com/zwliJay/jev-forge) - Auditable Qwen3.5-0.8B pipeline covering data synthesis, training, calibration, fixed evaluation, Jev-compatible serving, and public model and dataset artifacts; its metrics are project-local.
- [Jevlike](https://github.com/vinnylarouge/jevlike) - Trainable encoder and option-attention head for variable candidate sets, with separate visual game experiments.
- [Laya Vision](https://github.com/r33drichards/laya-vision) - Research fork of Laya that replaces its text encoder with SmolVLM-256M so typed `choice` and `noul` decisions are read from an image plus optional text in one forward pass with no generated text; reports 75.2% accuracy and post-calibration ECE 0.034 across A-OKVQA, ScienceQA image questions, and a VQAv2 yes/no re-split, and states that `score` questions are untrained and meaningless.
- [LitJev](https://github.com/zhengxuyu/litjev) - Reproduction of Jev that turns any Qwen model into a fast decision model, serving the same `/v1/systemone` schema (Choice, Score, Noul) with no training and no generated answer text.
- [jevmlx](https://github.com/bnsd55/jevmlx) - Jev-style parallel constrained decisions for MLX models on Apple Silicon.
- [jevos](https://github.com/feder-cr/jev) - MIT decision model served by one native binary (Windows, Linux, macOS, no Python) behind Jev's `/v1/systemone` wire format on a laptop CPU, also published as GGUF for llama.cpp; answers Noul, Choice and Score questions (Score still early) with a probability for each answer while code keeps the thresholds; its README reports 28 ms on a short request and 130 ms on a long one on a 16-thread laptop CPU against 311-314 ms for hosted Jev, and lower accuracy than hosted Jev on all six of its published task sets (for example 0.76 against 0.91 on a rental-policy set).
- [kev](https://github.com/jaredpalmer/kev) - Qwen2.5-0.5B adapter and decision head with training code, released weights, and parallel typed-question inference.
- [minojev](https://github.com/zeredy879/minojev) - Head-training reproduction: a frozen Qwen3-1.7B backbone plus a ~0.8M-parameter decision head returns calibrated Choice/Boolean/Score distributions in one forward pass with zero decoded tokens; ships an 8k-request converted dataset, source-isolated OOD evaluation, and a same-backbone generation baseline (95.8% vs 80.0% on its own balanced suite, ECE 0.024).
- [NanoJev](https://github.com/TianyuCodings/NanoJev) - Small parallel-decision model with dynamic candidates, a training pipeline, and recorded game comparisons that include shared code planning.
- [OneJev](https://github.com/OmniJev/OneJev) - Open multimodal System One model in four sizes (0.8B to 27B): typed questions about a screenshot, photo, video or text get a calibrated probability for every option in one forward pass. On one H200, a question about a 1280x720 screenshot takes 31 ms on the 0.8B and 189 ms on the 27B, and ten questions cost little more than one. On 354 TypeSafe questions with published Jev answers, OneJev-27B scores 89.3 against Jev 1.13's 89.0.
- [open-bonsai-jev](https://github.com/NicolaiLassen/open-bonsai-jev) - Applies the SemIf/OpenJev logit-reading method to PrismML's 1.75-bit Ternary Bonsai 27B GGUF under llama.cpp, returning typed choice probabilities from one forward pass on CPU, Metal, CUDA, or Vulkan; reports 74.6% on a 256-item WANLI sample.
- [open-jev (MLX)](https://github.com/daseinlabs/open-jev) - Gemma 3 option scorer for Apple MLX that shares one prefill across candidate continuations and exposes a System One-compatible endpoint; its docs show zero-shot overconfidence and an optional trained head.
- [openjev](https://github.com/zhihz/openjev) - Local bilingual probability decisions from context, questions, and candidate answers.
- [OpenJev (DiffusionGemma)](https://github.com/razorback16/openjev) - Independent Jev-compatible server over DiffusionGemma/vLLM; the documented setup requires custom vLLM patches.
- [openJev Verdict 2.0](https://github.com/Heman10x-NGU/openJev-verdict-2.0) - ModernBERT-based decision model with separate distribution and confidence heads, saved evaluation artifacts, public weights, and an in-browser WebGPU demo; reported results are project-local.
- [openjev-sglang](https://github.com/ekzhang/openjev-sglang) - Jev-compatible API endpoint backed by open models and prefill-only inference.
- [OpenJevSwift](https://github.com/Algorythm-Canada/OpenJevSwift) - Native Swift port of [OpenJev](https://github.com/razorback16/openjev): a Jev-compatible `/v1/systemone` server for Apple silicon Macs (Verdict and Laya on Core ML, DiffusionGemma and JevK5 on MLX) whose libraries also answer Choice, Score and Noul questions inside iPhone apps.
- [openvons](https://github.com/genai-craft/openvons) - Open decision layer for finite options across text, images, and Japanese voice commands.
- [parallelConstraintDecoding](https://github.com/stephanj/parallelConstraintDecoding) - Java and llama.cpp experiments in parallel constrained decoding.
- [Phocinae-Largha-150M](https://github.com/Phocinae/Phocinae-Largha-150M-v1) - Independent bilingual (English/Chinese) typed-decision model of 144.3M parameters on mmBERT-small, Apache-2.0, that returns calibrated Choice, Score and Noul answers in one forward pass and runs locally at 21.0 ms p50 per decision on an RTX 5090.
- [PlayJev](https://github.com/OmniJev/PlayJev) - Open 0.8B vision-language model that reads a 448 px game frame and returns one move from the game's typed option list with a probability on each, one forward pass and no generated text; the game loop executes the argmax, the confidence gates an optional handover to a search program, and the weights and a ten-game browser demo are public.
- [poorjev](https://github.com/rupeshpoojary9/poorjev) - Local-first reproduction of the Choice/Score/Noul interface on commodity zero-shot NLI models, adding temperature scaling and conformal abstention; ships a reproducible calibration eval (ECE 0.170 to 0.071 on its own labeled set) and runs offline with no API key.
- [Prosodia](https://github.com/alperiox/audio-jevlike) - Audio-native Jev-style decision model: a frozen Whisper encoder turns speech into one shared state and typed questions branch over it in parallel, returning Choice/Score/Noul distributions over emotion, sentiment and acoustic properties with no ASR step and no generated text; question text and option sets are supplied at request time, and a hosted demo takes mic input or an uploaded file.
- [reflex](https://github.com/kshetrajna12/reflex) - Open-model decision engine with shared-state inference, isolated question branches, and a WebGPU demo; browser and Python configurations differ.
- [RSI-Jev](https://github.com/Shanghua-Gao/RSI-Jev) - Open 4B and 27B models (v6.1-VL) that answer Choice, Score, and Noul about text and images on the same `POST /v1/systemone` wire format, returning a probability for every option in one forward pass at a chosen effort (low, medium, high, or auto, which picks its depth per question), trained by a self-improving loop of agents that publishes every experiment it ran, including the ones that failed.
- [ruling](https://github.com/bradAGI/ruling) - Reproduction that serves Jev's `/v1/systemone` schema from a frozen MLX model or OpenAI-compatible endpoint by reading option probabilities from the logits, with option-order averaging, temperature calibration, and a harness that replays Jev's published answers on public judgments.
- [SemIf](https://github.com/TheoLeeCJ/SemIf) - Formerly OpenJev: an independent study of typed option readout from frozen open models, with shared-prefix experiments and a WebGPU demo.
- [Simple Jev](https://github.com/featherless-ai/simple-jev) - Transforms compatible open-model logits into typed decisions without a separately trained classifier head; model compatibility is constrained.
- [sokudan](https://github.com/hiroki-abe-58/sokudan) - Apache-2.0 Japanese decision model on a ModernBERT-ja backbone (314.6M parameters) that returns typed choice, score and bool distributions in one forward pass with no generated text; v0.2 is a weight average (model soup) of eight seeds trained as v0.1, and on its own synthetic 300-item `bench_ja` (CC BY 4.0) it reports 0.880 choice accuracy, 0.075 score RPS and 0.844 bool AUROC from one run with no spread, states that bool under-predicts true, and does not call or measure Jev.
- [TetraJev](https://github.com/FeiLiuEM/tetrajev) - Decides complex bounded decisions (a state plus 2–20 options): two frozen open-weight readers contribute four readings (letter + per-candidate yes/no), fused fit-free and routed by agreement between auto-release and human review; eight decision suites and the RAG reranking pass evaluated with coverage–accuracy curves. Open reproduction; does not call the TypeSafe API.
- [Trio-Spark DI](https://huggingface.co/MachineFi/Trio-Spark-DI) - Gated 9B research checkpoint (GGUF, CC BY-NC 4.0, Qwen3.5-9B base) that answers Choice, Noul and Score questions behind a deterministic llama.cpp `/v1/systemone` server; reports 56.74 from its own run of the full public Decision Index 0.3 suite, with the run outputs linked from the model card; not on the leaderboard.
- [Valen](https://github.com/Valen-Team/Valen) - Independent Apache-2.0 multimodal decision models (Valen-Decision-1.5, 0.8B to 27B on Qwen bases) that answer yes/no, Choice, and Score questions about text, images, and video with a probability per candidate and return a box for bbox questions in the same forward pass; ships native, ONNX, and GGUF weights, a `/v1/systemone`-compatible server, training code, and a free hosted API.
- [VerdictAD](https://github.com/sgstq0811/VerdictAD-Jev-AD) - Training-free few-shot industrial anomaly detection from the paper [VerdictAD: Few-Shot Anomaly Detection via Decision-Guided Refinement](https://arxiv.org/abs/2611.02654): the open Jev-style model Clef-Flash 9B answers Noul questions on whether a query image and each of its local windows show a defect against a few normal references, and code multiplies the probabilities into an existing detector's image score and anomaly map; 4-shot Image AUROC rises for PatchCore, DINOv2-L, AnomalyDINO and SubspaceAD on MVTec AD, VisA and MVTec LOCO AD (68.7 to 77.5 on MVTec LOCO AD with DINOv2-L), with per-class logs and the decision cache public.
- [Vev](https://github.com/Xiaooolong/vev) - Open-source Jev implementation with vision input: 4B and 9B LoRA fine-tunes of Qwen3.5 that take screenshots and photos in the state alongside text, and return a probability for every allowed answer of each Choice, Noul or Score question, read from label-token logits rather than generated text. Serves the `/v1/systemone` format, so TypeSafe's SDK works after changing the base URL; conformance runs and evaluation results are in the repo. Code Apache-2.0, weights CC BY-NC 4.0 (non-commercial).
- [VideoJev](https://github.com/MCG-NJU/VideoJev) - Independent Jev-inspired video models that score temporal candidates and multiple-choice answers over a shared video prefix, returning probabilities and a selected interval or answer without text generation.
- [WaterSheep](https://github.com/SamratDuttaOfficial/WaterSheep) - Independent open-weight Jev alternative (Apache-2.0) behind a local server that accepts Jev's `POST /v1/systemone` request format; it answers Noul, Choice, Score, and multi-label questions about text with a probability for every option, and TypeSafe's Python SDK works against it unchanged.
- [decision-cascade](https://github.com/slavabars/decision-cascade) - Local runtime: an Apache-2.0 Python server that implements the `/v1/systemone` request shape for Noul, Choice, and Score over text, JSON, images, and video, with a cheap→strong cascade and calibration metrics. Jev-inspired, not affiliated with TypeSafe.

## Evaluation and calibration

Results belong to each project's dataset, prompts, model version, and measurement setup. Inclusion means the evidence is inspectable, not that benchmarks were independently rerun.

- [Convex Decision Evals](https://github.com/get-convex/convex-evals/tree/main/runner/decisions) - Leaderboard that asks Jev (native Choice questions through OpenRouter's decisions endpoint) and 14 other models (structured output limited to A-D, no tools, low reasoning effort) 108 verified four-option questions about the Convex backend platform, each asked 3 times per run with shuffled options (random guessing is 25%); in the 23 Sept 2026 benchmark jev-1.13 scored 84.6% ±0.7 (13th of 15) at a 199 ms median per question and $0.0088 per full run, against 98.0% at 2.12 s and $1.59 per run for the top model, GPT-6 Astra. [Leaderboard](https://www.convex.dev/evals/decision), [per-answer explorer](https://convex-evals.netlify.app).
- [Decision Model Leaderboard](https://github.com/huytieu/decision-model-leaderboard) - Benchmark that sends Jev 1.14 and three other decision models one typed `Noul`, `Choice` or `Score` question per item on 300 public items (sentiment, NLI, preference, star rating, toxicity); Jev supplies the answer and probabilities, and Python computes accuracy, Brier score and ECE. Results cover one fixed 60-item sample per task.
- [Decision Models as Guardrails](https://github.com/raxITlabs/decision-models-as-guardrails) - Guardrail benchmark where Jev 1.13.0 and 1.14.0 answer each of 9,975 labelled checks (content, direct and indirect prompt attacks, denied topics, profanity, PII, grounding) as a typed yes/no question, and code blocks at a probability of 0.5 or more; 16 other decision models and Amazon Bedrock Guardrails get the same fixed rule. Scored on balanced accuracy with 95% bootstrap intervals and USD per 1,000 checks at list price; version 1.0.0 reports 88.7 for Jev 1.14.0, 90.4 for the Perplexity Decisions API, and 79.0 for Bedrock Guardrails, with per-row results public, a 2,269-row contamination-check slice held back, and no per-model threshold tuning. [Leaderboard](https://dm-as-guardrails.raxitlabs.com), [dataset](https://huggingface.co/datasets/raxITLabs/decision-models-as-guardrails).
- [Janus](https://github.com/FirasSX914/Janus) - Measures when to use Jev versus other models and routes accordingly.
- [JevBench](https://github.com/fstandhartinger/jevbench) - Public evaluation of Jev and Jev-class typed-decision systems, with versioned aggregate results and measurement conditions.
- [Jev Calibration Study (Nautilus Assay)](https://github.com/chunxiaoxx/nautilus-compass/blob/main/docs/wall/GENESIS_HOSTED_JEV_CALIBRATION.md) - Independent, reproducible calibration evaluation of hosted Jev (240 seeded questions, all raw artifacts published): accuracy 92.2%, Brier 0.048, ECE 0.041 overall.
- [Jev Does Not Play Dice](https://github.com/KantaHayashiAI/jev-does-not-play-dice) - Calibration check on inputs with known true probabilities (hidden fair dice, coins, four-way spinners) and on synthetic forecast documents; Choice put 82.9% on face 1 across all 400 die rolls at 19.0% accuracy and turned a stated 30% shortage risk into 5.3%, while Noul returned 26.7%; raw responses and offline recomputation in the repo, run in launch week against jev-1.13.0. [Write-up](https://kantahayashiai.github.io/posts/jev-does-not-play-dice/).
- [Jev IDS](https://github.com/jev-ids/jev-ids) - Intrusion-detection prototype where one Noul (attack or not) and a five-way Choice (category) are asked per NSL-KDD network flow and Python applies a 0.5 cut; ships a 300-flow pilot comparison against GPT-5.6 Luna and a few-shot Random Forest with latency, cost, and novel-attack recall, and lists its limits (pilot split, gateway retries, list-price costs).
- [Jev in Search: Three Practical Evaluations](https://zc277584121.github.io/rag/2026/09/22/jev-search-deep-evaluation.html) - Independent experiments on search stopping, memory reranking, and multi-hop relation selection, with implementation links and limitations including private data, unequal sample counts, and a simulated speed illustration.
- [jev-behavior-study](https://github.com/RINNECODER/jev-behavior-study) - Independent synthetic-task study of Jev 1.13.0 framing sensitivity and failures, with raw responses and offline report checks.
- [jev-benchmarks](https://github.com/AbdelStark/jev-benchmarks) - Reproducible evaluation for calibration, selective risk, and latency.
- [jev-decision-benchmarks](https://github.com/baibizhe/jev-decision-benchmarks) - Independent evaluation of Jev on MetaTool, When2Call, and BFCL V4 agent decision tasks, focusing on tool selection, abstention, and tool-use decisions. Includes comparison tables against Claude, Qwen, and GPT models.
- [jev-eval](https://github.com/4esv/jev-eval) - Independent Jev versus GPT-5.6 Terra comparison on three labeled classification tasks, reporting accuracy, calibration, latency, and cost.
- [jev-eval-agent](https://github.com/vinilana/jev-eval-agent) - Compares LLM tool selection with Jev routing in a personal-assistant harness containing 100 mocked tools.
- [jev-fanout-bench](https://github.com/blowxian/jev-fanout-bench) - Reproducible comparison of batched and one-question-per-call Jev requests whose 2,976-request OpenRouter run reports approximately 261 fixed input tokens per request, observed charges matching the published token rate, and batched-vs-single answer differences comparable to repeat-request noise.
- [jev-korean-benchmark](https://github.com/mahlernim/jev-korean-benchmark) - Small Korean/English sample study with recorded responses, including medical-text questions; not a clinical validation.
- [jev-measured](https://github.com/WallerChen/jev-measured) - Reproducible measurements of hosted Jev (cost per request across twelve use cases, latency with the network floor separated out, the Score and Noul response shapes, and a 27-ticket labelled comparison with three chat models), plus thirteen decision models on OpenRouter's Decisions API answering the same 633 items; raw answers and scripts are in the repo, and runs dated September to October 2026.
- [jev-orderby-bench](https://github.com/yodablocks/jev-orderby-bench) - Measures whether ORDER BY over a Jev probability is defensible (inversion rate, Score ordinality against a human grade, calibration, wording invariants, sort-key ties) under a pre-registered gate; passes on 20 Newsgroups topics, fails four of six conditions on Amazon ESCI product relevance, and shows a DuckDB extension's default 40-row batching fails the ranking gate that one row per request passes.
- [jev-rerank-bench](https://github.com/anessbelbati/jev-rerank-bench) - Fourteen-dataset reranking study with saved raw responses, paired bootstrap intervals, order-sensitivity checks, and no-relevant-document tests; comparisons remain study-specific.
- [jev-scout golden-set study](https://github.com/kierandotai/jev-scout/blob/main/docs/accuracy/2026-09-19-jev-golden-set-study.md) - Hand-labeled 25-item search-triage study with pinned rubric versions and a drift baseline; reports 88% relevance and 96% credibility with all four misses decomposed.
- [jev-search-rerank-eval](https://github.com/zhuyansen/jev-search-rerank-eval) - Chinese/English retrieval evaluation comparing Jev reranking with lexical, embedding, and fusion baselines, including judge-circularity analysis.
- [jev-trust](https://github.com/chunxiaoxx/nautilus-compass/tree/main/sdks/jev-trust) - Python middleware around the Jev API that logs every typed decision, measures calibration in your own domain from outcomes you record (accuracy, Brier, top-label ECE), annotates each answer with its measured effective confidence, and signs the evidence (ed25519) for independent recomputation.
- [Jevals.com](https://jevals.com/) - Independent benchmark that grades hosted Jev and six LLMs against human labels on the same Noul, Choice and Score questions (PubMedQA, Banking77, HelpSteer2), with per-decision logs in [jevals-data](https://github.com/Jevals/jevals-data).
- [jevcal](https://github.com/abhixhek/jevcal) - Fits and drift-checks confidence thresholds against labeled data.
- [Jev Capability Atlas](https://github.com/Zaious/jev-capability-atlas) - Bilingual evidence map with recorded API runs and reusable suites that separates its own tests, third-party benchmarks, and editorial synthesis.
- [JevOss](https://github.com/mertkayacs/jevoss) - Scores any `/v1/systemone` server for accuracy and calibration on 16 suites, runs five probes that change a request in ways that should leave the answer alone, fits temperatures and conformal answer sets on your own labelled data, and compares two recorded runs with paired bootstrap intervals.
- [s1kit](https://github.com/Eliot5566/s1kit) - Runs your own labelled Choice, Score and Noul cases against Jev and other `/v1/systemone` servers side by side, picks the lowest confidence cutoff per question that reaches a target precision, and sends answers below it to the next model; a GitHub Action fails CI when accuracy drops.
- [S1MB](https://github.com/hotchpotch/S1MB) - Compares Jev and open decision models across 137 English Choice, Noul, and Score benchmarks, including six synthetic generalization probes, with public evaluation data, recorded results, and an interactive [leaderboard](https://huggingface.co/spaces/hotchpotch/S1MB-leaderboard).
- [typesafe-ai-benchmark](https://github.com/iammrduncan/typesafe-ai-benchmark) - LLM gateway that mimics the System One output shape for comparison work.
- [When a Judgment Layer's Self-Reported Fields Lie](https://doi.org/10.5281/zenodo.22901853) - Independent measurement of Jev's typed decisions as one of three judgment layers compared on a common item set, with a reproduction artifact and a 59-check verification suite; reports Jev's verdict vocabulary collapsing to three reachable values and a truncation flag that does not track the clamp actually in force.

## Guides and cookbooks

- [Augustus](https://github.com/24601/Augustus) - Independent augustus and augustus-train agent skills for application-specific decision models, covering primitive/base-model/method selection, data assembly, fitting, export/reload, bounded improvement and independent evaluation; TypeSafe Jev is the default hosted exemplar.
- [Building with Jev](https://github.com/dbreunig/building-with-jev-skill) - Community agent skill covering question design, state preparation, confidence thresholds, and debugging decisions.
- [Classifying RAG passages](https://docs.typesafe.ai/cookbooks/classifying_rag_passages) - Official example of judging retrieved passages before passing them to an answering model.
- [Date extraction](https://docs.typesafe.ai/cookbooks/date_extraction_cookbook) - Official pattern separating typed extraction from date validation and arithmetic in code.
- [Double-checking citations](https://docs.typesafe.ai/cookbooks/citation_check) - Official example of checking whether source context supports a claim.
- [Gating agent tool calls](https://openrouter.ai/docs/cookbook/building-agents/gate-tool-calls-with-jev) - OpenRouter recipe combining deterministic checks with Jev Noul probabilities and fixed approve, block, or human-review thresholds.
- [Jev by Example](https://github.com/ReallyArtificial/jev-by-example) - Ten runnable JavaScript lessons where Jev judges memory relationships, task evidence, and handoff constraints while application code enforces explicit policies; offline fixtures are the default and live calls are opt-in.
- [Jev Guide (jevguide.top)](https://jevguide.top/en/) - Independent bilingual tutorials for Jev: OpenRouter API-key setup, official-vs-OpenRouter channel comparison, and runnable cases.
- [Jev Cookbook](https://github.com/nexibeo/jev-cookbook) - Community cookbook of 15 runnable recipes where Jev picks categories, tags, dates, duplicates and next browser actions while deterministic code owns thresholds, review bands and every action.
- [Milvus Search with Jev](https://github.com/milvus-io/bootcamp/tree/master/bootcamp/RAG/search_with_jev) - Nine Python notebooks combining Gemini embeddings, Milvus retrieval, and typed Jev decisions for reranking, filtering, search stopping, routing, cache reuse, curation, guardrails, and evaluation.
- [Parallel questions](https://docs.typesafe.ai/cookbooks/parallel_questions) - Official worked example of evaluating many questions over shared state in one request.
- [Skill suggestion](https://docs.typesafe.ai/cookbooks/skill_suggestion) - Official two-stage workflow that selects a skill and can reject the shortlist.
- [Verified cascade](https://openrouter.ai/docs/cookbook/evaluate-and-optimize/jev-verified-cascade) - OpenRouter example that checks a cheaper draft against grounding constraints with Jev before accepting it or escalating to a stronger model.

## Related lists

- [awesome-jev-prompts](https://github.com/vicfei/awesome-jev-prompts) - 43 field-tested Jev question patterns (Choice/Score/Noul) with templates, thresholds, and failure modes, plus 10 anti-patterns. CC0, bilingual EN/中文.
- [awesome-jev-by-typesafe](https://github.com/Anil-matcha/awesome-jev-by-typesafe) - Evidence-backed use cases, patterns, prompts, and starter code.
- [awesome-jev](https://github.com/hellogumbo/awesome-jev) - Large community directory with a searchable companion site.
- [yibie/awesome-jev](https://github.com/yibie/awesome-jev) - High-signal field guide organized by decision domain.
- [awesome-open-system-one](https://github.com/rupeshpoojary9/awesome-open-system-one) - Open-only focus: open models and reproductions, independent benchmarks, and the calibration and constrained-decoding tooling behind typed decisions.
- [awesome-typesafe](https://github.com/AbdelStark/awesome-typesafe) - Broader TypeSafe and System One ecosystem list.
- [OmniJev/awesome-jev](https://github.com/OmniJev/awesome-jev) - Papers, open reproductions, independent evaluations, and technical lineage.
- [awesome-jev-typesafe](https://github.com/valentynkit/awesome-jev-typesafe) - CC0, awesome-lint clean, sorted by what you would install, with a short know-before-you-build section on the limits.
- [awesome-jev-verified](https://github.com/punk2898/awesome-jev-verified) - Every entry pinned to the exact file and line that calls Jev, alongside an independently run 2,390-question benchmark against TypeSafe's own marketing claims.
- [MrJev/awesome-jev](https://github.com/MrJev/awesome-jev) - Selective list with a 10-star bar and hands-on reviews of each tool at mrjev.com.
- [Made with Jev](https://madewithjev.com) - Use-case directory of Jev builds, guides, and posts, with the cost and speed each author reported, plus free Jev-powered tools.
- [jev-in-the-wild](https://github.com/Jessie-QingYu/jev-in-the-wild) - Index covering Reddit, Hacker News and YouTube alongside GitHub, with a dedicated section for limits and failed results. Data is JSON with a schema; the README is generated from it.
- [laya.tools](https://laya.tools) - Directory of about 950 projects built on the open Laya decision model (GitHub repos, npm packages, Hugging Face models and Spaces, and demos from X), browsable by platform and use case, with a Laya vs Jev comparison; independent and not affiliated with TypeSafe or ConvAI.
- [Jevfast](https://jevfast.com/) - Jev AI use-case directory with source-code analysis and visual explanations of what Jev decides in each analyzed project.

## Contributing

Built something with Jev? Read [CONTRIBUTING.md](CONTRIBUTING.md) and open a pull request. Small projects are welcome when the source clearly shows a concrete Jev decision loop.

**License:** [CC0 1.0 Universal](LICENSE). Linked projects keep their own licenses.

## Acknowledgements

Discovery used public GitHub search, TypeSafe and provider documentation, and the related community lists above. Descriptions added in this refresh were checked against pinned project READMEs and relevant source files; the latest research notes record those sources, and the [September 19 notes](research/2026-09-19.md) preserve the preceding review. Inclusion is not an endorsement by TypeSafe AI or a claim of production readiness.

