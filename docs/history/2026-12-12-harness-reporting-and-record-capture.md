---
id: HIST-20261212-HARNESS-REPORTING-CAPTURE
type: history
status: accepted
owner: Dev AI
supersedes: []
---

# 하네스의 보고 표현·실행 판단·기록 체계 검토

2026-12-12 기술 검토 이력. `accepted`는 이력의 보존 승인을 뜻하며, 기술 선택이나 설계 계약의 발효 또는 구현 완료를 뜻하지 않는다.

## 문제와 관찰

- 보고의 정확성뿐 아니라 정보 구조와 표현 선택이 이해도에 영향을 준다.
- 작업 프롬프트의 사전 검토와 실제 실행 주체 선택을 혼동하면 지원되는 도구로 직접 처리 가능한 업무도 불필요하게 위임될 수 있다.
- 로컬 실행 환경의 Hook은 외부 채팅 환경에서 자동 적용되지 않는다. 기록 여부와 실제 저장 결과를 별도로 확인해야 한다.

## 재사용할 기술 원칙

- 기존 F1과 소통 규격의 사실·수치·상태·근거·승인 경계를 보존한다. 내용에 따라 텍스트, 표, 트리, 카드, 구조도 등 표현 유형을 선택하며 미지원 환경에는 텍스트 대체 형식을 제공한다.
- UI 데이터의 구조화된 원본과 표시/내보내기 결과를 분리하는 방향을 검토한다. A2UI, json-render 등은 비교 후보이며 실제 라이브러리 선택·렌더링·내보내기 실험은 미실행이다.
- 현재 환경에서 지원되는 실행 능력과 권한을 확인하고 업무에 적합한 실행 주체를 선택한다. 독립 검수 및 Writer 경계를 유지한다. Prompt Preflight가 위임을 강제하지 않는다.
- 의미적 판단과 작성은 AI Host, 결정 가능한 계약 검사는 공통 Core에 둔다. 로컬 Hook과 서버 관리 경로 Guard가 공통 검증을 재사용할 수 있다. 외부 Host의 모든 대화나 다른 도구의 호출을 MCP만으로 강제할 수 있다고 가정하지 않는다.
- 필수 권한 및 안전 계약과 사용자 선택 가능한 선호를 분리한다. 실제 지원 여부와 정책 실효를 구분한다.
- 장기 기록은 사실·제안·확정 결정·업무를 구분하고 승인된 기록 경로의 권한·대상·중복·버전과 실제 저장 결과를 검증한다. 원문 대화 전체, 개인 정책, 민감 정보는 공개 기록에서 제외한다.

## 기존 계약과 관계

- [ADR-0008](https://github.com/ranikun-labs/shared-ai-architecture/blob/main/docs/adr/ADR-0008-docs-repo-orchestration.md): Spec/ADR/Decision/History 구분.
- [ADR-0009](https://github.com/ranikun-labs/shared-ai-architecture/blob/main/docs/adr/ADR-0009-context-resolver.md): 유효 문서 선별 및 검토 이력의 별도 취급.
- [공통 소통 규격](https://github.com/ranikun-labs/oh-my-ai/blob/master/docs/harness/communication-spec.md), [Senior Skill](https://github.com/ranikun-labs/oh-my-ai/blob/master/skills/senior/SKILL.md), [project-context](https://github.com/ranikun-labs/oh-my-ai/blob/master/skills/project-context/SKILL.md).

## 검증 한계

이번 검토는 기술 학습을 기록하는 작업이다. 코드·Hook·Runtime·실제 호스트별 통합·시각화 PoC·성능 실측은 NOT_RUN. 기존 계약 변경, 라이브러리 채택 또는 정책 기본값 확정을 의미하지 않는다.
