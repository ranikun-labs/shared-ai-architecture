# ADR-0008 — docs 레포·코드 레포·Jira 연결을 Dev AI 하네스가 오케스트레이션

| 항목 | 값 |
| --- | --- |
| status | Accepted |
| predecessor | [ADR-0007](ADR-0007-current-openai-gpt-provider-target.md) (주제 무관, 번호 순서만) |
| ADR namespace | shared-ai-architecture 로컬 (`ADR-000N`) |
| decision posture | 승인됨 2026-12-07 (Owner). 구현·문서 이동은 별도 작업(§7 RPL-270~273) |
| scope | 모든 제품의 설계 문서(docs 레포)·코드 레포·Jira·Owner 결정 동기화 방식 |
| Jira | 상위 RPL-268, 이 작업 RPL-275 |

---

## 1. Status

**Accepted.** 승인일 2026-12-07, 승인자 Owner (이 세션 질문 박스 명시 승인, 결정 "ADR-0008 승인 반영").

이 ADR은 채택된 방향만 정한다. 승인 범위는 ADR 채택이며, 제품별 위치 확정(§3.2 "후보")은 포함하지 않는다.
코드 구현, 기존 문서 이동, 레포 이름 변경은 하지 않는다.
구현은 §7 순서로 별도 작업에서 진행한다.

## 2. Context

결론: 규칙이 문서에 없으면 지켜지지 않는다. 지금은 설계 문서·코드·Jira·Owner 결정이 따로 움직인다.

- 설계 문서(docs 레포), 코드 레포, Jira, Owner 결정이 서로 동기화되지 않는다.
- 계약이 코드에서 먼저 바뀌고 spec은 나중에 따라가거나 안 따라간다.
- Owner 결정이 대화·Jira 댓글에만 남아 다음 세션이 찾지 못한다.
- 실제 사례: "AI는 새 세션을 직접 만들지 않는다"는 규칙이 어디에도 없었다.
  오히려 반대 문장이 oh-my-ai `docs/harness/communication-spec.md` §3과
  `skills/cloud-local-session-bridge`에 있었다.
- 제품마다 docs 레포 구조가 다르다(`adr/`, `decisions/`, `decision-log.md` 등 혼재).

목표: Dev AI 하네스(oh-my-ai)가 모든 제품에 같은 방식으로 docs↔코드↔Jira 연결을
지침(상시 규칙)과 훅(자동 검사)으로 오케스트레이션한다.

## 3. Decision

하네스에 5개 부품을 둔다.

### 3.1 연결표 (코드 레포 ↔ docs 레포)

- 위치: oh-my-ai 설정 파일 1개.
- 확정 표시가 없는 짝은 **후보**다. 확정은 구현 단계에서 Owner가 한다.

| 코드 레포 | docs 레포 (후보) |
| --- | --- |
| finance-harness-fe / finance-harness-be | finance-harness-architecture |
| carelog-fe / carelog-be | carelog-architecture |
| platform-* | harness-foundation-docs |
| AI 공통 (oh-my-ai, Shared AI) | shared-ai-architecture (확정. 개정 2026-12-22, RPL-294 · 결정 기록: `docs/decisions/README.md` 2026-12-22 줄) |

- 연결표가 낡아 다른 제품의 정본을 가리킬 수 있다. 매핑이 의심되면 docs 갱신을 보류하고 Owner에게 확인한다.

### 3.2 docs 레포 4칸 표준

| 칸 | 내용 | 갱신 규칙 |
| --- | --- | --- |
| 정본 | 현재 유효한 설계·계약 | 제자리 갱신 |
| `adr/` | 설계 결정 | 확정 후 본문 불변. 바꿀 땐 새 ADR + 기존은 Superseded |
| `decisions/` | Owner 의사결정 로그(날짜·결정·근거 링크·Jira 키) | 추가만 |
| `history/` | 폐기안·조사 | 추가만 |

- README 첫 줄: "이 레포는 ○○의 정본 spec이다."
- 기존 관례 우선. `adr/` 이름 유지. harness-foundation-docs의 `decisions/`,
  finance의 `decision-log.md`는 그대로 활용한다.
- 레포 이름은 바꾸지 않는다.

기존 기록 형식이 제품마다 다르다.
harness-foundation-docs `docs/decisions/`는 Owner 외 결정도 담는다.
finance-harness-architecture `decision-log.md`는 사실상 ADR 목록이다.
그래서 제품별 위치를 표로 지정한다. 모두 **후보**이고, 확정은 구현 단계에서 Owner가 한다.

| docs 레포 | Owner 결정 기록 위치 (후보) | 훅 검사 경로 (후보) |
| --- | --- | --- |
| harness-foundation-docs | `docs/decisions/` (Owner 결정 항목 구분 필요) | `docs/adr/`, `docs/decisions/` |
| finance-harness-architecture | `decisions/` 신설 (RPL-271) | `adr/`, `decisions/`, `decision-log.md` |
| carelog-architecture | `decisions/` 신설 | `adr/`, `decisions/` |
| shared-ai-architecture | `docs/decisions/` 신설 | `docs/adr/`, `docs/decisions/` |

- finance `decision-log.md`는 이름이 달라도 검사 경로에 넣어 빠지지 않게 한다.

### 3.3 지침 (oh-my-ai `instructions/harness.md`)

- 계약 변경은 spec 먼저, 코드는 그 다음.
- Owner 결정은 확정 즉시 `decisions/`에 기록한다. Jira에는 링크만 둔다.
- AI는 새 세션을 직접 만들지 않는다. 프롬프트·붙일 레포·모델을 Owner에게 준다.
  - 예외: Owner가 명시 요청했고 대상이 단일 레포일 때.
- 계약 변경·결정 발생·PR 생성 시 "어디에 무엇을 적는지"도 지침에 둔다.
  절차가 길어지면 그때 플레이북으로 뺀다. 지금은 별도 스킬을 만들지 않는다.

### 3.4 훅/CI

| 대상 | 검사 | 강도 |
| --- | --- | --- |
| 코드 PR 본문 | `Spec: <링크> \| 영향 없음` + Jira 키 | 2주 경고 → Owner 결정으로 차단 전환 |
| docs PR의 `adr/`·`decisions/` 항목 | Jira 키 | 경고 |
| `create_session` 호출 | 새 세션 생성 경고 | 경고만. Owner 의도를 훅이 판정할 수 없으므로 차단하지 않음 |

### 3.5 결정 누락 점검

- 새 스킬을 만들지 않는다.
- 기존 `project-context` CONTEXT CHECKPOINT를 확장한다.
- 세션 끝에 `decisions/`에 기록되지 않은 Owner 결정 목록을 보여준다.

## 4. 기존 장치와의 경계 (중복 방지)

| 기존 장치 | 역할 | 이 ADR과의 관계 |
| --- | --- | --- |
| `project-context` (`docs/context/`) | 세션 맥락 | 결정 원문은 docs 레포에 한 번만 적는다. context 결정 로그 행에는 링크만 둔다 |
| 문서 산출물 추적 정책 | 내부 계획·가격 문서 공개 레포 금지 | 유지. `history/`에는 검토 완료분만 |
| Jira-first 훅 (`scripts/prompt-routing-hook.mjs`) | 착수 전 이슈 확인 | 겹치지 않음. 이 ADR은 PR·결정 기록 시점 |

- 후속 구현: oh-my-ai `skills/project-context/SKILL.md`는 지금 context 결정 로그에 결정 행을 추가하라고 지시한다. 이 스킬을 "원문은 docs 레포, context에는 링크" 규칙에 맞게 고친다. 지금은 수정하지 않는다.

## 5. Alternatives

- **문서만 정리하고 하네스는 그대로**: 규칙이 다시 문서 밖으로 샌다. 버림.
- **처음부터 차단 훅**: 오경고 비용을 모른 채 작업을 막는다. 경고로 시작.
- **결정 누락 전용 새 스킬**: project-context와 겹친다. 기존 체크포인트 확장.
- **별도 `spec-sync` 플레이북 스킬**: 지금은 지침 몇 줄로 충분하다. 지침(§3.3)에 합침.

## 6. Consequences

### 좋아지는 점
- 계약·결정의 위치가 제품마다 같아진다.
- 다음 세션이 결정을 `decisions/`에서 찾는다.

### 숨은 비용
- 연결표 유지 비용: 레포가 생기거나 바뀔 때마다 갱신해야 한다.
- 훅 오경고: 문서 영향이 없는 PR에도 `Spec:` 줄을 요구한다.
- `decisions/` 기록 부담: 결정마다 한 줄씩 추가 작업이 생긴다.

### 한계
- 결정 누락은 완전 자동 감지가 불가능하다.
- 대화·Jira에만 남은 결정은 체크포인트(§3.5) 표시에 의존한다.
- 형식 검사는 잘못된 링크나 관성적인 "영향 없음"도 통과시킨다. 링크 적합성과 예외 사유는 PR 리뷰에서 확인한다.

### 롤백
- 훅은 경고 전용으로 시작하므로 훅 제거로 원복된다.
- 지침·스킬은 해당 PR revert로 되돌린다. docs 레포 폴더는 추가만 하므로 데이터 손실이 없다.

## 7. 실행 순서

1. 이 ADR 승인.
2. oh-my-ai 구현: RPL-272(PR 검사 훅), RPL-273(지침, project-context 스킬 링크 규칙 정리 포함).
3. finance-harness-architecture 시범: RPL-270(현행화), RPL-271(4칸 폴더).

## 8. Owner 결정 대기

- 연결표(§3.1) 짝과 제품별 결정 기록 위치·훅 검사 경로(§3.2) 확정.
- 코드 PR 검사의 경고 → 차단 전환 시점.
- 다른 docs 레포로 확산하는 순서.
