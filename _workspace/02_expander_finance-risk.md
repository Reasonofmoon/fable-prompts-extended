# 02 · Expander — finance-risk

분야: 개인·사업 재무, 리스크 노출, 반복 재무 결정 (1인 사업자 관점)
가정: "투자 조언"이 아니라 **진단·구조화** 프롬프트로 한정한다. 자산배분/종목 추천은 범위 밖. 겨냥 대상은 노출(exposure)·런웨이·가격·세금/환율 같은 **구조적 리스크**다.
중복 회피: 시드 12(decisions into policy) — 반복 결정을 정책화하는 일반형은 다루지 않는다. 시드 14(bus-factor) — 부재 시 붕괴하는 운영 의존성은 다루지 않는다. 여기서는 **재무 고유의 구조적 병리**만 겨냥한다.

---

## 이 분야의 고유 실패 모드 (10)

1. **수입원 집중 맹점** — 한 고객/플랫폼/상품이 매출의 절반 이상인데, 하는 일의 종류가 다양해서 "분산되어 있다"고 착각한다. 구조적 노출을 과업 다양성으로 오인.
2. **잘못 측정된 런웨이** — 통장 잔고를 런웨이로 착각한다. 변동성 큰 수입에 대한 순소진율(net burn)이 아니라, 좋았던 달을 기준선으로 삼는다.
3. **한계가치 이하로 파는 시간** — 시간당 가치가 낮은 일을 직접 하면서, 그 시간에 할 수 있었던 레버리지 작업의 기회비용을 한 번도 가격화하지 않는다.
4. **공포/앵커링으로 굳은 가격** — 가격이 런칭 시점에 고정된 채, 가치나 서비스 원가(cost-to-serve)에서 재도출된 적이 없다. 마진이 조용히 침식된다.
5. **숨은 구조적 리스크 (환율·세금·타이밍)** — KRW/USD 혼합 수입, 세금 충당, 미수금 회수 타이밍 — 충격이 오기 전까지 재무제표 어디에도 안 보인다.
6. **고정비 크리프 / 구독 비대화** — 반복 비용이 야금야금 쌓여 "생존에 필요한 최소 수입"의 바닥을 소리 없이 올린다.
7. **상관된 리스크가 분산으로 위장** — 수입원이 여럿이지만 같은 충격에 동시에 죽는다 (전부 한 플랫폼 알고리즘 의존, 전부 영어 EdTech, 전부 같은 통화). 독립처럼 보이나 상관계수 1.
8. **매출 허영 vs 실수령** — 총매출/탑라인을 최적화하면서, 원가·세금·투입시간을 뺀 순실수령은 정체하거나 감소하는 것을 못 본다.
9. **리저브 미분리** — 세금 충당금, 비상 버퍼, 기회 자본을 하나의 통장 잔고로 뭉쳐 본다. 위기 시 어느 돈까지 써도 되는지 모른다.
10. **가격 결정의 비대칭 리스크 무시** — 너무 낮게 부르면 마진만 잃지만, 너무 높게 불러 고객을 잃으면 회복 불가 — 이 비대칭을 계산 없이 감으로 처리한다.

가장 아픈 6개 선정: **1(집중 노출), 2(런웨이), 3+8(시간가치·실수령), 4+10(가격 구조), 5+9(환율/세금/리저브), 7(상관 리스크 스트레스 테스트)**.

---

## 프롬프트 6건

### 1. 수입 집중 노출 지도 — Income Concentration & Exposure Map

**왜 최상위 모델인가:** 다양해 보이는 과업 뒤에 숨은 단일 상관 노출을 찾으려면 모든 수입원·고객·플랫폼을 횡단해 "무엇이 함께 죽는가"를 종합해야 한다.
**루브릭:** 1, 4, 6 · 12/14 · `ultracode`

> Look across every income source I have — each client, product, platform, and channel — and map how my revenue is actually concentrated, not how varied my work feels. Find the single points of failure I've mistaken for diversification: the one customer, algorithm, or payout rail that a majority of my money quietly depends on. Surface the exposures I'd only notice after they've already cost me — a platform policy change, a churned anchor client, a payment processor freeze. Then produce a living exposure ledger (concentration by source, dependency, and the shock that would break each) as a file I re-run each quarter, and tell me the one diversification move that most reduces my largest single exposure this year.

**변형 팁:** 콘텐츠 판매 + 앱 수익 혼합이면 "플랫폼 알고리즘 노출"(스토어 랭킹·검색 노출)을 별도 축으로 넣게 하라. 파일명을 `exposure-ledger.md`로 지정하면 시드 8번의 러닝 리소스 패턴과 결이 맞는다.

---

### 2. 진짜 런웨이 — The Real Runway

**왜 최상위 모델인가:** 변동성 큰 수입에서 진짜 소진율을 뽑으려면 낙관 편향이 심어놓은 "좋았던 달 기준선"을 적대적으로 걷어내고 최악·중앙값 시나리오를 함께 종합해야 한다.
**루브릭:** 2, 3, 4 · 12/14 · `ultracode`

> Take my real cash position and my actual income and cost history, and turn on my optimism: tell me my true runway under a bad case, not the good-month baseline I've been quietly assuming. Separate cash I can actually spend from cash that's already owed to taxes, refunds, or someone else. Find where I'm reading a lucky month as my new normal and pricing my survival off it. Then give me the burn-rate model — median, bad, and catastrophic — plus the specific trigger levels at which I must cut costs or raise income, before I can feel the wall coming.

**변형 팁:** 세금 충당을 무시하는 게 최대 왜곡이면 "부가세/종소세 유보분을 지출 가능 현금에서 먼저 제거하라"를 강조. 1인 사업자는 미수금 회수 지연을 런웨이에 반영하는 걸 자주 빠뜨린다 — receivable timing을 명시적으로 요구하게 하라.

---

### 3. 시간의 실제 가격 — What My Hour Actually Costs Me

**왜 최상위 모델인가:** 직접 하는 저가치 노동의 기회비용은 어떤 장부에도 안 찍힌다. 실수령·투입시간·포기한 레버리지 작업을 시스템 전체에서 종합해야 숨은 손실이 드러난다.
**루브릭:** 3, 4, 6 · 12/14

> Look at how I actually spend my working hours against what each activity actually nets me after cost, tax, and the time it consumes — not gross revenue, the real take-home per hour. Find the work where I'm selling my time far below its marginal value: the low-leverage tasks I do myself while the high-leverage work that only I can do goes undone and unpriced. Show me where topline looks healthy but net-per-hour is flat or falling. Then produce a per-activity ledger of my real take-home-per-hour, ranked, with the opportunity cost of each low-leverage task priced in the hours of high-leverage work it displaces. From that ledger, derive the single rate floor below which any hour I spend is provably losing me money — computed from my own numbers, not chosen.

**변형 팁:** 콘텐츠 제작 vs 앱 개발처럼 활동군이 뚜렷하면 "활동군별 실수령/시간"을 표로 뽑게 하라. 산출물은 **재무 계량 원장 + 단일 손익분기 시급**이다 — 시드 12(반복 결정의 정책화)와 층위가 다르다. delegate/drop/automate 같은 다중 정책 룰이 아니라 **시간의 재무 가치를 재측정한 단일 임계치**로 끝내야 그 경계가 지켜진다.

---

### 4. 가격 오류의 비대칭 리스크 — The Asymmetry of Getting Price Wrong

**왜 최상위 모델인가:** 저가격의 숨은 마진 출혈과 고가격의 회복 불가 이탈 리스크를 기대값으로 저울질하려면, 원가·이탈 확률·고객 생애가치를 시스템 전체에서 종합해 확률가중 손실을 계량해야 한다 — 감이 못 하는 일.
**루브릭:** 3, 4, 6 · 12/14

> Treat my pricing as a two-sided risk problem, not a value question: at my current price and at each higher tier I might move to, weigh the asymmetry explicitly. Underpricing bleeds margin quietly every month I don't notice; overpricing can lose a client I can't easily win back. Find where I'm anchored by fear of churn into margins that are silently costing me more than the churn I'm avoiding. Quantify the asymmetry as an expected-value calculation: estimate the margin bled per month of underpricing against the probability-weighted lifetime value lost from a churned client at each higher tier, and tell me the price that minimizes total expected loss — not the one that feels safe. Then give me the monitoring trigger — the margin-erosion or churn signal — at which I must revisit the number before the hidden cost compounds again.

**변형 팁:** 이탈 확률 추정이 어려우면 "가격을 X% 올릴 때 몇 %가 이탈해야 손익분기인가"의 임계 이탈률(break-even churn rate)을 역산하게 하라. 이 프롬프트는 **비대칭 리스크 계량 전용**이다 — 가치·포지셔닝 기반 가격 재구성은 product-business 쪽 담당이므로 여기서 "what the market will bear / value delivered" 축은 다루지 않는다. 원화/달러 혼합이면 통화별로 이탈 리스크가 다르니 기대값 계산을 통화별로 분리하게 하라.

---

### 5. 조용한 구조적 리스크 — The Silent Structural Risks

**왜 최상위 모델인가:** 환율·세금·리저브 미분리는 표면 손익에 안 나타나는 잠재 구조다. 통화·세무·타이밍을 시스템 전체에서 파야 드러나고, 재사용 가능한 리저브 규칙으로 끝나야 한다.
**루브릭:** 4, 6, 7 · 12/14 · `ultracode`

> Go through the structural financial risks that never show up on my profit-and-loss until they hurt: currency exposure on mixed-currency income, tax liabilities I'm treating as spendable cash, and the timing gap between when I earn and when I actually get paid. Find where a single pooled bank balance is hiding the fact that some of that money is already spoken for. If you don't have enough detail on my tax setup or currency split, interview me before concluding. Then design a reserve architecture — separate buffers for tax, emergency, and opportunity capital, with the rule for what funds each and what may never be touched — plus an early-warning check for FX and receivable risk I can run monthly.

**변형 팁:** KRW 지출 / USD 수입 구조면 "환율이 X% 불리하게 움직이면 런웨이가 며칠 줄어드는가"를 정량화하게 하라. 부가세·원천징수·해외결제 수수료를 "실수령에서 먼저 빼는 항목"으로 명시. 인터뷰 탈출구(루브릭 7)를 열어둔 건 세무 구조가 사람마다 크게 다르기 때문.

---

### 6. 상관 리스크 스트레스 테스트 — The Correlated-Collapse Stress Test

**왜 최상위 모델인가:** 독립처럼 보이는 수입원들이 하나의 충격에 동시 붕괴하는지는 반사실적 시나리오로 시스템 전체를 스트레스해야만 드러나는 잠재 구조다.
**루브릭:** 1, 4, 8(가상 시나리오) · 13/14 · `ultracode`

> Treat my income streams as if they might all be secretly correlated, and stress-test them: for each realistic shock — a platform algorithm change, a currency swing, an AI tool that commoditizes my core offering, a lost anchor client — tell me how many of my "separate" income sources die at the same time. Find the streams I've counted as diversification that actually share one hidden dependency and would collapse together. Rank the shocks by damage against likelihood, and name the one I'm least prepared for and would least see coming. Then give me the concrete hedges — which correlation to break first, and what a genuinely independent income source would have to look like for me.

**변형 팁:** 영어 EdTech 1인 개발자라면 "생성형 AI가 내 콘텐츠/앱 핵심 가치를 상품화하는 충격"을 필수 시나리오로 넣게 하라 (시드 11의 obsolete 판단과 연결). 산출물은 헤지 우선순위 — 투자 추천이 아니라 **노출 구조 변경 처방**으로 유지한다.

---

## 자가 채점 요약

| # | 제목 | 루브릭 항목 | 점수 |
|---|------|-----------|------|
| 1 | 수입 집중 노출 지도 | 1, 4, 6 | 12/14 |
| 2 | 진짜 런웨이 | 2, 3, 4 | 12/14 |
| 3 | 시간의 실제 가격 | 3, 4, 6 | 12/14 (재수정) |
| 4 | 가격 오류의 비대칭 리스크 | 3, 4, 6 | 12/14 (재수정) |
| 5 | 조용한 구조적 리스크 | 4, 6, 7 | 12/14 |
| 6 | 상관 리스크 스트레스 테스트 | 1, 4, 8 | 13/14 |

전 항목 11점 이상. 모든 프롬프트가 루브릭 4번(잠재 구조 발굴) 2점을 확보 — 재무 고유의 "표면 손익에 안 보이는 구조"를 겨냥. 시드에 없는 병리 최소 3개 초과 달성: 집중 노출, 통화/세금/타이밍, 상관 붕괴, 시간의 한계가치, 가격 비대칭 리스크. 시드 12·14와의 중복은 각 변형 팁에서 명시적으로 경계선을 그어 회피.

**재호출 수정 이력 (검증 리포트 §7 반영):**
- **P3 (시간의 실제 가격):** 산출물을 "delegate/drop/automate 정책 룰"에서 **"재무 계량 원장 + 단일 손익분기 시급(rate floor)"**으로 교체. 시드 12(반복 결정의 정책화)와 산출물 층위가 겹치던 문제를 해소 — 다중 정책 룰을 단일 재무 임계치로 축소해 "시간의 재무 가치 재측정" 정체성으로 순수화. 재채점 12/14 회복.
- **P4 (가격 오류의 비대칭 리스크):** 역할 분리 옵션 A 적용. product-business P5와 골격 중복이던 "가치·서비스 원가·시장 재구성(value/positioning)" 요소를 전면 제거하고, **비대칭 리스크 계량 전용**(기대값 계산: 저가격의 월 마진 출혈 vs 고가격의 확률가중 LTV 손실 → 총 기대손실 최소화 가격)으로 재특화. 제목도 "가격의 재도출 → 가격 오류의 비대칭 리스크"로 변경해 정체성을 명시. 가치 기반 재구성은 product-business가 담당. 재채점 12/14.
