# 02 · Expander — content-writing (콘텐츠 제작·글쓰기·퍼스널 브랜드)

**분야 브리프:** 글쓰기 목소리(voice), 콘텐츠 전략, 아이디어-발행 파이프라인, 독자와의 관계.
**시드 중복 회피:** 시드 16(blog consolidation)은 "흩어진 글을 한 도메인으로 통합"하는 **인프라·물류** 문제다.
이 분야는 그 아래층의 **병리**를 겨냥한다 — 목소리의 자기배반, 프록시 최적화, 초안 폴더에서 죽는 아이디어, 독자와의 실제 관계.

---

## 분야 고유 실패 모드 (10개 나열 → 6개 선정)

1. **선언된 목소리 vs 실제 문장의 분열** — 어바웃 페이지·바이오는 "솔직하고 날카롭다"고 선언하지만 실제 최근 글은 무난하고 안전하다. (선정 → P1)
2. **프록시 최적화 드리프트** — 조회수·좋아요·구독자를 대리 지표로 삼다가, 정작 자기가 쓰고 싶었던 것에서 멀어진다. 지표는 오르는데 글은 자기 것이 아니게 된다. (선정 → P2)
3. **초안 폴더 묘지** — 가장 좋은 아이디어일수록 "더 준비되면" 발행하려다 초안 폴더에서 죽는다. 발행되는 건 늘 두 번째로 좋은 것. (선정 → P3)
4. **테마 없는 축적** — 200편을 썼지만 각 글이 독립 이벤트다. 어떤 글도 다음 글을 복리로 키우지 않고, 관통하는 논지가 없다. (선정 → P4)
5. **상상 속 독자 ↔ 실제 독자 불일치** — 머릿속 이상적 독자에게 쓰지만, 실제로 읽고 반응하고 돈 내는 사람은 다른 부류다. 아무도 없는 방향으로 목소리를 조율한다. (선정 → P5)
6. **트렌드 반사 vs 영속 논지** — 지금 뜨는 것에 반사적으로 올라타느라 5년 뒤에도 유효할 자기만의 논지를 못 세운다. AI가 트렌드 요약을 상품화하면 통째로 obsolete. (선정 → P6)
7. **형식의 화석화** — 한때 통했던 형식(리스티클·스레드·튜토리얼)에 갇혀, 하고 싶은 말이 형식에 맞지 않으면 안 쓴다.
8. **피드백 루프 부재** — 무엇이 실제로 통했는지 시스템이 기억하지 못해 매번 감으로 다시 시작한다.
9. **관객 없는 완벽주의** — 다듬기가 회피의 형태. 발행 공포를 편집으로 위장한다.
10. **정체성 인질** — 초기에 세운 페르소나에 갇혀, 성장한 자기를 글에 반영하지 못한다.

> 선정 기준: 루브릭 1번(전체 횡단) 또는 4번(잠재 구조)을 2점으로 만들 수 있고, 시드 16과 겹치지 않으며, mid-model이 80%를 못 내는 것. 7·8·9·10은 6개와 병리가 겹치거나(7↔4, 8↔2, 9↔3) 강도가 약해 제외.

---

### 1. 선언된 목소리와 실제 문장의 분열 감사 — The Voice-Drift Audit

**왜 최상위 모델인가:** 바이오의 자기선언과 수백 편 실제 산문의 문체적 지문을 대조해 "선언 vs 실행"의 갭을 잡아야 한다 — 단일 글 평가로는 안 보인다.
**루브릭:** 1, 2, 4, 6 · 12/14 · `ultracode`

> Read my entire published body of work — every post, thread, newsletter, and bio — and characterize the voice I *claim* to have against the voice I *actually* write in. Find where the two diverge: the places my About page says "blunt and personal" while my recent sentences hedge, soften, and play it safe. Name the specific moves — the qualifiers I reach for, the risks I stopped taking, the topics I now route around — that reveal the gap between my stated voice and my current one. Then produce a `voice.md` I can keep as a living standard: the three or four sentence-level rules that are genuinely mine, with real before/after examples pulled from my own archive, so I can tell drift from growth the next time it happens.

**변형 팁:** 교육 콘텐츠와 기술 블로그를 병행한다면 "voice"를 채널별로 분리해 검사하라 — 튜토리얼에서의 목소리와 에세이에서의 목소리가 서로를 오염시키는 지점을 짚으라고 지시하면 EdTech 창작자의 톤 분열을 정밀하게 잡는다.

---

### 2. 프록시 지표가 목소리를 삼킨 지점 — Where the Metric Ate the Message

**왜 최상위 모델인가:** 조회수 궤적과 콘텐츠 궤적을 겹쳐 읽어, 내가 최적화한다고 생각한 것과 실제로 최적화된 것이 갈라진 변곡점을 찾아야 한다. 반프록시 절이 핵심.
**루브릭:** 2, 3, 4 · 11/14 · `ultracode`

> Look across everything I've published alongside whatever engagement signal I have — views, saves, replies, subscribers. Find the moment the tail started wagging the dog: where I quietly began writing *toward the metric* instead of toward the thing I actually care about. Don't congratulate me on what performed; turn on me and show me the posts that did numbers but cost me something — a diluted position, a safer take, a voice I flattened for reach. Tell me which proxy I'm now serving without noticing, whether it's still drifting, and the one editorial rule that would put the message back in charge of the metric.

**변형 팁:** 1인 개발자로서 "구독 전환"이 실은 앱 유입 프록시일 수 있다. 지표를 "글의 목표"와 "제품의 목표"로 분리해 각각 어느 글이 어느 쪽을 위해 목소리를 굽혔는지 갈라 달라고 하면 사업-창작 충돌이 드러난다.

---

### 3. 초안 폴더 부검 — The Drafts-Folder Autopsy

**왜 최상위 모델인가:** 미발행 초안 전체와 실제 발행분을 대조해 "가장 좋은 것일수록 죽는다"는 숨은 규칙을 찾아야 한다. 표면은 "시간 부족"이지만 잠재 구조는 발행 공포다.
**루브릭:** 2, 4, 6 · 11/14 · `ultracode`

> Go through my drafts folder — every abandoned, half-finished, "not ready yet" piece — and read it against what I actually shipped. This is where my best ideas go to die, and I want to know why. Find the pattern in what gets stuck: is it the riskiest ideas, the most personal ones, the ones with no clean format? Tell me the real rule my hand is following when it moves a draft to "later" — and whether it's craft or fear wearing the mask of craft. Then design a publishing policy — a bar for "good enough to ship," a decay rule that force-publishes or kills a draft by a deadline — so my second-best work stops being the only work that sees daylight.

**변형 팁:** 기술 튜토리얼 초안이 "코드를 더 다듬어야" 때문에 막힌다면, "발행 후 수정 가능한 것"과 "발행 전 확정돼야 하는 것"을 갈라 reversibility 축으로 정렬해 달라고 하라 — 개발자 특유의 완벽주의 지연을 결단 축으로 바꾼다.

---

### 4. 관통하는 논지 발굴 — Find the Spine Under the Pile

**왜 최상위 모델인가:** 수백 편을 횡단해, 개별 글로는 안 보이는 암묵적 세계관·반복되는 주장을 추출해야 한다. 축적을 복리로 바꾸는 잠재 구조 발굴의 정수.
**루브릭:** 1, 4, 6 · 12/14 · `ultracode`

> Read my entire archive as if it were one long argument I've been making without realizing it. Most of my posts are independent events that don't compound — I want you to find the spine: the two or three claims I keep circling back to, the worldview leaking through pieces that look unrelated. Surface the through-line I'm too close to see, and just as important, name the places I contradict myself across posts — where I argued one thing in 2023 and its opposite last month without ever noticing. Then give me the organizing thesis and a map of which existing pieces become chapters of it, so the next thing I write builds on the pile instead of adding to it.

**변형 팁:** 영어 교육과 AI 도구라는 두 축을 병행한다면, "두 축을 잇는 상위 논지가 실제로 존재하는가, 아니면 두 개의 분리된 몸인가"를 판정해 달라고 하라 — 억지 통합을 경계하고, 진짜 스파인이 없으면 없다고 말하도록 인터뷰 권한을 주라.

---

### 5. 실제 독자와 상상 독자의 갭 — Who's Actually in the Room

**왜 최상위 모델인가:** 내가 상정한 이상적 독자와, 반응·공유·구독으로 드러나는 실제 독자를 대조해 "아무도 없는 방향으로 목소리를 튜닝한 지점"을 찾아야 한다.
**루브릭:** 2, 4, 7 · 11/14 · `ultracode`

> Take everything I've published and everything I know about who responds to it — comments, shares, who subscribes, who replies, who actually pays. Reconstruct two portraits: the reader I *think* I'm writing for, and the reader who's actually showing up. Find the gap. Show me where I'm tuning my voice, my references, my difficulty level toward a room that's mostly empty, while the people actually reading get talked past. Don't flatter my imagined audience into existence — if the real reader is someone I'd rather not be writing for, say so and tell me the choice that poses. If you can't tell who's really in the room from the data, interview me before you answer.

**변형 팁:** EdTech에서 "학습자"와 "동료 개발자"는 정반대 독자다. 두 집단이 각각 어느 글에 실제로 반응했는지 갈라, 지금 목소리가 어느 쪽으로 기울었고 그게 의도인지 표류인지 판정해 달라고 하면 페르소나 충돌이 드러난다.

---

### 6. 5년 뒤에도 살아남을 논지 vs 상품화될 콘텐츠 — What Survives the Commodity Wave

**왜 최상위 모델인가:** 프런티어 AI 궤적을 근거로, 내 콘텐츠 중 무엇이 곧 자동 요약에 상품화되고 무엇이 10×될지 외삽해야 한다. 미래 외삽 + 이분 분류.
**루브릭:** 4, 5, 6 · 12/14 · `ultracode`

> Given where frontier AI is actually heading, sort my body of work into what's about to be commoditized and what's about to become more valuable. Be specific: which of my pieces are the kind of explaining, summarizing, and how-to that a model will do for free on demand — and which rest on lived judgment, a stance, or a taste that doesn't commoditize? Turn on me here: don't spare the posts I'm proud of if they're the ones about to be worthless. Then give me the shift for this year — the content bets to stop making now, the ones to pour myself into, and one durable format or franchise that gets *stronger* as generic content gets cheaper. End with a one-page `content-thesis.md` I can steer by.

**변형 팁:** "영어 교육 콘텐츠"는 특히 AI 상품화 압력이 큰 카테고리다. "설명형 교육 콘텐츠 중 무엇이 AI 튜터에 대체되고, 무엇이 창작자 고유의 관점·커뮤니티·신뢰로 방어되는가"를 갈라 달라고 명시하면 EdTech 종사자의 방어선을 정확히 그린다.

---

## 자가 채점 요약

| # | 제목 | 루브릭 항목 | 점수 | ultracode |
|---|------|-----------|------|-----------|
| 1 | 목소리 분열 감사 | 1,2,4,6 | 12/14 | ✅ |
| 2 | 프록시가 목소리를 삼킨 지점 | 2,3,4 | 11/14 | ✅ |
| 3 | 초안 폴더 부검 | 2,4,6 | 11/14 | ✅ |
| 4 | 관통 논지 발굴 | 1,4,6 | 12/14 | ✅ |
| 5 | 실제 vs 상상 독자 갭 | 2,4,7 | 11/14 | ✅ |
| 6 | 상품화 파고에서 살아남을 것 | 4,5,6 | 12/14 | ✅ |

전 항목 11점 이상. 각 프롬프트가 루브릭 1번(전체 횡단) 또는 4번(잠재 구조)을 2점으로 확보.
시드 16(도메인 통합)과 병리 계층이 다름 — 이쪽은 목소리·프록시·아이디어 사멸·독자 관계를 겨냥.
시드에 없는 분야 고유 병리 6개 모두 신규(voice drift, metric capture, draft graveyard, missing spine, phantom reader, commodity wave).
