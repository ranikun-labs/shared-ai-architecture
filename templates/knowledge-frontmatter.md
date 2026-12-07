---
id: <레포 안에서 유일. 예: ADR-0001, DEC-0001, spec.auth-token>
type: <spec | adr | decision | history>
status: <draft | accepted | superseded | deprecated>
owner: <책임 역할 또는 팀>
supersedes: []
---

<!--
oh-my-ai knowledge 머리말 템플릿 (RPL-295).
- id 가 있는 문서만 knowledge-manifest.json 에 들어간다. adr/·decisions/·history/ 의 문서는 id 가 없으면 파일명에서 추론한다.
- 기존 키도 그대로 읽는다: adr_id·decision_id·document_id → id, document_status·lifecycle_status → status, artifact_type → type.
- superseded_by 는 적지 않는다. 목록 생성 때 supersedes 로부터 계산한다.
- 목록 갱신: ohmyai knowledge manifest <docs-repo> --apply / 검사: ohmyai knowledge check <docs-repo>
-->
