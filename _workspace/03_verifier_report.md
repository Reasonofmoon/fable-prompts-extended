# 03 · Verifier Report — Fable급 프롬프트 독립 재검증

> 검증자: prompt-verifier (opus). 생성자 자가 채점 무시하고 루브릭 7항목 처음부터 재채점.
> 대상: `_workspace/02_expander_*.md` 6개 파일 · 36개 프롬프트.
> 3대 적발: **Mid-model test**(Haiku 80% 재현 가능 시 FAIL) · **시드 표면 치환**(가장 유사 시드 번호 명시) · **분야 간 교차 중복**.
> 판정: **PASS**(11+, 문제 없음) / **REVISE**(8~10 또는 적발 1건, 구체 수정 지시) / **REJECT**(7↓ 또는 적발 2건+).

---

## 0. 총평 (선 요약)

- 전체 품질은 높다. 대부분 프롬프트가 시드의 리듬(다단계 명령 사슬 + 반프록시 절 + 영속 인공물)을 제대로 체화했고, 분야 고유 실패 모드도 실제로 겨냥한다.
- 가장 심각한 문제는 **분야 간 교차 중복 1건**(가격 재도출: product-business P5 ↔ finance-risk P4)이 구조적으로 사실상 같은 프롬프트라는 점. 라이브러리에 둘 다 수록하면 중복이다.
- 두 번째는 **"프록시/허영 지표" 계열의 과밀**이다. 개별로는 각 분야 고유형이지만, product-business 안에서 P6·P12가 서로 침식하고, finance P1과도 인접한다.
- 시드 표면 치환은 **없음**. 모든 분야가 시드를 단어 치환한 게 아니라 분야 병리로 재설계했다. 다만 personal-knowledge P5·edtech P4는 시드와의 경계가 본문에서 더 뚜렷해질 여지가 있다(아래 개별 판정).

전체 통계: **PASS 30 · REVISE 6 · REJECT 0** (36개 중).

---

## 1. edtech-learning-design (6개)

| 프롬프트 | 판정 | 재채점 | Mid-model | 표면 치환 | 교차 중복 | 사유 |
|---|---|---|---|---|---|---|
| P1 전이 감사 | **PASS** | 12/14 (1·3·4·6) | 통과(코퍼스 횡단+전이 갭) | 없음(고유) | 없음 | teachability–transfer split은 시드에 없는 교육 고유 병리. "coverage ≠ transfer" 절이 반프록시로 작동. |
| P2 정렬 삼각형 | **PASS** | 12/14 (1·2·4·6) | 통과(3코퍼스 대조) | 없음 | 없음 | 목표·콘텐츠·평가 3자 대조는 mid-model 불가. self-model(시드3) 아닌 constructive alignment 고유형. "which corner is lying" 자기모순 탐지 살아있음. |
| P3 복리 커리큘럼 | **PASS** | 12/14 (1·4·6·7) | 통과 | 시드4 인접이나 대상 상이 | 없음 | 시드4(AI 메모리)와 달리 대상이 인간 커리큘럼 시퀀싱. spiral/interleaving은 교육 고유. 인터뷰 탈출구 실제 포함. |
| P4 구인 타당도 적대 | **PASS** | 12/14 (2·3·4·5) | 통과 | 없음 | ⚠경미(프록시 계열) | 시드5 계열이나 "assessment construct validity"로 특화. 적대 전환+미래 외삽(AI가 gameable)까지 결합. 프록시 계열 공통이나 대상(평가 문항)이 뚜렷해 중복 아님. |
| P5 파지·엄밀성 eval | **PASS** | 12/14 (2·4·5·6) | 통과 | 시드5 특화 | 없음 | forgetting curve + rigor drift 이중 은닉손실은 교육 고유. 재실행 eval 인공물 산출. 시드5 표면 치환 아님(망각곡선은 시드에 없음). |
| P6 튜터 진부화 | **PASS** | 12/14 (1·4·5·6) | 통과 | 시드11 인접 | ⚠경미(진부화 계열) | 시드11(10×/obsolete)의 교육 특화판. "on-demand tutor가 구조적으로 못 하는 것" 절이 고유성 확보. content P6·finance P6와 진부화 계열 공유하나 대상(커리큘럼)이 달라 중복 아님. |

**분야 결론: 6 PASS.** 가장 강한 분야. ★고유 병리 4개(P1·P2·P5·P6) 직접 겨냥 확인. 재채점이 자가 채점(전부 12/14)과 일치.

---

## 2. content-writing (6개)

| 프롬프트 | 판정 | 재채점 | Mid-model | 표면 치환 | 교차 중복 | 사유 |
|---|---|---|---|---|---|---|
| P1 목소리 분열 감사 | **PASS** | 12/14 (1·2·4·6) | 통과 | 시드3 인접이나 고유 | 없음 | self-model audit(시드3)의 글쓰기 특화. "선언된 voice vs 실제 산문 지문"은 문체 수준 종합이라 고유. `voice.md` 영속 인공물. |
| P2 프록시가 목소리를 삼킴 | **PASS** | 11/14 (2·3·4) | 통과 | 시드5 반프록시 계열 | ⚠경미 | 반프록시+적대 전환 강함. 프록시 계열이나 대상이 "voice flattening"으로 고유. 재채점 11/14 동의(6번 인공물 절 약함 — "one editorial rule"은 인공물성 경계선). |
| P3 초안 폴더 부검 | **PASS** | 11/14 (2·4·6) | 통과 | 없음(고유) | 없음 | draft graveyard는 시드에 없는 고유 병리. "craft or fear wearing mask of craft" 잠재 구조 발굴 우수. publishing policy 인공물. |
| P4 관통 논지 발굴 | **PASS** | 12/14 (1·4·6) | 통과 | 없음 | 없음 | 아카이브 전체를 "하나의 긴 논증"으로 읽는 종합은 mid-model 불가. 자기모순("2023 vs last month") 탐지 포함. 고유. |
| P5 실제 vs 상상 독자 | **PASS** | 11/14 (2·4·7) | 통과 | 없음 | 없음 | phantom reader는 고유. 인터뷰 탈출구 실제 포함. "flatter into existence 하지 마라" 반아첨 명시. |
| P6 상품화 파고 | **PASS** | 12/14 (4·5·6) | 통과 | 시드11 인접 | ⚠경미(진부화 계열) | 시드11의 콘텐츠 특화. "lived judgment/taste doesn't commoditize" 이분 분류 명확. `content-thesis.md` 인공물. edtech P6·finance P6와 계열 공유하나 대상 상이. |

**시드 16(blog consolidation) 교차 확인:** 명시 요청 항목. **중복 아님.** 시드16은 도메인 통합=인프라/물류 문제. 이 분야 6개는 전부 그 아래층 병리(목소리·프록시·아이디어 사멸·독자·상품화)를 겨냥하며 "single domain/host consolidation" 언급조차 없다. 경계 분리 성공.

**분야 결론: 6 PASS.**

---

## 3. product-business (6개)

| 프롬프트 | 판정 | 재채점 | Mid-model | 표면 치환 | 교차 중복 | 사유 |
|---|---|---|---|---|---|---|
| P1 만듦-기쁨/팔림-가치 | **PASS** | 12/14 (1·2·4·6) | 통과 | 없음(고유) | 없음 | build-joy vs pay-value 분열은 고유. 커밋 vs 결제 데이터 횡단. "build-joy tax" 인공물. 자기기만(즐거움=진전) 지목. |
| P3 시끄러운 목소리 vs 결제 | **PASS** | 12/14 (3·4·6) | 통과 | 없음 | 없음 | 시드에 없는 고유. 적대 전환("roadmap captured by wrong audience") 명시. triage policy 인공물. |
| P5 가격 재도출(가치) | **REVISE** | 11/14 (3·4·6) | 통과 | 없음 | **⚠적발: finance P4와 구조 중복** | 프롬프트 자체는 우수하나 finance-risk P4(Reprice From First Principles)와 **골격이 사실상 동일**. 아래 상세 지시. |
| P6 새는 양동이 | **REVISE** | 12/14 (3·4·5·6) | 통과 | 없음 | **⚠적발: P12와 프록시/베팅 계열 침식** | 개별로 강함(코호트 리텐션+미래 외삽). 그러나 "vanity growth metric 최적화 폭로 + 어디에 성장비 쏟을지/plug leaks 결단"이 P12의 "vanity moat 폭로 + 어디에 베팅할지 결단"과 상당 부분 겹침. 아래 지시. |
| P7 좀비 제품 가지치기 | **PASS** | 12/14 (1·4·6) | 통과 | 시드11 인접이나 고유 | 없음 | keep/kill/merge 이분 분류 + 매몰비용 배제. portfolio-review workflow 인공물. 고유. |
| P12 트랙션 정직성 | **REVISE** | 12/14 (1·3·4·6) | 통과 | 없음 | **⚠적발: P6과 계열 침식 + 시드9/13 인접** | 강한 프롬프트지만 P6과 "vanity 폭로 → 단일 베팅 결단" 구조를 공유. 또 "spread myself thin / escape velocity"는 시드13(one constraint)·시드9(scattered projects focus)와 인접. 아래 지시. |

**시드 9·13 교차 확인:** 브리프 상단에서 의도적 분리 선언. 대체로 성공 — 6개 모두 "삶 전체 방향"이 아니라 제품-돈 트레이드오프에 국한. 단 **P12만 예외적으로 시드9(scattered projects, escape velocity, focus)·시드13(single binding constraint) 어휘에 근접**한다. P12를 "제품 경제" 축에 더 단단히 고정할 필요(아래).

**넘버링 포맷 위반(경미):** 파일이 P1·P3·P5·P6·P7·P12로 실패 모드 원번호를 그대로 씀. 채점엔 영향 없으나 라이브러리 인덱싱 시 curator가 P1~P6으로 재넘버링해야 함. 리포트에 기록.

**분야 결론: 3 PASS · 3 REVISE.**

---

## 4. personal-knowledge (6개)

| 프롬프트 | 판정 | 재채점 | Mid-model | 표면 치환 | 교차 중복 | 사유 |
|---|---|---|---|---|---|---|
| P1 수집의 무덤 | **PASS** | 12/14 (1·4·6) | 통과 | 없음(고유) | 없음 | collector's fallacy는 고유. "explain to someone today" 소화율 테스트. capture-and-review 룰 인공물. |
| P2 고아 노트 | **PASS** | 12/14 (1·4·6) | 통과 | 없음 | 없음 | 그래프 수준 잠재 연결 발굴은 mid-model 불가. 고유. linking discipline 인공물. |
| P3 아는 것-하는 것 간극 | **PASS** | 13/14 (2·3·4·6) | 통과 | 없음 | 없음 | 노트(선언) vs 코드/글(실행) 자기모순 탐지. 적대 전환("Don't let me off with 'still integrating'") 강함. 고유. |
| P4 소비 식단 검사 | **PASS** | 11/14 (1·4) | 통과 | 없음 | 없음 | consumption diet imbalance는 고유. 재채점 11/14 동의(항목 2개만이라 하한). "안 읽어서 생긴 맹점" 잠재 구조. `ultracode` 미태그 타당(변경 아닌 진단·처방). |
| P5 과거의 나로부터 온 편지 | **PASS** | 12/14 (4·6·8) | 통과 | **시드4 인접 — 경계 검증 필요** | 없음 | re-learning loop는 고유. **핵심 판정:** 시드4(memory that compounds)와 "resurfacing/retention" 어휘를 공유하나, 대상이 인간 노트 이력이고 산출물이 spaced-repetition/데일리노트(사람이 다시 만나는 장치)라 기계 메모리 룰과 층위 분리 성공. 본문이 "my notes across their full history / past self"로 인간 대상을 어휘 수준에서 못박음 → **표면 치환 아님, PASS.** |
| P6 산출 강제 함수 | **PASS** | 12/14 (1·4·6) | 통과 | 없음 | ⚠경미(edtech P1과 인접) | input without output은 고유. "설명하면 무너질 곳 예측"이 우수. edtech P1(transfer)과 "실제로 할 수 있나" 정신은 닮았으나 대상(내 지식 vs 학습자 커리큘럼)이 달라 중복 아님. |

**시드 4 교차 확인:** 명시 요청 항목. **P5 포함 6개 전부 인간 지식 시스템 대상으로 경계 방어 성공.** 분야 브리프가 "인간 vs 기계" 경계를 어휘 수준에서 못박으라 지시했고 실제 본문이 이를 지켰다. 우수.

**분야 결론: 6 PASS.**

---

## 5. codebase-engineering (6개)

| 프롬프트 | 판정 | 재채점 | Mid-model | 표면 치환 | 교차 중복 | 사유 |
|---|---|---|---|---|---|---|
| P1 아키텍처 드리프트 | **PASS** | 13/14 (1·2·4·6) | 통과 | 없음(고유) | 없음 | 선언 vs 커밋 아키텍처 갭. import-linter CI 룰 인공물. self-model(시드3)의 코드판이나 대상 상이. 우수. |
| P2 암묵 결합 블래스트 반경 | **PASS** | 12/14 (2·4·8) | 통과 | 없음 | 없음 | git 공동변경+런타임 채널 교차 종합은 mid-model 불가. `coupling-map.md` 인공물. 가상 시나리오("다음 분기 변경 1개") 활용. 고유. |
| P3 테스트 보호 갭 | **PASS** | 13/14 (2·3·4) | 통과 | 없음 | 없음 | "coverage % vs 실제 불변식" 적대 감사. mutation 예시 요구. mid-model이 "80%면 좋다"로 수렴하는 걸 명시 차단. 고유·우수. |
| P4 죽은 추상화 | **PASS** | 12/14 (3·4·6) | 통과 | **시드2 인접 — 경계 검증 필요** | 없음 | **핵심 판정:** 시드2(Bitter Lesson/오버엔지니어링)와 인접하나, "미래 대비 유연성"이 아니라 *이미 만들어졌으나 한 번도 안 쓰인* 간접화로 명시 한정. 본문이 "flexibility the code never used / that future ever arrived"로 과거완료 시제로 경계를 못박음 → **표면 치환 아님, PASS.** inlining plan 인공물. |
| P5 개념 파편화 | **PASS** | 13/14 (1·4·6) | 통과 | 없음 | 없음 | 이름 다른 구현을 의미로 클러스터링("grep으로 못 찾는")은 순수 종합. `concepts.md` registry 인공물. 고유·우수. |
| P6 리팩터 교착 | **PASS** | 12/14 (3·4·5) | 통과 | 없음 | 없음 | git 회피 패턴+미래 궤적 종합. steelman 적대 전환. strangler-fig 점진 시퀀스 인공물. 고유. |

**시드 2·7 교차 확인:** 명시 요청 항목. P4가 시드2와 가장 가깝지만 "미사용된 유연성"으로 경계 분리 성공(과거완료 시제가 결정적). 시드7(주입 방어)과는 주제 중첩 없음. 우수.

**분야 결론: 6 PASS.** edtech와 함께 최강 분야.

---

## 6. finance-risk (6개)

| 프롬프트 | 판정 | 재채점 | Mid-model | 표면 치환 | 교차 중복 | 사유 |
|---|---|---|---|---|---|---|
| P1 수입 집중 노출 | **PASS** | 12/14 (1·4·6) | 통과 | 시드8 러닝리소스 계열 | 없음 | "과업 다양성 ≠ 구조 분산" 고유. exposure ledger 재실행 인공물. 시드8은 attack surface, 여기는 income exposure — 대상 상이. |
| P2 진짜 런웨이 | **PASS** | 12/14 (2·3·4) | 통과 | 없음(고유) | 없음 | 낙관 편향 적대 제거+최악/중앙값 시나리오. "spendable vs owed" 분리 고유. burn-rate 모델+트리거 인공물. |
| P3 시간의 실제 가격 | **REVISE** | 11/14 (3·4·6) | 통과 | **시드3 인접(harness→시간) 아니라 시드13 인접** | ⚠적발: 시드 계열 흐림 위험 | 프롬프트는 좋으나 **자가 채점 12/14를 11/14로 하향.** 산출물이 "delegate/drop/automate 룰"인데 이는 시드12(decisions into policy) 결과물과 골격이 겹친다. 분야 브리프가 "시드12는 안 다룬다" 선언했으나 P3 산출물이 정확히 정책화 룰이다. 아래 지시. |
| P4 가격 재도출(원칙) | **REVISE** | 11/14 (3·4·6) | 통과 | 없음 | **⚠적발: product P5와 구조 중복** | product-business P5와 골격 사실상 동일(아래 상세). 둘 중 하나만 수록하거나 차별화 필요. |
| P5 조용한 구조적 리스크 | **PASS** | 12/14 (4·6·7) | 통과 | 없음(고유) | 없음 | 환율·세금·리저브 미분리는 재무 고유 잠재 구조. reserve architecture 인공물. 인터뷰 탈출구 실제 포함. 우수. |
| P6 상관 리스크 스트레스 | **PASS** | 13/14 (1·4·8) | 통과 | 시드14 인접이나 고유 | ⚠경미(진부화 계열) | 반사실 스트레스 테스트(시드14 버스팩터의 재무판이나 대상 상이). "상관계수 1 위장 분산" 고유. AI 상품화 충격은 진부화 계열이나 재무 노출 각도라 중복 아님. |

**시드 12·14 교차 확인:** 명시 요청 항목. P6은 시드14와 대상 분리 성공(운영 의존성 vs 재무 상관). **그러나 P3는 시드12와 산출물 층위에서 겹친다** — 브리프의 경계 선언과 실제 본문이 어긋남. 하향+수정 지시.

**분야 결론: 4 PASS · 2 REVISE.**

---

## 7. REVISE 상세 수정 지시 (실행 가능형)

### ⚠ 최우선 — 교차 중복: product-business P5 ↔ finance-risk P4 (가격 재도출)

**문제:** 두 프롬프트가 동일 골격이다.
- 공통 골격: ① 현재 가격을 잊고/실제 근거를 파헤쳐라(cost-plus·competitor·fear) → ② 반대편에서 가치 재구성(고통 제거·대안 비용·WTP) → ③ 비대칭 리스크 저울질(underprice bleeds vs overprice loses client) → ④ repricing 실험/플랜 + 재검토 트리거.
- product P5: "Steelman I'm underpriced / then opposite ... reversibility × stakes ... one repricing experiment this quarter."
- finance P4: "Weigh the asymmetry explicitly: underpricing bleeds margin, overpricing loses a client ... repricing plan with tiers, a test, review trigger."
- **비대칭 리스크 절·재도출 절·검토 트리거 인공물이 문장 단위로 대응된다. 라이브러리에 둘 다 넣으면 명백한 중복.**

**수정 지시 (택1, 생성자 조율 필요):**

**옵션 A (권장) — 역할 분리:** 두 프롬프트를 서로 다른 렌즈로 재특화.
- **finance-risk P4는 "비대칭 리스크 계량" 전용으로 좁힌다.** ③번 절을 본문 중심으로 끌어올리고, 가치 재구성(②)은 축소. 추가 문장: *"Quantify the asymmetry as an expected-value calculation: estimate the margin bled per month of underpricing versus the probability-weighted lifetime value lost from a churned client at each higher tier, and tell me the price that minimizes total expected loss, not the one that feels safe."* → 재무의 "리스크 계량" 정체성으로 이동. 가치·시장 재구성은 제거하여 product P5와 겹치지 않게.
- **product-business P5는 "가치 기반 재구성" 전용으로 좁힌다.** ②번(제품이 없애는 고통·대안 비용·결제 코호트 WTP)을 중심으로 두고, 비대칭 저울질(③)은 삭제하거나 한 줄로 축소. 대신 제품 포지셔닝과 연결하는 절 추가: *"Tie the reprice to positioning: show me where my current price signals the wrong tier of value to the paying cohort, and what the price itself would communicate if it matched the outcome I actually deliver."* → 제품·포지셔닝 정체성 강화.

**옵션 B — 하나 탈락:** finance-risk P4를 탈락시키고, finance-risk의 6번째 자리를 실패 모드 목록의 **#6(고정비 크리프/구독 비대화)** 또는 **#8(매출 허영 vs 실수령)**으로 교체 생성 요청. 이 둘은 현재 어느 프롬프트에도 독립 배정되지 않아 분야 커버리지 공백이다. (finance P8은 P2·P3에 부분 흡수됐을 뿐 독립 프롬프트 없음.)

→ **curator에게: 옵션 미조율 시 둘 중 점수 높은 쪽(동점 11/14)이 아니라, 분야 정합성이 큰 finance P4를 남기고 product P5를 옵션 A로 재특화하는 것을 기본값으로 권고.**

---

### ⚠ product-business P6(새는 양동이) ↔ P12(트랙션 정직성) 계열 침식

**문제:** 두 프롬프트가 "① vanity 지표 폭로 → ② 어디에 쏟을지/베팅할지 결단 → ③ 단일 선행 지표 산출"을 공유한다. P6은 리텐션 축, P12는 트랙션/집중 축이라 완전 동일은 아니나, "vanity metric optimizing that's drifting"(P6)과 "strip out the vanity moat"(P12)가 정면으로 겹친다.

**수정 지시:**
- **P6에서 vanity 지표 절을 삭제하고 리텐션 역학에 100% 집중.** 현재 "the vanity growth metric I'm quietly optimizing that's drifting away from durable revenue" 문장을 다음으로 교체: *"Decompose the retention cliff by cohort age and acquisition source — show me which cohorts churn on the same timeline and what shared cause the curve is hiding."* → 허영 지표 담론을 P12에 양보하고 P6은 코호트 리텐션 진단으로 순수화.
- **P12는 유지**(트랙션 정직성+단일 베팅이 P6보다 vanity 담론의 본진). 단 아래 시드 인접 문제도 함께 처리.

---

### ⚠ product-business P12 ↔ 시드 9·13 인접

**문제:** P12의 "find where starting the next project is a way to escape the boring middle ... fragmentation is quietly killing escape velocity ... name the single product ... bet the next six months"는 시드13(single binding constraint)·시드9(scattered projects → focus)의 어휘·구조에 근접한다. 분야 브리프가 시드9·13 분리를 선언했으나 P12가 가장 위태롭다.

**수정 지시:**
- P12를 **"제품 경제(willingness-to-pay)" 축에 재고정**한다. "escape velocity / fragmentation / bet six months" 절은 유지하되, 판단 기준을 삶의 초점이 아니라 **재무 신호**로 못박는 문장 추가: *"Judge each product only by replicable stranger-demand and unit economics — not by which one feels most like me or most aligned with my life's direction; that's a different question."* → 시드9(ikigai/삶 방향)과 명시적으로 선을 그어 교차 인접 해소.
- 이 한 문장 추가로 시드13(단일 병목=삶 전체)과도 분리됨(여기 "single product bet"은 포트폴리오 경제 결단이지 삶의 병목이 아님).

---

### ⚠ finance-risk P3(시간의 실제 가격) ↔ 시드 12 산출물 겹침

**문제:** P3 산출물이 "a decision rule — a rate floor and a delegate/drop/automate test ... I can apply to any recurring task"인데, 이는 시드12(decisions into policy — "turn each into a standing policy I can run on autopilot")의 결과물 골격과 겹친다. 분야 브리프는 "시드12는 안 다룬다"고 선언했으나 P3 산출물이 바로 반복 결정의 정책화다. 변형 팁이 이 위험을 자인("시드12와 결이 겹쳐 보이지만")하나 본문은 방어하지 못함. → **자가 채점 12/14를 11/14로 하향**(6번 인공물 항목이 시드12 중복이라 온전한 2점 아님).

**수정 지시:**
- 산출물의 초점을 "정책화"가 아니라 **"시간의 재무 가치 재측정"**으로 이동. 마지막 문장을 교체: 현재 *"build me a decision rule — a rate floor and a delegate/drop/automate test ... so I stop trading my scarcest hours for my cheapest dollars"* →
  *"Produce a per-activity ledger of my real take-home-per-hour, ranked, with the opportunity cost of each low-leverage task priced in the hours of high-leverage work it displaces. Then give me the single rate floor below which any hour I spend is provably losing me money — derived from that ledger, not chosen."* → 산출물을 "정책 룰 세트"에서 "재무 계량 원장 + 단일 손익분기 시급"으로 바꿔 시드12(정책화)와 층위 분리. delegate/drop/automate 다중 룰(=정책 사슬)을 단일 재무 임계치로 축소하는 게 핵심.
- 이렇게 하면 P3가 "시간의 재무 가치 재측정"(재무 고유)으로 순수화되어 시드12 인접 해소, 재채점 12/14 회복 가능.

---

## 8. 전체 통계

| 분야 | PASS | REVISE | REJECT | 소계 |
|---|---|---|---|---|
| edtech-learning-design | 6 | 0 | 0 | 6 |
| content-writing | 6 | 0 | 0 | 6 |
| product-business | 3 | 3 | 0 | 6 |
| personal-knowledge | 6 | 0 | 0 | 6 |
| codebase-engineering | 6 | 0 | 0 | 6 |
| finance-risk | 4 | 2 | 0 | 6 |
| **합계** | **31** | **5** | **0** | **36** |

- **PASS 31 · REVISE 5 · REJECT 0.**
- REVISE 5건: product P5, product P6, product P12, finance P3, finance P4.
- 그중 **교차 중복 적발 실질 1건**(product P5 ↔ finance P4, 동일 프롬프트 쌍 → 5건 목록에서 2슬롯 차지). 나머지 3건은 분야 내 침식(product P6↔P12) 및 시드 인접(product P12↔시드9/13, finance P3↔시드12).
- 시드 표면 치환 적발: **0건**. 경계 검증 필요했던 personal-knowledge P5(시드4)·codebase P4(시드2)는 본문 시제·어휘로 경계 방어 성공하여 PASS.
- Mid-model test 탈락: **0건**. 36개 전부 전체 코퍼스 횡단 종합 또는 잠재 구조 발굴을 요구.

**포맷 위반 기록:** product-business 파일이 실패 모드 원번호(P1·P3·P5·P6·P7·P12)를 프롬프트 번호로 그대로 사용 — curator가 라이브러리 인덱싱 시 P1~P6으로 재넘버링 필요. 채점엔 무영향.

**curator 전달 사항:** PASS 31건은 즉시 수록 가능. REVISE 5건은 위 §7 지시 반영 후 재검증(재호출 시 REVISE 항목만 재채점) 통과 시 수록. 특히 P5/P4 가격 쌍은 **반드시 둘 중 하나만 최종 수록하거나 옵션 A로 역할 분리**해야 중복 방지.

---

## 9. 재검증 결과 (2차 재호출 — REVISE 5건만)

> 재검증 모드: PASS 31건은 재채점하지 않는다. §7 수정 지시 반영 여부 + 교차 중복 해소 + 루브릭 11점 이상 유지만 판정.
> 대상: product-business 신 P3(가격·포지셔닝), 신 P4(새는 양동이), 신 P6(트랙션 정직성) / finance-risk P3(시간의 실제 가격), P4(가격 오류의 비대칭 리스크).
> 판정: **PASS**(수록) / **REJECT**(재시도 소진 — 라이브러리 제외).

### 9.1 핵심 대조: product P3 ↔ finance P4 (가격 쌍 골격 분리 확인)

두 프롬프트를 절 단위로 나란히 놓고 비교한 결과 **골격이 이제 실질적으로 다르다.**

| 축 | product-business 신 P3 (Reprice from Value and Positioning) | finance-risk P4 (Asymmetry of Getting Price Wrong) |
|---|---|---|
| 프레이밍 | "가치 질문" — 제품이 실제로 얼마의 가치인가 | "two-sided **risk** problem, **not a value question**" (명시적 대립 선언) |
| 중심 절 | 가치 재구성(고통 제거·대안 비용·WTP) + **포지셔닝 신호**(가격이 어떤 가치 티어를 시장에 신호하는가) | **비대칭 EV 계량**(월 마진 출혈 vs 확률가중 LTV 손실 → 총 기대손실 최소화 가격) |
| 산출물 | 이번 분기 repricing 실험 1개(세그먼트 + 가치 스토리 오류 판정 지표) | 모니터링 트리거(마진 침식/이탈 신호에서 재검토) |
| 배제 조항 | 변형 팁: "비대칭 리스크 재무 계량은 finance-risk가 전담 — 여기선 요구 말 것" | 변형 팁: "가치·포지셔닝 재구성은 product 담당 — value delivered 축은 안 다룸" |

§7 옵션 A가 양쪽에 정확히 대칭으로 반영됐다. 이전 리포트가 지적한 "비대칭 리스크 절·재도출 절·검토 트리거가 문장 단위로 대응"하던 중복이 **완전 해소**됐다. product P3은 가치·포지셔닝 렌즈로 순수화(비대칭·EV 절 전면 삭제, 포지셔닝 신호 절 신설), finance P4는 리스크 계량 렌즈로 순수화(가치 재구성 삭제, EV 계산 절 본문 중심화, 제목까지 "가격 재도출→비대칭 리스크"로 변경). 두 프롬프트가 각자 명시적 배제 조항으로 상대 영역을 서로 넘겨준 것이 결정적. **교차 중복 없음.**

### 9.2 개별 판정

| 항목 | §7 지시 | 반영 확인 | 재채점 | 판정 |
|---|---|---|---|---|
| **product 신 P3** (가격·포지셔닝) | 옵션 A: 비대칭·EV 절 삭제, ②(가치 재구성) 중심화, 포지셔닝 절 추가 | ✅ 비대칭/EV 문장 부재 확인. "Tie the reprice to positioning: ... what the price itself would communicate if it matched the outcome I actually deliver" 절 신설. 변형 팁에 배제 조항 명시. | 11/14 (3·4·6). 4번(포지셔닝 신호=잠재 구조) 2점 유지, 6번(repricing 실험 인공물) 유지 | **PASS** |
| **product 신 P4** (새는 양동이) | vanity 지표 절 삭제 → 코호트 나이·획득 소스별 리텐션 절벽 분해로 순수화 | ✅ "vanity growth metric" 문장 삭제 확인. "Decompose the retention cliff by cohort age and acquisition source — ... what shared cause the curve is hiding" 로 교체됨. P6과의 vanity 담론 침식 해소. | 12/14 (3·4·5·6). 4번(공통 이탈 원인=잠재 구조) 2점, 5번(채널 obsolete 외삽) 유지 | **PASS** |
| **product 신 P6** (트랙션 정직성) | "stranger-demand·unit economics로만 판단, 삶의 방향은 별개 질문" 절 추가로 시드 9·13 인접 해소 | ✅ "Judge each product only by replicable stranger-demand and unit economics — not by which one feels most like me or most aligned with my life's direction; that's a different question" 절 신설 확인. 시드9(ikigai/삶 방향)와 어휘 수준에서 선 그음. P4가 vanity 담론을 넘겨받아 P6이 트랙션 본진으로 정리됨(계열 침식 해소). | 12/14 (1·3·4·6). 1번(전체 횡단) 2점, 3번(turn on me) 유지 | **PASS** |
| **finance P3** (시간의 실제 가격) | 산출물을 "delegate/drop/automate 정책 룰"→"재무 계량 원장 + 단일 손익분기 시급"으로 교체(시드12 층위 분리) | ✅ 마지막 문장 교체 확인: "produce a per-activity ledger of my real take-home-per-hour, ranked, ... derive the single rate floor below which any hour I spend is provably losing me money — computed from my own numbers, not chosen." delegate/drop/automate 다중 정책 룰 삭제됨. 변형 팁에 "시드12와 층위 다름" 명시. | 12/14 (3·4·6) 회복. 6번(재무 원장 인공물)이 이제 시드12 중복 없이 온전한 2점 | **PASS** |
| **finance P4** (비대칭 리스크) | 옵션 A: value/positioning 요소 전면 제거, 비대칭 EV 계량 전용 재특화, 제목 변경 | ✅ 9.1 대조표 참조. "not a value question" 명시, EV 계산 절("price that minimizes total expected loss") 본문 중심, 제목 "가격 오류의 비대칭 리스크"로 변경. value delivered 축 배제 확인. | 12/14 (3·4·6). 4번(비대칭=표면 손익에 안 보이는 잠재 구조) 2점 | **PASS** |

### 9.3 재검증 결론

- **5건 전부 PASS.** §7 수정 지시가 5건 모두 문장 단위로 정확히 반영됐다.
- **가격 쌍(product P3 ↔ finance P4) 교차 중복 완전 해소** — 골격이 실질적으로 분리됐고, 양쪽 변형 팁의 상호 배제 조항이 재발 방지 장치로 작동한다.
- **분야 내 계열 침식 해소** — product P4가 vanity 담론을 P6에 양보, P6은 트랙션 본진으로 정리. 둘이 더는 겹치지 않는다.
- **시드 인접 해소** — product P6은 삶 방향과 명시적으로 선을 그어 시드9·13 인접 해제. finance P3은 산출물을 재무 원장으로 좁혀 시드12 인접 해제.
- **루브릭 11점 이상 전원 유지** (최저 product P3 11/14, 나머지 12/14).
- **포맷:** product-business 넘버링이 P1~P6 연번으로 정리됨(이전 리포트 포맷 위반 해소). curator 재넘버링 불필요.

**최종 통계 갱신: PASS 36 · REVISE 0 · REJECT 0** (전 36건 수록 가능).
