# 코드베이스·아키텍처 심층 감사 — Codebase Engineering

코드베이스 전체를 횡단해야만 보이는 구조적 병리를 다루는 **일회성 심층 감사** 분야다. 반복 유지보수 루프가 아니라, 최상위 모델의 전체 종합 능력이 있어야 한 번에 드러나는 것들을 겨냥한다 — 선언된 구조와 커밋된 구조의 갭, import 그래프에 안 보이는 결합, 테스트가 지킨다고 믿는 것과 실제로 지키는 것의 델타, 이름이 달라 grep으로 못 찾는 개념 파편화. git 히스토리·테스트·문서·의존성 그래프에 모델이 접근 가능하다고 전제하며, 접근 불가 시 인터뷰로 폴백한다.

---

### 아키텍처 드리프트 감사 — Declared vs. Committed Architecture

**왜 최상위 모델인가:** 문서·설정·실제 import 그래프 전체를 동시에 읽어 "선언된 규칙"과 "커밋된 현실"의 갭을 좌표별로 짚어야 한다. 단일 파일로는 절대 안 보인다.
**루브릭:** 1·2·4·6 · 13/14 · `ultracode`

> Read the architecture this codebase *claims* — READMEs, ADRs, module docstrings, folder conventions, lint/boundary configs — and then read the architecture it *actually has* by tracing real imports, call graphs, and dependency direction across the whole repo. Find every place the committed code has drifted from its declared design: layering rules that are documented but routinely violated, "boundaries" that everything reaches through, direction-of-dependency inversions nobody sanctioned. For each drift, tell me whether the doc is now the lie or the code is now the bug — and rank drifts by how much future change they'll silently corrupt. Then produce an `architecture-invariants.md` that states the boundaries the code actually needs, plus a machine-checkable rule (an import-linter / dependency-cruiser / eslint-boundaries config) that fails CI the next time reality diverges.

**변형 팁:** Next.js App Router 프로젝트라면 "server/client 경계, `app/` vs `lib/` 방향성, Supabase 클라이언트가 새어 들어간 컴포넌트"를 드리프트 후보로 명시하라. 룰 산출물은 `eslint-plugin-boundaries` 또는 `dependency-cruiser` 설정으로 지정하면 1인 개발에서도 CI 없이 pre-commit 훅으로 강제 가능하다.

---

### 암묵 결합·블래스트 반경 지도 — The Invisible Blast Radius

**왜 최상위 모델인가:** "같이 깨지는데 import로는 안 이어진" 모듈 쌍을 찾으려면 코드·테스트·git 공동변경 이력·런타임 결합 채널을 교차 종합해야 한다. 정적 그래프 하나로는 잡히지 않는 잠재 구조다.
**루브릭:** 2·4·8 · 12/14 · `ultracode`

> Map the coupling in this codebase that doesn't show up in the import graph. Look past explicit dependencies and find the modules that break *together* even though nothing connects them on paper — shared global or module-level state, event ordering, database triggers and cascades, implicit initialization order, files that co-change in git history but reference no common symbol. For each hidden coupling, name the invisible channel carrying it and describe the real blast radius: "change X here, and Y breaks over there, and no type checker will warn you." Then pick the single change I'm most likely to attempt next quarter and trace its true blast radius end to end. Deliver a `coupling-map.md` that lists each latent coupling, its channel, and the cheapest cut that would make the two sides independently changeable.

**변형 팁:** Supabase 스택이면 "RLS 정책·DB 트리거·Realtime 구독·Edge Function이 코드와 별개로 형성하는 결합"을 명시적 탐색 대상으로 넣어라. "다음 분기 변경 1개"에는 실제 계획 중인 마이그레이션을 넣으면 블래스트 반경이 구체화된다.

---

### 테스트 보호 갭 감사 — What the Tests Guard vs. What They Claim

**왜 최상위 모델인가:** 커버리지 숫자가 아니라 "이 테스트가 실제로 어떤 불변식을 붙잡고 있는가"를 판정하려면 프로덕션 코드의 진짜 계약과 테스트 단언을 나란히 놓고 종합해야 한다. 아첨하는 mid-model은 "커버리지 80%면 좋다"로 수렴한다.
**루브릭:** 2·3·4 · 13/14 · `ultracode`

> Turn on my test suite, not on my behalf. For every meaningful invariant this system actually relies on in production, ask whether a test would fail if that invariant broke — and for every test that exists, ask what would have to break for it to go red. Surface the gap between what my tests *claim* to protect (coverage %, test count) and what they *actually* protect: assertions that can't fail, tests that pin implementation details instead of behavior, mocks so thick they test the mock, whole load-bearing paths with green checks and zero real protection. Give me the specific mutations you could make to my source that every test would sail through. Then rank the undefended invariants by blast radius, and write the handful of tests that would actually catch a regression before I feel it in production.

**변형 팁:** TypeScript strict + Zod 스택이면 "런타임 검증(Zod)이 없는 신뢰 경계"와 "타입은 맞지만 값 불변식은 안 지켜지는 지점"을 undefended invariant 후보로 지목하라. Vitest/Jest면 실제 mutation testing(Stryker) 실행을 폴백으로 제안할 수 있다.

---

### 죽은 추상화 인구조사 — The Abstraction Graveyard

**왜 최상위 모델인가:** "이 인터페이스가 사는 유일한 구현체는 하나뿐"임을 확신하려면 전 코드베이스의 사용처를 세어야 한다. 미래 유연성이 아니라 *이미 만들어졌으나 그 유연성이 한 번도 쓰이지 않은* 간접화를 겨냥한다.
**루브릭:** 3·4·6 · 12/14 · `ultracode`

> Take a census of the abstractions in this codebase that were built for flexibility the code never used. Find every interface with exactly one implementation, every config knob set to the same value everywhere, every plugin system with one plugin, every generic parameter always bound to one type, every "strategy" with a single strategy, every indirection layer that only forwards. For each, tell me what future the author was hedging against, whether that future ever arrived, and what comprehension tax the dead abstraction charges every reader who has to trace through it to reach the one real thing underneath. Separate the abstractions that are cheap to keep from the ones actively obscuring the code. Deliver an inlining plan that collapses the deadweight — ordered so the highest comprehension-tax, lowest-risk removals go first — and a one-line rule I can apply going forward before I abstract again.

**변형 팁:** 이 프롬프트는 "미래 대비"가 아니라 "이미 존재하나 미사용된 유연성"에 한정하라. 1인 개발 맥락에선 "혼자 쓰는데 만든 확장 포인트"가 특히 많다 — "solo-dev 가정하에 YAGNI 위반부터"를 추가하라.

---

### 개념 파편화 → 단일 진실 원천 — One Concept, N Implementations

**왜 최상위 모델인가:** "같은 도메인 개념이 서로 모르는 채 4번 재구현됐다"를 발견하려면 명명이 제각각인 구현들을 의미 수준에서 클러스터링해야 한다. grep으로는 이름이 다르면 못 찾는, 순수 종합 과제다.
**루브릭:** 1·4·6 · 13/14 · `ultracode`

> Find the domain concepts in this codebase that got implemented more than once by people (or past-me) who didn't know the other version existed. Cluster the code by *meaning*, not by name: every place that formats a date, checks a permission, validates an email, computes a price, retries a request, shapes an API error — and show me where the same concept has three or four divergent implementations that will inevitably drift out of agreement. For each fragmented concept, tell me which implementation should become canonical and which are latent bugs waiting for the versions to disagree. Then design the consolidation: the single source of truth, the migration path to route every caller through it, and a `concepts.md` registry that names each core concept and its one canonical home so the next fragment gets caught at review.

**변형 팁:** "가격/레벨/진도 계산" 같은 EdTech 도메인 개념이 특히 파편화되기 쉽다 — 도메인 개념 목록을 앞줄에 넣어 클러스터링을 씨딩하라. 산출 registry는 `concepts.md` 대신 코드 내 `domain/` 배럴 모듈로 강제해도 된다.

---

### 리팩터 교착 해제 — The Load-Bearing Mess Nobody Touches

**왜 최상위 모델인가:** "모두가 피하는 변경"을 찾으려면 코드 냄새·git 회피 패턴(주변만 고치고 핵심은 안 건드림)·미래 궤적을 함께 읽어야 한다. 적대적으로, 내가 이 난장을 합리화하는 이유까지 반박해야 한다.
**루브릭:** 3·4·5 · 12/14 · `ultracode`

> Find the one refactor in this codebase everyone quietly steers around — the load-bearing mess that ossifies because touching it means touching everything, so instead we patch the edges and let the core rot. Use the evidence: modules with high churn in their neighbors but none in themselves, the file with the most "// TODO: clean up" and "// don't touch" comments, the function every feature routes through but no one owns. Then steelman my avoidance — make the strongest case that leaving it alone is correct — and tell me honestly whether that case holds or whether I'm just afraid. Factor in where frontier tooling and my own roadmap are heading: is this mess about to matter 10× more, or about to become irrelevant? If it must be broken open, give me the incremental strangler-fig sequence that dismantles it without a big-bang rewrite, each step shippable and reversible.

**변형 팁:** 1인 개발이라 "코드 리뷰가 없어 교착이 조용히 누적"되는 특성이 있다 — "solo-dev: git blame이 전부 나이므로, 회피 신호는 커밋 메시지의 회피 언어('일단', 'temporary', 'TODO later')로 대체 탐색"을 넣어라. strangler-fig 대신 Next.js 점진 마이그레이션 패턴(route 단위 교체)으로 구체화 가능.
