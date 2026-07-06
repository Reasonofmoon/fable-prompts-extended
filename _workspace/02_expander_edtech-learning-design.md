# 02 · Domain Expander — edtech-learning-design (교육 설계·평가·학습과학)

> 분야 브리프: 커리큘럼 설계, 평가(assessment) 타당도, 학습 전이(transfer),
> 콘텐츠-학습성과 정렬을 다루는 분야. 교육 콘텐츠 제작자는 "가르치기 쉬운 것"과
> "실제로 전이되는 것"이 갈라지고, 평가가 프록시 능력을 측정하며, 콘텐츠가
> 축적만 되고 커리큘럼으로 복리화되지 않는 고유 실패 모드를 가진다.

> 가정(브리프 해석): "harness/시스템 전체 횡단"을 이 분야에서는 **커리큘럼·콘텐츠
> 라이브러리·평가 문항 은행·학습자 로그 전체**로 매핑한다. 시드의 "harness"가 곧
> 여기서는 "교육 시스템 전체(콘텐츠 코퍼스 + 학습 성과 목표 + 평가 도구 + 학습자
> 상호작용 데이터)"다. 프롬프트 본문은 특정 스택에 의존하지 않는 일반형으로 쓴다.

---

## A. 이 분야 고유 실패 모드 (먼저 나열)

시드에 이미 있는 병리(측정 프록시, 복리 안 됨, 버스팩터)는 **교육 특유의 형태로 변형**해야
의미가 있다. 아래 10개 중 시드에 없는 분야 고유 병리를 별표(★)로 표시했다.

1. **가르치기 쉬운 것 ≠ 전이되는 것 (teachability–transfer split).** ★
   설명 가능하고 채점 쉬운 스킬(문법 규칙, 어휘 목록)에 콘텐츠가 몰리고, 실제 목표
   상황(실전 대화, 낯선 지문)으로 전이되는 능력은 방치된다. 제작 편의가 커리큘럼을
   조용히 지배한다.
2. **평가가 프록시를 측정 (assessment measures a proxy).**
   시험 점수·완료율·정답률이 "실제 능력"의 프록시인데, 학습자가 프록시 자체를
   최적화(문항 패턴 암기, teaching-to-the-test)하면서 구인 타당도가 조용히 붕괴한다.
3. **콘텐츠 축적 ≠ 커리큘럼 복리 (accumulation without compounding).**
   레슨·문항·영상이 쌓이지만 서로를 강화하는 계열(sequence)·나선(spiral)로 엮이지
   않아, 100번째 콘텐츠가 1번째와 독립적으로 존재한다. 라이브러리는 커지는데
   학습자의 누적 실력은 선형도 안 된다.
4. **선수지식 사슬의 은닉 단절 (broken prerequisite chains).** ★
   콘텐츠 C가 암묵적으로 스킬 A·B를 전제하는데 그게 커리큘럼 어디에도 명시적으로
   길러지지 않는다. 학습자는 "이유 모를 벽"에 부딪히고 제작자는 난이도 탓만 한다.
5. **성과 목표의 인플레이션 (learning-objective inflation).** ★
   "이해한다/파악한다" 같은 측정 불가능한 동사로 성과가 선언되고, 실제 콘텐츠·평가는
   훨씬 낮은 인지 수준(회상)만 건드린다. 선언된 Bloom 수준과 실제 요구 수준이 갈라진다.
6. **참여 지표가 학습을 가장 (engagement masquerading as learning).**
   체류시간·스트릭·클릭이 좋아 보이지만 인지적 노력(desirable difficulty)을 오히려
   낮춰서, 재미있을수록 덜 배우는 역설이 데이터에 숨는다.
7. **망각을 무시한 설계 (forgetting curve blindness).** ★
   콘텐츠가 "한 번 가르치면 배운 것"으로 취급되어 간격 반복·인출 연습이 구조에
   없다. 학습자가 3주 뒤 다 잊는데 라이브러리에는 그 손실이 기록되지 않는다.
8. **학습자 모델의 노후화 (stale learner model).**
   커리큘럼이 상정한 "학습자"가 실제 사용자(수준 분포·모국어 간섭·목표)와 다른데,
   콘텐츠는 상상 속 평균 학습자를 위해 계속 만들어진다. (시드3 self-model의 교육판)
9. **정렬 부채: 목표–콘텐츠–평가 삼각 불일치 (alignment debt).** ★
   선언된 성과 목표, 실제 가르치는 콘텐츠, 그것을 재는 평가가 삼각형으로 어긋난다.
   셋 중 둘만 맞아도 나머지 하나가 조용히 학습을 왜곡한다(constructive alignment 붕괴).
10. **AI 시대 진부화 (what the tutor obsoletes).** ★
    LLM이 즉석 설명·번역·교정을 무료로 하는 세계에서, 커리큘럼의 어떤 부분이
    "이미 죽었는데 계속 가르쳐지는지" 그리고 어떤 부분이 10배 가치를 갖는지 미판정.

### 6개 선정 (가장 아픈 것 → 프롬프트 배정)

| # | 실패 모드 | 프롬프트 |
|---|-----------|---------|
| 1 | 가르치기 쉬운 것 ≠ 전이 (★) | P1 Transfer audit |
| 9 | 정렬 부채 삼각 불일치 (★) | P2 Alignment triangle |
| 3 | 축적 ≠ 복리 | P3 Compounding curriculum |
| 2 | 평가가 프록시 측정 | P4 Construct-validity turn |
| 7+5 | 망각 무시 + 목표 인플레 (★) | P5 Retention & rigor eval |
| 10 | AI 시대 진부화 (★) | P6 Tutor-obsolescence |

시드에 없는 분야 고유 병리 최소 3개 요건 충족: ★ 항목 1·4·5·7·9·10 중 P1·P2·P5·P6이
직접 겨냥(4개) → 표면 치환 아님.

---

## B. 프롬프트 6건

### 1. 전이 감사 — The Transfer Audit `ultracode`

**왜 최상위 모델인가:** 콘텐츠 코퍼스 전체와 실제 목표 수행 상황을 동시에 읽어
"가르치기 쉬워서 만든 것"과 "전이에 필요한 것"의 갭을 가로질러 진단해야 한다 —
문항 하나 검토로는 절대 안 보인다.
**루브릭:** 1·3·4·6 · 12/14 · `ultracode`

> Read my entire content library — every lesson, drill, and example — and characterize the real-world performance it claims to build toward. Then find the split between what's here because it was easy to author and grade, and what a learner actually needs to transfer the skill into an unfamiliar, high-stakes situation. Name the transfer-critical abilities that no content in the library ever exercises, and the "teachable but inert" material that's crowding them out. Don't accept coverage as evidence of transfer — show me where practicing my content would still leave a learner unable to do the thing in the wild. Then produce a transfer map: for each target outcome, the near-transfer and far-transfer tasks the curriculum is missing, ranked by how load-bearing they are.

**변형 팁:** 영어 교육이라면 "unfamiliar high-stakes situation"을 실전 회화·낯선
원어민 지문·시험 외 실사용으로 구체화하라. Supabase 로그가 있으면 "완료했지만
이후 유사 과제에서 실패한 학습자" 코호트를 전이 실패의 증거로 붙여달라고 추가.

---

### 2. 정렬 삼각형 진단 — The Alignment Triangle `ultracode`

**왜 최상위 모델인가:** 선언된 성과 목표 · 실제 콘텐츠 · 평가 문항이라는 세 코퍼스를
서로 대조해 삼각 불일치를 찾아야 한다. 어느 둘만 봐도 세 번째 왜곡이 안 보이는
전체 횡단 종합 과제다.
**루브릭:** 1·2·4·6 · 12/14 · `ultracode`

> Lay my stated learning objectives, the actual content that teaches toward them, and the assessments that measure them side by side, and audit the triangle for constructive alignment. Find every place two corners agree while the third quietly betrays them — objectives that no content builds, content that no assessment ever checks, assessments that reward something the objectives never asked for. Flag the objectives written in unmeasurable verbs ("understand," "be familiar with") and tell me what cognitive level the content and tests *actually* operate at versus what I declared. Where the three disagree, tell me which corner is lying. Then output a realignment spec: the specific objective rewrites, content gaps, and item revisions that make all three corners describe the same competence.

**변형 팁:** Bloom/DOK 수준으로 "실제 인지 수준"을 라벨링해달라고 명시하면 인플레이션이
숫자로 드러난다. 문항 은행이 크면 "가장 정렬 부채가 큰 성과 목표 3개만 먼저"로
스코프를 좁혀 반복 실행.

---

### 3. 복리 커리큘럼 설계 — The Compounding Curriculum `ultracode`

**왜 최상위 모델인가:** 개별 콘텐츠가 아니라 콘텐츠 간 계열·나선·상호 강화 구조라는
잠재 구조를 발굴하고, 축적을 복리로 바꾸는 재사용 가능한 배열 규칙을 산출해야 한다.
**루브릭:** 1·4·6·7 · 12/14 · `ultracode`

> Look at everything in my library and how a learner moves through it across sessions. Find where content just accumulates — each piece standing alone, teaching in isolation, never resurfacing or building on what came before — versus where it actually compounds into rising capability. Show me the missing spiral: the concepts introduced once and never revisited, the skills that should be interleaved but sit in separate silos, the sequencing where a later lesson silently depends on something earlier that was never actually taught. If you can't infer the intended progression from the content itself, interview me about the target competence and its prerequisite structure. Then design the sequencing, interleaving, and prerequisite-gating rules that make each new piece of content strengthen the whole rather than sit beside it.

**변형 팁:** 1인 제작 파이프라인이면 "새 콘텐츠를 만들 때 자동 적용할 배열 규칙"을
제작 체크리스트가 아니라 **의사결정 정책**으로 뽑아달라고 하라(시드12 계열). 선수지식
그래프를 산출물로 요청하면 4번 실패 모드(은닉 단절)도 같이 잡힌다.

---

### 4. 구인 타당도 적대 검증 — Turn On My Assessments `ultracode`

**왜 최상위 모델인가:** 모델을 제작자 편이 아니라 "이 평가는 실력을 재지 못한다"를
steelman하는 반대편에 세워, 프록시 최적화·문항 누출·teaching-to-the-test를 적대적으로
드러내야 한다. 기본 동조 성향을 꺼야 나오는 답이다.
**루브릭:** 2·3·4·5 · 12/14 · `ultracode`

> Turn on my assessments. Take everything I use to measure whether learning happened — scores, completion, accuracy, streaks — and steelman the case that they measure a proxy, not the competence I actually care about. Show me exactly how a motivated learner could max out every metric while remaining unable to perform in the real target situation: the item patterns they'd memorize, the test-taking tricks that substitute for skill, the ways my content is quietly teaching to the test. Find the constructs I claim to measure and the gap between them and what the items truly elicit. Then, given where AI tutoring and answer-generation are heading, tell me which of my assessments will be trivially gameable within a year — and design the harder-to-fake evidence of learning I should be collecting instead.

**변형 팁:** 자동 채점 AI 도구를 만든다면 "네 자신의 채점 루브릭을 상대로 turn on me"를
붙여, 도구가 프록시를 강화하는지 자기감사시켜라. "harder-to-fake evidence"는 수행
과제·산출물·전이 태스크로 구체화 요청.

---

### 5. 파지·엄밀성 회귀 평가 — Retention & Rigor Regression `ultracode`

**왜 최상위 모델인가:** 망각 곡선과 인지 수준 인플레이션이라는 두 은닉 손실을
전체 코퍼스에서 찾아, "학습이 나빠지는 걸 학습자가 느끼기 전에 잡는" 재사용 eval을
산출해야 한다. 시드5의 교육 특화 심화판.
**루브릭:** 4·5·6·2 · 12/14 · `ultracode`

> I can't see forgetting, and I can't feel rigor drift — build me the instruments that catch both before my learners do. Go through my whole curriculum and find where it treats "taught once" as "learned": concepts with no spaced retrieval, skills never re-tested after introduction, everything designed as if the forgetting curve didn't exist. Separately, find where the rigor has quietly deflated — objectives that promise high cognitive work while the content and practice only demand recall. Then design a standing eval suite: retention checks that surface decay over weeks, difficulty-calibration checks that catch a lesson drifting toward the easy-and-fun-but-inert zone, and a regression alarm that fires when a curriculum edit lowers real learning even as engagement metrics rise. Make it re-runnable every time I add content.

**변형 팁:** 간격 반복 스케줄러가 이미 있으면 그 파라미터(간격·감쇠)를 이 eval이
역으로 검증하게 하라. "engagement 오르는데 학습 내려가는" 회귀 알람은 A/B 로그에
붙일 수 있는 형태로 지표 정의까지 요청.

---

### 6. AI 튜터 진부화 판정 — What the Tutor Obsoletes `ultracode`

**왜 최상위 모델인가:** 프런티어 AI 궤적을 근거로 커리큘럼의 어느 부분이 이미 죽었고
어느 부분이 10배가 되는지 미래 외삽 판정을 요구한다. 개별 레슨이 아니라 교육 가치
전체의 재배치를 판단해야 하는, 최상위 모델의 희소 능력.
**루브릭:** 5·1·6·4 · 12/14 · `ultracode`

> Given that a capable AI tutor now explains, translates, corrects, and generates examples on demand for free, go through my entire curriculum and tell me which parts are already obsolete — teaching a skill the learner will never again perform without an AI beside them — and which parts just became 10× more valuable because AI raised the ceiling on what a motivated learner can reach. Separate the content I should stop producing from the content I should pour myself into. Be specific about the pedagogical role that survives: what a human-designed curriculum must still do that an on-demand tutor structurally cannot — sequencing, motivation, transfer engineering, judgment about what's worth learning. Then give me the concrete portfolio shift to make this year: what to retire, what to double down on, and the new kind of content the AI-tutor world makes newly essential.

**변형 팁:** 본인이 AI 학습 도구 제작자라면 "내 도구가 진부화시키는 내 콘텐츠"의
자기잠식 지점을 명시적으로 짚어달라고 하라 — 카니발라이제이션을 전략으로 전환하는
드문 각도. "새롭게 필수가 된 콘텐츠 유형"은 3개 구체 포맷으로 강제.

---

## C. 자가 채점 요약

| 프롬프트 | 루브릭 항목 | 점수 | 1 or 4 = 2점? | ultracode |
|---------|-----------|------|--------------|-----------|
| P1 전이 감사 | 1·3·4·6 | 12/14 | 1·4 둘 다 ✓ | ✓ |
| P2 정렬 삼각형 | 1·2·4·6 | 12/14 | 1·4 둘 다 ✓ | ✓ |
| P3 복리 커리큘럼 | 1·4·6·7 | 12/14 | 1·4 둘 다 ✓ | ✓ |
| P4 구인 타당도 적대 | 2·3·4·5 | 12/14 | 4 ✓ | ✓ |
| P5 파지·엄밀성 eval | 2·4·5·6 | 12/14 | 4 ✓ | ✓ |
| P6 튜터 진부화 | 1·4·5·6 | 12/14 | 1·4 둘 다 ✓ | ✓ |

전 프롬프트 11점 이상(수록 가능선), 각 프롬프트 1번 또는 4번 최소 하나가 2점.
Mid-model test: 6개 모두 전체 코퍼스 횡단 종합 또는 잠재 구조 발굴을 요구하므로
Haiku급 80% 재현 불가 → Fable-worthy 판정.

안티패턴 점검: 표면 치환 없음(★ 고유 병리 4개 직접 겨냥), 체크리스트화 없음(모두 종합형),
아첨 유도 없음(P4는 명시적 turn-on), 일회성 보고서 회피(P2·P3·P5는 spec/rules/eval
인공물 산출), 과잉 제약 없음(목표·판단 기준만 주고 경로 개방).
