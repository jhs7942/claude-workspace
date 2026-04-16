⏺ 실제 설계 파일을 검토해 자동 관리와 팀원 반영 부분의 허점을 찾겠습니다.

  Searched for 2 patterns (ctrl+o to expand)

⏺ 두 파일을 실측 검토했습니다. 치명적 허점 2개 + 중요 허점 4개가
  발견되었습니다.

  A. 자동 태스크 관리 점검

  ✅ 정상 동작하는 부분

  ┌───────────────────┬─────────────────────────────┬──────────────────────┐
  │       항목        │         트리거 시점         │        action        │
  ├───────────────────┼─────────────────────────────┼──────────────────────┤
  │ 등록              │ Phase 0 기획 승인 직후      │ create_issue         │
  │ (Full/Partial)    │ (y/n/d)                     │                      │
  ├───────────────────┼─────────────────────────────┼──────────────────────┤
  │ 등록 (Minimal)    │ Phase 3 진입 직전 (y/n)     │ create_issue         │
  ├───────────────────┼─────────────────────────────┼──────────────────────┤
  │ Phase 전환        │ Phase 2/3/4/7 자동          │ update_phase         │
  ├───────────────────┼─────────────────────────────┼──────────────────────┤
  │ 서브이슈 생성     │ Phase 4 CRITICAL/HIGH 발견  │ create_subissue      │
  │                   │ 시 (y/n/d)                  │                      │
  ├───────────────────┼─────────────────────────────┼──────────────────────┤
  │ 코멘트 추가       │ Phase 4 MEDIUM 발견 시      │ add_comment          │
  │                   │ (y/n)                       │                      │
  ├───────────────────┼─────────────────────────────┼──────────────────────┤
  │ 종료              │ Phase 7 문서화 후 (y/n/d)   │ close_issue          │
  │                   │                             │ (state=Done)         │
  └───────────────────┴─────────────────────────────┴──────────────────────┘

  ❌ 누락된 기능

  1. 이슈 속성 직접 수정 경로 없음 (중요)

  현재 /project/linear-sync 서브커맨드는 create / phase / close / subissue /
  comment만 있습니다. 다음 케이스가 불가능:
  - 제목 오타 수정
  - description 보강
  - priority 직접 변경 (phase 전환이 아닌)
  - assignee 변경
  - estimate 조정
  - 라벨 추가/제거 (phase/* 외)

  원인: save_issue(id, ...)를 직접 노출하는 action이 에이전트에 없음.
  update_phase는 state+labels만 처리.

  수정안: linear-project-manager에 edit_issue action 추가 +
  /project/linear-sync edit <field> <value> 서브커맨드 신설.

  2. 이슈 취소(Canceled) 경로 없음 (중요)

  - close_issue는 state=Done으로 고정
  - 실수로 만든 이슈나 요구사항이 사라진 이슈를 Canceled로 보낼 수 없음
  - state_map.cancelled는 스키마에 있으나 실제 호출 경로 없음

  수정안: close_issue에 reason: "completed" | "cancelled" 파라미터 추가, 또는
  cancel_issue 별도 action.

  3. 이슈 삭제 — MCP 범위 밖

  Linear MCP에는 delete_issue 도구가 없습니다(인벤토리 §3에서 확인:
  delete_comment, delete_attachment만 존재). 삭제는 Linear 웹 UI에서만 가능.
  이는 설계 한계가 아니라 MCP 서버의 제약입니다.

  B. 팀원 수정 반영 점검

  ✅ 감지 메커니즘은 갖춰짐

  ┌────────────────────┬───────────────────────────────────────────────────┐
  │        시점        │                       동작                        │
  ├────────────────────┼───────────────────────────────────────────────────┤
  │ 세션 재개          │ pull(apply=false) 자동 1회                        │
  ├────────────────────┼───────────────────────────────────────────────────┤
  │ Phase 2/3/4/7 전이 │ pull(apply=false) 역방향 훅 선행                  │
  │  직전              │                                                   │
  ├────────────────────┼───────────────────────────────────────────────────┤
  │ 수동               │ /project/linear-pull [--apply]                    │
  ├────────────────────┼───────────────────────────────────────────────────┤
  │ 주기 폴링          │ /loop 15m /project/linear-pull (사용자가          │
  │                    │ 명시적으로 걸어야 함)                             │
  └────────────────────┴───────────────────────────────────────────────────┘

  ❌ 치명적 허점

  4. mechanical 반영이 실제로는 state만 저장됨 ⚠️  치명적

  linear-project-manager.md §Action: pull STEP 10:

  PROGRESS_MD_PERSISTED_FIELDS = ["state", "last_action", "last_sync_at",
  "last_pull_hash"]

  비교 필드 목록에는 state, labels, assignees, priority, estimate 5개가 있지만,
   progress.md에 실제 저장되는 건 state 하나뿐입니다. 나머지(labels, priority,
  assignee, estimate)는 "drift 알림에만 사용"으로 처리.

  결과:
  - 팀원이 Linear에서 priority를 high → critical로 바꿔도 → 감지는 되지만
  progress.md에는 저장 안 됨 → 다음 pull에서 같은 drift가 계속 감지됨
  - 팀원이 assignee를 Alice → Bob으로 바꿔도 동일
  - 팀원이 labels를 추가해도 동일

  사용자가 "반영" 승인을 눌러도 state 외에는 저장되지 않아 승인이 무의미합니다.

  5. cached_* 필드 저장소가 스키마에 없음 ⚠️  치명적

  pull STEP 6의 textual/structural 분류 로직:

  if remote.title != local.cached_title: ...
  if sha256(remote.description) != local.cached_description_hash: ...
  if len(remote.comments) > local.cached_comment_count: ...
  if remote.parentId != local.cached_parentId: ...

  그런데 progress.md § Linear 스키마(template §2.1)에 cached_title,
  cached_description_hash, cached_comment_count, cached_parentId,
  cached_labels, cached_assignees, cached_priority 같은 기준값 저장 필드가
  없습니다.

  결과:
  - 첫 pull에서는 비교 대상이 없어 모든 필드가 "drift"로 오판될 수 있음
  - 또는 로직이 undefined 비교로 false negative
  - 결국 textual/structural drift가 아예 감지되지 않음

  6. Phase 3 Linear 전용 섹션 부재 (중요)

  dev-orchestrator.md에 🎯 Linear 동기화 트리거 (Phase 0/2/4/7) 는 별도
  섹션으로 있으나 Phase 3 진입 직전용 Linear 전용 섹션은 없습니다. 대신 기존
  GitHub Phase 3 섹션 내부에 "Linear 활성 시"·"Full/Partial 모드 + Linear 활성"
   서브섹션으로 섞여 있어 흐름 파악이 어렵습니다.

  영향: Phase 3 진입 시 역방향 pull 훅이 Linear용으로 명확히 실행되는지 모호.
  Full/Partial 모드의 design→implement update_phase 호출이 GitHub 훅 안쪽에
  묻혀 있습니다.

  7. 실시간성 부재

  - Linear webhook 미지원 (Claude Code 이벤트 루프 부재)
  - Phase 3 구현이 1시간 걸리는 동안 팀원 변경은 감지되지 않음
  - 사용자가 /loop 15m /project/linear-pull을 명시적으로 걸지 않으면 세션 중간
  감지 없음

  ---
  심각도별 요약

  ┌─────┬────────────────────┬────────┬────────────────────────────────────┐
  │  #  │        허점        │ 심각도 │            수정 난이도             │
  ├─────┼────────────────────┼────────┼────────────────────────────────────┤
  │     │ mechanical 반영이  │ 🔴     │ Small —                            │
  │ 4   │ state만 저장됨     │ 치명적 │ PROGRESS_MD_PERSISTED_FIELDS 확장  │
  │     │                    │        │ + ## Linear 스키마에 cached_* 추가 │
  ├─────┼────────────────────┼────────┼────────────────────────────────────┤
  │     │ cached_* 기준값    │ 🔴     │ Small — template §2 스키마 확장 +  │
  │ 5   │ 저장소 부재        │ 치명적 │ STEP 2/10에 cached 필드 read/write │
  │     │                    │        │  명시                              │
  ├─────┼────────────────────┼────────┼────────────────────────────────────┤
  │     │ 이슈 속성 직접     │ 🟠     │ Medium — edit_issue action 신설 +  │
  │ 1   │ 수정 action 부재   │ 중요   │ /project/linear-sync edit          │
  │     │                    │        │ 서브커맨드                         │
  ├─────┼────────────────────┼────────┼────────────────────────────────────┤
  │     │ 이슈               │ 🟠     │ Small — close_issue에 reason       │
  │ 2   │ 취소(Canceled)     │ 중요   │ 파라미터 추가 또는 cancel_issue    │
  │     │ 경로 부재          │        │ 신설                               │
  ├─────┼────────────────────┼────────┼────────────────────────────────────┤
  │     │ Phase 3 Linear     │ 🟡     │ Small — dev-orchestrator.md 구조   │
  │ 6   │ 섹션이 GitHub 섹션 │ 보통   │ 정리                               │
  │     │  내부에 섞임       │        │                                    │
  ├─────┼────────────────────┼────────┼────────────────────────────────────┤
  │ 7   │ 실시간 감지 부재   │ 🟡     │ 설계 한계 (해결 = 사용자가 loop    │
  │     │                    │ 보통   │ 수동 설정)                         │
  ├─────┼────────────────────┼────────┼────────────────────────────────────┤
  │     │                    │ ⚪     │                                    │
  │ 3   │ 이슈 삭제 경로     │ 설계   │ MCP 범위 밖 (Linear 웹 UI 사용)    │
  │     │                    │ 한계   │                                    │
  └─────┴────────────────────┴────────┴────────────────────────────────────┘

  권장 수정 순서

  1. 허점 4, 5 즉시 수정: progress.md 스키마 확장 + pull STEP 2/10 로직 명시 —
  안 하면 역방향 동기화가 사실상 작동 안 함
  2. 허점 1, 2 추가: edit_issue / cancel 경로 신설 — 실용성 크게 향상
  3. 허점 6 구조 정리: Phase 3 Linear 섹션 분리 — 가독성·유지보수성
  4. 허점 7 문서화: 트러블슈팅 가이드에 "장시간 작업 시 /loop 권장" 명시 이미
  되어 있음, 추가 조치 불필요

  진행할까요? 치명적 2개(#4, #5)만 먼저 수정하는 것을 권장하며, 허점 1·2까지
  포함할지는 선택입니다.