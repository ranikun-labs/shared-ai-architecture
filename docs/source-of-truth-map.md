# Source-of-Truth Map

| 항목 | 값 |
| --- | --- |
| status | draft (RPL-97 Foundation) |
| owner | shared-ai-architecture |
| purpose | Shared AI 관련 개념별 canonical owner를 고정하고, 기존 결정과의 충돌을 분류 |

---

## 1. Purpose

Shared AI 설계가 상위 canonical source의 기존 결정을 조용히 재해석·덮어쓰지 않도록,
개념별 **canonical owner**와 **충돌 상태**를 명시한다. 이 문서는 판정만 하고, 실제 규칙
원문은 각 owner repository가 소유한다.

## 2. Canonical source reality (RPL-97 preflight, fresh 확인)

| Repository | Canonical branch | 이번 preflight에서 읽은 SHA | 참고 |
| --- | --- | --- | --- |
| `harness-foundation-docs` | `main` | `origin/main` = `69fceb26` | local checkout은 `docs/RPL-72-g1-runtime-authority`(`449c0232`)였고 read 대상 파일 tree는 origin/main과 동일 |
| `carelog-architecture` | `main` | `6b581dd3` (local=remote 정렬) | clean |
| `finance-harness-docs` | `main` | `origin/main` = `53269776` | local checkout은 `docs/service-policy-foundation`(`0cbed02b`, 20 ahead/4 behind); read한 00-core lens/routing/knowledge 파일 tree는 origin/main과 동일 |
| `shared-ai-architecture` | `main` | bootstrap 이전 empty remote (ls-remote 무결과) | 이번 세션에서 root commit 생성 |

> SHA는 재현 anchor이며 영구 business invariant가 아니다. finance/foundation의 feature branch는
> 이번 작업의 canonical source가 아니다 — canonical은 각 repo의 `main`이다.

위 §2는 RPL-97 preflight 당시의 historical snapshot이다. 현재 Repository와 implementation
상태는 아래 current projection에서 별도로 판정한다.

## 2.1 Current implementation projection

이 section은 이 Repository의 **primary current implementation/status projection owner**다.
Accepted ADR의 decision body를 재작성하지 않으며, architecture authority와 mutable
implementation evidence를 분리한다. 다른 Shared AI 문서는 이 section을 참조하고, 동일한
PR/SHA/gate/smoke package를 복제하지 않는다.

**제안 개정 (2026-12-22, Foundation ADR-0029가 발효되기 전에는 효력이 없다).** 발효되면 이 문서의
same-JVM 표기는 "같은 `platform-core:app` 산출물"로 읽고, 그 산출물을 Identity·Shared AI·만료 회수
실행 단위로 나눠 배포할 수 있다([ADR-0005](adr/ADR-0005-runtime-placement-platform-core-modular-monolith-boundary.md) §18).
논리 모듈 위치와 독립 산출물·저장소 추출 조건은 바뀌지 않는다. 발효 전의 현행은 same-JVM이다.

| Classification | Current projection | Authority / evidence |
| --- | --- | --- |
| `CANONICAL` | Shared AI ownership, provider-neutral boundary, Phase 1 `platform-core` same-JVM placement와 OpenAI/GPT target | Accepted ADR-0001~0007 및 Foundation ADR-0015/0018. 이 Repository의 `main`을 canonical documentation branch로 해석하며, 자체 current-main SHA는 고정하지 않는다. 실행 단위 분리 개정(ADR-0005 §18·ADR-0006 §21)은 제안 상태이며 이 행을 아직 바꾸지 않는다(위 "제안 개정"). |
| `DOCUMENTED_DRAFT` | Shared AI user-facing scope와 adoption boundary | 이 section과 상위 Product roadmap의 projection. Public support promise나 Product release가 아니다. |
| `IMPLEMENTED` | RPL-107 OpenAI synchronous Slice A: neutral `ModelGateway` 뒤의 bounded synchronous provider execution | `ranikun-labs/platform-services` `main`의 PR #16 merge와 아래 external implementation evidence |
| `DEFERRED` | Streaming Slice B, Gemini, routing/fallback, exact GPT default/alias, embeddings/reranker, independent process, Python/Pydantic/Agent runtime (not implemented) | Provider/runtime evolution과 broader capability에 대한 accepted boundary. |
| `MISSING` | Product consumer integration, Finance/Carelog user-facing AI feature, public Product route, runtime support, deployment와 release evidence | RPL-107 Slice A는 Product consumer 또는 user-facing release를 포함하지 않는다. |
| `OUT_OF_SCOPE_OTHER_PRODUCT` | Product Prompt, Workflow/Skill semantics, Domain Policy, Tool/Retriever selection semantics, Product semantic validation/business effects와 Character Chat | 각 Product/Domain의 canonical ownership. Shared AI는 generic execution mechanics와 enforcement boundary만 소유한다. |

RPL-107 synchronous OpenAI Slice A는 첫 실제 synchronous OpenAI model execution capability에
대한 `IMPLEMENTED` evidence다. Exact GPT model은 runtime configuration으로 남고,
`gpt-5.4-mini`는 아래 live smoke evidence이지 영구 architecture mandate가 아니다.
Product integration과 Finance/Carelog user-facing feature는 구현되지 않았다.

External implementation evidence:

```text
platform-services PR #16
reviewed head: 0e6d20f356502361248ed205ebcb206789b3dd38
merge commit: b9cae7967182b0776a2dc64023009f5d96cfc8d4

RPL107_OPENAI_SLICEA_DELTA_REVIEW_PASS
LIVE_OPENAI_SMOKE_PASS
RPL107_OPENAI_SLICEA_FINAL_MERGE_GATE_PASS
RPL107_OPENAI_SLICEA_MERGED

live smoke: gpt-5.4-mini, one real synchronous invocation, PASS
```

이 exact SHA pin은 외부 implementation evidence에만 적용한다. 이 Repository 자신의
current `main`은 merge 시점에 달라질 수 있으므로 current projection에서 exact SHA로
self-pin하지 않는다.

## 3. Existing decision inventory (영역별)

### Platform-owned (`harness-foundation-docs`)

```text
- "AI Runtime Server"는 목표 Deployment Unit 중 하나 (ADR-0013, boundaries §9)
- Shared AI ↔ Product 책임 경계 (ADR-0015 §7.4): 아래 §4 표의 근거
- AI Token Streaming = SSE, flow: Shared AI → Product → Gateway → Client (ADR-0015 §7.5)
- 비동기 AI Job = NATS JetStream, 첫 use case 발생 후 도입 (ADR-0015 §7.6, deferred)
- 내부 통신 기본값 HTTP/JSON, 내부 호출은 Gateway 우회 안 함 (ADR-0015 §7.1)
- 각 Service가 자기 DB 소유, cross-service DB 직접 접근·FK·JOIN 금지 (ADR-0015 §7.8)
- ai_runtime_db = AI Runtime Server 소유 논리 DB (boundaries §10.1)
- 이전 Foundation은 Shared AI를 platform-services 밖 future independent Python Runtime으로
  기술했다(boundaries §13.3). ADR-0005 / Foundation ADR-0018의 2026-08-26 coordinated
  acceptance는 이 placement assumption만 partial supersede했다. Phase 1 selected placement는
  `platform-core` same-JVM logical module이며 independent runtime은 evidence-triggered extraction option이다.
  실행 단위 분리는 제안 상태다(§2.1 "제안 개정").
- Shared AI neutral foundation은 `platform-services`의 RPL-106으로 canonical하게 존재한다.
  이 repository는 계속 documentation-only owner다. RPL-103 Stage B owner decision은
  [ADR-0006](adr/ADR-0006-runtime-technology-framework-dependency-boundary.md)에 accepted/effective
  상태로 기록됐고, Shared AI=Kotlin/JVM, Spring AI=adapter/integration library, no Phase 1
  Python worker다. PR #7은 canonical `shared-ai-architecture` `main`에 merge됐다.
- 현재 첫 production model-inference provider target은 OpenAI API / GPT family이며
  [ADR-0007](adr/ADR-0007-current-openai-gpt-provider-target.md)가 provider-neutral boundary와
  함께 기록한다. Exact GPT model, embeddings와 reranker는 deferred다.
- Candidate before promotion, Cloud/AI 결과는 자동 Truth 아님 (master §6.4~6.5)
```

### Carelog-owned (`carelog-architecture`)

```text
- Workspace / Product Membership / Customer ownership / CustomerEvent 의미·시간 불변식
- Product authorization, cross-workspace 금지
- identityUserId는 weak reference (Identity DB 직접 접근·물리 FK 금지)
- CRM Customer != Identity User
- Shared AI provider/model/DTO는 이 identity contract 밖 = Deferred
```

### Finance-owned (`finance-harness-docs`)

```text
- Lens semantics / 본문 / catalog / lens_tier / trigger
- PolicyGuard 규칙(intent 12종, guard action 7종) 원문
- Routing Contract (Input Guard → intent → action → lens/redirect → template → validator)
- Output Validator 규칙, Prompt Template 원문
- Market Data Grounding, Professional Standards, Human Review Protocol
- Knowledge Artifact 저장 결정: Markdown authoring SoT + WAS private resource,
  MVP에서 PostgreSQL 미도입 (knowledge-storage-decision)
- Lens activation gate / runtime_loadable / routable / fixture_refs 의미
```

### Shared-AI execution mechanisms (RPL-97 + accepted follow-ups)

```text
- Model Gateway (provider adapter, key, alias, timeout/retry, rate limit, usage/cost, trace)
  제안(ADR-0001 §5 개정 주석): 자동 재시도·fallback 0회, cost는 토큰 측정·전달까지. 단가·원가 기록은 Commerce
- Tool orchestration 실행 계약 (Product Tool/API adapter 호출 규약)
- Retriever 실행 계약 + tenant-scoped RAG substrate
- Skill/Lens 실행 계약 (interface/mechanism만; 정의·semantics는 Product/Finance)
- Evidence / Provenance envelope
- Tenant scope 전파
- LLM reasoning과 runtime/mechanical enforcement의 실행 경계
```

## 4. Ownership / conflict matrix

| Concept | Existing owner | Proposed owner | Conflict | Action |
| --- | --- | --- | --- | --- |
| Provider 실행·key·model alias·timeout·rate limit·usage·trace | Shared AI (ADR-0015 §7.4) | Shared AI | No | Keep |
| Current model-inference provider target | Shared AI (ADR-0015 §7.4) | Shared AI — OpenAI API / GPT family for current target | Resolved | **RESOLVED — [ADR-0007](adr/ADR-0007-current-openai-gpt-provider-target.md)** (first concrete Spring AI model adapter; provider-neutral contract 유지; permanent/exclusive choice 아님) |
| LLM output trust와 runtime enforcement | Product Prompt/Workflow/Policy semantics | Shared AI — untrusted output 처리, mechanical validation, capability/side-effect gate, execution state, outcome/trace | No | **DOCUMENTED — [execution-model](execution-model.md) §3~§8** (Prompt says X ≠ System guarantees X; structured shape ≠ semantic correctness) |
| AI Token Streaming transport (SSE) | Platform (ADR-0015 §7.5) | Platform 유지, Shared AI는 기술 구현 | No | Preserve |
| 제품별 System Prompt / Workflow / Domain Policy | Product (ADR-0015 §7.4) | Product | No | Preserve |
| Finance Lens **semantics** | Finance | Finance | No | Keep |
| Finance PolicyGuard / Output Validator / Routing **규칙** | Finance | Finance | No | Keep |
| Lens/Skill **실행 계약**(interface) | Finance 자체 runtime contract 보유; Platform은 "공통 AI Orchestration"을 candidate로만 인정 | Shared AI (실행 mechanism) | Resolved | **RESOLVED — [ADR-0001](adr/ADR-0001-skill-lens-workflow-execution-ownership.md)** (실행 mechanism=Shared AI, 정의·선택·검증=Product/Domain; Finance는 병존+opt-in) |
| Retriever / RAG · Embedding · Index projection | Platform이 candidate로만 인정 (ADR-0015 §10 follow-up) | Product/Domain=semantic SoT·admission·selection, Shared AI=projection lifecycle·retrieval execution | Resolved | **RESOLVED — [ADR-0003](adr/ADR-0003-retrieval-knowledge-runtime-ownership-lifecycle.md)**; Phase 1 persistence baseline=PostgreSQL+pgvector(+필요 시 FTS), Spring AI VectorStore=adapter ([accepted ADR-0006](adr/ADR-0006-runtime-technology-framework-dependency-boundary.md); exact embedding/reranker는 deferred) |
| Finance **Knowledge Artifact** 저장(Lens/PolicyGuard 문서) | Finance (Markdown+WAS, no DB) | Finance 유지 | No | Preserve — RAG corpus와 구분 |
| Product structured 사실(미납·예약·통증 score·journal metadata) | Product Backend / DB | Product (Shared AI는 Tool로 소비) | No | Preserve — direct DB 금지 |
| Evidence contract | Finance evidence/grounding semantics, Carelog Product/privacy semantics | Shared AI Core envelope + Product/Domain extension | Resolved | **RESOLVED — [ADR-0002](adr/ADR-0002-evidence-provenance-core-domain-boundary.md)** (공통 envelope·correlation만 Shared AI; admissibility·time·validation은 Product/Domain) |
| Tenant/identity context | Platform(Identity) + Product(authz) | Shared AI는 scope 전파만 | No | Preserve — Shared AI는 authz 판단 안 함 |
| Execution Context·API 경계·tenant/resource isolation | Platform 인증 + Product authorization; Shared AI 실행 계약 | Shared AI=context 계약·무결성 검증·격리 seam, Product=authority/query-time 판정 | Resolved | **RESOLVED — [ADR-0004](adr/ADR-0004-execution-context-api-tenant-isolation.md)** (identity≠authz, identifier≠authority, query-time authority, child scope 비확대, fail-closed; OD-5 부분·OD-7 security-boundary) |
| Product DB ownership | Product/Foundation | Product | No | Preserve |
| Shared AI Phase 1 physical placement | Platform (이전 assumption: 외부 independent runtime) | `platform-core` same-JVM logical module | Resolved by coordinated owners | **ACCEPTED — [ADR-0005](adr/ADR-0005-runtime-placement-platform-core-modular-monolith-boundary.md) + Foundation ADR-0018, effective 2026-08-26**. 같은 산출물의 실행 단위 분리(ADR-0005 §18 + Foundation ADR-0029)는 **PROPOSED**, 발효 전 |
| Shared AI Phase 1 runtime technology | Shared AI implementation owner; Platform-wide boundary 보존 | Kotlin/JVM core, Spring MVC host, Spring AI adapter, optional future Python worker | Accepted/effective 2026-08-26; canonical projection complete | **ACCEPTED — [ADR-0006](adr/ADR-0006-runtime-technology-framework-dependency-boundary.md)** (owner approval + `RPL103_STAGE_B_DELTA_REVIEW_PASS`, PR #7 merge); implementation과 deployment activation은 별도 |

충돌 분류 요약:

```text
NO_CONFLICT              : Provider 실행 경계, Prompt/Workflow/Policy=Product,
                          Lens semantics=Finance, Product SSOT direct-DB 금지,
                          tenant scope=전파만, LLM reasoning=untrusted output
RESOLVED (ADR-0001)     : Lens/Skill 실행 계약 소유(OD-1), Finance runtime contract 관계(OD-4)
RESOLVED (ADR-0002)     : Evidence core envelope vs Product/Domain extension 경계(OD-8)
RESOLVED (ADR-0003)     : Retriever/RAG execution·projection lifecycle 소유(OD-2/OD-6)
RESOLVED (ADR-0004)     : Execution Context·API 경계·tenant/resource isolation·query-time authority
                          (OD-5 부분: 신뢰/context 계약 WHAT; OD-7 security-boundary 부분)
RESOLVED (ADR-0005 / Foundation ADR-0018): Phase 1 placement — platform-core same-JVM logical module
PROPOSED (ADR-0005 §18 / Foundation ADR-0029): 같은 산출물의 실행 단위 분리 — 발효 전, 효력 없음
RESOLVED (ADR-0006)    : Phase 1 runtime technology — accepted/effective 2026-08-26; PR #7 canonical projection complete
RESOLVED (ADR-0007)    : Current model-inference target — OpenAI API / GPT family through provider-neutral contracts; exact GPT model, embeddings와 reranker deferred
NEEDS_OWNER_REPO_UPDATE : 없음
BLOCKING_CONFLICT       : 없음
```

## 5. 재해석 방지 규칙

1. 이 repo의 어떤 문서도 Finance Lens 판단 내용, Carelog business rule, Platform 통신/배포/데이터
   결정을 **복사하거나 재정의하지 않는다.** 필요하면 owner repo의 canonical path를 참조한다.
2. `NEEDS_ADR` 항목은 이 repo가 단독으로 확정하지 않는다. 독립 Architecture Review + 해당 owner repo
   합의로 ADR을 만든 뒤 확정한다.
3. 상위 canonical과 이 repo 문서가 충돌하면 상위 canonical이 이긴다
   (`ADR-0015` > boundaries/master > 이 repo).
4. Runtime Evolution policy는 [execution-model](execution-model.md)의 bounded default와
   enforcement boundary를 따른다. 이 policy가 Product/Domain semantics나 상위 Platform 결정을
   재정의하지 않는다.

## 6. Related canonical sources

- `harness-foundation-docs/docs/adr/ADR-0015-...` §7.1, §7.4~7.6, §7.8, §10
- `harness-foundation-docs/docs/adr/ADR-0013-...`
- `harness-foundation-docs/docs/architecture/repository-service-boundaries.md` §9, §10, §13.3
- `carelog-architecture/architecture/ownership-map.md`, `contracts/authenticated-carelog-context.md`
- `finance-harness-docs/00-core/0-d-knowledge-architecture/finance-knowledge-storage-decision.md`
- [execution-model](execution-model.md)
