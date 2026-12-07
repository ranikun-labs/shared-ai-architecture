# Decisions

Owner 의사결정 로그. 추가만 한다. 한 줄 형식: 날짜 · 결정 · 근거 링크 · Jira 키.
- 2026-12-07 · Owner 결정: 결정 기록 위치 확정. shared-ai-architecture·carelog-architecture는 `docs/decisions/`, finance-harness-architecture는 기존 `decision-log.md`, harness-foundation-docs는 결정 기록이 생길 때 정한다. 이 결정은 ADR-0008 §3.2 위치 후보 표(carelog `decisions/` 포함)를 대체한다 · 근거: `docs/adr/ADR-0008-docs-repo-orchestration.md` §3.2, https://github.com/ranikun-labs/shared-ai-architecture/pull/14 · RPL-306
- 2026-12-07 · Owner 결정: 승인된 ADR의 머리말(YAML front matter)에서 supersedes·superseded_by와 그에 따른 superseded_scope 정정만 본문 변경 없이 허용한다. 그 밖의 필드와 본문은 포함하지 않는다 · 근거: https://github.com/ranikun-labs/harness-foundation-docs/pull/59, https://github.com/ranikun-labs/harness-foundation-docs/pull/60 · RPL-271
- 2026-12-07 · Owner 결정: ADR-0009 Context Resolver 설계 승인, §7 결정 6개 추천대로 확정 · 근거: `docs/adr/ADR-0009-context-resolver.md`, https://github.com/ranikun-labs/shared-ai-architecture/pull/16 · RPL-307
- 2026-12-07 · Owner 결정: knowledge 도구는 frontmatter·메타데이터 표에 상태가 없으면 문서 첫머리(H1 다음~첫 섹션 전)의 `Status:` 줄도 상태로 읽는다. finance ADR처럼 상태가 본문 한 줄에만 있는 문서를 고치지 않고 읽기 위함 · 근거: https://github.com/ranikun-labs/oh-my-ai (RPL-320 도구 PR, 병합 후 링크 보강) · RPL-320
- 2026-12-07 · Owner 결정: 문서 상태 `in_review`(검토 중)는 문서 값을 바꾸지 않고 도구가 draft로 분류한다(원문 값은 status_raw로 보존) · 근거: harness-foundation-docs ADR-0022·ADR-0024 · RPL-320
- 2026-12-07 · Owner 결정: 승인된 ADR 머리말의 본문 변경 없는 정정 허용 범위에 remaining_valid_scope를 추가한다(superseded_scope와 짝인 칸). 위 RPL-271 결정을 넓히며 그 밖의 필드와 본문은 여전히 포함하지 않는다 · 근거: harness-foundation-docs ADR-0017·ADR-0021 · RPL-320
