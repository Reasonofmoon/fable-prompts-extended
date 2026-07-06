# 분야 확장: codebase-engineering (코드베이스·아키텍처 심층 감사)

**에이전트:** domain-prompt-expander
**분야 slug:** codebase-engineering
**타깃:** 코드베이스 전체를 횡단해야만 보이는 문제를 다루는 **일회성 심층 감사**.
시드 15번(Steinberger loop)이 반복 유지보수 루프였다면, 여기는 최상위 모델의
전체 종합 능력이 있어야 한 번에 드러나는 구조적 병리를 겨냥한다.

**중복 회피:** 시드 2번(Bitter Lesson/오버엔지니어링)·7번(prompt injection)과 겹치지 않도록,
"미래 모델 유연성"이나 "주입 방어"가 아니라 **선언된 구조 vs 실제 구조의 갭**,
**보이지 않는 결합**, **테스트가 지킨다고 믿는 것 vs 실제로 지키는 것**에 집중한다.

**가정:** 대상은 하나의 (모노레포 또는 단일) 코드베이스이며, git 히스토리·테스트·문서·의존성
그래프에 모델이 접근 가능하다고 전제한다. 접근 불가 시 각 프롬프트는 인터뷰 탈출구로 폴백한다.

---

## 이 분야의 고유 실패 모드 (10개)

1. **아키텍처 드리프트** — 문서/설계상 계층 규칙은 존재하나 실제 코드는 조용히 이탈. "선언된 아키텍처"와 "커밋된 아키텍처"가 갈라진다.
2. **암묵 결합(implicit coupling)** — 독립처럼 보이나 같이 깨지는 모듈. 공유 전역·이벤트 순서·DB 트리거·시간적 결합 같은 비가시 채널로 변경이 전파된다.
3. **죽은 추상화** — 쓰이지 않는 유연성을 위해 만든 계층·인터페이스·설정 knob. 이해 비용만 물리고 아무것도 사주지 않는 간접화.
4. **테스트 보호 갭** — 테스트가 *지킨다고 주장하는 것*(커버리지 %)과 *실제로 지키는 것*(진짜 불변식)의 델타. 무엇을 바꿔도 통과하는, 아무것도 단언하지 않는 테스트.
5. **개념 파편화** — 하나의 도메인 개념이 코드베이스 전역에서 N가지로 구현됨(날짜 포매터 3개, 인증 체크 4개). 단일 진실 원천 부재.
6. **경계 침식** — 모듈 경계가 더 이상 개념/멘탈 경계와 일치하지 않음. "진짜 seam"이 있어야 할 자리 vs 파일이 실제로 그어진 자리.
7. **리팩터 교착** — 모두가 피하는, 전부를 건드리는 변경. 아무도 감히 손대지 않아 화석화되는 load-bearing 난장.
8. **암묵 동작 계약** — 문서화 안 된 불변식에 호출자가 의존. 아무도 선언한 적 없는 우연한 속성 덕에 "돌아가는" 코드.
9. **마이그레이션 림보** — 절반만 끝난 이주(구·신 패턴 공존). 두 상태 사이에 영구히 낀 코드베이스.
10. **에러 처리 엔트로피** — 시스템 전역 실패 의미론의 비일관. 어디서 삼켜지고, 어디서 연쇄되고, 복구 모델이 어디서 무너지는가.

**선정된 6개 (가장 아프고 서로 구별되는 것):**
드리프트(1) · 암묵 결합(2) · 테스트 보호 갭(4) · 죽은 추상화(3) · 개념 파편화(5) · 리팩터 교착(7).
암묵 계약(8)·마이그레이션 림보(9)·에러 엔트로피(10)는 위 6개에 부분 흡수. 경계 침식(6)은 개념 파편화·드리프트와 겹쳐 제외.

---

## 프롬프트 6건

### 1. 아키텍처 드리프트 감사 — Declared vs. Committed Architecture `ultracode`

**왜 최상위 모델인가:** 문서·설정·실제 import 그래프 전체를 동시에 읽어 "선언된 규칙"과 "커밋된 현실"의 갭을 좌표별로 짚어야 한다. 단일 파일로는 절대 안 보인다.
**루브릭:** 1, 2, 4, 6 · 13/14 · `ultracode`

> Read the architecture this codebase *claims* — READMEs, ADRs, module docstrings, folder conventions, lint/boundary configs — and then read the architecture it *actually has* by tracing real imports, call graphs, and dependency direction across the whole repo. Find every place the committed code has drifted from its declared design: layering rules that are documented but routinely violated, "boundaries" that everything reaches through, direction-of-dependency inversions nobody sanctioned. For each drift, tell me whether the doc is now the lie or the code is now the bug — and rank drifts by how much future change they'll silently corrupt. Then produce an `architecture-invariants.md` that states the boundaries the code actually needs, plus a machine-checkable rule (an import-linter / dependency-cruiser / eslint-boundaries config) that fails CI the next time reality diverges.

**변형 팁:** Next.js App Router 프로젝트라면 "server/client 경계, `app/` vs `lib/` 방향성, Supabase 클라이언트가 새어 들어간 컴포넌트"를 드리프트 후보로 명시하라. 룰 산출물은 `eslint-plugin-boundaries` 또는 `dependency-cruiser` 설정으로 지정하면 1인 개발에서도 CI 없이 pre-commit 훅으로 강제 가능하다.

---

### 2. 암묵 결합·블래스트 반경 지도 — The Invisible Blast Radius `ultracode`

**왜 최상위 모델인가:** "같이 깨지는데 import로는 안 이어진" 모듈 쌍을 찾으려면 코드·테스트·git 공동변경 이력·런타임 결합 채널을 교차 종합해야 한다. 정적 그래프 하나로는 잡히지 않는 잠재 구조다.
**루브릭:** 2, 4, 8 · 12/14 · `ultracode`

> Map the coupling in this codebase that doesn't show up in the import graph. Look past explicit dependencies and find the modules that break *together* even though nothing connects them on paper — shared global or module-level state, event ordering, database triggers and cascades, implicit initialization order, files that co-change in git history but reference no common symbol. For each hidden coupling, name the invisible channel carrying it and describe the real blast radius: "change X here, and Y breaks over there, and no type checker will warn you." Then pick the single change I'm most likely to attempt next quarter and trace its true blast radius end to end. Deliver a `coupling-map.md` that lists each latent coupling, its channel, and the cheapest cut that would make the two sides independently changeable.

**변형 팁:** Supabase 스택이면 "RLS 정책·DB 트리거·Realtime 구독·Edge Function이 코드와 별개로 형성하는 결합"을 명시적 탐색 대상으로 넣어라. "다음 분기 변경 1개"에는 실제 계획 중인 마이그레이션을 넣으면 블래스트 반경이 구체화된다.

---

### 3. 테스트 보호 갭 감사 — What the Tests Guard vs. What They Claim `ultracode`

**왜 최상위 모델인가:** 커버리지 숫자가 아니라 "이 테스트가 실제로 어떤 불변식을 붙잡고 있는가"를 판정하려면 프로덕션 코드의 진짜 계약과 테스트 단언을 나란히 놓고 종합해야 한다. 아첨하는 mid-model은 "커버리지 80%면 좋다"로 수렴한다.
**루브릭:** 2, 3, 4 · 13/14 · `ultracode`

> Turn on my test suite, not on my behalf. For every meaningful invariant this system actually relies on in production, ask whether a test would fail if that invariant broke — and for every test that exists, ask what would have to break for it to go red. Surface the gap between what my tests *claim* to protect (coverage %, test count) and what they *actually* protect: assertions that can't fail, tests that pin implementation details instead of behavior, mocks so thick they test the mock, whole load-bearing paths with green checks and zero real protection. Give me the specific mutations you could make to my source that every test would sail through. Then rank the undefended invariants by blast radius, and write the handful of tests that would actually catch a regression before I feel it in production.

**변형 팁:** TypeScript strict + Zod 스택이면 "런타임 검증(Zod)이 없는 신뢰 경계"와 "타입은 맞지만 값 불변식은 안 지켜지는 지점"을 undefended invariant 후보로 지목하라. Vitest/Jest면 실제 mutation testing(Stryker) 실행을 폴백으로 제안할 수 있다.

---

### 4. 죽은 추상화 인구조사 — The Abstraction Graveyard `ultracode`

**왜 최상위 모델인가:** "이 인터페이스가 사는 유일한 구현체는 하나뿐"임을 확신하려면 전 코드베이스의 사용처를 세어야 한다. 미래 유연성(시드 2)이 아니라 *이미 만들어졌으나 그 유연성이 한 번도 쓰이지 않은* 간접화를 겨냥한다.
**루브릭:** 3, 4, 6 · 12/14 · `ultracode`

> Take a census of the abstractions in this codebase that were built for flexibility the code never used. Find every interface with exactly one implementation, every config knob set to the same value everywhere, every plugin system with one plugin, every generic parameter always bound to one type, every "strategy" with a single strategy, every indirection layer that only forwards. For each, tell me what future the author was hedging against, whether that future ever arrived, and what comprehension tax the dead abstraction charges every reader who has to trace through it to reach the one real thing underneath. Separate the abstractions that are cheap to keep from the ones actively obscuring the code. Deliver an inlining plan that collapses the deadweight — ordered so the highest comprehension-tax, lowest-risk removals go first — and a one-line rule I can apply going forward before I abstract again.

**변형 팁:** 이 프롬프트는 시드 2와 인접하므로 반드시 "미래 대비"가 아니라 "이미 존재하나 미사용된 유연성"에 한정하라. 1인 개발 맥락에선 "혼자 쓰는데 만든 확장 포인트"가 특히 많다 — 변형 팁으로 "solo-dev 가정하에 YAGNI 위반부터"를 추가하라.

---

### 5. 개념 파편화 → 단일 진실 원천 — One Concept, N Implementations `ultracode`

**왜 최상위 모델인가:** "같은 도메인 개념이 서로 모르는 채 4번 재구현됐다"를 발견하려면 명명이 제각각인 구현들을 의미 수준에서 클러스터링해야 한다. grep으로는 이름이 다르면 못 찾는, 순수 종합 과제다.
**루브릭:** 1, 4, 6 · 13/14 · `ultracode`

> Find the domain concepts in this codebase that got implemented more than once by people (or past-me) who didn't know the other version existed. Cluster the code by *meaning*, not by name: every place that formats a date, checks a permission, validates an email, computes a price, retries a request, shapes an API error — and show me where the same concept has three or four divergent implementations that will inevitably drift out of agreement. For each fragmented concept, tell me which implementation should become canonical and which are latent bugs waiting for the versions to disagree. Then design the consolidation: the single source of truth, the migration path to route every caller through it, and a `concepts.md` registry that names each core concept and its one canonical home so the next fragment gets caught at review.

**변형 팁:** "가격/레벨/진도 계산" 같은 EdTech 도메인 개념이 특히 파편화되기 쉽다 — 변형 팁으로 도메인 개념 목록을 앞줄에 넣어 클러스터링을 씨딩하라. 산출 registry는 `concepts.md` 대신 코드 내 `domain/` 배럴 모듈로 강제해도 된다.

---

### 6. 리팩터 교착 해제 — The Load-Bearing Mess Nobody Touches `ultracode`

**왜 최상위 모델인가:** "모두가 피하는 변경"을 찾으려면 코드 냄새·git 회피 패턴(주변만 고치고 핵심은 안 건드림)·미래 궤적을 함께 읽어야 한다. 적대적으로, 내가 이 난장을 합리화하는 이유까지 반박해야 한다.
**루브릭:** 4, 3, 5 · 12/14 · `ultracode`

> Find the one refactor in this codebase everyone quietly steers around — the load-bearing mess that ossifies because touching it means touching everything, so instead we patch the edges and let the core rot. Use the evidence: modules with high churn in their neighbors but none in themselves, the file with the most "// TODO: clean up" and "// don't touch" comments, the function every feature routes through but no one owns. Then steelman my avoidance — make the strongest case that leaving it alone is correct — and tell me honestly whether that case holds or whether I'm just afraid. Factor in where frontier tooling and my own roadmap are heading: is this mess about to matter 10× more, or about to become irrelevant? If it must be broken open, give me the incremental strangler-fig sequence that dismantles it without a big-bang rewrite, each step shippable and reversible.

**변형 팁:** 1인 개발이라 "코드 리뷰가 없어 교착이 조용히 누적"되는 특성이 있다 — 변형 팁으로 "solo-dev: git blame이 전부 나이므로, 회피 신호는 커밋 메시지의 회피 언어('일단', 'temporary', 'TODO later')로 대체 탐색"을 넣어라. strangler-fig 대신 Next.js 점진 마이그레이션 패턴(route 단위 교체)으로 구체화 가능.

---

## 자가 채점 요약

| # | 제목 | 루브릭 항목 | 점수 | ultracode |
|---|------|-----------|------|-----------|
| 1 | 아키텍처 드리프트 감사 | 1,2,4,6 | 13/14 | ✓ |
| 2 | 암묵 결합·블래스트 반경 지도 | 2,4,8 | 12/14 | ✓ |
| 3 | 테스트 보호 갭 감사 | 2,3,4 | 13/14 | ✓ |
| 4 | 죽은 추상화 인구조사 | 3,4,6 | 12/14 | ✓ |
| 5 | 개념 파편화 → 단일 진실 원천 | 1,4,6 | 13/14 | ✓ |
| 6 | 리팩터 교착 해제 | 3,4,5 | 12/14 | ✓ |

전 프롬프트 11점 이상 (라이브러리 수록 기준 충족). 6개 모두 루브릭 1번 또는 4번이 2점 —
mid-model이 동등 수행 불가함을 확인. 시드 2(미래 유연성)·7(주입 방어)과 주제 중첩 없음을 재확인:
프롬프트 4는 시드 2와 인접하나 "미래 대비"가 아닌 "이미 미사용된 유연성"으로 경계를 분리했다.
