---
id: DEC-0001
type: decision
status: proposed
owner: Shared AI
supersedes: []
---

# 디자인 시스템 규칙과 결정을 찾는 입구 (design system knowledge entry)

## 1. 목적과 현재 상태

- 디자인 작업을 시작하는 AI 세션이 "디자인 규칙과 결정을 어디서 찾는지"를 이 문서 하나로 알 수 있게 한다.
- 이 문서는 입구(안내)다. 규칙 내용을 복사하지 않는다. 규칙의 정본은 design-system 저장소에 있다.
- 상태: `proposed`. Owner 승인 기록이 아직 없다. 승인 전에는 이 문서를 확정된 결정으로 쓰지 않는다.
- 확인 기준: design-system `main` 커밋 `3f9723d16dbcb0440c9bf9a580b9e6995d6cf1fc`. 이 SHA 이후 규칙이 바뀌었으면 main을 다시 본다.

## 2. 디자인 시스템 (design system) 규칙 정본

공통 규칙의 정본은 공개 저장소 design-system의 `main` 브랜치 `docs/rules/`다.

- 먼저 읽을 파일: [AI_START_HERE.md](https://github.com/ranikun-labs/design-system/blob/main/AI_START_HERE.md) (읽는 순서 §2, 충돌 우선순위 §3)
- 규칙 목록과 등급: [docs/rules/README.md](https://github.com/ranikun-labs/design-system/blob/main/docs/rules/README.md)

역할별로 읽을 파일은 아래와 같다. 규칙 자체는 각 링크에서 읽는다.

| 무엇을 정하려는가 | 읽을 파일 (design-system `main`) |
| --- | --- |
| 색·배경 (color, background) | [docs/02-foundation.md](https://github.com/ranikun-labs/design-system/blob/main/docs/02-foundation.md) §4 레이어, §5 제한된 스케일 · [tokens/README.md](https://github.com/ranikun-labs/design-system/blob/main/tokens/README.md) (토큰 값) · [docs/rules/decoration.md](https://github.com/ranikun-labs/design-system/blob/main/docs/rules/decoration.md) §1.2 브랜드 머리 면 |
| 컴포넌트 (component) | [docs/05-specs.md](https://github.com/ranikun-labs/design-system/blob/main/docs/05-specs.md) §2 Button, §3 Modal, §3a 체크박스·상태 표시 · [docs/rules/screen-patterns.md](https://github.com/ranikun-labs/design-system/blob/main/docs/rules/screen-patterns.md) (비규범 후보) |
| 반응형 (responsive layout) | [docs/rules/responsive-layout.md](https://github.com/ranikun-labs/design-system/blob/main/docs/rules/responsive-layout.md) · [docs/rules/wide-layout.md](https://github.com/ranikun-labs/design-system/blob/main/docs/rules/wide-layout.md) · 원본 [docs/04-guidelines.md](https://github.com/ranikun-labs/design-system/blob/main/docs/04-guidelines.md) §4 |
| UX 문구 (UX writing) | [docs/rules/ux-writing.md](https://github.com/ranikun-labs/design-system/blob/main/docs/rules/ux-writing.md) · [docs/rules/save-outcome-and-next-action.md](https://github.com/ranikun-labs/design-system/blob/main/docs/rules/save-outcome-and-next-action.md) · [docs/rules/date-display.md](https://github.com/ranikun-labs/design-system/blob/main/docs/rules/date-display.md) |
| 움직임 (motion) | [docs/rules/motion.md](https://github.com/ranikun-labs/design-system/blob/main/docs/rules/motion.md) |
| 장식 그래픽 (decoration) | [docs/rules/decoration.md](https://github.com/ranikun-labs/design-system/blob/main/docs/rules/decoration.md) |
| 디자인 의도 (design intent, 왜 이렇게 정했나) | [docs/11-integration-architecture.md](https://github.com/ranikun-labs/design-system/blob/main/docs/11-integration-architecture.md) §0 해결하는 문제 · [docs/01-visual-critique-and-candidates.md](https://github.com/ranikun-labs/design-system/blob/main/docs/01-visual-critique-and-candidates.md) §1 시각 원인 분석 |

규칙에는 등급이 있다. **필수**는 위반하면 검수 FAIL이고, **권장**은 근거를 화면 문서에 남기면 예외를 둘 수 있다. **자유**는 제품이 정한다. 검증 방법(자동·수동·혼합)도 같은 표에 적혀 있다.

## 3. Dev AI 화면 UX (Dev AI screen UX)

- Dev AI 전용 디자인 규칙은 design-system에 정식 규칙으로 없다. 먼저 §2의 공통 규칙을 읽는다.
- Dev AI의 색 팔레트(Forest Green 계열)와 Art Direction은 미승인 후보다. 공통 Foundation이나 공통 UI에 넣지 않고, 제품 Brand Token으로만 검증한다 ([docs/11-integration-architecture.md](https://github.com/ranikun-labs/design-system/blob/main/docs/11-integration-architecture.md) §6).
- Dev AI 화면의 정식 채택 여부와 범위는 Owner 승인 전까지 확정이 아니다. 이 문서는 채택을 뜻하지 않는다.

## 4. 시안 (mockup)과 공개하지 않은 결정

- 공개 저장소에는 아직 공개하지 않은 시안(mockup)과 제품 결정을 두지 않는다.
- 이 문서에도 비공개 문서의 제목, 주소, 요지를 적지 않는다.
- 위치는 Jira RPL-633의 최신 댓글에서 찾는다. 접근 권한이 있는 세션만 그 댓글을 읽을 수 있다.
- 접근 권한이 없는 세션은 이 항목을 "확인하지 못함"으로 보고한다. 시안이나 결정이 있다고 추측하지 않는다.

## 5. 결정 이력 (decision history)

- Owner 결정의 한 줄 기록: [docs/decisions/README.md](https://github.com/ranikun-labs/shared-ai-architecture/blob/dev/docs/decisions/README.md) (날짜 · 결정 · 근거 · Jira 키).
- 디자인 규칙의 변경 기록: design-system [docs/rules/CHANGELOG.md](https://github.com/ranikun-labs/design-system/blob/main/docs/rules/CHANGELOG.md).
- 공개하지 않은 결정의 이력: §4의 Jira 댓글에만 있다.

## 6. 문서끼리 충돌할 때 (precedence)

1. 공통 디자인 규칙: design-system `main`의 `docs/rules/`. 같은 주제는 `AI_START_HERE.md` §3 순서를 따른다 (`docs/02` > `docs/rules/` > `docs/05` > `docs/04` > `docs/06`).
2. 제품 구현 상태: 해당 제품의 코드. 실제로 무엇이 동작하는지는 코드가 정한다.
3. 업무 상태 (무엇을 누가 승인했고 지금 어디까지 왔는가): Jira.

다음은 규칙으로 취급하지 않는다: `docs/proposals/`, `docs/drafts/`, `docs/11` §6 Dev AI 팔레트처럼 미승인으로 표시된 후보. 이것들은 비규범 초안이다.

## 7. 이 문서로 알 수 없는 것 (unknown)

- 특정 화면이 규칙을 지켰는지. 화면별 검수 결과는 화면 문서와 Jira에서 확인한다.
- 미승인 후보의 최종 채택 여부 (예: Dev AI 팔레트).
- 공개하지 않은 시안과 결정의 내용 (§4 참고).
- 제품별 최신 결정의 전문. 디자인 결정의 세부는 design-system 쪽 문서를 본다.
- 이 문서가 최신인지. 규칙이 바뀌면 이 문서보다 design-system `main`이 우선이다.

## 8. 확인 기록

- 조회 입구는 `ohmyai knowledge resolve`다. 이 문서가 proposed 상태라 기본 조회 결과에서 빠질 수 있다. 조회 결과가 비었다고 디자인 문서가 없다는 뜻은 아니다.
- 확인하지 않은 사실은 UNKNOWN으로 취급한다.
