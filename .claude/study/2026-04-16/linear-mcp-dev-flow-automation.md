# Linear MCP 개발 플로우 자동화 구축

## 학습 환경
- 날짜: 2026-04-15 ~ 2026-04-16 / 관련 프로젝트: claude-workspace (글로벌 ~/.claude 인프라) / 기술·버전: Linear MCP (HTTP 원격, mcp.linear.app/mcp), Claude Code 에이전트 시스템, Linear API (GraphQL)

---

## 배경
기존 `dev-orchestrator` 개발 파이프라인은 `github-project-manager` 서브에이전트를 통해 GitHub Projects와만 연동되어 있었다. 팀원과 진행상황·태스크를 공유하기 위해 Linear을 사용하려는 요구가 있었고, 세 가지 질문을 중심으로 연동 가능성을 분석했다:
1. 개발 플로우 진행과 동시에 Linear를 자동으로 수정할 수 있는가?
2. 팀원 워크스페이스에 초대됐을 때도 MCP로 수정 가능한가?
3. 팀원이 Linear를 수정했을 때 개발 플로우에 반영 가능한가?

---

## 핵심 개념

### 1. Linear MCP 구조

Linear MCP는 **HTTP 원격 MCP 서버**(`https://mcp.linear.app/mcp`)로, OAuth 인증 기반이다. 플러그인 설치 → OAuth 인증 → 세션에서 도구 노출의 3단계를 거친다.

```
/plugin install linear@claude-plugins-official  →  /mcp (OAuth)  →  mcp__plugin_linear_linear__* 도구 32종 노출
```

### 2. `save_*` upsert 패턴

Linear MCP는 GitHub의 `create_*` / `update_*` 분리 구조와 달리 **`save_*` 하나로 create·update를 겸용**한다:

| 호출 방식 | 동작 |
|---|---|
| `save_issue(team, title, ...)` — `id` 없음 | **create** |
| `save_issue(id="CDS-42", state=...)` — `id` 있음 | **update** |

### 3. MCP 응답의 `id` 필드 = Linear identifier

스모크 테스트에서 확인: MCP 응답의 `id` 필드는 내부 UUID(`bc1fe577-...`)가 아닌 **Linear identifier(`CDS-1`)**를 반환한다. 모든 도구가 identifier를 수용하므로 UUID 별도 조회가 불필요하다.

### 4. `labels` 파라미터는 완전 덮어쓰기 (replace)

스모크 테스트 핵심 결과:

```
# 이전 상태: labels = ["type/feat", "priority/medium", "phase/ideate"]
save_issue(id="CDS-1", labels=["type/feat", "priority/medium", "phase/design"])
# 결과: labels = ["type/feat", "priority/medium", "phase/design"]
# → phase/ideate가 사라지고 phase/design만 남음 → 완전 덮어쓰기 확정
```

이는 `update_phase` action의 설계(현재 labels에서 `phase/*`만 치환한 새 배열 전달)가 정확히 동작함을 의미한다. 반면 `blocks`/`blockedBy`/`relatedTo`/`links`는 **append-only**로 동작한다.

### 5. Phase ↔ Linear workflow state 매핑

| Phase | Linear state | state type |
|---|---|---|
| ideate | Backlog | backlog |
| design | Todo | unstarted |
| implement | In Progress | started |
| review | In Review | started |
| docs | In Progress (재사용) | started |
| done | Done | completed |
| cancelled | Canceled | canceled |

다른 팀 대응을 위해 **퍼지 매칭 규칙** 적용: 이름 exact match → type 기반 → 라벨 fallback.

### 6. 4버킷 drift 분류 (pull action)

팀원 변경 감지 시 원격과 로컬의 차이를 4가지 버킷으로 분류:

| 버킷 | 내용 | 자동 반영 |
|---|---|---|
| **blocking** | 원격 이슈 취소·차단 | Phase 즉시 중단 |
| **mechanical** | state/labels/priority/assignee | 사용자 y/n 승인 후 반영 |
| **textual** | 제목·description·코멘트 변경 | 알림만, 파일 미변경 |
| **structural** | parentId 변경, 신규 서브이슈 | 알림만 |

### 7. 동기화 대상 결정 (dual-sync)

GitHub와 Linear 양쪽 섹션이 `progress.md`에 존재할 때 `sync_target` 필드로 결정:

| `sync_target` | `authoritative` | GitHub 동작 | Linear 동작 |
|---|---|---|---|
| `github` | — | 읽기·쓰기 | skip |
| `linear` | — | skip | 읽기·쓰기 |
| `both` | `linear` | pull만 (mirror) | 읽기·쓰기 |
| `both` | `github` | 읽기·쓰기 | pull만 (mirror) |

### 8. GraphQL 에러 파싱 규칙

Linear MCP 내부의 GraphQL 에러 응답 구조:

```json
{
  "response": {
    "errors": [{
      "message": "Entity not found: Issue",
      "extensions": {
        "type": "invalid input",
        "code": "INPUT_ERROR",
        "statusCode": 400,
        "userPresentableMessage": "Could not find referenced Issue."
      }
    }]
  }
}
```

`message` 접두 기반 매핑: `Entity not found: Issue` → `issue_not_found`, `Entity not found: Team` → `team_not_found` 등.

---

## 실제 적용

### 생성된 파일 목록

| 파일 | 역할 |
|---|---|
| `~/.claude/agents/dev/linear-project-manager.md` | 8개 action 에이전트 (bootstrap/create_issue/update_phase/close_issue/create_subissue/add_comment/sync_state/pull) |
| `~/.claude/templates/linear-project-template.md` | progress.md 스키마, 매핑표, 에러 코드, bootstrap 절차, dual-sync 정책 |
| `~/.claude/plans/linear-tool-inventory.md` | MCP 도구 32종 인벤토리 + sandbox 팀 메타 + 스모크 테스트 확정 사항 |
| `~/.claude/commands/project/linear-init.md` | `/project/linear-init` — 부트스트랩 |
| `~/.claude/commands/project/linear-sync.md` | `/project/linear-sync` — 정방향 동기화 |
| `~/.claude/commands/project/linear-pull.md` | `/project/linear-pull` — 역방향 동기화 |
| `~/.claude/commands/project/linear-status.md` | `/project/linear-status` — 상태 조회 |
| `~/.claude/docs/linear-integration-troubleshooting.md` | 에러 코드 16종 트러블슈팅 |

### 수정된 파일

| 파일 | 변경 내용 |
|---|---|
| `~/.claude/agents/dev/dev-orchestrator.md` | 동기화 대상 결정표, Phase 0/2/3/4/7 Linear 훅, Linear Pull 훅 규약, Phase 8 보고, 에스컬레이션 |
| `~/.claude/templates/dev-claude.md` | Linear Sync Rule + Linear Pull Rule 섹션 |
| `~/.claude/CLAUDE.md` | 이슈 동기화(GitHub/Linear) 문단 |
| `~/.claude/settings.json` | MCP 도구 29개 allow 권한 + `enabledPlugins.linear` |

### sandbox 실측 결과 (CDS 팀)

```
CDS-1: [Test] Linear MCP 연동 스모크 테스트 → Done
CDS-2: [HIGH] 테스트 서브이슈 — 입력 검증 누락 → In Progress (parent=CDS-1)
라벨: 16종 전부 생성 (phase/* 5, priority/* 4, type/* 4, severity/* 3)
코멘트: 3건 (MEDIUM 체크리스트, Phase 7 종료, 외부 수정 시뮬)
workspace slug: wqeqw → URL https://linear.app/wqeqw/issue/CDS-*/
```

---

## 주의사항

### 치명적 허점 2개 (수정 필요)

1. **mechanical drift 반영이 state만 저장됨**
   - `PROGRESS_MD_PERSISTED_FIELDS = ["state", "last_action", "last_sync_at", "last_pull_hash"]`
   - labels/priority/assignee/estimate 변경은 감지는 되지만 **progress.md에 저장되지 않음** → 다음 pull에서 같은 drift가 반복
   - **수정**: `PROGRESS_MD_PERSISTED_FIELDS`를 확장하고 스키마에 `cached_*` 필드 추가

2. **drift 계산 기준값(`cached_*`) 저장소가 스키마에 없음**
   - pull STEP 6에서 `local.cached_title`, `local.cached_description_hash`, `local.cached_comment_count` 등을 참조하지만 progress.md 스키마에 해당 필드가 정의되지 않음
   - 첫 pull 이후 diff 계산 기반이 없어 textual/structural drift 감지 불가
   - **수정**: template §2 스키마에 `cached_snapshot:` 블록 추가

### 중요 허점 2개 (개선 권장)

3. **이슈 속성 직접 수정 action 없음**: 제목·description·priority·assignee 수동 변경 경로 없음. `edit_issue` action 신설 필요

4. **이슈 취소(Canceled state) 경로 없음**: `close_issue`가 Done으로만 동작. `reason` 파라미터 또는 `cancel_issue` action 필요

### 기타

- **Linear에 delete_issue API 없음**: 삭제는 Linear 웹 UI에서만 가능 (MCP 서버의 제약)
- **실시간 감지 불가**: Claude Code에 이벤트 루프 없음 → webhook 수신 불가. 대안: `/loop 15m /project/linear-pull`
- **`labels`는 완전 덮어쓰기, 관계(`blocks` 등)는 append-only**: 이 비대칭을 혼동하면 버그 발생. Phase 전환 시 반드시 전체 라벨 배열 재구성
- **OAuth 토큰 만료**: `/mcp` 재인증 필요. 만료 시 세션 내 후속 Linear 훅은 자동 스킵, GitHub 훅은 영향 없음

---

## 참고 자료
- Linear MCP 서버: `https://mcp.linear.app/mcp` (HTTP 원격 MCP, OAuth)
- 계획서: `/Users/jeonghyeonseung/claude-workspace/linear-mcp-integration-plan.md`
- 태스크 로드맵: `/Users/jeonghyeonseung/claude-workspace/.claude/tasks/roadmap.md`
- Linear API 공식 문서: `https://developers.linear.app/docs/graphql/working-with-the-graphql-api`
- Claude Code 에이전트 표준: `~/.claude/commands/AGENTS.md`
