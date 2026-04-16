# Linear MCP 개발 플로우 연동 계획서

- 작성일: 2026-04-15
- 대상: `~/.claude/` 글로벌 개발 파이프라인
- 목적: `dev-orchestrator` 기반 개발 플로우를 Linear MCP와 연동하여, 팀 협업 태스크 관리 자동화
- 기준 문서: 이전 세션의 가능성 분석 및 허점 분석 결과

---

## 1. 목표

1. **자동 반영**: `dev-orchestrator`의 Phase 전환에 맞춰 Linear 이슈·상태·코멘트가 자동 갱신된다.
2. **팀원 워크스페이스 호환**: 본인이 초대된 팀원 워크스페이스에서도 동일하게 동작한다.
3. **역방향 감지**: 팀원이 Linear에서 수정한 내용을 Phase 경계(또는 옵션 폴링)에서 감지해 `progress.md`에 반영한다.
4. **기존 GitHub 연동과 공존**: 선택적으로 `sync_target`을 통해 GitHub 단독 / Linear 단독 / 병행(authoritative=linear) 중 택일.

## 2. 비범위 (Out of Scope)

- 기존 GitHub Projects 이슈의 Linear 일괄 백필 (수동 import로 대응)
- Linear Webhook 실시간 수신 (Claude Code 이벤트 루프 부재)
- Linear Insights / Roadmap / Initiative 수준의 상위 오브젝트 관리

---

## 3. 현재 상태 스냅샷

| 항목 | 상태 | 근거 |
|---|---|---|
| Linear 플러그인 설치 | ❌ 미설치 | `installed_plugins.json`에 skill-creator만 존재 |
| Linear 마켓플레이스 등록 | ✅ 검색 가능 | `external_plugins/linear/` 디렉토리 확인 |
| Linear MCP 엔드포인트 | HTTP 원격 | `https://mcp.linear.app/mcp` (OAuth 기반) |
| Linear MCP 도구 스키마 | ❓ 런타임 결정 | 서버가 tools/list로 반환. 설치 전까지 확인 불가 |
| 기존 `github-project-manager` | ✅ 가동 중 | 855줄, 8개 action |
| `dev-orchestrator` GitHub 훅 | ✅ 구현됨 | Phase 0/2/3/4/7에서 서브에이전트 호출 |

---

## 4. 핵심 설계 결정

### 4.1 신규 구성요소

- **에이전트**: `~/.claude/agents/dev/linear-project-manager.md`
- **템플릿**: `~/.claude/templates/linear-project-template.md`
- **커맨드**: `~/.claude/commands/project/linear-init.md`, `linear-sync.md`, `linear-pull.md`, `linear-status.md`
- **오케스트레이터 분기**: `~/.claude/agents/dev/dev-orchestrator.md` Phase 0/2/3/4/7 훅 수정
- **설정**: `~/.claude/settings.json`에 Linear MCP 도구 권한 추가

### 4.2 진실의 원천 정책

- `progress.md`가 단일 진실 공급원. Linear는 거울(mirror).
- `progress.md`에 `## Linear` 섹션 신설. 스키마:
  ```yaml
  sync_target: linear                    # github | linear | both
  authoritative: linear                  # both일 때만 의미
  workspace_url: https://linear.app/acme
  team_key: ENG
  team_id: team_abc123
  linear_project_id: prj_xyz789          # Linear의 Project (선택)
  current_issue_id: issue_aaa111
  current_issue_identifier: ENG-42
  state_map:
    ideate: state_backlog_id
    design: state_todo_id
    implement: state_in_progress_id
    review: state_in_review_id
    docs: state_in_progress_id
    done: state_done_id
  label_map:
    "type/feat": label_id_1
    "priority/high": label_id_2
    "phase/ideate": label_id_3
  user_map:
    jeonghyeonseung: user_id_1
  last_action: create_issue
  last_sync_at: 2026-04-15T13:40:00Z
  last_pull_hash: sha256:...
  ```
- 캐시: `.claude/cache/linear-fields.json` (team, workflow states, labels, users 휘발성 캐시)

### 4.3 Phase ↔ Linear State 매핑 원칙

Linear workflow state는 팀별 커스터마이즈되므로 **고정 매핑 금지**. 규칙:

1. bootstrap 시 대상 팀의 workflow state 목록을 조회
2. 각 Phase에 대해 이름 기반 fuzzy match로 최적 state 탐색
   - `ideate` → Backlog / Ideas / Triage 순 우선
   - `design` → Todo / Spec / Planned
   - `implement` → In Progress / Doing / Building
   - `review` → In Review / Code Review / Testing
   - `docs` → In Progress 재사용 (문서화는 별도 state 잘 안 둠)
   - `done` → Done / Closed / Completed
3. 매칭 실패 시 **라벨로 fallback** (`phase/ideate` 등 팀에 label 생성) + state는 가장 가까운 것 사용
4. 결과를 `progress.md`의 `state_map`에 캐싱하고 이후 호출은 이것만 사용

### 4.4 Priority/Estimate 매핑표

**Priority** (GitHub 라벨 → Linear int):
| GitHub | Linear |
|---|---|
| `priority/critical` | 1 (Urgent) |
| `priority/high` | 2 (High) |
| `priority/medium` | 3 (Medium) |
| `priority/low` | 4 (Low) |
| 없음 | 0 (No priority) |

**Estimate** (GitHub Size → Linear estimate):
| GitHub | Linear |
|---|---|
| XS | 1 |
| S | 2 |
| M | 3 |
| L | 5 |
| XL | 8 |

### 4.5 Dual-sync 충돌 정책

- `sync_target: both` 허용하되, **authoritative 쪽만 쓰기** 가능
- 비authoritative 쪽은 read-only 미러. `pull` action만 동작
- 기본 권장값: `linear`가 authoritative (팀 협업이 주목적인 상황)

---

## 5. 에이전트 action 목록

`linear-project-manager`는 `github-project-manager`의 8 action 셋에 대응:

| action | 역할 | Linear 도구 호출 (후보) |
|---|---|---|
| `bootstrap` | 팀/프로젝트/상태·라벨 매핑 초기화, 캐시 생성, `progress.md` `## Linear` 섹션 기록 | `teams.list`, `workflowStates.list`, `issueLabels.list`, `users.list` |
| `create_issue` | Phase 0에서 이슈 생성 | `issues.create` |
| `update_phase` | Phase 라벨·state 전환 + 전환 코멘트 | `issues.update`, `comments.create` |
| `create_subissue` | review.md의 CRITICAL/HIGH를 parentId로 서브이슈화 | `issues.create(parentId=...)` |
| `add_comment` | MEDIUM 체크리스트 코멘트 | `comments.create` |
| `close_issue` | 이슈 Done + 종료 코멘트 | `issues.update(stateId=done)`, `comments.create` |
| `sync_state` | read-only drift 조회 | `issues.get` |
| `pull` | 4버킷 drift 분류 + mechanical 자동 반영 | `issues.get`, `comments.list` |

> 실제 도구 이름은 **조사 단계(§6 Phase A)** 에서 확정.

---

## 6. 구현 로드맵

### Phase A — 조사 및 인증 (1 세션)

1. **플러그인 설치**
   - `/plugin install linear@claude-plugins-official`
   - `installed_plugins.json` 확인
2. **OAuth 인증**
   - `/mcp` → Linear 선택 → 브라우저 OAuth 로그인
3. **도구 인벤토리 조사**
   - 새 세션 열고 시스템 리마인더의 deferred tool 목록에서 `linear` 관련 도구 이름·파라미터 확보
   - 결과를 `~/.claude/plans/linear-tool-inventory.md`에 기록
4. **Sandbox 팀 준비**
   - 개인 Linear 워크스페이스에 `claude-dev-sandbox` 팀 생성
   - workflow state, 기본 라벨, 테스트 사용자 확인
5. **완료 기준**: 도구 이름 확정 + sandbox 팀 ID 확보 + OAuth 세션 유지 확인

### Phase B — 설계 (1 세션)

1. `linear-project-template.md` 작성
   - `## Linear` 섹션 스키마, 매핑표, 에러 코드표 포함
2. `linear-project-manager.md` 초안 작성
   - `github-project-manager.md`를 베이스로 복제
   - Bash(`gh`) 호출부를 Phase A에서 확정한 MCP 도구 호출로 치환
   - 임시파일(`/tmp/gpm-*.md`) 의존 제거 (MCP는 문자열 직접 전달)
   - dry_run 래퍼: 호출 직전 인터셉트 → 로그만 쓰고 `{ok: true, dry_run: true}` 반환
3. 에러 코드 셋 확정 (§7 참조)
4. `agent-validator` 서브에이전트로 구조 검증
5. **완료 기준**: validator 통과, 코드리뷰 self-check 통과

### Phase C — 오케스트레이터 통합 (1 세션)

1. `dev-orchestrator.md` 분기 추가
   - Phase 0 훅: `progress.md`에 `## Linear` 섹션 존재 → `linear-project-manager(bootstrap/create_issue)` 호출
   - Phase 2/3/4/7 훅: 동일 패턴으로 `update_phase`, `create_subissue`, `add_comment`, `close_issue` 호출
   - 세션 재개 및 Phase 3 진입 시 `pull(apply=false)` 호출
   - `sync_target: both`일 때는 GitHub·Linear 모두 호출, 쓰기는 authoritative만
2. 커맨드 4개 생성:
   - `/project/linear-init` → bootstrap
   - `/project/linear-sync` → 현재 Phase 수동 동기화
   - `/project/linear-pull` → 수동 pull
   - `/project/linear-status` → `progress.md` `## Linear` 섹션 + 원격 상태 요약
3. `settings.json`에 `mcp__linear__*` 중 쓰기 도구는 individually allow, 삭제/아카이브는 `ask`
4. **완료 기준**: 오케스트레이터 unit-level dry-run이 모든 Phase에서 성공

### Phase D — 스모크 테스트 (1 세션)

Sandbox 팀에서 시나리오별 실행:

1. **S1. Full flow dry-run**: `/project/dev` Full 모드 → Phase 0~7 완주, 모든 action이 dry_run=true로 로그에만 기록
2. **S2. Full flow live**: 실제 이슈 생성/상태 전환/종료 검증
3. **S3. Pull drift**: 팀원 시뮬레이션으로 Linear에서 수동 수정 → 세션 재개 시 drift 감지 및 버킷 분류 확인
4. **S4. OAuth 만료**: 토큰 강제 폐기 후 플로우 진행 → graceful degrade 확인
5. **S5. Dual sync**: `sync_target: both, authoritative: linear` 설정 후 GitHub 미러 검증
6. **완료 기준**: 5개 시나리오 모두 예상 결과 확인, 로그 파일 정상 기록

### Phase E — 문서화 및 배포 (0.5 세션)

- `~/.claude/templates/dev-claude.md`에 Linear 섹션 추가 (GitHub 섹션 옆)
- `CLAUDE.md` 글로벌 규칙에 Linear 사용 안내 한 문단 추가
- 트러블슈팅 가이드: `linear-integration-troubleshooting.md`

---

## 7. 에러 코드 셋

| 코드 | 의미 | graceful degrade |
|---|---|---|
| `plugin_not_installed` | Linear 플러그인 미설치 | ⚠️ 경고 후 Phase 계속 |
| `oauth_missing` | OAuth 미인증 | ⚠️ 경고 후 Phase 계속 |
| `oauth_expired` | 토큰 만료 | ⚠️ 경고 후 Phase 계속 |
| `team_not_found` | `team_id` 무효 | ❌ bootstrap 재실행 유도 |
| `workflow_state_missing` | 매핑된 state가 팀에 없음 | ⚠️ 라벨 fallback |
| `label_not_found` | 매핑 라벨 없음 | ⚠️ label 재생성 시도 |
| `linear_project_not_found` | Linear Project ID 무효 | ⚠️ Project 없이 진행 |
| `issue_not_found` | `current_issue_id` 무효 | ❌ Phase 중단, 사용자 확인 |
| `complexity_limit` | Linear API 복잡도 한도 초과 | 🔄 페이지네이션 재시도 |
| `rate_limit` | 일반 rate limit | 🔄 지수 백오프 재시도 |
| `network_error` | MCP 서버 연결 실패 | ⚠️ 경고 후 Phase 계속 |
| `version_mismatch` | MCP 도구 시그니처 변경 감지 | ❌ 에이전트 업데이트 필요 |
| `internal_error` | 기타 | ❌ 로그만 남기고 Phase 계속 |

---

## 8. 로깅 규약

- 경로: `.claude/logs/linear-sync/YYYY-MM-DD.log`
- 포맷: `YYYY-MM-DD HH:MM:SS | {action} | {ok/fail/skip/dry_run} | {tool_name} | {input_앞80자} | {response_앞200자}`
- 민감정보(OAuth 토큰, 사용자 이메일) 마스킹

---

## 9. 용어 정의

- **linear_project**: Linear 내 Project 오브젝트
- **github_project**: GitHub Projects 보드
- **Phase**: dev-orchestrator의 개발 단계 (ideate/design/implement/review/docs)
- **workflow state**: Linear 이슈 상태 (팀별 커스터마이즈)
- **authoritative**: dual-sync 시 쓰기 권한을 가진 쪽
- **drift**: 원격과 로컬 상태 간 차이

---

## 10. 리스크 및 미결 사항

| 리스크 | 영향 | 완화 |
|---|---|---|
| Linear MCP 도구 이름·시그니처 변경 | 에이전트 호출 전부 실패 | Phase A 조사 결과를 버전 태그와 함께 기록, `version_mismatch` 감지 |
| OAuth 토큰의 세션 간 재인증 | 세션마다 로그인 요구 가능성 | 플러그인 레벨 토큰 저장소 확인 후, 필요 시 사용자 안내 |
| Linear team별 state 다양성 | 매핑 실패 | 라벨 fallback + bootstrap 시 사용자 확인 단계 |
| 팀원 변경 실시간 감지 불가 | 협업 중 stale 상태 | `/loop 15m /project/linear-pull` 옵션 가이드 |
| complexity limit으로 pull 실패 | 원격 drift 감지 지연 | 페이지네이션 + `comments` 분리 호출 |
| dual-sync 시 양쪽 이슈 중복 생성 | 이력 이중화 | `authoritative` 강제, 비authoritative는 쓰기 action 스킵 |

**미결 질문**:

1. 기존 GitHub Projects 프로젝트에 Linear를 추가할 때, 기존 이슈 매핑은 어떻게? → 수동 매핑만 허용 (Phase B 설계 확정 시 재논의)
2. Linear Project(상위 오브젝트)를 필수로 쓸지 선택으로 둘지? → 선택 (team만 있으면 동작)
3. Phase 라벨(`phase/ideate` 등)을 팀마다 생성할지, state로만 표현할지? → state 우선 + 라벨은 fallback
4. `user_map`을 자동 채울지 수동으로 둘지? → bootstrap 시 `me()` 호출로 본인은 자동, 팀원은 수동 추가

---

## 11. 우선순위 체크리스트

**(필수)**
- [ ] Phase A: 플러그인 설치 + OAuth + 도구 인벤토리 확보
- [ ] Phase B: 에이전트·템플릿 작성, agent-validator 통과
- [ ] Phase C: 오케스트레이터 분기 + 커맨드 4개
- [ ] Phase D: S1, S2, S3 시나리오 통과
- [ ] `sync_target` 및 `authoritative` 필드 구현
- [ ] 에러 코드 13종 및 graceful degrade

**(권장)**
- [ ] Phase D의 S4, S5 시나리오
- [ ] Phase E 문서화
- [ ] priority/estimate 매핑
- [ ] user_map 및 assignee 해석
- [ ] dry_run 래퍼

**(선택)**
- [ ] `/loop 15m` 백그라운드 폴링 옵션
- [ ] 트러블슈팅 가이드
- [ ] Linear Project(상위) 지원

---

## 12. 완료 기준

1. Sandbox 팀에서 Full 모드 개발 플로우가 Phase 0→7 완주
2. 팀원 시뮬레이션으로 수정한 내용이 세션 재개 시 감지되고 `progress.md`에 반영
3. 기존 GitHub 전용 프로젝트가 영향받지 않음 (회귀 없음)
4. dual-sync 모드에서 양쪽 쓰기 충돌이 발생하지 않음
5. 에러 코드 13종에 대한 graceful degrade가 로그로 검증됨
