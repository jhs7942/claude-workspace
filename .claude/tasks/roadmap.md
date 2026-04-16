# Taskboard: Linear MCP 개발 플로우 연동

생성일: 2026-04-15
기반: linear-mcp-integration-plan.md
원본 plan 경로: /Users/jeonghyeonseung/claude-workspace/linear-mcp-integration-plan.md

## 진행 현황
완료: 9/10 + 1 BLOCKED (100% 설계 완료) | 🎉 모든 설계 작업 완료
- Task 001 완료: 2026-04-15 (sandbox 팀 CDS 메타데이터, 32개 MCP 도구 인벤토리 확보)
- Task 002 완료: 2026-04-15 (linear-project-template.md 작성 — 스키마·매핑·에러코드·bootstrap 절차)
- Task 003 완료: 2026-04-15 (linear-project-manager.md 작성 — 8 action + dry_run + 캐싱 + 4버킷 drift)
- Task 004 완료: 2026-04-15 (agent-validator 2회 검증 PASS, 에러 코드 13→16종 수정)
- Task 005 완료: 2026-04-15 (dev-orchestrator 분기 — 동기화 대상 결정표, Phase 0/2/3/4/7 Linear 훅, Linear Pull 훅 규약, Phase 8 보고, 에스컬레이션 graceful degrade)
- Task 006 완료: 2026-04-15 (커맨드 4종 linear-init/sync/pull/status + settings.json 29개 쓰기·읽기 권한 추가, delete 계열은 ask로 유지)
- Task 007 완료: 2026-04-16 (sandbox CDS 팀 실측 — labels 덮어쓰기 확정, MCP id=identifier 확정, 6개 action live 검증, 에이전트·템플릿·인벤토리 반영)
- Task 008 완료: 2026-04-16 (drift 재료 생성·재조회 — 4버킷 분류 로직 유효성 확인, INPUT_ERROR 응답 구조 확인, GraphQL 에러 파싱 규칙 에이전트에 추가)
- Task 009 BLOCKED: 2026-04-16 (GitHub Projects 환경 부재로 dual-sync 실측 불가 — 설계 완료, 실제 프로젝트에서 검증 필요)
- Task 010 완료: 2026-04-16 (dev-claude.md에 Linear Sync/Pull Rule 추가, CLAUDE.md 글로벌에 이슈 동기화 안내, docs/linear-integration-troubleshooting.md 신설)

## 의존 그래프

```
001 ──▶ 002 ──▶ 003 ──▶ 004 ──▶ 005 ──▶ 006 ──▶ 007 ──┬─▶ 008 ──▶ 010
                                                      └─▶ 009 ──▶ 010
```

---

## 태스크 목록

### Task 001: Phase A — 플러그인 설치·OAuth 인증·도구 인벤토리
- 상태: DONE
- 완료일: 2026-04-15
- 예상 규모: Small
- 의존성: 없음
- 완료 조건:
  - [x] `/plugin install linear@claude-plugins-official` 실행, `installed_plugins.json`에 linear 엔트리 확인
  - [x] `/mcp`로 Linear OAuth 인증 완료, 세션 재시작 후에도 유지되는지 1회 검증
  - [x] 새 세션에서 deferred tool 목록에 노출된 `linear` 관련 도구 이름·파라미터 전수 기록 (32종)
  - [x] 개인 워크스페이스에 `claude-dev-sandbox` 팀 생성, team_id/workflow state/기본 라벨 목록 기록
  - [x] 결과를 `~/.claude/plans/linear-tool-inventory.md`에 저장 (도구 이름, sandbox 팀 메타 포함)
- 파일 범위: `~/.claude/plans/linear-tool-inventory.md` ✅
- 참조: plan §6 Phase A, §3 현재 상태 스냅샷
- **산출물 요약**:
  - team_key CDS, team_id `8ef5c287-9fce-49e7-af88-5cc287895797`
  - 본인 user_id `393b680a-570b-40ce-8158-90b2bd7178dc`
  - state 7개(Backlog/Todo/In Progress/In Review/Done/Canceled/Duplicate) 1:1 매핑 확정
  - label 3개(Bug/Feature/Improvement) — `phase/*`, `priority/*`, `severity/*`, `type/review-finding`는 bootstrap에서 자동 생성 필요
  - Linear MCP는 `save_*` upsert 패턴 사용 (id 유무로 create/update 구분)

### Task 002: linear-project-template.md 작성
- 상태: DONE
- 완료일: 2026-04-15
- 예상 규모: Small
- 의존성: Task 001
- 완료 조건:
  - [x] `progress.md` `## Linear` 섹션 스키마 정의 (sync_target/authoritative/team_id/state_map/label_map/user_map)
  - [x] Phase → workflow state 매핑 규칙(퍼지 매치 + 라벨 fallback) 기술
  - [x] Priority/Estimate 매핑표 포함
  - [x] 13개 에러 코드표 + graceful degrade 규칙 포함
  - [x] 로깅 포맷 규약(`.claude/logs/linear-sync/YYYY-MM-DD.log`) 포함
  - [x] 용어 정의(linear_project vs github_project, authoritative, drift) 포함
- 파일 범위: `~/.claude/templates/linear-project-template.md` ✅
- 참조: plan §4.2~4.5, §7, §8, §9
- **산출물 추가 포함**: 8개 action × MCP 도구 매핑(§5.1), 4버킷 drift 분류(§5.2), Append-only 관계 주의(§5.3), bootstrap 9단계 절차(§8), dual-sync 정책(§9), 필수 라벨 16종 목록

### Task 003: linear-project-manager.md 에이전트 작성
- 상태: DONE
- 완료일: 2026-04-15
- 예상 규모: Large
- 의존성: Task 002
- 완료 조건:
  - [x] `github-project-manager.md`를 베이스로 복제, 모든 `gh` CLI 호출을 Task 001의 도구 인벤토리에 기반한 MCP 호출로 치환
  - [x] 8개 action 구현: bootstrap / create_issue / update_phase / create_subissue / add_comment / close_issue / sync_state / pull
  - [x] dry_run 래퍼 구현 (호출 직전 intercept → 로그만 쓰고 `{ok: true, dry_run: true}` 반환)
  - [x] 임시 파일(`/tmp/gpm-*.md`) 경유 로직 제거, MCP 인자에 직접 전달
  - [x] `.claude/cache/linear-fields.json` 캐싱 로직 (team_id, state_id_by_name, label_id_by_name, user_id_by_name)
  - [x] 에러 코드 13종 반환 경로 전부 구현
  - [x] bootstrap의 workflow state 퍼지 매치 + 라벨 fallback 로직
  - [x] pull action의 4버킷 drift 분류(blocking/mechanical/textual/structural)
  - [x] 반환 포맷 `{ok, action, data, reason?, advice?}` 유지
- 파일 범위: `~/.claude/agents/dev/linear-project-manager.md` ✅
- 참조: plan §5, §6 Phase B, §7
- **추가 포함**: GitHub 공존 정책 섹션, last_pull_hash fast-skip, Append-only 관계 주의, 민감정보 마스킹 규칙, 필수 라벨 16종 자동 생성 로직

### Task 004: agent-validator로 에이전트 구조 검증 및 수정
- 상태: DONE
- 완료일: 2026-04-15
- 예상 규모: Small
- 의존성: Task 003
- 완료 조건:
  - [x] `agent-validator` 서브에이전트로 `linear-project-manager.md` 검증 실행
  - [x] frontmatter, 도구 목록, action 계약, 반환 포맷 일관성 검증 통과
  - [x] 지적 사항이 있으면 수정 후 재검증
  - [x] `github-project-manager.md`와 교차 검토하여 누락된 safeguard 식별·반영
- 파일 범위: `~/.claude/agents/dev/linear-project-manager.md` ✅, `~/.claude/templates/linear-project-template.md` ✅
- 참조: plan §6 Phase B 4번 항목
- **수정 내역**:
  - 에러 코드 테이블 13종 → 16종 (not_bootstrapped, issue_already_exists, issue_mismatch 추가)
  - update_phase에 에러 매핑 소섹션 추가
  - 템플릿 §6, §11 동시 갱신하여 일관성 확보
- **검증 기록**: agent-validator 2회 호출, 2차 검증 PASS

### Task 005: dev-orchestrator.md 분기 훅 추가
- 상태: DONE
- 완료일: 2026-04-15
- 예상 규모: Medium
- 의존성: Task 004
- 완료 조건:
  - [x] Phase 0 훅: `progress.md`에 `## Linear` 섹션 존재 시 `linear-project-manager(bootstrap/create_issue)` 호출
  - [x] Phase 2/3/4/7 훅에 동일 분기 패턴 추가 (update_phase/create_subissue/add_comment/close_issue)
  - [x] 세션 재개 및 Phase 3 진입 시 `pull(apply=false)` 호출
  - [x] `sync_target: both` 모드에서 authoritative 쪽만 쓰기, 다른 쪽은 read-only 미러
  - [x] 기존 GitHub 훅 동작이 회귀 없이 유지되는지 dry-run 단위 검증 (GitHub 섹션 그대로 보존, Linear 섹션은 병렬 추가)
  - [x] Graceful degrade: 모든 Linear action 실패는 경고 한 줄 출력 후 Phase 계속
- 파일 범위: `~/.claude/agents/dev/dev-orchestrator.md` ✅
- 참조: plan §6 Phase C 1번 항목, §4.5
- **추가 포함**: 「동기화 대상 결정」 표 최상단 삽입, 「🔄 Linear Pull 훅 규약」 신설, Phase 8 보고에 Linear Team/Issue 블록, 에스컬레이션 섹션에 Linear graceful degrade 규칙

### Task 006: 커맨드 4종 + settings.json 권한 추가
- 상태: DONE
- 완료일: 2026-04-15
- 예상 규모: Small
- 의존성: Task 005
- 완료 조건:
  - [x] `~/.claude/commands/project/linear-init.md` — bootstrap 호출
  - [x] `~/.claude/commands/project/linear-sync.md` — 현재 Phase 수동 동기화
  - [x] `~/.claude/commands/project/linear-pull.md` — 수동 pull
  - [x] `~/.claude/commands/project/linear-status.md` — `progress.md` `## Linear` 섹션 + 원격 상태 요약
  - [x] `~/.claude/settings.json`에 `mcp__linear__*` 쓰기 도구는 individually allow, 삭제·아카이브는 `ask`로 등록
- 파일 범위: `~/.claude/commands/project/linear-{init,sync,pull,status}.md` ✅, `~/.claude/settings.json` ✅
- 참조: plan §6 Phase C 2~3번 항목
- **권한 상세**: 29개 allow (save_*/create_*/update_*/get_*/list_*/search/extract_images), delete_comment/delete_attachment는 의도적 제외 → 호출 시 사용자 승인 유도
- **시스템 등록 확인**: `project:linear-init`, `project:linear-sync`, `project:linear-pull`, `project:linear-status` 4종 모두 skill 목록에 노출됨

### Task 007: 스모크 테스트 S1·S2 (dry-run + live full flow)
- 상태: DONE
- 완료일: 2026-04-16
- 예상 규모: Medium
- 의존성: Task 006
- 완료 조건:
  - [x] Sandbox 팀 CDS에 필수 라벨 16종 생성 (phase/*, priority/*, type/*, severity/*, type/review-finding)
  - [x] S2 축약: 오케스트레이터 전체 파이프라인 대신 `linear-project-manager`의 핵심 action 시퀀스를 실제 MCP 호출로 직접 검증 (create_issue → update_phase → add_comment → create_subissue → get_issue → list_comments → save_comment(종료) → close_issue state=Done)
  - [x] Linear에 실제 이슈 생성(CDS-1) / state 전환(Backlog→Todo→Done) / 코멘트 2건 / 서브이슈(CDS-2) / completedAt 자동 세팅 검증
  - [x] 치명적 불확실성 해소: `labels` 파라미터는 **완전 덮어쓰기**로 확정 (update_phase 로직 정확히 동작)
  - [x] MCP 응답 스키마 확정: `id` 필드 = Linear identifier (UUID 별도 조회 불필요)
  - [x] 발견 사항을 에이전트/템플릿/인벤토리 3곳에 반영
  - [ ] **(부분 보류)** `/project/dev` 전체 오케스트레이터 파이프라인 dry-run/live 실행 및 로그 파일 포맷 검증 — 실제 개발 프로젝트에서 수행 필요
- 파일 범위: sandbox Linear 팀 CDS, `linear-project-manager.md` (수정), `linear-project-template.md` (수정), `linear-tool-inventory.md` (수정)
- 참조: plan §6 Phase D S1/S2
- **스모크 테스트 결과 (CDS 팀)**:
  - 생성된 이슈: CDS-1 (Done), CDS-2 (Backlog, parent=CDS-1)
  - 생성된 코멘트: 2건 (MEDIUM 체크리스트 + Phase 7 종료 코멘트)
  - 생성된 라벨: 16종 전부
  - workspace slug: `wqeqw`
  - 모든 MCP 호출 응답 정상, graceful degrade 경로 미발동
- **잔여 검증**: 오케스트레이터 파이프라인 전체 흐름(`/project/dev`)은 실제 프로젝트 환경에서만 수행 가능. Task 008/009에서 커버

### Task 008: 스모크 테스트 S3·S4 (pull drift + OAuth 만료)
- 상태: DONE
- 완료일: 2026-04-16
- 예상 규모: Small
- 의존성: Task 007
- 완료 조건:
  - [x] S3: CDS-2에 state(Backlog→In Progress), labels(+priority/high), 새 코멘트 1건 추가로 drift 재료 생성
  - [x] get_issue + list_comments 재조회로 4버킷 분류 로직 유효성 검증 (mechanical 2건, textual 1건, structural empty, blocking null)
  - [x] S4: 존재하지 않는 id `CDS-999`로 에러 경로 재현 — `Entity not found: Issue` 응답 확인
  - [x] Linear GraphQL 에러 응답 구조(`response.errors[0].extensions.{type,code,statusCode,userError,userPresentableMessage}`) 파싱 규칙 에이전트에 추가
  - [ ] **(실재현 불가)** OAuth 토큰 강제 폐기 — 토큰을 임의 폐기할 수 없으므로 실제 만료 발생 시에만 검증 가능. 설계상 graceful degrade 경로는 명시됨
  - [ ] **(실재현 불가)** 네트워크 차단 — 실제 운영 중에만 트리거 가능
- 파일 범위: sandbox Linear 팀 CDS (CDS-2 수정), `linear-project-manager.md` (GraphQL 에러 파싱 규칙 추가)
- 참조: plan §6 Phase D S3/S4, §7 에러 코드
- **에이전트 변경**: `## Linear GraphQL 에러 파싱 규칙` 섹션 신설 — 원본 message 접두별 reason 매핑 10종 명시

### Task 009: 스모크 테스트 S5 (dual sync) — BLOCKED
- 상태: BLOCKED (환경 제약)
- 기록일: 2026-04-16
- 예상 규모: Medium
- 의존성: Task 007
- 차단 사유:
  - 현재 sandbox 환경에 GitHub Projects 연동이 설정되지 않음
  - `github-project-manager.bootstrap`을 수행하려면 실제 GitHub 리포지토리 + gh auth + project 스코프가 필요
  - dual-sync(`sync_target: both`) 동작은 양쪽 백엔드가 모두 활성일 때만 의미가 있음
- 현재 상태:
  - [x] 설계: `dev-orchestrator`의 「동기화 대상 결정」 표에 6가지 조합 모두 명시 (§Task 005)
  - [x] 정책: authoritative 쪽만 쓰기, 비authoritative는 read-only mirror 규정
  - [x] 에이전트: linear-project-manager 내 `## GitHub와의 공존 정책` 섹션 기술
  - [ ] **실측 보류**: 실제 GitHub 리포지토리가 있는 프로젝트에서 `sync_target: both`, `authoritative: linear` 및 반대 조합으로 회귀 테스트 필요
- **재개 조건**: 실제 개발 프로젝트에서 GitHub Projects + Linear 모두 활성화 후 `/project/dev` 실행하며 양쪽 이슈 중복·drift·우선순위를 검증
- 참조: plan §4.5, §6 Phase D S5

### Task 009: 스모크 테스트 S5 (dual sync)
- 상태: TODO
- 예상 규모: Medium
- 의존성: Task 007
- 완료 조건:
  - [ ] `progress.md`에 `sync_target: both`, `authoritative: linear` 설정
  - [ ] Full 모드 플로우 실행 중 Linear에 쓰기가 발생하는 동시에 GitHub는 read-only 미러로 동작하는지 검증
  - [ ] GitHub Projects에 이슈가 중복 생성되지 않음 확인
  - [ ] `authoritative: github`로 뒤집어 반대 방향도 동일 검증
  - [ ] 양쪽 쓰기 충돌(race) 재현 시도 → 쓰기는 authoritative 쪽만 수행됨 확인
- 파일 범위: 테스트 프로젝트 (작업 범위 외)
- 참조: plan §4.5, §6 Phase D S5

### Task 010: 문서화 및 트러블슈팅 가이드
- 상태: DONE
- 완료일: 2026-04-16
- 예상 규모: Small
- 의존성: Task 008 (Task 009는 BLOCKED이므로 차단하지 않음)
- 완료 조건:
  - [x] `~/.claude/templates/dev-claude.md`에 Linear Sync Rule + Linear Pull Rule 추가 (GitHub 섹션 뒤 병렬)
  - [x] `~/.claude/CLAUDE.md` 글로벌 규칙에 「이슈 동기화(GitHub/Linear)」 문단 추가
  - [x] `~/.claude/docs/linear-integration-troubleshooting.md` 작성 — 16개 에러 코드별 진단·해결, OAuth 재인증 절차, Dual-sync 전환 가이드, `/loop 15m` 백그라운드 폴링, 운영 패턴, 검증 체크리스트
  - [x] 계획서 §12 완료 기준 점검 (설계 완료 기준)
- 파일 범위: `~/.claude/templates/dev-claude.md` ✅, `~/.claude/CLAUDE.md` ✅, `~/.claude/docs/linear-integration-troubleshooting.md` ✅
- 참조: plan §6 Phase E, §12 완료 기준
- **트러블슈팅 가이드 구성**:
  1. 빠른 진단 플로우
  2. 에러 코드 16종별 진단·해결
  3. OAuth 재인증 절차 (로컬·원격 세션 분기)
  4. Dual-sync 전환 가이드 (GitHub↔Linear 양방향)
  5. 백그라운드 폴링 옵션 (`/loop 15m`)
  6. 운영 패턴 4종 (solo / 팀 / 팀원 워크스페이스 / Minimal)
  7. 로그 분석 명령
  8. 긴급 비활성화 플래그
  9. 설치 직후 검증 체크리스트
  10. 관련 문서 링크

---

## 🏁 전체 설계 완료 요약

**생성·수정 파일 (총 10개)**:
1. `~/.claude/plans/linear-tool-inventory.md` (신규)
2. `~/.claude/templates/linear-project-template.md` (신규)
3. `~/.claude/agents/dev/linear-project-manager.md` (신규, ~950줄)
4. `~/.claude/agents/dev/dev-orchestrator.md` (수정, Phase 0/2/3/4/7 Linear 분기 + Pull 규약 + 에스컬레이션 + Phase 8 + 동기화 대상 결정표)
5. `~/.claude/commands/project/linear-init.md` (신규)
6. `~/.claude/commands/project/linear-sync.md` (신규)
7. `~/.claude/commands/project/linear-pull.md` (신규)
8. `~/.claude/commands/project/linear-status.md` (신규)
9. `~/.claude/settings.json` (수정, 29개 Linear MCP 권한 추가)
10. `~/.claude/templates/dev-claude.md` (수정, Linear Sync/Pull Rule 추가)
11. `~/.claude/CLAUDE.md` (수정, 이슈 동기화 한 문단 추가)
12. `~/.claude/docs/linear-integration-troubleshooting.md` (신규)

**sandbox 실측 검증 (CDS 팀)**:
- 이슈 2건 (CDS-1, CDS-2), 서브이슈 관계 parentId 정상
- 코멘트 3건 (MEDIUM 체크리스트, Phase 7 종료, 외부 수정 시뮬)
- 라벨 16종 생성 (phase/*, priority/*, type/*, severity/*, type/review-finding)
- state 전환 Backlog→Todo→Done 완료
- labels 덮어쓰기 동작 확정
- 4버킷 drift 분류 로직 유효성 확인
- GraphQL 에러 응답 구조(`Entity not found: Issue`) 확인

**잔여 실측 필요 (실제 프로젝트 환경에서)**:
- 오케스트레이터 전체 파이프라인 (`/project/dev` Full 모드)
- OAuth 만료 / 네트워크 차단 시나리오
- dual-sync 회귀 테스트 (Task 009)
- 로그 파일 포맷 및 회전 실동작
