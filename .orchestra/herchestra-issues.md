# herchestra 사용 기록

### 2026-12-18 17:14 0.9.4를 받았는데 0.9.0이 계속 쓰여 product 에이전트가 보이지 않음
- 명령: Claude Code에서 `@"herchestra:product (agent)"` 호출
- 에이전트/역할/단계: claude / product / -
- 기대한 동작: 0.9.4에 들어 있는 `agents/herchestra-product.md`가 `herchestra:product` 에이전트로 보임
- 실제 동작: 세션에는 docs, frontend, orchestrator, researcher, reviewer, security, tester, worker만 보이고 product는 없음. 플러그인 캐시와 마켓플레이스에는 0.9.4가 있지만, `installed_plugins.json`에 적힌 활성 버전은 여전히 0.9.0(installPath …/herchestra/0.9.0)
- 우회 방법: `/plugin`으로 herchestra 업데이트("Updated herchestra") → `/reload-plugins`. 재시작 없이 활성 버전이 0.9.4가 되고 product 에이전트가 보임 (확인함). 캐시가 새 버전으로 받아졌는데도 활성 버전은 자동으로 바뀌지 않았음
- 재현: 한 번

### 2026-12-18 17:40 OpenCode 에이전트에는 --role(product 등)을 줄 수 없음
- 명령: `herchestra roles` / `herchestra spawn --help`
- 에이전트/역할/단계: opencode (opencode/gpt-6.3-astra) / product / -
- 기대한 동작: opencode 작업자에도 product 역할 프리셋 적용
- 실제 동작: "--role <role> apply a role preset (see herchestra roles); claude and codex only." / roles 출력: "OpenCode: not supported yet."
- 우회 방법: `roles/product.md` 내용을 작업 파일(--task-file)에 직접 넣어서 전달
- 재현: 항상

### 2026-12-18 17:32 opencode 모델 경고가 잘못 뜸 (실제로는 요청한 모델로 실행)
- 명령: `herchestra spawn opencode problem --model opencode/gpt-6.3-astra --worktree --task-file .orchestra/task-problem.md`
- 에이전트/역할/단계: opencode / (product 지침 직접 전달) / --model
- 기대한 동작: 모델이 적용되면 경고가 없어야 함
- 실제 동작: spawn 결과 warning에 "opencode model not visible, requested opencode/gpt-6.3-astra"가 뜸. 하지만 작업자 화면 하단에는 "Build · GPT-6.3 Astra"가 표시돼, 요청한 모델로 실행 중이었음
- 우회 방법: `herchestra read problem`으로 화면을 보고 모델을 직접 확인
- 재현: 한 번
- 후속(17:35): 실행 직후 작업자가 오류로 멈춤. 오류 원문: "This model is from OpenCode API, which is billed from your balance, not your Go subscription. Your balance is empty." spawn 단계와 doctor 모두 Go 구독 모델과 잔액 차감 모델을 구분하지 않아, 실행하고 나서야 알 수 있었음. 오류 알림(hc)은 오케스트레이터에 바로 도착함

### 2026-12-18 17:32 창 너비 120칸에서 작업자 패널 3개가 모두 숨김 상태로 시작됨
- 명령: spawn 3회 (problem / market / tech, `--tab` 지정 없음)
- 에이전트/역할/단계: opencode, claude, codex / - / -
- 기대한 동작: 오케스트레이터 탭에 패널이 보이게 뜨거나, 새 탭이 생김
- 실제 동작: "window 120 cols is too narrow; started hidden, view it with ... read <name>". 사용자는 작업 화면을 직접 볼 수 없음
- 우회 방법: `--tab new`를 쓰거나 창을 넓혀야 할 듯 (확인 전)
- 재현: 항상 (창이 120칸일 때)

### 2026-12-18 17:32 codex 작업자가 worktree에서 폴더 신뢰 창에 멈춤
- 명령: `herchestra spawn codex tech --role product --tier large --worktree --task-file .orchestra/task-tech.md`
- 에이전트/역할/단계: codex / product / large
- 기대한 동작: 작업을 바로 시작함 (doctor 출력은 approval_policy=never)
- 실제 동작: "Trust this folder? ... Trusting will apply to the repository root". spawn 경고: "codex has not trusted ...: it will stop at a trust dialog". 새 저장소에서 처음 쓸 때는 doctor가 이 상황을 미리 알려 주지 않음
- 우회 방법: 사용자 승인을 받은 뒤 해당 패널에서 "1. Trust and continue" 선택 (`hc keys <터미널> enter`)
- 재현: 새 저장소에서 처음 쓸 때 항상
- 후속(17:36): 저장소 루트를 한 번 신뢰했는데도, 다음 codex 작업자(problem, worktree hairsync-wt-problem)가 같은 신뢰 창에서 또 멈춤. worktree마다 신뢰를 새로 묻는 것으로 보임

### 2026-12-18 17:36 실패한 작업자를 cleanup한 뒤 같은 이름으로 다시 spawn하면 거절됨
- 명령: `herchestra cleanup problem --force` 다음 `herchestra spawn codex problem ... --worktree`
- 에이전트/역할/단계: codex / product / large
- 기대한 동작: 커밋이 없는 빈 브랜치이니 다시 쓰거나, cleanup이 지워 줌
- 실제 동작: "herchestra: branch orch/problem already exists (kept from an earlier worker?): delete it if merged (git branch -d orch/problem), or pass --branch <other>"
- 우회 방법: `git branch -d orch/problem`으로 지운 뒤 다시 spawn (main과 같은 커밋이라 안전함)
- 재현: 항상

### 2026-12-18 17:50 claude 리뷰어가 읽기 전용 git 명령의 권한 확인에서 멈춤
- 명령: `herchestra review main...review/stage1 --agents claude,codex --id stage1 --focus "..."`
- 에이전트/역할/단계: claude / reviewer (--readonly) / large
- 기대한 동작: 고정된 diff를 읽는 데 필요한 git 읽기 명령(`git ls-tree`, `git show`)은 미리 허용돼 있음
- 실제 동작: `git ls-tree -r --name-only <head>`에서 "Do you want to proceed?" 권한 창이 떠 blocked 상태가 됨. `wait done`은 exit 3으로 끝남
- 우회 방법: 해당 패널에서 1회 허용 (`hc keys <터미널> enter`)
- 재현: 한 번 (지켜보는 중)
- 후속(17:55): 같은 리뷰어가 이번에는 "Claude in Chrome wants to create a browser window and read your tabs"에서 다시 멈춤. --readonly 리뷰어가 사용자 브라우저 탭까지 읽으려 함. 오케스트레이터가 거절(Deny)하고 `herchestra send`로 WebFetch/WebSearch만 쓰라고 지시. 읽기 전용 프리셋이 브라우저 MCP 도구는 막지 않는 것으로 보임
- 후속(17:58): 리뷰어 보고 "link checks skipped: no WebFetch tool". 읽기 전용 리뷰어에게 WebFetch는 없고, 대신 브라우저 MCP로 우회하려 했던 것으로 보임. 문서 리뷰에서 출처 링크를 확인하려면 읽기 전용 상태에서 쓸 웹 읽기 수단이 필요함. 또 보고에는 "claude.json"이라고만 적혀 있었는데, 실제 파일은 `.orchestra/reviews/stage1/`이 아니라 `.orchestra/reports/review-<uuid>/claude.json`에 있었음

### 2026-12-18 18:05 두 번째 report 파일에 첫 번째 보고 본문이 다시 들어감
- 명령: 작업자 `herchestra report problem DONE "<수정 요약>" --body-file .../problem-10000-body.md` (작업자가 실행)
- 에이전트/역할/단계: codex / product / large
- 기대한 동작: `problem-2.md`에 리뷰 반영 결과가 담김
- 실제 동작: `problem-2.md`의 summary(한 줄 요약)는 새 내용인데, 본문은 첫 보고(problem-1)와 똑같음. 작업 안내문이 처음 정한 body 파일 경로를 그대로 다시 쓰게 해서, 작업자가 이전 본문 파일을 재사용한 것으로 보임
- 우회 방법: hc 메시지의 한 줄 요약과 커밋 diff로 확인
- 재현: 한 번

### 2026-12-18 17:36 같은 --role product인데 codex 프로필이 한 번은 쓰이고 한 번은 "usable 아님"
- 명령: `herchestra spawn codex problem --role product --tier large --worktree --task-file ...`
- 에이전트/역할/단계: codex / product / large
- 기대한 동작: tech(같은 옵션)와 똑같이 프로필이 적용됨
- 실제 동작: problem spawn에서만 경고가 뜸: "codex profile herchestra-product is not usable; prepended roles/product.md to the task instead. To use the profile, run herchestra install ... (outdated)". `herchestra roles`는 `codex herchestra-product ok`로 표시. 4분 전 tech spawn에서는 경고가 없었음
- 우회 방법: 자동으로 roles/product.md를 작업 앞에 붙여 주므로 그대로 진행
- 재현: 한 번
