# 검수 교훈 기록 (review-lessons)

- 계약: [검수 교훈 Knowledge Push 계약](https://github.com/ranikun-labs/oh-my-ai/blob/dev/docs/contracts/review-knowledge-push.md)
- 사람·Main이 수동 기록, 자동 전송 없음

---

## 금지 단언을 문자열 정리로 지우면 재유입 방지가 사라진다

- 요지: 옛 용어를 검색해 지울 때, 일치한 줄이 "다시 들어오면 안 된다"는 금지 단언인지 먼저 확인한다. 금지 단언이면 지우지 않고 유지한다.
- 적용 범위: 용어·계약 정리 작업
- 출처: [oh-my-ai PR #610](https://github.com/ranikun-labs/oh-my-ai/pull/610) (RPL-401, 병합됨), `scripts/test-dev-main-flow-jira-closure-contract.mjs`의 금지 목록(`proofPhrases`)
- 상태: candidate
- 재확인 조건: 같은 패턴이 다른 PR에서 다시 확인되거나 Owner가 수락하면 verified로 올린다. (정본: oh-my-ai `docs/contracts/review-knowledge-push.md` §5)

## 정책 전환 뒤 스킬 본문이 옛 뜻을 남기면 반대로 지시한다

- 요지: 정본과 코드를 바꿔도 같은 규칙을 설명하는 스킬 본문이 남으면 반대 지시가 된다. 전환할 때는 단어가 아니라 뜻으로 스킬·지침·템플릿을 대조한다.
- 적용 범위: 정책·계약 전환
- 출처: [oh-my-ai PR #604](https://github.com/ranikun-labs/oh-my-ai/pull/604) (RPL-401, 병합됨) 이후 oh-my-ai dev 0383837의 `skills/dev-main-flow/SKILL.md` 104·106행. 이 두 행은 PR 코멘트를 증거로 인정하지 않는다고 적는다. 정본은 `docs/contracts/review-merge-responsibility.md` §3(REQUIRED 검수 기록은 PR 코멘트이고 병합 가드가 읽는다)이다. 스킬 본문 104·106행이 옛 뜻이었다. `skills/agent-review/SKILL.md`는 정본과 같은 뜻으로 적는다. 근거 결정: 2026-12-21 Owner 결정 RPL-401 (D1 검수 정책 ADVISORY·REQUIRED, D3 검수 결과는 PR에 최소 기록), [harness-foundation-docs `docs/decisions/decision-log.md`](https://github.com/ranikun-labs/harness-foundation-docs/blob/dev/docs/decisions/decision-log.md) 의 "DEC 번호 미정(RPL-401)" 항목(dev, DEC 번호는 병합 시 부여).
- 상태: candidate
- 재확인 조건: 같은 패턴이 다른 PR에서 다시 확인되거나 Owner가 수락하면 verified로 올린다. (정본: oh-my-ai `docs/contracts/review-knowledge-push.md` §5)
