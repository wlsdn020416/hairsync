# herchestra 사용 기록

### 2026-12-18 17:14 0.9.4를 받았는데 0.9.0이 계속 쓰여 product 에이전트가 보이지 않음
- 명령: Claude Code에서 `@"herchestra:product (agent)"` 호출
- 에이전트/역할/단계: claude / product / -
- 기대한 동작: 0.9.4에 들어 있는 `agents/herchestra-product.md`가 `herchestra:product` 에이전트로 보임
- 실제 동작: 세션에는 docs, frontend, orchestrator, researcher, reviewer, security, tester, worker만 보이고 product는 없음. 플러그인 캐시와 마켓플레이스에는 0.9.4가 있지만, `installed_plugins.json`에 적힌 활성 버전은 여전히 0.9.0(installPath …/herchestra/0.9.0)
- 우회 방법: `/plugin`으로 herchestra 업데이트("Updated herchestra") → `/reload-plugins`. 재시작 없이 활성 버전이 0.9.4가 되고 product 에이전트가 보임 (확인함). 캐시가 새 버전으로 받아졌는데도 활성 버전은 자동으로 바뀌지 않았음
- 재현: 한 번
