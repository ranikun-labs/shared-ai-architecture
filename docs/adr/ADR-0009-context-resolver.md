# ADR-0009 — Context Resolver: 작업 주제별 유효 문서 선택 계약

| 항목 | 값 |
| --- | --- |
| status | Proposed |
| jira | RPL-307 (parent RPL-294) |
| predecessor | [ADR-0003](ADR-0003-retrieval-knowledge-runtime-ownership-lifecycle.md) (제품 런타임 Retrieval 소유), [ADR-0008](ADR-0008-docs-repo-orchestration.md) (docs 레포 4칸 구조) |
| ADR namespace | shared-ai-architecture 로컬 (`ADR-000N`) |
| scope | 하네스(oh-my-ai)가 docs 레포의 `knowledge-manifest.json`을 읽어, 작업 주제에 맞는 현재 유효한 정본·ADR·결정만 고르는 계약 (설계만) |
| 구현 | 범위 밖 (§6). 코드·DB·제품 런타임 변경 없음 |

---

## 1. Status

**Proposed.** 설계 초안이다. Owner 승인 전에는 구현하지 않는다.
이 ADR은 "무엇을 입력받아 무엇을 돌려주는지"와 "대체된 문서를 어떻게 다루는지"만 정한다.
검색 방식, 구현 위치, manifest 스키마 확장은 후속 티켓으로 넘긴다.

## 2. Context

문제: AI 세션이 작업을 시작할 때 주제에 맞는 현재 기준 문서를 찾지 못한다.
그 결과 대체된 ADR을 근거로 삼거나, 레포를 여러 번 훑으며 시간을 쓴다.

실제 manifest 4개(fresh `origin/main` 기준)를 확인한 결과는 다음과 같다.

| 레포 | 문서 수 | status 상태 | 대체 관계 |
| --- | --- | --- | --- |
| harness-foundation-docs | 15 | accepted 12, draft 1(decision-log), null 2 | superseded_by 있는 항목 5건 |
| shared-ai-architecture | 8 | accepted 8 | 없음 |
| finance-harness-architecture | 5 | 전부 null | 없음 |
| carelog-architecture | 3 | 전부 null | 없음 |

확인된 사실은 다음과 같다.

- **superseded 상태가 manifest에 없다.** 대체된 문서도 `status`는 `accepted`로 남는다. 대체 여부는 `superseded_by` 배열로만 드러난다. "status가 superseded인 문서는 제외"라는 규칙만으로는 아무것도 걸러지지 않는다.
- **부분 대체는 본문에만 있다.** foundation ADR-0013 본문의 `> **Partial supersession:**` 블록(§70, §74, §222)과 ADR-0012 §49가 범위를 설명한다. manifest에는 범위 필드가 없다.
- **참조의 부가 설명이 버려진다.** `knowledge.mjs`의 `refsOf`는 참조 문자열의 앞 id 토큰만 남긴다. `ADR-0017 (partial; …)`처럼 적어도 manifest에는 `ADR-0017`만 남는다.
- **`superseded_by` 계산 규칙.** 생성기는 `supersedes`에서 역방향으로 `superseded_by`를 계산한다. 중복 id, 없는 대상만 오류로 본다. 순환 참조는 검사하지 않는다.
- **status 미매핑.** finance·carelog는 상태 칸이 없어 전부 `null`이다. foundation의 `in_review`(ADR-0022, ADR-0024)도 `null`로 떨어진다.
- **drift 검사.** `knowledge check`는 manifest를 재생성해 현재 파일과 비교한다. 다르면 exit 1이다.
- **id 충돌 위험.** 지금은 충돌이 없다. foundation은 `ADR-00NN`(11부터), shared는 `ADR-000N`, finance는 `ADR-00N`, carelog는 `ADR-CNN`을 쓴다. 번호 체계가 다르지만 전역 유일성은 보장되지 않는다.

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

### 3.2 출력 계약

```json
{
  "schema_version": 1,
  "query": { "topic": "rpl-307 설계", "repos": ["shared-ai-architecture"] },
  "coverage": { "shared-ai-architecture": { "state": "ok", "manifest_sha": "92c33c2" } },
  "results": [
    {
      "ref": "shared-ai-architecture:ADR-0003",
      "repo": "shared-ai-architecture",
      "path": "docs/adr/ADR-0003-retrieval-knowledge-runtime-ownership-lifecycle.md",
      "id": "ADR-0003",
      "type": "adr",
      "status": "accepted",
      "status_raw": "Accepted",
      "eligibility": "effective",
      "effective_scope": null,
      "superseded_by": [],
      "matched": ["retrieval", "knowledge"]
    }
  ],
  "excluded": [
    { "ref": "harness-foundation-docs:ADR-0012", "reason": "superseded_unscoped", "superseded_by": ["harness-foundation-docs:ADR-0017"] }
  ],
  "warnings": [
    { "repo": "finance-harness-architecture", "code": "unmapped_status", "message": "status null: 불확실로 표시" }
  ]
}
```

- `eligibility`는 세 값 중 하나다. `effective`는 사용 가능, `partial`은 `effective_scope`만 사용 가능, `uncertain`은 사람이 확인 후 사용이다.
- 결과에 쓰지 않은 문서는 `excluded`에 이유와 대체 문서를 남긴다. 조용히 버리지 않는다.
- `coverage`는 레포마다 결과 상태를 보고한다. 일부 레포가 빠졌다면 성공으로 보이지 않게 한다.

### 3.3 레포 간 조회

**레포 등록 위치.**

- 추천: ADR-0008 §3.1 연결표를 재사용한다. oh-my-ai 설정 파일 1개에 `repo-id → 원격 주소 → 기본 브랜치`를 둔다. 새 등록 파일을 만들지 않으므로 목록이 한 곳에만 있다.
- 대안 A: 각 docs 레포가 자기 manifest URL을 공개하고, 하네스는 허브 인덱스 없이 그 URL만 읽는다. 등록 파일은 없어지지만 레포마다 URL 규칙을 따로 관리해야 한다.
- 대안 B: 사용자 로컬 private profile에 경로를 둔다. 공개 레포에 개인 경로를 적지 않는다는 장점이 있지만, 팀 전체가 같은 결과를 얻기 어렵다.
- 버리는 것: 대안 A의 자동 발견 편의성. 레포 추가 빈도가 낮아 등록 파일 1개의 비용이 더 작다.
- 의존성: ADR-0008 §3.1은 연결표를 "후보"로 둔다. 확정 전에는 이 계약의 레포 목록도 후보다.

**읽기 기준.** 로컬 작업 트리가 아니라 `origin/<기본 브랜치>`의 `knowledge-manifest.json`을 `git show`로 읽는다. 로컬 클론이 오래되어도 결과가 옛 상태로 나오지 않게 한다. 결과에는 `manifest_sha`를 남긴다.

**레포 간 id 충돌.** 참조 키는 `repo-id:id`다. 같은 id가 다른 레포에 있어도 충돌하지 않는다.

- 레포 안에서의 유일성만 생성기가 검사한다. 레포를 넘는 `supersedes`는 반드시 `repo-id:id` 형식으로 쓴다.
- foundation의 전역 번호와 shared의 로컬 번호는 같은 키 공간에 섞이지 않는다.

### 3.4 선택 규칙

판정은 위에서 아래 순서로 한다.

| 조건 | eligibility | 결과 포함 |
| --- | --- | --- |
| status `deprecated`, 또는 `retired` 매핑 | 제외 | `excluded` |
| status `draft`(Proposed 포함) | draft | `include.draft=true`일 때만 |
| status 없음(`null`) 또는 미매핑 | uncertain | 포함, 경고. 자동 인용 금지 |
| `accepted`이고 `superseded_by` 비어 있음 | effective | 포함 |
| `superseded_by` 있음, 범위 미선언 | 기본 제외 | `excluded`에 `superseded_unscoped`로 대체 문서 표시 |
| `superseded_by` 있음, 구조화된 partial 범위 선언 | partial | 포함. `effective_scope`에 남은 범위 |
| `superseded_by` 있음, 구조화된 full 범위 선언 | 제외 | `excluded` |

- 부분 대체의 범위는 **구조화 필드로만 읽는다.** 본문 문장을 파싱하지 않는다. 문장 파싱은 문서 문구 한 글자에 따라 판정이 바뀌어 취약하다.
- 구조화 필드(예: `supersedes_scope: [{id, scope: full|partial, remaining}]`)는 현재 스키마에 없다. 도입은 §6 후속이다.
- 범위가 선언되지 않은 대체 문서를 기본 제외하는 것은 재현율 위험을 낳는다. 대신 `excluded`에 대체 문서와 이유를 남겨 AI나 사람이 되살릴 수 있게 한다.

### 3.5 실패 모드

| 실패 | 동작 |
| --- | --- |
| manifest drift (`knowledge check` exit 1) | 그 레포를 제외하고 `coverage.state=drift` 경고. 옛 manifest로 대체 상태를 판정하면 대체된 문서가 살아날 수 있으므로 fail-closed로 한다. |
| manifest 없음 | 레포 제외, `manifest_missing`. 파일명 스캔으로 대신하지 않는다. 스캔은 대체 관계를 무시하므로 옛 문서를 되살린다. |
| 없는 문서 (manifest 경로에 파일 없음) | 해당 항목 제외, `doc_missing`. 같은 상황은 drift로도 잡힌다. |
| 순환 supersedes (A→B→A) | 순환에 든 문서 전부 `uncertain`, 경고. 현재 생성기는 순환을 검사하지 않는다(§6 후속). |
| 레포 접근 불가 (fetch 실패, 인증) | 레포를 `coverage.state=unreachable`로 표시. `offline=true`면 로컬 `origin/*`을 쓰고 그 사실을 결과에 남긴다. |
| 오래된 로컬 클론 | 질의 시 fetch한다. fetch가 실패하면 `stale_clone`과 로컬 SHA를 표시한다. 성공처럼 보이지 않게 한다. |
| status 미매핑 | `uncertain`, `status_raw` 원문 보존 |

## 4. Consequences

좋아지는 점:

- 다음 세션이 대체된 문서를 근거로 쓰는 일이 줄어든다.
- 제외 이유가 `excluded`에 남아 판단 근거를 추적할 수 있다.

숨은 비용:

- 현재 manifest는 대체 범위를 담지 못한다. 구조화 필드를 넣으려면 docs 레포 작성 규칙과 생성기를 함께 바꿔야 한다(유지보수 결합).
- 연결표(§3.3)가 낡으면 잘못된 레포를 읽는다. ADR-0008 §3.1과 같은 위험이다.
- 범위 미선언 대체를 기본 제외하면 일부 유효한 문서가 빠진다. `excluded` 노출로 완화하지만 완전히 없애지는 못한다.
- `topic` 매칭은 manifest에 제목·키워드 필드가 없어 현재로선 제목을 따로 읽어야 한다(성능·정확도 비용).

## 5. Alternatives

- **manifest를 쓰지 않고 파일을 스캔한다.** 대체 관계를 잃는다. 기각.
- **본문에서 Partial supersession 문장을 파싱한다.** 문장 한 글자에 따라 판정이 바뀐다. 기각.
- **모든 대체 문서를 결과에 넣고 표시만 한다.** 노이즈가 커서 작업 시작 시 읽는 양이 늘어난다. 기각. 기본 제외 + `excluded` 노출을 택한다.
- **drift가 있어도 옛 manifest로 계속 응답한다.** 빠른 응답을 얻지만 대체 판정이 틀릴 수 있다. 기각.

## 6. 범위 밖 · 후속

- 구현 위치: oh-my-ai `knowledge` 하위 명령 후보 (`ohmyai knowledge resolve`). 별도 구현 티켓.
- 검색 방식: 키워드 기반으로 시작하고 임베딩은 필요가 확인되면 따로 판단한다. 별도 티켓.
- manifest 확장 (별도 티켓): `supersedes_scope` 구조화 필드, 순환 검사, `title` 또는 `keywords` 필드.
- docs 레포 정비 (별도 티켓): finance·carelog 상태 칸 추가, foundation `in_review` 매핑 결정.
- **이 ADR과 ADR-0003의 관계.** ADR-0003은 제품 런타임의 corpus 소유와 Retrieval 실행을 다룬다. 이 ADR은 하네스가 docs 레포를 읽는 개발 도구 계약이다. 제품 corpus·embedding·index·tenant 경계를 다루지 않으며 ADR-0003의 소유 결정을 바꾸지 않는다.

## 7. Trade-off, 추천, Owner 결정 필요 항목

추천 요약:

- 레포 목록: ADR-0008 연결표 재사용 (대안 A·B보다 목록이 한 곳에 있다).
- 부분 대체: 구조화 필드로 선언, 본문 파싱 금지.
- 범위 미선언 대체: 기본 제외 + `excluded` 노출.
- drift 레포: 제외 (fail-closed).
- status 없음: `uncertain` 표시, 자동 인용 금지.
- 검색: 키워드 시작, 임베딩은 별도 판단.

Owner 결정 필요:

1. 레포 목록을 ADR-0008 연결표로 확정할지 (ADR-0008 §8과 같은 결정).
2. `supersedes_scope` 구조화 필드를 docs 레포 작성 규칙에 넣을지.
3. 범위 미선언 대체 문서를 기본 제외할지 (추천: 제외 + 노출).
4. drift 레포를 제외할지, `stale` 표시로 남길지 (추천: 제외).
5. finance·carelog의 status 칸을 docs 레포 정비 티켓에서 채울지.
