# 교육 설계·평가·학습과학 — EdTech / Learning Design

커리큘럼 설계, 평가(assessment) 타당도, 학습 전이(transfer), 콘텐츠-학습성과 정렬을 다루는 분야다. 교육 콘텐츠 제작자는 "가르치기 쉬운 것"과 "실제로 전이되는 것"이 갈라지고, 평가가 프록시 능력을 측정하며, 콘텐츠가 축적만 되고 커리큘럼으로 복리화되지 않는 고유 실패 모드를 가진다. 여기서 "시스템 전체 횡단"은 커리큘럼·콘텐츠 라이브러리·평가 문항 은행·학습자 로그 전체를 뜻한다.

---

### 전이 감사 — The Transfer Audit

**왜 최상위 모델인가:** 콘텐츠 코퍼스 전체와 실제 목표 수행 상황을 동시에 읽어 "가르치기 쉬워서 만든 것"과 "전이에 필요한 것"의 갭을 가로질러 진단해야 한다 — 문항 하나 검토로는 절대 안 보인다.
**루브릭:** 1·3·4·6 · 12/14 · `ultracode`

> Read my entire content library — every lesson, drill, and example — and characterize the real-world performance it claims to build toward. Then find the split between what's here because it was easy to author and grade, and what a learner actually needs to transfer the skill into an unfamiliar, high-stakes situation. Name the transfer-critical abilities that no content in the library ever exercises, and the "teachable but inert" material that's crowding them out. Don't accept coverage as evidence of transfer — show me where practicing my content would still leave a learner unable to do the thing in the wild. Then produce a transfer map: for each target outcome, the near-transfer and far-transfer tasks the curriculum is missing, ranked by how load-bearing they are.

**변형 팁:** 영어 교육이라면 "unfamiliar high-stakes situation"을 실전 회화·낯선 원어민 지문·시험 외 실사용으로 구체화하라. Supabase 로그가 있으면 "완료했지만 이후 유사 과제에서 실패한 학습자" 코호트를 전이 실패의 증거로 붙여달라고 추가.

---

### 정렬 삼각형 진단 — The Alignment Triangle

**왜 최상위 모델인가:** 선언된 성과 목표 · 실제 콘텐츠 · 평가 문항이라는 세 코퍼스를 서로 대조해 삼각 불일치를 찾아야 한다. 어느 둘만 봐도 세 번째 왜곡이 안 보이는 전체 횡단 종합 과제다.
**루브릭:** 1·2·4·6 · 12/14 · `ultracode`

> Lay my stated learning objectives, the actual content that teaches toward them, and the assessments that measure them side by side, and audit the triangle for constructive alignment. Find every place two corners agree while the third quietly betrays them — objectives that no content builds, content that no assessment ever checks, assessments that reward something the objectives never asked for. Flag the objectives written in unmeasurable verbs ("understand," "be familiar with") and tell me what cognitive level the content and tests *actually* operate at versus what I declared. Where the three disagree, tell me which corner is lying. Then output a realignment spec: the specific objective rewrites, content gaps, and item revisions that make all three corners describe the same competence.

**변형 팁:** Bloom/DOK 수준으로 "실제 인지 수준"을 라벨링해달라고 명시하면 인플레이션이 숫자로 드러난다. 문항 은행이 크면 "가장 정렬 부채가 큰 성과 목표 3개만 먼저"로 스코프를 좁혀 반복 실행.

---

### 복리 커리큘럼 설계 — The Compounding Curriculum

**왜 최상위 모델인가:** 개별 콘텐츠가 아니라 콘텐츠 간 계열·나선·상호 강화 구조라는 잠재 구조를 발굴하고, 축적을 복리로 바꾸는 재사용 가능한 배열 규칙을 산출해야 한다.
**루브릭:** 1·4·6·7 · 12/14 · `ultracode`

> Look at everything in my library and how a learner moves through it across sessions. Find where content just accumulates — each piece standing alone, teaching in isolation, never resurfacing or building on what came before — versus where it actually compounds into rising capability. Show me the missing spiral: the concepts introduced once and never revisited, the skills that should be interleaved but sit in separate silos, the sequencing where a later lesson silently depends on something earlier that was never actually taught. If you can't infer the intended progression from the content itself, interview me about the target competence and its prerequisite structure. Then design the sequencing, interleaving, and prerequisite-gating rules that make each new piece of content strengthen the whole rather than sit beside it.

**변형 팁:** 1인 제작 파이프라인이면 "새 콘텐츠를 만들 때 자동 적용할 배열 규칙"을 제작 체크리스트가 아니라 **의사결정 정책**으로 뽑아달라고 하라. 선수지식 그래프를 산출물로 요청하면 은닉 단절(broken prerequisite chains)도 같이 잡힌다.

---

### 구인 타당도 적대 검증 — Turn On My Assessments

**왜 최상위 모델인가:** 모델을 제작자 편이 아니라 "이 평가는 실력을 재지 못한다"를 steelman하는 반대편에 세워, 프록시 최적화·문항 누출·teaching-to-the-test를 적대적으로 드러내야 한다. 기본 동조 성향을 꺼야 나오는 답이다.
**루브릭:** 2·3·4·5 · 12/14 · `ultracode`

> Turn on my assessments. Take everything I use to measure whether learning happened — scores, completion, accuracy, streaks — and steelman the case that they measure a proxy, not the competence I actually care about. Show me exactly how a motivated learner could max out every metric while remaining unable to perform in the real target situation: the item patterns they'd memorize, the test-taking tricks that substitute for skill, the ways my content is quietly teaching to the test. Find the constructs I claim to measure and the gap between them and what the items truly elicit. Then, given where AI tutoring and answer-generation are heading, tell me which of my assessments will be trivially gameable within a year — and design the harder-to-fake evidence of learning I should be collecting instead.

**변형 팁:** 자동 채점 AI 도구를 만든다면 "네 자신의 채점 루브릭을 상대로 turn on me"를 붙여, 도구가 프록시를 강화하는지 자기감사시켜라. "harder-to-fake evidence"는 수행 과제·산출물·전이 태스크로 구체화 요청.

---

### 파지·엄밀성 회귀 평가 — Retention & Rigor Regression

**왜 최상위 모델인가:** 망각 곡선과 인지 수준 인플레이션이라는 두 은닉 손실을 전체 코퍼스에서 찾아, "학습이 나빠지는 걸 학습자가 느끼기 전에 잡는" 재사용 eval을 산출해야 한다.
**루브릭:** 2·4·5·6 · 12/14 · `ultracode`

> I can't see forgetting, and I can't feel rigor drift — build me the instruments that catch both before my learners do. Go through my whole curriculum and find where it treats "taught once" as "learned": concepts with no spaced retrieval, skills never re-tested after introduction, everything designed as if the forgetting curve didn't exist. Separately, find where the rigor has quietly deflated — objectives that promise high cognitive work while the content and practice only demand recall. Then design a standing eval suite: retention checks that surface decay over weeks, difficulty-calibration checks that catch a lesson drifting toward the easy-and-fun-but-inert zone, and a regression alarm that fires when a curriculum edit lowers real learning even as engagement metrics rise. Make it re-runnable every time I add content.

**변형 팁:** 간격 반복 스케줄러가 이미 있으면 그 파라미터(간격·감쇠)를 이 eval이 역으로 검증하게 하라. "engagement 오르는데 학습 내려가는" 회귀 알람은 A/B 로그에 붙일 수 있는 형태로 지표 정의까지 요청.

---

### AI 튜터 진부화 판정 — What the Tutor Obsoletes

**왜 최상위 모델인가:** 프런티어 AI 궤적을 근거로 커리큘럼의 어느 부분이 이미 죽었고 어느 부분이 10배가 되는지 미래 외삽 판정을 요구한다. 개별 레슨이 아니라 교육 가치 전체의 재배치를 판단해야 하는, 최상위 모델의 희소 능력.
**루브릭:** 1·4·5·6 · 12/14 · `ultracode`

> Given that a capable AI tutor now explains, translates, corrects, and generates examples on demand for free, go through my entire curriculum and tell me which parts are already obsolete — teaching a skill the learner will never again perform without an AI beside them — and which parts just became 10× more valuable because AI raised the ceiling on what a motivated learner can reach. Separate the content I should stop producing from the content I should pour myself into. Be specific about the pedagogical role that survives: what a human-designed curriculum must still do that an on-demand tutor structurally cannot — sequencing, motivation, transfer engineering, judgment about what's worth learning. Then give me the concrete portfolio shift to make this year: what to retire, what to double down on, and the new kind of content the AI-tutor world makes newly essential.

**변형 팁:** 본인이 AI 학습 도구 제작자라면 "내 도구가 진부화시키는 내 콘텐츠"의 자기잠식 지점을 명시적으로 짚어달라고 하라 — 카니발라이제이션을 전략으로 전환하는 드문 각도. "새롭게 필수가 된 콘텐츠 유형"은 3개 구체 포맷으로 강제.
