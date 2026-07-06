# 02 · Domain Expander — personal-knowledge (개인 학습·지식 관리, PKM)

**분야 브리프:** 노트 시스템, 학습 파이프라인, 읽기-생각-산출의 연결. 지식 노동자는 수집이 학습을 대체하고(collector's fallacy), 노트가 연결 없이 축적되며, 배운 것이 행동 변화로 이어지지 않는 고유 실패 모드를 가진다.

**시드 4번과의 경계 (중복 방지):** 시드 4(memory that compounds)는 *AI 하네스*의 세션 간 메모리 — 기계의 retention/decay/promotion 룰을 설계한다. 이 분야의 대상은 *인간의 지식 시스템* — 사람이 직접 읽고 쓰고 하이라이트한 노트·문헌·산출물이며, 실패 모드도 인간 인지·습관의 것(수집 대체, 고아 노트, 실천 없는 통찰)이다. 아래 프롬프트는 전부 "네 노트/하이라이트/글/코드"를 대상으로 삼아 이 경계를 본문 어휘 수준에서 못박는다.

**가정:** "지식 시스템"은 노트 앱(Obsidian/Notion/Roam 등), 하이라이트 저장소(Readwise/킨들), 읽기 대기열, 그리고 그로부터 나온 공개 산출물(글·강의·코드)의 총합을 뜻한다고 해석했다. 도구는 특정하지 않고 어떤 스택에도 붙게 일반형으로 썼다.

---

## 고유 실패 모드 (10개 중 6개 배정)

1. **수집이 학습을 대체 (collector's fallacy)** — 저장 행위가 이해했다는 착각을 주고, 대기열은 불어나지만 소화율은 0에 수렴한다. 하이라이트는 "다시 안 볼 무덤"이 된다. → **P1**
2. **고아 노트 / 연결 없는 축적** — 노트는 늘지만 서로 링크되지 않아 재조합·창발이 일어나지 않는다. 폴더는 깔끔한데 아이디어는 만나지 못한다. → **P2**
3. **통찰이 행동으로 안 감 (knowing–doing gap)** — 배운 것이 하이라이트·요약에서 멈추고 실제 코드·글·의사결정·습관을 바꾸지 못한다. → **P3**
4. **소비 편식 (consumption diet imbalance)** — 새 인풋의 출처·형식·저자·난이도가 편향되어(같은 서클, 같은 관점) 지식 그래프가 에코챔버로 굳는다. 안 읽는 영역이 곧 맹점이 된다. → **P4**
5. **재학습 루프 (re-learning the same thing)** — 같은 개념을 반년마다 다시 배우고 다시 정리한다. 과거의 나는 이미 이걸 이해했는데 현재의 나에게 닿지 않는다. → **P5**
6. **산출 없는 입력 (input without output / no forcing function)** — 읽기·수집만 있고 스스로 설명·검증하는 산출(글쓰기·가르치기)이 없어 이해의 착시를 걸러낼 장치가 없다. → **P6**
7. **에버그린의 화석화** — "영구 노트"가 처음 쓴 날 이후 갱신되지 않아, 지금은 스스로도 안 믿는 옛 결론을 시스템이 참으로 보관한다. *(미배정 — P3/P5와 부분 중첩)*
8. **태그·구조에 대한 메타워크 중독** — 노트 정리 시스템 자체를 끝없이 리팩터링하며 실제 사고를 회피한다. *(미배정 — 도구 편향, 프롬프트화 시 얕음)*
9. **출처 소실 (provenance decay)** — 결론만 남고 왜 그렇게 믿는지·어디서 왔는지가 끊겨, 나중에 검증도 반박도 못한다. *(미배정 — P4에 부분 흡수)*
10. **학습 목표와 실제 소비의 괴리** — "나는 X를 배우는 사람"이라 선언해놓고 실제 시간은 Y에 쓴다(self-model 갭의 학습판). *(미배정 — 시드 3과 구조 유사)*

> 6개 중 최소 3개는 시드에 없는 분야 고유 병리다: 수집 대체(P1), 소비 편식(P4), 재학습 루프(P5). P2(고아 노트)·P6(산출 없는 입력)도 인간 지식 시스템 고유다.

---

## 프롬프트 6건

### 1. 수집의 무덤 감사 — The Collector's Graveyard Audit `ultracode`

**왜 최상위 모델인가:** 하이라이트·저장물 전체를 횡단해 "저장했으나 두 번 다시 닿지 않은 것"의 패턴을 읽고, 수집 행위가 학습을 대체한 지점을 통계가 아닌 의미 단위로 진단해야 한다.

**루브릭:** 1, 4, 6 · 12/14 · `ultracode`

> Read everything I've saved but never returned to — highlights, clipped articles, bookmarked papers, my whole read-later queue — and find where saving became a substitute for learning. Separate the material I've actually metabolized into my own words from the material I merely archived to feel like I'd learned it. Tell me the honest ratio, name the topics where my collecting is loudest but my understanding is thinnest, and show me which saved items I would fail to explain to someone today. Then design a capture-and-review rule that refuses new saves unless the old ones are being processed, so my queue can never again grow faster than my comprehension.

**변형 팁:** Readwise/킨들 하이라이트를 붙이거나 export를 첨부하면 "무덤" 판정이 구체화된다. 영어 교육 콘텐츠 제작자라면 "explain to a student" 기준으로 소화율 테스트를 바꿔도 좋다.

---

### 2. 고아 노트와 만나지 못한 아이디어 — Orphan Notes and the Ideas That Never Met `ultracode`

**왜 최상위 모델인가:** 노트 전체를 읽고 표면 폴더 구조가 아닌 *잠재적 연결*(아직 링크되지 않았지만 같은 문제를 다루는 노트쌍)을 발굴해야 한다 — 개별 노트 요약으로는 절대 나오지 않는 그래프 수준의 종합.

**루브릭:** 1, 4, 6 · 12/14 · `ultracode`

> Read my entire note system as a graph, not a folder tree, and find the orphans — the notes that connect to nothing and the ideas that should have met but never did. Surface the pairs and clusters where two notes are secretly about the same problem yet have never been linked, and the single unlinked note that, if connected, would unlock the most. Show me where my structure is neat but sterile: tidy folders producing no recombination. Then propose the specific links to create and design a linking discipline that makes every new note earn its place by connecting to at least one existing thought.

**변형 팁:** Obsidian이라면 vault 폴더째, Notion이면 export를 대상으로. AI·교육학·개발 세 영역이 서로 안 만난 지점을 특히 캐라고 지시하면 크로스도메인 아이디어가 드러난다.

---

### 3. 아는 것과 하는 것의 간극 — The Knowing–Doing Gap `ultracode`

**왜 최상위 모델인가:** 노트·하이라이트에 *선언된* 학습과, 실제 코드·글·의사결정에 *반영된* 학습을 대조해 "배웠다고 적었지만 행동은 안 바뀐" 갭을 찾는 자기모순 탐지가 핵심.

**루브릭:** 2, 3, 4, 6 · 13/14 · `ultracode`

> Compare what my notes and highlights say I've learned against what my actual output — my code, my writing, my recent decisions — reveals I actually apply. Turn on me here: find every insight I've carefully captured and then completely ignored in practice, every principle I've highlighted and then violated in my own work. Don't let me off with "I'm still integrating it" — name the specific learnings that have produced zero behavioral change and tell me whether they're dormant or dead. Then, for the few that are worth acting on, give me the concrete change to make this week that turns the note into a habit.

**변형 팁:** "actual output"에 최근 커밋·발행 글·강의안을 실제로 물려주면 갭이 날카로워진다. 개발자라면 코드베이스를, 콘텐츠 제작자라면 최근 레슨을 대조 대상으로.

---

### 4. 소비 식단 검사 — The Consumption Diet Audit

**왜 최상위 모델인가:** 인풋 전체의 출처·저자·관점·형식 분포를 읽어 에코챔버로 굳는 편향과 "안 읽어서 생긴 맹점"을 찾는다 — 표면은 다양해 보여도 잠재 구조는 단일할 수 있어 종합이 필요하다.

**루브릭:** 1, 4 · 11/14

> Look at everything I've consumed and saved over the last year and profile my information diet — the sources, authors, viewpoints, formats, and difficulty levels I actually feed on. Find where it's narrower than I think: the same circle citing itself, the perspective I never let in, the format I've stopped challenging myself with. Tell me what my reading list reveals I'm avoiding, and map the blind spots that exist precisely because of what I never read. Then prescribe a rebalanced diet — the specific kinds of input that would most stretch my current knowledge graph, not just confirm it.

**변형 팁:** 팔로우 목록·구독 피드·북마크 export를 붙이면 "같은 서클" 판정이 실증된다. 영어 교육·AI·교육학이 서로 다른 인식론을 갖는데 한쪽 관점만 소비 중인지 점검하는 렌즈로 써라.

---

### 5. 과거의 나로부터 온 편지 — Letters From a Past Self Who Already Knew `ultracode`

**왜 최상위 모델인가:** 노트 이력 전체를 시간축으로 읽어 "이미 이해했다가 잊고 다시 배운" 재학습 루프를 발굴한다. 반복되는 재발견을 잠재 규칙으로 압축하는 것은 단일 노트 조회로 불가능하다.

**루브릭:** 4, 6, 8 · 12/14 · `ultracode`

> Read my notes across their full history and find where I keep re-learning things I already understood. Surface the concepts I've re-explained to myself three times from scratch, the insights my past self already wrote down clearly but my present self never found again. Show me the re-learning loops that are quietly taxing me — where old me solved a problem that current me is still paying for. Then design the resurfacing mechanism that puts my past conclusions back in front of me at the moment they're relevant, so a thing I've truly learned never has to be learned twice.

**변형 팁:** 노트에 날짜 메타데이터가 있으면 루프 탐지가 정확해진다. 시드 4(AI 메모리)와 달리 여기 resurfacing은 *사람이 다시 만나게 하는* 장치 — spaced repetition·데일리 노트·MOC 갱신 리듬 설계로 확장하라.

---

### 6. 산출이라는 강제 함수 — Output as the Forcing Function `ultracode`

**왜 최상위 모델인가:** 입력만 있고 산출(글·가르침)이 없는 영역을 찾아, 어떤 주제를 강제로 써내면 이해의 착시가 가장 많이 깨질지 판단한다 — 지식 그래프 전체를 보고 "설명하면 무너질 곳"을 예측하는 능력을 요구한다.

**루브릭:** 1, 4, 6 · 12/14 · `ultracode`

> Look across everything I take in versus everything I actually produce, and find the topics where I consume endlessly but have never once made myself explain, write, or teach. These are where my understanding is most likely an illusion — inputs with no forcing function to expose the gaps. Rank them by how much I'd learn if I were forced to produce something, and predict which of my confident beliefs would collapse the moment I tried to write them down. Then turn my highest-leverage topic into a concrete output commitment — the piece I should write or the thing I should teach — and design a standing rule that no topic gets to stay input-only for long.

**변형 팁:** 콘텐츠 제작자에게 특히 강력하다 — "produce"를 다음 레슨·블로그·강의 주제 선정 기준으로 직접 연결하면 학습과 파이프라인이 한 축이 된다. 개발자라면 "teach"를 사내 문서·README 작성으로 치환.

---

## 자가 채점 요약

| # | 제목 | 루브릭 항목 | 점수 | ultracode |
|---|------|-----------|------|-----------|
| 1 | 수집의 무덤 감사 | 1,4,6 | 12/14 | ✓ |
| 2 | 고아 노트와 만나지 못한 아이디어 | 1,4,6 | 12/14 | ✓ |
| 3 | 아는 것과 하는 것의 간극 | 2,3,4,6 | 13/14 | ✓ |
| 4 | 소비 식단 검사 | 1,4 | 11/14 | — |
| 5 | 과거의 나로부터 온 편지 | 4,6,8 | 12/14 | ✓ |
| 6 | 산출이라는 강제 함수 | 1,4,6 | 12/14 | ✓ |

전 프롬프트 11점 이상 (라이브러리 수록 기준 충족). 모든 프롬프트가 루브릭 1번(전체 횡단) 또는 4번(잠재 구조) 중 하나 이상에서 2점 — mid-model test 통과. 시드 4와의 중복은 대상(인간 vs 기계)·어휘·산출물 층위에서 분리됨.
