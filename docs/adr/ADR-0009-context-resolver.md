# ADR-0009 — Context Resolver: 작업 주제별 유효 문서 선택 계약

| 항목 | 값 |
| --- | --- |
| status | Accepted |
| jira | RPL-307 (parent RPL-294) |
| predecessor | [ADR-0003](ADR-0003-retrieval-knowledge-runtime-ownership-lifecycle.md) (제품 런타임 Retrieval 소유), [ADR-0008](ADR-0008-docs-repo-orchestration.md) (docs 레포 4칸 구조) |
| ADR namespace | shared-ai-architecture 로컬 (`ADR-000N`) |
| scope | 하네스(oh-my-ai)가 docs 레포의 `knowledge-manifest.json`을 읽어, 작업 주제에 맞는 현재 유효한 정본·ADR·결정만 고르는 계약 (설계만) |
| 구현 | 범위 밖 (§6). 코드·DB·제품 런타임 변경 없음 |

---

## 1. Status

**Accepted.** 승인됨 2026-12-07 (Owner). 구현은 별도 티켓이며, 이 ADR은 설계만 확정하고 코드·DB는 바꾸지 않는다.
이 ADR은 "무엇을 입력받아 무엇을 돌려주는지"와 "대체된 문서를 어떻게 다루는지"만 정한다.
검색 방식, 구현 위치, manifest 스키마 확장은 후속 티켓으로 넘긴다.

이 리졸버는 개발 하네스 전용 도구다. 제품 Retrieval이 쓰는 corpus를 고르는 기능이 아니다.

## 2. Context

문제: AI 세션이 작업을 시작할 때 주제에 맞는 현재 기준 문서를 찾지 못한다.
그 결과 대체된 ADR을 근거로 삼거나, 레포를 여러 번 훑으며 시간을 쓴다.

실제 manifest 4개(fresh `origin/main` 기준)를 확인한 결과는 다음과 같다.

| 레포 | 문서 수 | status 상태 | 대체 관계 |
| --- | --- | --- | --- |
| harness-foundation-docs | 15 | accepted 12, draft 1(decision-log), null 2 | superseded_by 있는 항목 6건 (ADR-0012·0013·0014·0015·0017·0021) |
| shared-ai-architecture | 8 | accepted 8 | 없음 |
| finance-harness-architecture | 5 | 전부 null | 없음 |
| carelog-architecture | 3 | 전부 null | 없음 |

확인된 사실은 다음과 같다.

- **superseded 상태가 manifest에 없다.** 대체된 문서도 `status`는 `accepted`로 남는다. 대체 여부는 `superseded_by` 배열로만 드러난다. "status가 superseded인 문서는 제외"라는 규칙만으로는 아무것도 걸러지지 않는다.
- **부분 대체 범위는 원본 머리말에 이미 있다.** foundation ADR-0012·0013·0014·0017·0021 머리말에 `superseded_scope`(대체된 범위)와 `remaining_valid_scope`(남은 유효 범위) 필드가 있다. 생성기(`knowledge.mjs`)가 이 두 필드를 manifest로 옮기지 않아 manifest에는 없다. 같은 내용이 본문 blockquote `> **Partial supersession:**`에도 중복되어 있다(ADR-0013 L70·L74·L222·L369, ADR-0012 L49, ADR-0014 L54).
- **대체자 표기의 부가 설명이 버려진다.** `superseded_by` 항목 중 `ADR-0018 (partial: …)`처럼 부분 표기를 붙인 항목이 있다. `refsOf`는 앞 id 토큰만 남겨 partial 표기가 사라진다.
- **`superseded_by` 계산 규칙.** 생성기는 `supersedes`에서 역방향으로 `superseded_by`를 계산한다. 중복 id, 없는 대상만 오류로 본다. 순환 참조는 검사하지 않는다(현재 manifest는 수동 확인 기준 순환 없음).
- **레포 간 참조는 현재 깨진다.** `refsOf`의 정규식은 `:`에서 끊으므로 `repo-id:ADR-0003` 형식은 `repo-id`만 남고 `not in the manifest` 오류가 난다. 이번 단계는 레포 안 id만 쓴다.
- **status 미매핑.** finance·carelog는 상태 칸이 없어 전부 `null`이다. foundation의 `in_review`(ADR-0022, ADR-0024)도 `null`로 떨어진다.
- **drift 검사.** `knowledge check`는 manifest를 재생성해 현재 파일과 비교한다. 다르면 exit 1이다.
- **id 충돌 위험.** 지금은 레포 안에서만 번호를 쓰므로 실제 충돌은 없다. foundation은 `ADR-00NN`(11부터), shared는 `ADR-000N`, finance는 `ADR-00N`, carelog는 `ADR-CNN`을 쓴다. 레포를 넘는 전역 유일성은 보장되지 않는다.

## 3. Decision

### 3.1 입력 계약

```text
resolve(
  repos:   [repo-id, ...]          # 생략 시 등록된 전체 레포 (§3.3)
  topic:   string | [keyword, ...] # 작업 주제 자유 텍스트 또는 키워드
  include: {
    draft:   bool   # 기본 false
    partial: bool   # 기본 true (부분 대체 문서의 남은 범위 표시)
  }
  types:   [spec | adr | decision | history]  # 기본 [spec, adr, decision]
  offline: bool     # 기본 false. true면 fetch 없이 로컬 origin/* 기준
)
```

입력 데이터는 manifest와 원본 머리말이다. 생성기가 부분 대체 필드와 partial 표기를 manifest에 싣기 전까지는 원본 머리말을 함께 읽는다(§3.4, §6).

**topic 매칭 대상 (개정 2026-12-08, RPL-418).** `topic`은 다음 값에 매칭한다.

- 문서 id, 경로, 제목, `superseded_scope`, `remaining_valid_scope` (기존)
- 문서 본문의 Markdown 헤딩 H1~H3 (신설). 코드 펜스(```` ``` ````) 안의 `#` 줄은 제외한다.

근거: 현재 대상만으로는 주제당 유효 문서 4~15건이 결과에서 빠졌다. 헤딩까지 넣으면 0~6건으로 줄었다(RPL-418 Jira 코멘트 11252, 실측).

- 헤딩은 매칭에만 쓴다. 응답(§3.2)에는 싣지 않는다. 응답 스키마와 manifest 스키마는 바꾸지 않는다.
- 헤딩은 판정기가 제목을 얻으려고 이미 읽는 문서 본문에서 뽑는다. 추가 파일 읽기는 없다.
- 헤딩은 후보를 올리는 데만 쓴다. §3.4 판정 규칙 1~14는 헤딩으로 바뀌지 않는다. eligibility는 헤딩으로 정하지 않는다.
- **일치 방식 (Owner 결정 2026-12-08, RPL-418).** id·경로·제목·`superseded_scope`·`remaining_valid_scope`는 기존대로 대소문자 무시 부분 일치다. 회귀를 막기 위해 바꾸지 않는다.
- **소제목 단어 경계 (Owner 결정 2026-12-08, RPL-418).** 본문 소제목(헤딩)의 영문·숫자 키워드는 토큰 경계에서만 일치한다. 앞뒤가 문자열 끝이거나 영숫자가 아니어야 한다. 키워드 뒤의 영어 굴절 접미사 `s`·`es`·`d`·`ed`·`r`·`er`·`ing`은 허용한다(예: `resolve`→`resolver`). 예: 소제목 "Authority"에는 `auth`가 일치하지 않는다. 비ASCII 키워드(한국어 등)는 조사가 붙으므로 소제목에서도 부분 일치다. ADR ID(`ADR-0013`)는 하이픈이 경계이므로 그대로 동작한다.
- **후보 발견과 Context 로딩은 다르다 (개정 2026-12-08, RPL-418).** 매칭은 넓게 하고, 읽는 양은 소비자(knowledge-resolve 스킬)가 줄인다. 응답 스키마는 바꾸지 않는다. 소비자는 다음 순서로 읽는 범위를 정한다.
  - 키워드가 응답의 `id`·`path`·`title`·`effective_scope`에 있으면 문서 본문 전체를 읽는다.
  - 없으면 문서 머리말의 범위 필드(`superseded_scope`·`remaining_valid_scope`)를 먼저 본다. 거기 맞으면 전문을 읽는다. 이 두 필드는 응답에 나오지 않으므로 머리말에서 읽는다.
  - 그래도 없고 단어 경계로 맞는 소제목이 있으면 그 절을 우선 읽는다.
  - 위치를 구분할 수 없으면 전문을 읽는다. 누락하지 않는 쪽이 기본이다.
  - `partial` 문서는 `effective_scope`(남은 유효 범위)만 현재 내용으로 인용한다. 대체된 범위는 인용하지 않는다.
  - 짧은 약어(`auth` 등)는 소제목에서 놓치기 쉽다. 구체 키워드(`authentication`·`authorization`)를 쓴다.
- 한계: 헤딩에 없는 본문 주제와 한국어·영어 동의어(예: "인증"과 "identity")는 여전히 놓친다. 별칭 필드는 manifest 스키마 변경이 필요해 이번 개정에서 보류한다. 숨은 비용은 헤딩 품질에 따른 재현율 편차다.
- **결정 기록 절 검색 (개정안 2026-12-29, RPL-683 · Owner가 설계·구현을 승인함 · main 병합 전까지 발효 전).** 결정 기록 파일(`decision-log.md`)의 `## DEC-<번호>` 절은 절마다 id·제목으로 매칭한다. 절 항목은 §3.4.1로 판정한다. 경로는 매칭하지 않는다. 경로로 매칭하면 한 파일의 모든 절이 걸린다. 주제 검색어가 없는 전체 목록에는 절 항목을 싣지 않는다.
- 따라서 `topic` 결과가 비었거나 적어도 "관련 문서 없음"으로 읽지 않는다(§3.2 `note`와 같은 원칙).

### 3.2 출력 계약

```json
{
  "schema_version": 1,
  "query": { "topic": "rpl-307 설계", "repos": ["shared-ai-architecture", "harness-foundation-docs"] },
  "coverage": {
    "shared-ai-architecture": { "state": "ok", "manifest_sha": "<origin/main 커밋 SHA>" },
    "harness-foundation-docs": { "state": "ok", "manifest_sha": "4cc36cc" }
  },
  "results": [
    {
      "repo": "shared-ai-architecture",
      "id": "ADR-0003",
      "title": "Retrieval 지식 런타임의 소유와 생명주기",
      "path": "docs/adr/ADR-0003-retrieval-knowledge-runtime-ownership-lifecycle.md",
      "type": "adr",
      "status": "accepted",
      "status_raw": "Accepted",
      "eligibility": "effective",
      "effective_scope": null,
      "superseded_by": [],
      "matched": ["retrieval", "knowledge"]
    },
    {
      "repo": "harness-foundation-docs",
      "id": "ADR-0012",
      "title": "Shared Identity와 Commerce 경계",
      "path": "docs/adr/ADR-0012-shared-identity-commerce-boundary.md",
      "type": "adr",
      "status": "accepted",
      "status_raw": "accepted",
      "eligibility": "partial",
      "effective_scope": [
        "PlatformAccount와 Identity/Commerce 독립 경계 및 Commerce physicalization deferral",
        "Shared Identity와 Shared Commerce의 독립 논리 경계",
        "Shared Commerce physicalization deferral",
        "V1 Local OSS 독립성과 물리화 Trigger 원칙"
      ],
      "superseded_by": ["ADR-0017"],
      "matched": ["identity"]
    }
  ],
  "excluded": [],
  "warnings": [
    { "repo": "finance-harness-architecture", "code": "unmapped_status", "message": "status null: 불확실로 표시" }
  ],
  "note": "결과 없음 ≠ 문서 없음. coverage.state가 ok가 아닌 레포의 문서는 확인되지 않았다."
}
```

- 예시의 `excluded`가 비어 있는 이유: 현재 manifest에서 12번 규칙(전체 대체로 제외)에 해당하는 문서가 없다(수동 확인). ADR-0017은 13번으로 `uncertain`이다.
- `eligibility`는 세 값 중 하나다. `effective`는 사용 가능, `partial`은 `effective_scope`만 사용 가능, `uncertain`은 사람이 확인 후 사용이다.
- 결과에서 뺀 문서는 `excluded`에 이유·대체자·근거를 남긴다. 조용히 버리지 않는다.
- `coverage`는 레포마다 상태를 보고한다. drift·manifest 없음·접근 불가로 레포가 빠지면 `note`의 문구가 출력에 함께 나간다. 빈 결과를 "해당 문서 없음"으로 읽지 않게 하기 위해서다.

### 3.3 레포 간 조회

**이번 단계는 레포 안의 id만 쓴다.** 레포 간 참조 표기 `repo-id:id`는 현재 생성기가 지원하지 않는다(§2). 출력은 `repo` 필드와 `id` 필드를 따로 둔다. 레포 간 `supersedes` 참조 지원은 §6 후속(생성기 변경)이다.

**레포 등록 위치.**

- 추천: ADR-0008 §3.1 연결표를 재사용한다. oh-my-ai 설정 파일 1개에 `repo-id → 원격 주소 → 기본 브랜치`를 둔다. 새 등록 파일을 만들지 않으므로 목록이 한 곳에만 있다.
- 대안 A: 각 docs 레포가 자기 manifest URL을 공개하고, 하네스는 허브 인덱스 없이 그 URL만 읽는다. 등록 파일은 없어지지만 레포마다 URL 규칙을 따로 관리해야 한다.
- 대안 B: 사용자 로컬 private profile에 경로를 둔다. 공개 레포에 개인 경로를 적지 않는다는 장점이 있지만, 팀 전체가 같은 결과를 얻기 어렵다.
- 버리는 것: 대안 A의 자동 발견 편의성. 레포 추가 빈도가 낮아 등록 파일 1개의 비용이 더 작다.
- 의존성: ADR-0008 §3.1은 연결표를 "후보"로 둔다. 확정 전에는 이 계약의 레포 목록도 후보다.
- 공용 등록 파일에 저장소를 추가하면 로컬 조회와 원격 도구 양쪽의 대상이 된다(개정 2026-12-28, RPL-294). 노출 정책이나 접근 제어가 정해지지 않은 저장소는 공용 파일에 넣지 않는다. 구현이 지원하기 전에는 "로컬 전용" 같은 표시를 넣지 않는다. 표시가 무시되어 노출될 수 있다.

**등록 보류: `finance-harness-docs` (개정 2026-12-28, RPL-294).** 공용 등록 파일에 넣지 않는다. 다음 5개를 모두 만족하면 등록을 다시 검토한다. 만족해도 자동으로 등록되지 않으며 Owner 승인이 필요하다.

1. 공개 문서 정리(RPL-659)가 끝난다.
2. 그 저장소의 문서 노출 정책에 "개발용 AI 조회"와 "원격 도구"가 허용 대상인지 적힌다.
3. 원격 도구에서 누가 볼 수 있는지(접근 제어) 정해진다.
4. 목록 파일(`knowledge-manifest.json`)이 조회 기준 브랜치(main)에 있다.
5. 어떤 정책 문서를 등록할지 §3.7 기준으로 정해진다.

**읽기 기준.** 로컬 작업 트리가 아니라 `origin/<기본 브랜치>`의 `knowledge-manifest.json`을 `git show`로 읽는다. 로컬 클론이 오래되어도 옛 상태가 나오지 않게 한다. 결과에는 `manifest_sha`를 남긴다.

### 3.4 선택 규칙

**부분 범위의 판정 단위는 (대체 문서, 범위) 쌍이다.** 문서 X의 `superseded_scope`와 `remaining_valid_scope`는 X의 `superseded_by`가 정확히 1건일 때만 그 대체자에게 귀속된다. 대체자가 2건 이상이면 평면 범위 목록을 어느 대체자에게 줘야 할지 알 수 없다. ~~ADR-0013이 그 예다(대체자 4건, 범위 목록 1개). 이 경우 `uncertain`이다.~~ (개정 2026-12-08, RPL-357) 대체자 2건 이상이어도 **모든** 대체자 표기가 `partial`이면 남은 범위는 모든 대체자에 걸쳐 일부만 대체된 문서 자신의 유효 범위이므로 귀속 문제가 없다. 이때 `partial`로 판정한다(규칙 8). 대체자 중 `partial` 표기가 없는 것이 하나라도 있으면 `uncertain`이다(규칙 10). ADR-0013(대체자 4건, 범위 목록 1개)도 이 기준을 따른다. 즉 모든 대체자에 partial 표기가 있으면 partial, 없으면 uncertain이다.

판정은 위에서 아래 순서로 한다.

| 순서 | 조건 | eligibility | 결과 처리 |
| --- | --- | --- | --- |
| 1 | `supersedes`·`superseded_by` 간선의 순환에 든 문서 | uncertain | 포함, 순환 경고. 자동 인용 금지 |
| 2 | `superseded_by` 값을 하나라도 해석하지 못함(§3.6) | uncertain | 포함, 사유 `unparsed_relation`, 원문은 manifest 경고. 자동 인용 금지 (개정 2026-12-08, RPL-418: 신설) |
| 3 | status `deprecated` 또는 `retired` 매핑 | 제외 | `excluded` |
| 4 | status `superseded` (대체자가 비어 있어도) | 제외 | `excluded`, 근거 노출 |
| 5 | status 없음(`null`) 또는 미매핑 | uncertain | 포함, 경고. 자동 인용 금지 |
| 6 | status `draft`(Proposed 포함) | draft | `include.draft=true`일 때만 포함 |
| 7 | `accepted`이고 `superseded_by` 비어 있음 | effective | 포함 |
| 8 | `superseded_by` 2건 이상, **모든** 대체자 표기가 partial, `remaining_valid_scope` 있음 | partial | 포함. `effective_scope`에 remaining 항목 (개정 2026-12-08, RPL-357: 기존 7번 중 이 경우를 분리) |
| 9 | `superseded_by` 2건 이상, **모든** 대체자 표기가 partial, `remaining_valid_scope` 비어 있음 | uncertain | 포함, "범위 필드 모순"(`scope_field_conflict`) 경고 (개정 2026-12-08, RPL-357: 신설) |
| 10 | `superseded_by` 2건 이상, 대체자 중 partial 표기가 없는 것이 하나라도 있음 | uncertain | 포함, "대체자별 범위 귀속 불가"(`multiple_superseders`) 경고 (기존 7번의 나머지 경우) |
| 11 | `superseded_by` 1건, 범위 필드 없음 | 제외 | `excluded`, `superseded_unscoped`, 대체자 표시 |
| 12 | `superseded_by` 1건, `remaining_valid_scope` 비어 있고 대체 표기에 partial 없음 | 제외 | `excluded`, 전체 대체 근거 노출 |
| 13 | `superseded_by` 1건, `remaining_valid_scope` 비어 있는데 대체 표기에 partial 있음 | uncertain | 포함, "범위 필드 모순" 경고 |
| 14 | `superseded_by` 1건, `remaining_valid_scope` 있음 | partial | 포함. `effective_scope`에 remaining 항목 |

- 행 번호는 개정으로 바뀌었다. 2번(RPL-418, 2026-12-08)이 추가되어 기존 2~13번은 3~14번이 된다. 표 안의 "기존 N번" 표기는 당시 번호다.
- 2번을 cycle(1번) 뒤, status 규칙 앞에 둔다. 해석 못 한 값은 대체 그래프에서 빠져 순환을 볼 수 없고, 관계를 읽지 못한 문서는 status와 무관하게 자동 인용하지 않기 위해서다.
- `supersedes` 값의 해석 실패는 2번으로 판정하지 않는다. 그 값이 가리키는 대체당한 문서를 특정할 수 없어 대상 문서의 판정을 바꿀 수 없다. 경고만 남긴다(§3.6).
- **partial 표기**는 대체되는 문서의 `superseded_by` 항목 표기(`superseded_by_notes[대체자]`) 또는 대체자의 `supersedes` 항목 표기(`supersedes_notes[문서]`)가 `partial`로 시작하는 것이다(개정 2026-12-08, RPL-357).
- 8번이 `partial`로 판정한 문서의 `effective_scope`는 그 문서의 `remaining_valid_scope`다. 대체자별로 나누지 않는다. 대체자가 모두 일부만 대체하므로 남은 범위가 한 묶음으로 유효하다.

- 범위는 **구조화 필드로만 읽는다.** 본문 문장을 파싱하지 않는다. 문장 파싱은 문구 한 글자에 따라 판정이 바뀌어 취약하다.
- 8~10번과 12~14번은 기존 필드(`superseded_scope`·`remaining_valid_scope`)와 partial 표기를 입력으로 쓴다. 새 필드를 만들지 않는다.
- **리졸버 입력 (생성기 후속 변경 전까지).** manifest + 원본 머리말이다. `superseded_scope`·`remaining_valid_scope`는 manifest에 없으므로 원본 머리말에서 읽는다. `superseded_by`의 partial 표기(괄호 부가 설명)도 원본 머리말에서 읽는다.
- 현재 데이터에 적용하면 다음과 같다(수동 확인, 생성기 미반영 상태).
  - ADR-0012: 대체자 ADR-0017 1건 + remaining 4항목 → partial(14번). effective_scope에 4항목을 그대로 싣는다.
  - ADR-0014: 대체자 ADR-0017 1건 + remaining 3항목 → partial.
  - ADR-0013: 대체자 4건 → 모든 대체자 표기가 partial이면 partial(8번), 하나라도 없으면 uncertain(10번). 4건의 표기 상태는 이 개정에서 확인하지 않았다(UNKNOWN, docs 레포 원본 확인 필요).
  - ADR-0017: 대체자 ADR-0018 1건, remaining 비어 있는데 대체 표기에 `(partial: …)` → uncertain(13번). 범위 필드가 §7 일부만 대체한다고 하면서 remaining을 비운 모순이다.
  - ADR-0021: 대체자 ADR-0023 1건, remaining 있음 → partial. 단 `superseded_scope` 문장 두 줄이 ADR-0013 §8을 가리켜 귀속이 불분명하다. docs 레포에서 확인이 필요하다(§7 항목 6으로 올린다).
- 범위 필드가 없는 단일 대체 문서(11번)를 기본 제외하면 재현율이 떨어진다. 대신 `excluded`에 대체자와 근거를 남겨 되살릴 수 있게 한다.

### 3.4.1 결정 기록 절 판정 [개정안 2026-12-29, RPL-683 · Owner가 설계·구현을 승인함(Owner 2026-12-29, Jira RPL-683) · main 병합 전까지 발효 전]

문제: `decision-log.md`는 결정 여러 개를 한 파일에 담고 파일 상태는 draft다. 파일 하나의 상태만 읽으면 승인된 결정(예: DEC-016)도 `draft_hidden`으로 숨는다.

해결 방식: 조회할 때 파일 안의 `## DEC-<번호> — 제목` 절을 절마다 읽어 기존 결과 항목 형식으로 더한다. 파일 자체의 판정(draft → `draft_hidden`)은 바꾸지 않는다.

버린 안: 파일 전체 발효(미승인 결정이 노출된다), 승인된 결정만 별도 문서로 복제(이중 관리, 사람이 매번 옮겨야 한다).

- **대상과 절 경계.** 대상은 목록에 있고 파일 이름이 `decision-log.md`인 문서다. 절 제목은 `## DEC-<숫자> — 제목`이다. 코드 펜스 안, `OPEN-` 항목, 본문 자리표시(`DEC-번호` 등)는 제외한다. 절의 끝은 다음 H1·H2 제목 또는 파일 끝이다.
- **상태 줄.** 절 머리(첫 H3 전)의 `**Status:** 값` 한 줄만 인정한다. 상태 줄이 둘 이상이거나 형식이 다르면 읽지 못한 것이다. 코드 펜스·HTML 주석 안은 제외하고, 닫히지 않은 펜스·주석이 든 절도 읽지 못한 것이다. 펜스·주석 안에 다른 결정 제목(`## DEC-숫자`)이 있어도 읽지 못한 것이다.
- **같은 저장소 범위.** id 중복과 대체 관계는 파일 하나가 아니라 같은 저장소의 결정 기록 전체에서 본다. 문서 목록에 같은 id가 있어도 uncertain이다.
- **상태 값.** 대소문자까지 정확히 일치해야 유효다(`Accepted`는 유효가 아니다). `draft`·`in_review`는 승인 전이므로 제외한다. `deprecated`는 기존 사유로 제외한다.
- **발효 범위.** 절 항목이 `effective`여도 그것이 가리키는 계약 문서의 발효를 뜻하지 않는다. 파일 전체를 발효시키지 않는다.
- **읽지 못하면 유효로 추정하지 않는다.** 애매한 절은 uncertain으로 둔다.
- **문장으로만 적힌 대체는 자동 판정하지 않는다.** 본문 문장의 "DEC-087을 부분 대체한다" 같은 표기는 구조화 필드가 아니므로 판정에 쓰지 않는다. 단 다른 절의 `**Status:**` 줄이 이 id와 "대체"를 함께 적고 부정(대체하지)이 아니면 uncertain(`decision_relation`)으로 본다. 이 `**Status:**` 줄의 "대체" 문구 검사는 위의 문장을 읽지 않는다는 원칙의 예외이며, 결과를 uncertain으로만 낮춘다. 현재 main 원문에서 확인된 이런 대체는 DEC-065 1건(DEC-074가 일부 대체)이며, 이 규칙으로 잡히지 않는 한계로 남긴다.

판정은 아래 순서로 한다. 앞 단계에서 정해지면 뒤 단계는 보지 않는다. 단 순서 5의 파일 판정은 마지막에 덧씌운다.

| 순서 | 조건 | 결과 |
| --- | --- | --- |
| 1 | 같은 저장소의 결정 기록 전체에서 같은 id의 절이 둘 이상이거나, 목록의 문서 id와 같음 | uncertain, `duplicate_decision_id` |
| 2 | 상태 줄이 없거나 둘 이상, 형식이 다름, 절이 닫히지 않은 펜스·주석을 가짐, 또는 펜스·주석 안에 다른 결정 제목(`## DEC-숫자`)이 있음 | uncertain, `decision_status_unreadable` |
| 3 | `superseded` | excluded, 기존 `superseded_status` |
| 3 | `deprecated` | excluded, 기존 `deprecated` 사유 |
| 3 | `rejected` | excluded, `decision_not_accepted`(`--include-draft`여도 제외) |
| 3 | `draft`·`in_review`·`deferred`·`experiment`·`open`·`proposed`·`candidate` | 승인 전. excluded, `decision_not_accepted`. `--include-draft`면 draft로 포함 |
| 3 | 값이 정확히 `accepted` 또는 `accepted_with_constraints` | effective. 뒤의 것은 status=accepted로 두고 원문은 `status_raw`에 보존 |
| 3 | 그 밖(괄호 설명·`active`·대소문자 다름·모르는 값) | uncertain, `decision_status_note` 또는 `unmapped_status`, 원문은 `status_raw` |
| 4 | (순서 3이 effective 또는 uncertain일 때만) `superseded_by`·`partial_superseded_by`가 비어 있지 않거나, 같은 저장소의 다른 절 `supersedes`·`partial_supersedes`가 이 id를 가리킴, 또는 다른 절의 `**Status:**` 줄이 이 id와 "대체"를 함께 적고 부정이 아님 | uncertain, `decision_relation` |
| 4 | (같은 조건) 절 안의 다른 상태 칸이 승인·발효와 어긋남(예: `Document lifecycle:`이 candidate·draft·proposed, `Document review: in_review`) | uncertain, `decision_status_conflict` |
| 5 | 결정이 속한 파일의 판정이 excluded(폐기·대체)면 | 결정도 excluded, 파일의 사유 |
| 5 | 파일 판정이 uncertain(순환·관계 해석 실패)이거나 부분 유효면, 결정이 effective일 때 | 결정은 uncertain, 파일의 사유. 파일 판정 draft는 결정 판정을 바꾸지 않는다 |

- 새 사유 코드는 reason 문자열이다. 응답 스키마 변경이 아니다.
- 예: DEC-233처럼 `- 상태: 방향 승인 … 발효 전 draft` 형식의 상태 줄은 순서 2번으로 uncertain이다. effective로 내지 않는다. 결정 항목은 기본 정렬에서 모든 저장소의 문서 항목 뒤에 붙는다. 기존 문서의 순서와 서버 상한 안의 자리를 밀어내지 않는다. DEV 채널의 검토 중 표시는 문서 단위라 결정 하나의 변경을 알리지 않는다.
- **응답 항목.** 기존 항목 필드만 쓴다. `id`=`DEC-016`, `path`=그 파일, `type`=decision, `title`=절 제목, `status`, `status_raw`, `eligibility`, `reason`, `matched`. 응답 스키마(`knowledge-resolve.schema.json` v2)에 새 필드를 넣지 않는다.
- **불변.** 목록 파일(`knowledge-manifest.json`)의 내용·스키마, drift 판정, coverage 상태는 바뀌지 않는다. 절 항목은 목록에 싣지 않는다. 기존 문서의 판정·순서·출력은 그대로다. 결정이 맞지 않는 조회의 출력은 바이트 단위로 같아야 한다.
- **실패 구분.** 저장소를 읽지 못함(coverage 상태), 상태를 읽지 못함(uncertain), 승인 전이라 제외(excluded)는 서로 다른 값으로 나온다.
- **show.** `ohmyai knowledge show DEC-016`은 그 절의 본문만 보여 준다. 파일 전체나 다른 결정은 보여 주지 않는다. effective가 아닌 결정은 기존 규칙대로 사유를 보여 준다. uncertain은 경고와 함께 보여 주고, excluded는 본문을 보여 주지 않는다. 펜스·주석 안에 다른 결정 제목이 있는 경우 본문은 그 제목 앞에서 자른다.

### 3.5 실패 모드

| 실패 | 동작 |
| --- | --- |
| manifest drift (`knowledge check` exit 1) | 그 레포를 제외하고 `coverage.state=drift` 경고. 옛 manifest로 대체 상태를 판정하면 대체된 문서가 살아날 수 있으므로 fail-closed로 한다. 출력 `note` 문구 적용. |
| manifest 없음 | 레포 제외, `manifest_missing`. 파일명 스캔으로 대신하지 않는다. 스캔은 대체 관계를 무시하므로 옛 문서를 되살린다. |
| 없는 문서 (manifest 경로에 파일 없음) | 해당 항목 제외, `doc_missing`. 같은 상황은 drift로도 잡힌다. |
| 순환 supersedes (A→B→A) | 순환에 든 문서 전부 `uncertain`, 경고(§3.4 1번). 현재 생성기는 순환을 검사하지 않는다(§6 후속). |
| 레포 접근 불가 (fetch 실패, 인증) | 레포를 `coverage.state=unreachable`로 표시. `offline=true`면 로컬 `origin/*`을 쓰고 그 사실을 결과에 남긴다. |
| 오래된 로컬 클론 | 질의 시 fetch한다. fetch가 실패하면 `stale_clone`과 로컬 SHA를 표시한다. 성공처럼 보이지 않게 한다. |
| status 미매핑 | `uncertain`, `status_raw` 원문 보존 |

### 3.6 관계 값 표기 (개정 2026-12-08, RPL-418)

manifest의 관계 값(`supersedes`·`superseded_by` 항목)은 다음 표기를 같은 ID로 정규화한다.

- `ID`
- `ID (부가 설명)` (기존)
- `[[ID]]`, `"[[ID]]"`, `[[ID]] (부가 설명)`: Obsidian wikilink. 따옴표 유무와 뒤 부가 설명은 무시하고 ID만 쓴다.
- 부가 설명(`partial: …` 등)은 ID 판정에 쓰지 않는다. 보존 여부는 §6의 생성기 후속 변경에서 정한다.

지원하지 않는 형식은 다음과 같이 처리한다.

- `[[ID|별칭]]`, `[[ID#제목]]`, 그 밖의 Obsidian 문법(임베드 `![[…]]` 등)은 지원하지 않는다.
- 형식이 맞지 않거나 ID를 뽑지 못한 값은 버리지 않는다. 기존 경고 체계(`manifest_warning`)로 값과 사유를 명시한다.
- 해석하지 못한 `superseded_by` 값이 하나라도 있으면 그 문서를 `uncertain`(사유 `unparsed_relation`)으로 판정한다(§3.4 2번). 대체 관계를 알 수 없는 문서를 자동 인용하지 않기 위해서다.
- 해석하지 못한 `supersedes` 값은 판정을 바꾸지 않고 경고만 남긴다. 그 값이 가리키는 대체당한 문서를 특정할 수 없기 때문이다(숨은 비용: 그 문서는 여전히 유효로 보일 수 있다. §4 참고).
- 존재하지 않는 ID는 기존 검사(`not in the manifest` 오류)를 그대로 따른다.
- 이 규칙의 판정 변경은 `superseded_by` 해석 실패에 한정한다(§3.4 2번). 나머지 판정 규칙은 바뀌지 않는다.
- **작성 규칙.** 한 줄 값은 따옴표로 감싼다. 예: `superseded_by: "[[ADR-0013]]"`. 블록 목록 항목(`- [[ID]]`)은 따옴표 없이도 읽힌다.
- 따옴표 없는 한 줄 `key: [[ID]]`는 YAML 인라인 배열로 읽혀 `[ID]`가 되므로 해석에 실패한다. 실패 결과는 `superseded_by`면 `uncertain`(`unparsed_relation`), `supersedes`면 경고만 남는다.
- 파서와 지원 문법은 바꾸지 않는다. 이 항목은 작성 규칙과 실패 결과를 적을 뿐이다.

### 3.7 목록 등록 기준 (개정 2026-12-28, RPL-294)

모든 문서에 식별자를 붙이지 않는다. 다음을 모두 만족하는 문서만 식별자를 붙여 목록에 올린다.

1. 다른 작업이 근거로 삼는 계약·정책·결정이다.
2. 그 주제의 정본이다. 다른 정본을 설명하거나 옮긴 문서가 아니다.
3. 유지할 책임자가 있다.

등록하지 않는 것: 색인 README, 한 번 쓰는 계획·전환 절차, 승인 판단용 묶음, 입력 자료, 인계 문서, Markdown이 아닌 스키마 파일. 이 문서들은 정본 문서에서 링크한다. `adr/`·`decisions/`·`history/`의 기존 파일명 추론은 그대로 둔다.

이 기준으로 새로 식별자를 붙이는 문서는 상태를 머리말 `status`에 적는다. 본문의 상태 줄만으로 등록하지 않는다. 기존 ADR·결정 문서의 표와 `Status:` 줄 읽기(RPL-320)는 그대로 둔다.

- Draft·Proposed·proposal·In review 문서는 `status: draft`로 적는다.
- 계약의 `status: accepted`는 Owner의 발효 승인 기록이 있을 때만 적고 그 기록을 링크한다. 병합, 방향 승인, 검수 통과는 발효 승인이 아니다.
- 일부 절만 발효된 문서는 `draft`를 유지하고, 발효된 절은 결정 기록에서 찾게 한다. 이런 문서는 초안을 포함해 조회해야 보인다.
- 폐기되거나 전부 대체된 문서는 유효한 정본으로 등록하지 않는다. 목록에 남겨야 하면 `status`를 `deprecated` 또는 `superseded`로 적어 대체 관계만 남긴다(§3.4 3·4번에 따라 결과에서 제외된다). 일부만 대체된 문서는 §3.4의 부분 대체 규칙을 따른다.

목록 등록은 문서를 찾을 수 있게 할 뿐이다. 발효, 구현 승인, 공개 승인이 아니다.

## 4. Consequences

좋아지는 점:

- 다음 세션이 대체된 문서를 근거로 쓰는 일이 줄어든다.
- 제외 이유와 대체자가 `excluded`에 남아 판단 근거를 추적할 수 있다.
- 기존 머리말 필드를 그대로 쓰므로 docs 레포 작성 규칙을 새로 늘리지 않는다.

숨은 비용:

- 생성기가 `superseded_scope`·`remaining_valid_scope`를 manifest로 옮기도록 바꿔야 한다(유지보수 결합). 지금은 원본 필드가 있어도 manifest로는 보이지 않는다.
- 두 필드의 작성 품질에 의존한다. ADR-0017처럼 범위와 remaining이 모순되거나 ADR-0021처럼 귀속이 불분명한 사례가 실제로 있다. 판정이 `uncertain`으로 떨어지는 이유다.
- 연결표(§3.3)가 낡으면 잘못된 레포를 읽는다. ADR-0008 §3.1과 같은 위험이다.
- 범위 미선언 대체를 기본 제외하면 일부 유효한 문서가 빠진다. `excluded` 노출로 완화하지만 완전히 없애지는 못한다.
- 해석 못 한 `supersedes` 값이 가리키는 문서는 대체 표시가 없어 유효로 보일 수 있다. 경고(`manifest_warning`)로만 드러난다. 대상을 특정할 수 없어서다.
- `topic` 매칭은 manifest에 제목·키워드 필드가 없어, 제목과 헤딩을 판정기가 이미 읽는 본문에서 얻는다(추가 파일 읽기 없음, §3.1). 헤딩 품질에 따라 재현율이 흔들린다.

## 5. Alternatives

- **manifest를 쓰지 않고 파일을 스캔한다.** 대체 관계를 잃는다. 기각.
- **본문의 Partial supersession 문장을 파싱한다.** 문장 한 글자에 따라 판정이 바뀐다. 기각. 머리말 필드를 쓴다.
- **새 `supersedes_scope` 필드를 도입한다.** 이미 같은 목적의 필드가 있어 중복이다. 기각.
- **모든 대체 문서를 결과에 넣고 표시만 한다.** 노이즈가 커서 작업 시작 시 읽는 양이 늘어난다. 기각. 기본 제외 + `excluded` 노출을 택한다.
- **drift가 있어도 옛 manifest로 계속 응답한다.** 빠른 응답을 얻지만 대체 판정이 틀릴 수 있다. 기각.

## 6. 범위 밖 · 후속

- 개발 도구 전용이다. 제품 Retrieval이 쓰는 corpus 선택이 아니며, ADR-0003의 제품 런타임 소유를 바꾸지 않는다.
- 생성기 후속 변경에 `superseded_by`의 partial 표기(괄호 부가 설명) 보존을 포함한다. 현재 `refsOf`가 이 표기를 버리므로, 그 전까지 리졸버는 원본 머리말을 함께 읽는다(§3.1).
- 구현 위치: oh-my-ai `knowledge` 하위 명령 후보 (`ohmyai knowledge resolve`). 별도 구현 티켓.
- 검색 방식: 키워드 기반으로 시작하고 임베딩은 필요가 확인되면 따로 판단한다. 별도 티켓.
- 생성기 변경 (별도 티켓): `superseded_scope`·`remaining_valid_scope`를 manifest에 싣기, 순환 검사 추가, 레포 간 `repo-id:id` 참조 지원, `title` 또는 `keywords` 필드 추가.
- docs 레포 정비 (별도 티켓): finance·carelog 상태 칸 추가, foundation `in_review` 매핑 결정, ADR-0017 범위·remaining 모순과 ADR-0021 귀속 확인.
- 이 ADR과 ADR-0003의 관계: ADR-0003은 제품 런타임의 corpus 소유와 Retrieval 실행을 다룬다. 이 ADR은 하네스가 docs 레포를 읽는 개발 도구 계약이다. 제품 corpus·embedding·index·tenant 경계를 다루지 않는다.
- 구현 상태: 결정 기록 절 판정(§3.4.1)의 구현은 oh-my-ai 쪽 변경에 있으며 병합 전이다. 병합 전까지 현재 출력은 파일 단위 판정만 한다(RPL-683 결함). [개정안 2026-12-29, RPL-683 · Owner가 설계·구현을 승인함 · main 병합 전까지 발효 전]

## 7. Trade-off, 추천, Owner 결정 필요 항목

각 항목에 추천 1개를 둔다.

1. **레포 목록 확정.** ADR-0008 연결표를 재사용할지.
   - 추천: 재사용한다. 대안 A·B보다 목록이 한 곳에 있다.
   - 결정: 추천대로 승인(2026-12-07)
2. **범위 필드 사용.** 새 필드를 만들지 않고, 기존 `superseded_scope`·`remaining_valid_scope`를 생성기가 manifest에 싣도록 후속 변경할지.
   - 추천: 예. 기존 필드를 쓰므로 docs 작성 규칙을 늘리지 않는다.
   - 결정: 추천대로 승인(2026-12-07)
3. **범위 필드 없는 단일 대체 문서.** 기본 제외하고 `excluded`에 노출할지.
   - 추천: 예. 제외 + 노출.
   - 결정: 추천대로 승인(2026-12-07)
4. **drift 레포.** 제외할지, `stale` 표시로 남길지.
   - 추천: 제외. fail-closed이며 출력 `note`로 빈 결과를 설명한다.
   - 결정: 추천대로 승인(2026-12-07)
5. **finance·carelog status 칸.** docs 레포 정비 티켓에서 채울지.
   - 추천: 예. status가 없으면 전부 `uncertain`이 되어 리졸버가 쓸모없어진다.
   - 결정: 추천대로 승인(2026-12-07)
6. **순환·모순·귀속 불명 문서.** 제외할지, `uncertain`으로 노출할지.
   - 추천: `uncertain`으로 노출. 숨기면 대체 판정 오류를 사람이 볼 수 없다.
   - 결정: 추천대로 승인(2026-12-07)

## 8. 개정 (2026-12-08, RPL-357): 서버 경로

- 승인: Owner 2026-12-08 (RPL-357). 원래 결정(§1~§7)은 바꾸지 않는다. 이 절은 원격 MCP 도구 `knowledge_resolve`(서버 경로)에만 덧붙인다.
- CLI(`ohmyai knowledge resolve`)는 §3.1·§3.5를 그대로 따른다. `offline` 입력과 로컬 `origin/*` 기준도 CLI에만 남는다.
- 근거 설계: [oh-my-ai `docs/architecture/knowledge-mcp-tools.md` §5.0·§7·§8-6·7](https://github.com/ranikun-labs/oh-my-ai/blob/master/docs/architecture/knowledge-mcp-tools.md) (Draft). 구현 상태는 그 문서 §9를 따른다.

### 8.1 입력과 읽기 기준 (서버)

- 서버 도구 입력에서 `offline`을 뺀다. 서버에는 로컬 클론이 없어서 로컬 기준 입력이 의미가 없다.
- 서버는 GitHub에서 읽는다. 호출을 시작할 때 레포의 기본 브랜치 HEAD SHA를 하나 확정하고, manifest와 문서를 모두 그 SHA에서 읽는다. 한 호출 안에서 서로 다른 시점의 파일이 섞이지 않게 하기 위함이다.
- 읽기 전용이다. 서버 경로는 파일·브랜치·PR을 바꾸지 않는다. 쓰기 도구 `knowledge_init`은 이 ADR 범위 밖이며 별도 승인을 받는다.
- 숨은 비용: 호출마다 GitHub를 읽으므로 지연과 rate limit이 생긴다. 대신 오래된 로컬 클론이 옛 상태를 내놓는 문제가 없다.

### 8.2 실패 규칙: fail-closed (서버)

원칙: **"결과가 없음"은 "문서가 없음"이 아니다.** 레포를 읽지 못했거나 검증하지 못했으면 추측으로 판정하지 않는다.

- 레포마다 `coverage.state`를 보고한다. 값은 `ok`, `manifest_missing`, `structure_error`, `drift`, `unreachable`이다.
- 상세 사유는 oh-my-ai `scripts/lib/knowledge-github.mjs`의 `GITHUB_REASONS` 코드로 남기고, 상태는 그 코드의 `state`를 따른다.
  - `unreachable`: `github_unauthorized`(401), `github_forbidden`(403), `github_rate_limited`(429·한도), `github_not_found`(404), `github_unavailable`(5xx), `github_unexpected`, `network_error`, `timeout`
  - `structure_error`: `unsupported_remote`, `tree_truncated`, `gitignore_unsupported`, `nested_gitignore`, `too_large`, `internal_error`
  - `drift`, `manifest_missing`: §3.5과 같다.
- 실패한 레포의 문서는 결과에서 뺀다. 경고에 상태와 사유를 남긴다. 다른 레포는 계속 읽는다. 한 레포 실패가 전체 실패가 되지 않는다.
- 모든 레포가 실패하면 "결과 없음"으로 끝내지 않고, 레포를 읽지 못했다는 사실을 `note`에 명시한다.
- rate limit은 재시도 시각을 경고에 남긴다. 자동 재시도는 1회 이내다.
- 출력 계약의 정본은 oh-my-ai `contracts/knowledge-resolve.schema.json`(tool_schema_version 1)이다. 이 ADR의 §3.2는 그 계약과 맞춘다.

### 8.3 바뀌지 않는 것

- §3.4 선택 규칙 1~14, §3.2 출력의 기본 구조, §6 범위(개발 도구, 제품 Retrieval 아님)는 서버에도 그대로 적용한다.
