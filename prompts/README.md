# Fable급 프롬프트 라이브러리

최상위 지능 모델(Fable급)에서만 진가가 나오는 **메타 프롬프트** 모음이다. 대부분의 프롬프트는 중간급 모델로도 충분하지만, 이 라이브러리가 다루는 것은 그 반대 — **모델 지능이 한 단계 오를 때마다 산출물 가치가 비선형으로 뛰는 프롬프트**다. 시스템·삶·프로젝트 전체를 읽고 자기모순을 잡아내며 미래를 외삽하는, 최상위 모델의 희소 능력을 요구하는 과제에만 최상위 모델을 배정한다.

**시드 출처:** Daniel Miessler, "Prompts To Run When Fable Comes Back" — <https://danielmiessler.com/blog/prompts-to-run-when-fable-comes-back>. Miessler가 제시한 "tactical META-prompts that upgrade your entire system" 16개를 시드로 삼아, 6개 분야별 고유 실패 모드에 맞춰 재설계·검증한 프롬프트다.

---

## Fable-worthiness 루브릭 (요약)

프롬프트가 최상위 모델 가치를 갖는지 판단하는 7항목 기준. 각 항목 0~2점, 총 14점. **11점 이상**이면 라이브러리 수록.

| # | 기준 | 2점의 의미 |
|---|------|-----------|
| 1 | **전체 횡단 종합** | 파일 하나가 아니라 시스템·삶·프로젝트 전체를 읽고 연결해야 답이 나온다 |
| 2 | **자기모순 탐지** | "선언된 것 vs 실제 행동"의 갭을 찾게 한다 |
| 3 | **적대적 전환** | 모델에게 사용자 편이 아닌 반대편에 서라고 명시한다 (turn on me, steelman) |
| 4 | **잠재 구조 발굴** | 표면 증상이 아닌 숨은 규칙·진짜 병목·암묵 의존성을 찾게 한다 |
| 5 | **미래 외삽** | 프런티어 AI/시장 궤적을 근거로 obsolete/10× 판단을 요구한다 |
| 6 | **시스템 변경 산출물** | 보고서가 아니라 정책·룰·eval·워크플로우 등 재사용 가능한 인공물로 끝난다 |
| 7 | **인터뷰 탈출구** | 정보가 부족하면 사용자를 인터뷰하라는 권한을 준다 |

각 프롬프트는 1번(전체 횡단) 또는 4번(잠재 구조) 중 하나가 반드시 2점이다 — 이 둘이 없으면 중간 모델도 동등하게 수행하기 때문. **Mid-model test:** "Haiku급 모델이 이 프롬프트로 80% 품질을 낼 수 있는가?" Yes라면 탈락. 수록된 36개는 전부 이 테스트를 통과했다.

`ultracode` 태그는 전체 시스템을 읽고 변경까지 하는 최대 강도 작업을 뜻한다.

---

## 분야별 목차

| 분야 | 파일 | 초점 |
|------|------|------|
| 교육 설계·평가·학습과학 | [edtech-learning-design.md](./edtech-learning-design.md) | 커리큘럼 전이·평가 타당도·학습 복리·AI 진부화 |
| 콘텐츠 제작·글쓰기 | [content-writing.md](./content-writing.md) | 목소리 분열·프록시 포획·초안 사멸·독자 갭·상품화 |
| 제품·비즈니스 전략 | [product-business.md](./product-business.md) | 만듦-기쁨/팔림-가치·로드맵 포획·가격·리텐션·포트폴리오·트랙션 |
| 코드베이스·아키텍처 감사 | [codebase-engineering.md](./codebase-engineering.md) | 드리프트·암묵 결합·테스트 보호 갭·죽은 추상화·개념 파편화·리팩터 교착 |
| 개인 학습·지식 관리 | [personal-knowledge.md](./personal-knowledge.md) | 수집 무덤·고아 노트·아는-하는 간극·소비 편식·재학습 루프·산출 강제 |
| 개인·사업 재무·리스크 | [finance-risk.md](./finance-risk.md) | 집중 노출·런웨이·시간 가격·가격 비대칭·구조 리스크·상관 붕괴 |

---

## 전체 프롬프트 (36건)

### 교육 설계·평가·학습과학
| 제목 | 한 줄 설명 | 점수 | ultracode |
|------|-----------|:---:|:---:|
| 전이 감사 — The Transfer Audit | 가르치기 쉬운 것과 전이에 필요한 것의 갭을 코퍼스 전체에서 진단 | 12/14 | ✓ |
| 정렬 삼각형 진단 — The Alignment Triangle | 목표·콘텐츠·평가 삼각의 조용한 배반 지점을 대조 감사 | 12/14 | ✓ |
| 복리 커리큘럼 설계 — The Compounding Curriculum | 축적을 복리로 바꾸는 계열·나선·선수지식 배열 규칙 산출 | 12/14 | ✓ |
| 구인 타당도 적대 검증 — Turn On My Assessments | 평가가 프록시를 잰다는 반대편을 steelman하고 게이밍 노출 | 12/14 | ✓ |
| 파지·엄밀성 회귀 평가 — Retention & Rigor Regression | 망각·엄밀성 저하를 학습자보다 먼저 잡는 재사용 eval | 12/14 | ✓ |
| AI 튜터 진부화 판정 — What the Tutor Obsoletes | 커리큘럼의 죽은 부분과 10× 부분을 미래 외삽으로 재배치 | 12/14 | ✓ |

### 콘텐츠 제작·글쓰기
| 제목 | 한 줄 설명 | 점수 | ultracode |
|------|-----------|:---:|:---:|
| 선언된 목소리와 실제 문장의 분열 감사 — The Voice-Drift Audit | 바이오의 자기선언과 실제 산문의 문체 지문을 대조 | 12/14 | ✓ |
| 프록시 지표가 목소리를 삼킨 지점 — Where the Metric Ate the Message | 지표를 좇으며 목소리가 갈라진 변곡점 발굴 | 11/14 | ✓ |
| 초안 폴더 부검 — The Drafts-Folder Autopsy | 좋은 아이디어일수록 죽는 숨은 규칙과 발행 정책 | 11/14 | ✓ |
| 관통하는 논지 발굴 — Find the Spine Under the Pile | 아카이브 전체를 하나의 논증으로 읽어 스파인 추출 | 12/14 | ✓ |
| 실제 독자와 상상 독자의 갭 — Who's Actually in the Room | 상상 독자와 실제 반응 독자의 어긋남 진단 | 11/14 | ✓ |
| 상품화 파고에서 살아남을 것 — What Survives the Commodity Wave | AI 상품화될 콘텐츠와 10×될 콘텐츠를 이분 분류 | 12/14 | ✓ |

### 제품·비즈니스 전략
| 제목 | 한 줄 설명 | 점수 | ultracode |
|------|-----------|:---:|:---:|
| 만듦-기쁨과 팔림-가치의 분열선 — The Build-Joy / Pay-Value Divide | 시간 쓴 축과 돈 들어온 축의 어긋남을 정량화 | 12/14 | ✓ |
| 시끄러운 목소리 대 결제하는 침묵 — Loud Voices vs. Paying Silence | 로드맵이 어느 청중에 포획됐는지 적대적 감사 | 12/14 | ✓ |
| 가격을 가치와 포지셔닝으로 다시 세우기 — Reprice from Value and Positioning | 원가·경쟁사 복붙 가격을 가치·포지셔닝으로 재구성 | 11/14 | ✓ |
| 새는 양동이의 진짜 크기 — The Leaky-Bucket Truth | 신규 유입이 가린 리텐션 붕괴를 코호트로 분해 | 12/14 | ✓ |
| 좀비 제품과 포트폴리오 가지치기 — Zombie Products and the Portfolio Prune | 매몰비용 배제하고 죽일 것/쏟을 것 이분 분류 | 12/14 | ✓ |
| 트랙션의 정직성 감사와 하나의 베팅 — The Traction Honesty Audit | 진전 신호를 지불의사로 환산하고 단일 베팅 결단 | 12/14 | ✓ |

### 코드베이스·아키텍처 감사
| 제목 | 한 줄 설명 | 점수 | ultracode |
|------|-----------|:---:|:---:|
| 아키텍처 드리프트 감사 — Declared vs. Committed Architecture | 선언된 구조와 커밋된 구조의 갭 + CI 룰 산출 | 13/14 | ✓ |
| 암묵 결합·블래스트 반경 지도 — The Invisible Blast Radius | import에 안 보이는 결합과 진짜 블래스트 반경 지도 | 12/14 | ✓ |
| 테스트 보호 갭 감사 — What the Tests Guard vs. What They Claim | 커버리지가 아닌 실제 지키는 불변식을 뮤테이션으로 검증 | 13/14 | ✓ |
| 죽은 추상화 인구조사 — The Abstraction Graveyard | 쓰이지 않은 유연성을 위한 간접화를 인라인 계획으로 | 12/14 | ✓ |
| 개념 파편화 → 단일 진실 원천 — One Concept, N Implementations | 이름 다른 동일 개념 구현을 의미로 클러스터링·통합 | 13/14 | ✓ |
| 리팩터 교착 해제 — The Load-Bearing Mess Nobody Touches | 모두가 피하는 변경을 steelman 후 점진 해체 시퀀스 | 12/14 | ✓ |

### 개인 학습·지식 관리
| 제목 | 한 줄 설명 | 점수 | ultracode |
|------|-----------|:---:|:---:|
| 수집의 무덤 감사 — The Collector's Graveyard Audit | 저장했으나 소화 안 된 것을 걸러내는 수집 룰 | 12/14 | ✓ |
| 고아 노트와 만나지 못한 아이디어 — Orphan Notes and the Ideas That Never Met | 노트를 그래프로 읽어 잠재 연결 발굴 | 12/14 | ✓ |
| 아는 것과 하는 것의 간극 — The Knowing–Doing Gap | 선언된 학습과 실제 산출의 자기모순 탐지 | 13/14 | ✓ |
| 소비 식단 검사 — The Consumption Diet Audit | 인풋 편향과 안 읽어 생긴 맹점을 프로파일링 | 11/14 | — |
| 과거의 나로부터 온 편지 — Letters From a Past Self Who Already Knew | 재학습 루프를 찾아 resurfacing 장치 설계 | 12/14 | ✓ |
| 산출이라는 강제 함수 — Output as the Forcing Function | 설명하면 무너질 곳을 예측하고 산출 강제 룰 | 12/14 | ✓ |

### 개인·사업 재무·리스크
| 제목 | 한 줄 설명 | 점수 | ultracode |
|------|-----------|:---:|:---:|
| 수입 집중 노출 지도 — Income Concentration & Exposure Map | 분산으로 착각한 단일 상관 노출을 재실행 원장으로 | 12/14 | ✓ |
| 진짜 런웨이 — The Real Runway | 낙관 편향 걷어낸 최악·중앙값 소진율과 트리거 | 12/14 | ✓ |
| 시간의 실제 가격 — What My Hour Actually Costs Me | 실수령/시간 원장과 단일 손익분기 시급 도출 | 12/14 | — |
| 가격 오류의 비대칭 리스크 — The Asymmetry of Getting Price Wrong | 저가/고가 오류를 기대값으로 계량한 최적 가격 | 12/14 | — |
| 조용한 구조적 리스크 — The Silent Structural Risks | 환율·세금·타이밍 잠재 구조와 리저브 아키텍처 | 12/14 | ✓ |
| 상관 리스크 스트레스 테스트 — The Correlated-Collapse Stress Test | 동시 붕괴하는 수입원을 반사실 시나리오로 스트레스 | 13/14 | ✓ |

---

## 사용법

1. **최상위 모델에 붙여넣기.** 각 프롬프트의 영어 인용블록을 그대로 복사해 Fable급(최상위 지능) 모델에 붙여넣는다. 시드와 동일한 관용구·리듬을 유지했으므로 어떤 하네스에도 그대로 작동한다. 중간급 모델에서는 이 프롬프트들의 가치가 대부분 사라지니, 최상위 모델에만 배정하라.
2. **컨텍스트를 실제로 물려라.** 대부분 프롬프트가 "내 전체 아카이브/코드베이스/노트/데이터"를 대상으로 한다. 파일·export·로그를 실제로 첨부하거나 접근을 열어줄수록 진단이 날카로워진다.
3. **변형 팁을 활용하라.** 각 프롬프트 아래 한국어 변형 팁은 EdTech·1인 개발·한국 시장 맥락에 맞게 프롬프트를 조정하는 지점을 짚는다. 본인 상황에 맞는 절을 골라 본문에 덧붙여라.
4. **산출물을 시스템에 남겨라.** `ultracode` 프롬프트는 보고서가 아니라 정책·룰·eval·워크플로우 같은 재사용 인공물(`voice.md`, `coupling-map.md`, `exposure-ledger.md` 등)로 끝난다. 그 인공물을 실제 파일로 저장해 다음 분기에 재실행하라.
