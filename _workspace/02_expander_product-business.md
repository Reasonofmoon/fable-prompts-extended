# 02 · Domain Expander — product-business

분야: **제품·비즈니스 전략** (1인 개발자 / 인디 메이커 관점)
브리프 해석: 제품 포트폴리오·시장 포지셔닝·가격·성장 대 유지의 트레이드오프.
시드 9번(big picture / ikigai)·13번(one real constraint)과 의도적으로 분리 —
저 두 시드는 "삶 전체의 방향/병목"을 다루므로, 여기서는 **제품과 돈 사이의 고유 병리**만 겨냥한다.

---

## 분야 고유 실패 모드 (10개)

1. **만듦-기쁨 ↔ 팔림-가치 분열**: 만들기 재밌는 것과 사람들이 돈 내는 것이 갈라지는데,
   빌드 로그·커밋 히스토리는 전자로 가득 차 있다. 즐거움을 진전으로 착각한다.
2. **포트폴리오 에너지 분산**: 제품 N개에 각 1/N의 주의가 흩어져, 어느 것도 탈출 속도에
   도달하지 못한다. 새 프로젝트 착수가 기존 것의 "지루한 구간"에 대한 도피처가 된다.
3. **시끄러운 피드백 ↔ 결제하는 피드백 혼동**: 목소리 큰 무료 사용자가 로드맵을 끌고 가고,
   조용히 결제하는 소수의 니즈는 데이터에 묻힌다. 트위터 리플라이가 P&L을 이긴다.
4. **가짜 트랙션 / 허영 해자**: GitHub 스타, 웨이트리스트 가입, 지인 MRR을 성장으로 읽는다.
   "관심"과 "지불 의사"를 구분하는 계측이 없다.
5. **가격의 사후성**: 가격이 원가·두려움·경쟁사 복붙으로 정해지고, 가치·지불의사(WTP)로
   정해지지 않는다. 한 번 정한 가격을 다시 열어보길 두려워한다.
6. **성장 ↔ 유지 착시**: 새는 양동이에 물을 붓는다. 획득에 에너지를 쏟는 동안 리텐션 곡선이
   바닥을 향하고, 신규 유입이 그 사실을 가려준다.
7. **좀비 제품 / 매몰비용 세금**: 죽여야 할 제품을 "여기까지 만들었는데"로 살려두고,
   그것이 포트폴리오 전체에 유지보수·주의·브랜드 혼란의 세금을 조용히 물린다.
8. **포지셔닝 표류**: 기능이 쌓이면서 "이건 누구를 위한 것인가"가 소리 없이 바뀐다.
   랜딩 페이지 헤드라인과 실제 결제 유저의 이유가 어긋나 있다.
9. **창업자-곧-차별점 함정**: 진짜 해자가 창업자의 취향·손품·응대 속도인데, 그게
   제품에 내장되어 있지 않다. 스케일하거나 손을 떼는 순간 무너진다.
10. **경제 엔진 없는 로드맵**: 기능 요청 순으로 만들 뿐, "이 기능을 만들기 전에 돈을 냈을
    사람"이라는 렌즈가 없다. 로드맵이 매출 구조가 아니라 인기투표로 굴러간다.

**선정한 6개 (가장 아픈 것):** 실패모드 #1, #3, #5, #6, #7, 그리고 #2+#4를 묶은 트랙션-정직/집중 결단.
→ 프롬프트 넘버링은 아래 본문에서 1~6 연번으로 정리했다(실패모드 #1→P1, #3→P2, #5→P3, #6→P4, #7→P5, #2+#4→P6).
→ 실패모드 #8·#9·#10은 6개 프롬프트 본문 안에 부분적으로 흡수(포지셔닝은 P2·P3, 창업자-해자는 P5, 경제 엔진은 P4).

---

## 프롬프트 6건

### 1. 만듦-기쁨과 팔림-가치의 분열선 — The Build-Joy / Pay-Value Divide

**왜 최상위 모델인가:** 커밋·릴리스·랜딩·결제 데이터를 횡단해 "내가 시간을 쓴 축"과 "돈이 들어온 축"의 어긋남을 정량화하고, 자기기만(즐거움=진전)을 지목해야 한다.
**루브릭:** 1, 2, 4, 6 · 12/14 · `ultracode`

> Read everything I've actually built across all my products — commit history, changelogs, the features I've shipped — and separately read everything that has actually generated revenue or retained a paying user. Draw the line where the two diverge: the work I pour myself into because it's fun to build versus the work people quietly pay for. Name the specific features that were pure build-joy with no economic pull, and the unglamorous ones I keep avoiding that the paying evidence says matter most. Don't let me count effort or elegance as progress. Then produce a standing "build-joy tax" rule I can run before starting any new feature — a checklist that forces me to locate where it sits on the joy-versus-pay axis before I write a line of code.

**변형 팁:** EdTech 맥락이면 "revenue" 대신 "완주율/재구매/추천 전환"까지 페이 신호에 포함시켜라 — 영어 학습 도구는 결제와 학습 성과가 분리되기 쉬우니 두 축을 나눠 물어라.

---

### 2. 시끄러운 목소리 대 결제하는 침묵 — Loud Voices vs. Paying Silence

**왜 최상위 모델인가:** 지원 채널·리뷰·소셜의 "시끄러운 요청"과 실제 결제·리텐션 코호트를 대조해, 로드맵이 어느 쪽에 포획됐는지 잠재 구조로 드러내야 한다. 단순 집계로는 안 된다.
**루브릭:** 3, 4, 6 · 12/14 · `ultracode`

> Map every source of user feedback I listen to — support tickets, Discord, replies, reviews, feature-request boards — against the actual behavior of users who pay and stay. Find where the loudest voices are steering my roadmap away from the silent people who fund it: the requests I've prioritized that came from users who will never convert, and the unspoken needs of my paying cohort that no one is shouting about. Turn on me here — assume my current roadmap is captured by the wrong audience and make that case as strongly as the evidence allows. Then hand me a triage policy that weights every incoming request by its link to retained revenue, so I stop letting volume masquerade as signal.

**변형 팁:** 1인 개발이라 응대 자체가 즐거워 시끄러운 유저에게 끌리기 쉽다. "내가 답장하기 즐거운 유저 = 로드맵 편향의 원인"이라는 가설을 명시적으로 검증하라고 덧붙여도 좋다.

---

### 3. 가격을 가치와 포지셔닝으로 다시 세우기 — Reprice from Value and Positioning

**왜 최상위 모델인가:** 제품이 실제로 없애주는 고통·대안 비용·결제 코호트의 지불의사를 종합하고, 그 가격이 어떤 가치 티어를 시장에 신호하는지까지 읽어, 원가/경쟁사 복붙으로 굳은 암묵 가정을 발굴해야 한다.
**루브릭:** 3, 4, 6 · 12/14 · `ultracode`

> Look at how every price I charge was actually set, and surface the real basis underneath each one — cost-plus, competitor-copy, or fear that a higher number scares people off. Then reconstruct what my product is worth from the other side: the pain it removes, what the alternative costs my users in time or money, and what my paying cohort has already revealed about their willingness to pay. Tie the reprice to positioning: show me where my current price signals the wrong tier of value to the paying cohort, and what the price itself would communicate if it matched the outcome I actually deliver. Then give me one concrete repricing experiment to run this quarter — the exact segment to test it on and the exact metric that tells me my value story was wrong.

**변형 팁:** 구독형 학습 도구면 "월 구독 vs 코스 단건 vs 기관 라이선스"를 지불의사·포지셔닝 축에 얹어 물어라. 한국 개인 결제 저항이 크므로 "무료 콘텐츠가 유료 도구의 앵커를 깎아먹는 지점"도 짚게 하라. (비대칭 리스크의 재무 계량은 finance-risk 프롬프트가 전담하니 여기선 요구하지 말 것.)

---

### 4. 새는 양동이의 진짜 크기 — The Leaky-Bucket Truth

**왜 최상위 모델인가:** 획득·활성·리텐션·매출 데이터를 코호트 단위로 횡단해, 신규 유입이 가려주는 유지 붕괴를 드러내고 "이 성장은 진짜인가"를 판정해야 한다. 코호트 분해로 숨은 공통 이탈 원인을 잠재 구조로 짚는 게 핵심.
**루브릭:** 3, 4, 5, 6 · 13/14 · `ultracode`

> Pull apart my growth into acquisition versus retention, cohort by cohort, and tell me whether I'm actually building a business or just pouring new users into a leaky bucket while fresh signups hide the drain. Decompose the retention cliff by cohort age and acquisition source — show me which cohorts churn on the same timeline and what shared cause the curve is hiding. Given where the market and frontier AI tools are heading, tell me whether my current acquisition channel is about to get more expensive or obsolete — and whether my product is one I should be pouring growth spend into at all, or one I should be plugging leaks on first. Then give me the single instrumentation change that would make the leak impossible to ignore next month.

**변형 팁:** EdTech는 학습 동기 소진으로 리텐션이 특히 잘 무너진다. "결제 리텐션"과 "학습 리텐션"을 분리해 물어라 — 돈은 내는데 안 쓰는 유저(곧 이탈)가 최대 위험 코호트다.

---

### 5. 좀비 제품과 포트폴리오 가지치기 — Zombie Products and the Portfolio Prune

**왜 최상위 모델인가:** 여러 제품을 횡단해 각각이 포트폴리오 전체에 물리는 숨은 세금(유지보수·주의·브랜드 혼란)을 계산하고, 매몰비용을 배제한 채 죽일 것/쏟을 것을 이분 분류해야 한다.
**루브릭:** 1, 4, 6 · 12/14 · `ultracode`

> Take my entire product portfolio and treat each one as a line item that either compounds or taxes the whole. Find the zombies — products I keep alive out of sunk cost or identity, not economics — and quantify the tax each one levies on the rest: maintenance hours, divided attention, support load, and the confusion they create about what I even am. Separate what I should sunset now from the one or two I should pour myself into, and refuse to let "but I already built it" count as a reason to keep anything. Then write me a portfolio-review workflow I can run every quarter that forces a keep / kill / merge verdict on each product against a fixed bar, so pruning becomes a routine instead of a crisis.

**변형 팁:** 1인 개발이라 제품이 곧 정체성이라 죽이기가 감정적으로 어렵다. "이 제품이 내일 사라지면 나는 무엇을 잃는가 — 매출인가 정체성인가"를 각 제품에 물어 감정 세금과 경제 세금을 분리하라.

---

### 6. 트랙션의 정직성 감사와 하나의 베팅 — The Traction Honesty Audit

**왜 최상위 모델인가:** 흩어진 "진전 신호"(스타·가입·지인 매출·시끄러운 응원)를 횡단해 지불의사로 환산하고, 분산된 에너지가 어디서 탈출 속도를 죽이는지 잠재 구조로 드러내며, 하나에 베팅하라는 결단 산출물을 요구한다.
**루브릭:** 1, 3, 4, 6 · 13/14 · `ultracode`

> Look at every signal I currently read as traction across all my products — stars, waitlist signups, revenue from friends and early supporters, encouraging replies — and re-score each one by a single honest question: does it represent a stranger's willingness to pay again? Strip out the vanity moat and show me which products have real, replicable demand and which are running on applause. Then turn on the way I spread myself thin: find where starting the next project is a way to escape the boring middle of the current one, and where that fragmentation is quietly killing escape velocity on the one thing that could actually work. Judge each product only by replicable stranger-demand and unit economics — not by which one feels most like me or most aligned with my life's direction; that's a different question. Force the decision — name the single product the evidence says I should bet the next six months on, the ones I should freeze, and the leading indicator that would prove the bet right or wrong.

**변형 팁:** 새 아이디어가 계속 떠오르는 메이커라면 "아이디어 감옥" 규칙을 추가로 요청하라 — 얼리지 않은 제품이 특정 지불의사 임계치를 넘기 전엔 새 프로젝트 착수를 스스로 금지하는 정책을 인공물로 뽑아내라.

---

## 자가 채점 요약

| # | 제목 | 루브릭 항목 | 점수 |
|---|------|-----------|------|
| 1 | The Build-Joy / Pay-Value Divide | 1,2,4,6 | 12/14 |
| 2 | Loud Voices vs. Paying Silence | 3,4,6 | 12/14 |
| 3 | Reprice from Value and Positioning | 3,4,6 | 12/14 |
| 4 | The Leaky-Bucket Truth | 3,4,5,6 | 13/14 |
| 5 | Zombie Products and the Portfolio Prune | 1,4,6 | 12/14 |
| 6 | The Traction Honesty Audit | 1,3,4,6 | 13/14 |

전 항목 11점 이상. 6건 모두 루브릭 1번(전체 횡단) 또는 4번(잠재 구조) 중 하나 이상이 2점.
Mid-model test: 6건 모두 단일 파일/조회로 80% 품질 불가 — 여러 제품·데이터 소스 횡단 종합과
반프록시 판정이 필수라 통과. 시드 9·13과 중복 회피 확인(삶 전체 방향/단일 병목이 아니라
제품 간 경제 트레이드오프에 국한 — P6에 "삶의 방향이 아닌 unit economics로만 판단하라"는 명시 절 추가로 재고정).

**재검증 반영 이력 (verifier §7):**
- **P3 (구 P5, 가격):** finance-risk P4와의 교차 중복 해소 — 옵션 A 적용. 비대칭 리스크·EV 계량 절 전면 삭제, "가치·포지셔닝 기반 재구성" 전용으로 재특화(포지셔닝 신호 절 추가).
- **P4 (구 P6, 새는 양동이):** vanity 지표 폭로 절 삭제 → 코호트 나이·획득 소스별 리텐션 절벽 분해로 순수화(vanity 담론은 P6에 양보).
- **P6 (구 P12, 트랙션 정직성):** "stranger-demand·unit economics로만 판단, 삶의 방향은 별개 질문" 절 추가로 시드 9·13 인접 해소.
- **포맷:** 프롬프트 넘버링을 실패모드 원번호(P1·P3·P5·P6·P7·P12)에서 P1~P6 연번으로 정리.
