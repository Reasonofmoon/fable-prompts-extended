# 제품·비즈니스 전략 — Product & Business

1인 개발자·인디 메이커 관점에서 제품 포트폴리오·시장 포지셔닝·가격·성장 대 유지의 트레이드오프를 다루는 분야다. "삶 전체의 방향/병목"이 아니라 **제품과 돈 사이의 고유 병리**만 겨냥한다 — 만듦-기쁨과 팔림-가치의 분열, 시끄러운 목소리에 포획된 로드맵, 새는 양동이를 가리는 신규 유입, 매몰비용으로 살아남는 좀비 제품. 판단 기준은 언제나 삶의 초점이 아니라 재무 신호에 고정한다.

---

### 만듦-기쁨과 팔림-가치의 분열선 — The Build-Joy / Pay-Value Divide

**왜 최상위 모델인가:** 커밋·릴리스·랜딩·결제 데이터를 횡단해 "내가 시간을 쓴 축"과 "돈이 들어온 축"의 어긋남을 정량화하고, 자기기만(즐거움=진전)을 지목해야 한다.
**루브릭:** 1·2·4·6 · 12/14 · `ultracode`

> Read everything I've actually built across all my products — commit history, changelogs, the features I've shipped — and separately read everything that has actually generated revenue or retained a paying user. Draw the line where the two diverge: the work I pour myself into because it's fun to build versus the work people quietly pay for. Name the specific features that were pure build-joy with no economic pull, and the unglamorous ones I keep avoiding that the paying evidence says matter most. Don't let me count effort or elegance as progress. Then produce a standing "build-joy tax" rule I can run before starting any new feature — a checklist that forces me to locate where it sits on the joy-versus-pay axis before I write a line of code.

**변형 팁:** EdTech 맥락이면 "revenue" 대신 "완주율/재구매/추천 전환"까지 페이 신호에 포함시켜라 — 영어 학습 도구는 결제와 학습 성과가 분리되기 쉬우니 두 축을 나눠 물어라.

---

### 시끄러운 목소리 대 결제하는 침묵 — Loud Voices vs. Paying Silence

**왜 최상위 모델인가:** 지원 채널·리뷰·소셜의 "시끄러운 요청"과 실제 결제·리텐션 코호트를 대조해, 로드맵이 어느 쪽에 포획됐는지 잠재 구조로 드러내야 한다. 단순 집계로는 안 된다.
**루브릭:** 3·4·6 · 12/14 · `ultracode`

> Map every source of user feedback I listen to — support tickets, Discord, replies, reviews, feature-request boards — against the actual behavior of users who pay and stay. Find where the loudest voices are steering my roadmap away from the silent people who fund it: the requests I've prioritized that came from users who will never convert, and the unspoken needs of my paying cohort that no one is shouting about. Turn on me here — assume my current roadmap is captured by the wrong audience and make that case as strongly as the evidence allows. Then hand me a triage policy that weights every incoming request by its link to retained revenue, so I stop letting volume masquerade as signal.

**변형 팁:** 1인 개발이라 응대 자체가 즐거워 시끄러운 유저에게 끌리기 쉽다. "내가 답장하기 즐거운 유저 = 로드맵 편향의 원인"이라는 가설을 명시적으로 검증하라고 덧붙여도 좋다.

---

### 가격을 가치와 포지셔닝으로 다시 세우기 — Reprice from Value and Positioning

**왜 최상위 모델인가:** 제품이 실제로 없애주는 고통·대안 비용·결제 코호트의 지불의사를 종합하고, 그 가격이 어떤 가치 티어를 시장에 신호하는지까지 읽어, 원가/경쟁사 복붙으로 굳은 암묵 가정을 발굴해야 한다.
**루브릭:** 3·4·6 · 11/14 · `ultracode`

> Look at how every price I charge was actually set, and surface the real basis underneath each one — cost-plus, competitor-copy, or fear that a higher number scares people off. Then reconstruct what my product is worth from the other side: the pain it removes, what the alternative costs my users in time or money, and what my paying cohort has already revealed about their willingness to pay. Tie the reprice to positioning: show me where my current price signals the wrong tier of value to the paying cohort, and what the price itself would communicate if it matched the outcome I actually deliver. Then give me one concrete repricing experiment to run this quarter — the exact segment to test it on and the exact metric that tells me my value story was wrong.

**변형 팁:** 구독형 학습 도구면 "월 구독 vs 코스 단건 vs 기관 라이선스"를 지불의사·포지셔닝 축에 얹어 물어라. 한국 개인 결제 저항이 크므로 "무료 콘텐츠가 유료 도구의 앵커를 깎아먹는 지점"도 짚게 하라. (비대칭 리스크의 재무 계량은 finance-risk 프롬프트가 전담하니 여기선 요구하지 말 것.)

---

### 새는 양동이의 진짜 크기 — The Leaky-Bucket Truth

**왜 최상위 모델인가:** 획득·활성·리텐션·매출 데이터를 코호트 단위로 횡단해, 신규 유입이 가려주는 유지 붕괴를 드러내고 "이 성장은 진짜인가"를 판정해야 한다. 코호트 분해로 숨은 공통 이탈 원인을 잠재 구조로 짚는 게 핵심.
**루브릭:** 3·4·5·6 · 12/14 · `ultracode`

> Pull apart my growth into acquisition versus retention, cohort by cohort, and tell me whether I'm actually building a business or just pouring new users into a leaky bucket while fresh signups hide the drain. Decompose the retention cliff by cohort age and acquisition source — show me which cohorts churn on the same timeline and what shared cause the curve is hiding. Given where the market and frontier AI tools are heading, tell me whether my current acquisition channel is about to get more expensive or obsolete — and whether my product is one I should be pouring growth spend into at all, or one I should be plugging leaks on first. Then give me the single instrumentation change that would make the leak impossible to ignore next month.

**변형 팁:** EdTech는 학습 동기 소진으로 리텐션이 특히 잘 무너진다. "결제 리텐션"과 "학습 리텐션"을 분리해 물어라 — 돈은 내는데 안 쓰는 유저(곧 이탈)가 최대 위험 코호트다.

---

### 좀비 제품과 포트폴리오 가지치기 — Zombie Products and the Portfolio Prune

**왜 최상위 모델인가:** 여러 제품을 횡단해 각각이 포트폴리오 전체에 물리는 숨은 세금(유지보수·주의·브랜드 혼란)을 계산하고, 매몰비용을 배제한 채 죽일 것/쏟을 것을 이분 분류해야 한다.
**루브릭:** 1·4·6 · 12/14 · `ultracode`

> Take my entire product portfolio and treat each one as a line item that either compounds or taxes the whole. Find the zombies — products I keep alive out of sunk cost or identity, not economics — and quantify the tax each one levies on the rest: maintenance hours, divided attention, support load, and the confusion they create about what I even am. Separate what I should sunset now from the one or two I should pour myself into, and refuse to let "but I already built it" count as a reason to keep anything. Then write me a portfolio-review workflow I can run every quarter that forces a keep / kill / merge verdict on each product against a fixed bar, so pruning becomes a routine instead of a crisis.

**변형 팁:** 1인 개발이라 제품이 곧 정체성이라 죽이기가 감정적으로 어렵다. "이 제품이 내일 사라지면 나는 무엇을 잃는가 — 매출인가 정체성인가"를 각 제품에 물어 감정 세금과 경제 세금을 분리하라.

---

### 트랙션의 정직성 감사와 하나의 베팅 — The Traction Honesty Audit

**왜 최상위 모델인가:** 흩어진 "진전 신호"(스타·가입·지인 매출·시끄러운 응원)를 횡단해 지불의사로 환산하고, 분산된 에너지가 어디서 탈출 속도를 죽이는지 잠재 구조로 드러내며, 하나에 베팅하라는 결단 산출물을 요구한다.
**루브릭:** 1·3·4·6 · 12/14 · `ultracode`

> Look at every signal I currently read as traction across all my products — stars, waitlist signups, revenue from friends and early supporters, encouraging replies — and re-score each one by a single honest question: does it represent a stranger's willingness to pay again? Strip out the vanity moat and show me which products have real, replicable demand and which are running on applause. Then turn on the way I spread myself thin: find where starting the next project is a way to escape the boring middle of the current one, and where that fragmentation is quietly killing escape velocity on the one thing that could actually work. Judge each product only by replicable stranger-demand and unit economics — not by which one feels most like me or most aligned with my life's direction; that's a different question. Force the decision — name the single product the evidence says I should bet the next six months on, the ones I should freeze, and the leading indicator that would prove the bet right or wrong.

**변형 팁:** 새 아이디어가 계속 떠오르는 메이커라면 "아이디어 감옥" 규칙을 추가로 요청하라 — 얼리지 않은 제품이 특정 지불의사 임계치를 넘기 전엔 새 프로젝트 착수를 스스로 금지하는 정책을 인공물로 뽑아내라.
