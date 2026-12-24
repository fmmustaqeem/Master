# FM Master

**FM Master** is the central documentation and coordination repository for the FM project ecosystem. It is intended to keep the account structure, repository inventory, project boundaries, audit findings, and future integration plan in one place.

> **Current phase:** Read-only repository audit and documentation. No repository changes, migrations, merges, deployments, or automated workflows are authorized as part of the audit.

## Mission

- Maintain a clear inventory of the FM GitHub ecosystem.
- Document what each account and repository is responsible for.
- Preserve the identity and boundaries of individual FM projects.
- Record verified status, dependencies, risks, and next steps.
- Prepare a future integration plan only after the repository audit is complete and reviewed.

## GitHub account scope

The latest connected GitHub inventory snapshot (20 December 2026) shows **four FM ecosystem identities plus one separate Mujtaba identity, across 35 repositories**:

1. [fmmustaqeem](https://github.com/fmmustaqeem)
2. [wakilmustaqeem](https://github.com/wakilmustaqeem)
3. [hidayattubeofficial-ai](https://github.com/hidayattubeofficial-ai)
4. [fmaigames](https://github.com/fmaigames) — same account identity as `letustwatches` in the owner's account map.
5. [mujtabawakil](https://github.com/mujtabawakil) — separate owner/project; keep its credentials and work separate.

The repository inventory is being collected account by account. Repository ownership, visibility, purpose, default branch, README, releases, packages, issues, pull requests, and existing automation should be documented from available evidence. Counts and statuses must be updated only when verified.

## Project boundaries

These project identities must remain distinct during the audit and planning process:

| Project | Purpose |
|---|---|
| **FM Commerce** | Digital products, software, tools, creator resources, and digital services. It is not a physical-goods marketplace. |
| **FM Gifts & Luxury Watches** | Separate physical-goods gift and luxury-watch storefront. |
| **FM Market** | Separate FM marketplace project. |
| **FM B2B Market** | Separate business-to-business marketplace project. |
| **Fm-computer** | Separate computer-related project. |
| **FM AI Games** | Game-focused project/account under fmaigames. |
| **HidayatTube AI** | Separate project/account under hidayattubeofficial-ai. |
| **DroidRunner / FM Droid** | Android-based runner and app work, including the fmmustaqeem/DroidRunner repository. |

A shared FM ecosystem does not mean these products should be merged into one indistinguishable product. Any future control panel or integration must preserve separate project identities, repositories, ownership, and permissions.

## Known project notes

### FM Commerce

- Live site: [fm-tech.byethost15.com](https://fm-tech.byethost15.com)
- Main repository: [fm-commerce-platform](https://github.com/fmmustaqeem/fm-commerce-platform)
- The platform is for digital goods and services.
- Large video files should be hosted externally (YouTube is the preferred option); the website should use links or embeds rather than storing large video files on the free host.
- The site's language direction is English-first, with optional Urdu support.
- Do not confuse FM Commerce with FM Gifts & Luxury Watches or the separate FM Market projects.

### FM Gifts & Luxury Watches

- Storefront: [giftsandwatch.byethost18.com](https://giftsandwatch.byethost18.com)
- Repository: [fm-gifts-luxury-watches](https://github.com/fmmustaqeem/fm-gifts-luxury-watches)
- This is a separate physical-products storefront, not the FM Commerce digital marketplace.

### DroidRunner / FM Droid

- Target repository: [fmmustaqeem/DroidRunner](https://github.com/fmmustaqeem/DroidRunner)
- The work includes an Android runner environment and an FM Droid app build.
- The documented device/testing context includes a ZTE Z2352N running Android 13 (API 33) with a Unisoc T820 platform.
- Earlier P0 testing was reported as successful; retain exact run links and logs when adding a formal test record.
- Do not assume a build is released or deployed unless a release or deployment is verified.

## Audit rules

1. **Read-only:** inspect and document; do not edit repositories during the audit.
2. **No GitHub Actions:** do not trigger, rerun, or add Actions workflows for this audit.
3. **No spending:** prefer free and open-source approaches; do not introduce paid services without explicit approval.
4. **No unapproved changes:** no commits, branches, pull requests, merges, deployments, secrets, settings, or configuration changes during the audit.
5. **Evidence first:** distinguish verified facts from user-provided notes, assumptions, and items still requiring verification.
6. **Keep boundaries:** do not combine separate accounts or projects merely because they share the FM name.
7. **No background monitoring:** this is a one-time, consolidated review unless monitoring is explicitly requested again.

## Audit status

- [x] Master repository created.
- [x] Initial repository details recorded: public repository, main branch, one initial commit, and README as the only file shown in the supplied repository snapshot.
- [ ] Complete read-only inventory of all 33 repositories across the four accounts.
- [ ] Record repository-level findings and outstanding risks.
- [ ] Produce the consolidated audit report.
- [ ] Propose a future architecture and integration plan for review.
- [ ] Obtain explicit approval before any implementation or repository mutation.

## Future direction

After the inventory is complete, this repository can hold the approved FM Master Plan: a documented architecture for a unified overview or control plane that connects the relevant projects without erasing their independent identities. No integration or migration should begin until the audit findings and proposed plan have been reviewed and explicitly approved.

## Repository information

- Repository: [fmmustaqeem/Master](https://github.com/fmmustaqeem/Master)
- Visibility: Public
- Default branch shown in the supplied repository snapshot: main
- Initial commit shown in the supplied snapshot: 6dc018daae66b2d7b7189ea7bc239eaf4eaa241e
- Current purpose: FM ecosystem documentation and master planning

---

*This README is a working record. Update it as repository facts are verified; do not present pending audit items as completed work.*


## Verified AI provider inventory — 20 December 2026

The current 35-repository AI/provider review is maintained in [FM Home — AI Ecosystem Inventory](https://github.com/fmmustaqeem/fm-home/blob/feat/four-account-ai-team-dispatcher-plan/docs/AI-ECOSYSTEM-INVENTORY-2026-12-20.md). It records the 16/10/5/3/1 repository split, distinguishes the four named cloud providers (OpenAI, DeepSeek, Gemini and OpenRouter) from Qwen models routed through OpenRouter, and documents local Ollama/Hidayat LLM and Piper/eSpeak projects. Provider code is not proof of a configured key or live connection. Mujtaba remains a separate owner.

## FM AI Engineering Master Audit 2027 — Upgradeable Roadmap

**Purpose:** Maintain a staged, evidence-based upgrade plan for the FM AI ecosystem across its existing repositories. This roadmap is additive: it does not replace working components, require a single framework, or authorize implementation by itself.

### Architecture principles

- **Provider-neutral:** keep model providers behind adapters so providers and models can be added, replaced, or routed without rewriting agent logic.
- **Local-first and cost-controlled:** prefer existing local runtimes and free/open-source components; no paid API, hosted database, cloud compute, or subscription is introduced without explicit approval.
- **Additive upgrades:** preserve working APIs, projects, user data, and existing functionality. Use compatibility layers and migrations only when separately reviewed.
- **Evidence-based status:** mark a capability PASS only with a reproducible test, log, commit, or live integration result. Source code or a configuration example alone does not prove a live connection.
- **Least privilege:** tools start read-only. Writes, external actions, credentials, deployments, transfers, and sensitive data access require scoped authorization and human approval where applicable.
- **Project separation:** FM Home, Fm-computer, DroidRunner, FM Commerce, FM Gifts & Luxury Watches, FM Market, and other projects retain their own repositories, identities, credentials, and permissions. Mujtaba's projects remain separate.

### Upgrade roadmap

| Stage | Capability | Upgrade path | Acceptance evidence |
|---|---|---|---|
| 0 — Baseline | Master audit and inventory | Record repository, branch/commit, existing capability, dependencies, risks, owner, and next action for each in-scope project. | Dated inventory with source links and explicit VERIFIED / PARTIAL / UNVERIFIED status. |
| 1 — Model providers | Provider adapters and model routing | Standardize provider contracts, model capability metadata, timeout/retry policy, credential isolation, and fallback routing. Add or replace providers independently. | Local mock tests plus a successful, explicitly authorized provider smoke test; secrets never appear in source or logs. |
| 2 — AI application core | FM AI Center and orchestration | Keep task intake, routing, task queue, specialist registry, and result contracts modular. Add specialists without changing existing task interfaces. | Contract tests, routing tests, queue lifecycle tests, and a recorded end-to-end task result. |
| 3 — Memory and RAG | Conversational memory and knowledge retrieval | Build on the existing Fm-computer local RAG baseline. Keep ingestion, chunking, embeddings, retrieval, citations, and storage behind replaceable interfaces. Evaluate a dedicated vector database only when scale or measured retrieval quality justifies it. | Repeatable retrieval tests against a fixed source set; source-grounded answers, access isolation, deletion behavior, and latency recorded. |
| 4 — MCP and tools | Authenticated tool interoperability | Implement MCP client/server boundaries with explicit tool schemas, identity, scoped permissions, approval gates, audit events, and per-project endpoints. | Authenticated read-only round trip first; denied unauthorized calls; separately approved write-path tests; no cross-project credential reuse. |
| 5 — Agent workflows | Single-agent and multi-agent execution | Add collaboration, delegation, and specialist hand-offs only where they improve measured task outcomes. Preserve deterministic workflow paths and human checkpoints for consequential actions. | Scenario tests, bounded tool permissions, traceable hand-offs, failure recovery, and human-approval evidence. |
| 6 — Prompt quality and observability | Prompt evaluation, tracing, and regression checks | Version prompts and task templates; add golden datasets, quality/safety checks, structured traces, cost/latency tracking, and redaction. | Baseline evaluation report and regression results before changing production prompts or routing. |
| 7 — Runtime integration | Local devices and execution workers | Integrate DroidRunner and FM Home through authenticated, narrowly scoped worker contracts. Keep the control-plane supervisor lifecycle independent from the GitHub Actions runner lifecycle. | Local device health and authenticated read-only round trip; lifecycle/recovery tests; execution remains disabled until separately approved. |
| 8 — Production readiness | Security, reliability, and release governance | Add threat review, dependency review, backup/restore, rate limits, retention controls, monitoring, incident procedures, and release gates. | Security checklist, restore test, failure-mode tests, audit-log review, and explicit release approval. |

### Reference technology categories

These are interchangeable options, not mandatory dependencies:

- **Model providers:** OpenAI, Anthropic Claude, Google Gemini, Meta Llama, Mistral, xAI Grok, DeepSeek, Cohere, AI21, and locally hosted models such as Qwen through an approved runtime/provider route.
- **Agent orchestration:** existing FM AI task/dispatcher components first; frameworks such as LangGraph, AutoGen, CrewAI, or Semantic Kernel may be evaluated independently against concrete requirements.
- **Application and retrieval frameworks:** direct provider APIs or existing FM interfaces first; LangChain, LlamaIndex, Haystack, DSPy, and Guardrails may be evaluated only where they add measurable value.
- **Vector and search storage:** retain the current local retrieval baseline while evaluating FAISS, Chroma, Qdrant, Milvus, Weaviate, or another store against data size, filtering, backup, and device constraints.
- **Prompt evaluation and tracing:** use versioned prompts and reproducible local tests first; Promptfoo, Langfuse, or equivalent tools are optional candidates.
- **Workflow builders:** n8n, Flowise, and Langflow are optional operator interfaces, not replacements for the secured FM control plane.

### Cross-project ownership map

| Repository / project | Primary responsibility in this roadmap |
|---|---|
| [fm-home](https://github.com/fmmustaqeem/fm-home) | Governance, authorization, control-plane records, task coordination, and approved integration contracts. |
| [Fm-computer](https://github.com/fmmustaqeem/Fm-computer) | Local AI runtime, knowledge ingestion, RAG, and retrieval evaluation. |
| [DroidRunner](https://github.com/fmmustaqeem/DroidRunner) | Android-side runtime and device execution integration, subject to explicit authorization. |
| [Runner_Manager](https://github.com/fmmustaqeem/Runner_Manager) | Separate runner management workstream; remains on hold unless explicitly reopened. |
| [AI-Cinema-Engine-](https://github.com/fmmustaqeem/AI-Cinema-Engine-) | Independent media-generation product; consume approved AI services without merging its product identity into the control plane. |
| [FM Commerce](https://github.com/fmmustaqeem/fm-commerce-platform) | Independent commerce product; any future MCP integration must use its own authenticated connector and project credentials. |

### Governance and execution gates

1. This roadmap is a planning record, not permission to modify every listed repository.
2. Start with read-only inspection and record the exact branch and commit before each project change.
3. Complete existing approved backlog work before opening unrelated implementation work.
4. Do not trigger GitHub Actions, use Codespaces, incur paid usage, or deploy as part of this roadmap without explicit authorization. Prefer local DroidRunner testing where suitable.
5. Never copy ChatGPT account credentials, personal ChatGPT memory, provider secrets, customer data, or project credentials into another project's source or configuration.
6. Keep FM Commerce and FM Gifts & Luxury Watches separate; never reuse one project's endpoint, credentials, or data in the other.
7. Every implementation stage must have a rollback/compatibility plan, tests, evidence, and a clear owner before it is considered complete.
8. Stage status remains **PLANNED / PARTIAL / UNVERIFIED** until current repository evidence supports a stronger claim.

### Progress record template

For each future audit update, record:

- Date and audit scope
- Repository and file/component
- Branch and commit SHA
- Capability and current status
- Evidence (test command/result, log, or source link)
- Gaps, risks, and dependencies
- Next smallest safe action
- Owner and acceptance criteria

**Current roadmap status:** documented for staged planning; implementation status must be verified repository by repository. No code, configuration, provider credential, deployment, or runtime behavior is changed by this roadmap entry.
