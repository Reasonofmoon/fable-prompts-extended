# Fable Prompts Extended

최상위 지능 모델(Fable급)에서만 진가가 나오는 **메타 프롬프트 라이브러리** — 그리고 그 라이브러리를 분야별로 계속 확장하는 **생성-검증 하네스**.

Daniel Miessler의 ["Prompts To Run When Fable Comes Back"](https://danielmiessler.com/blog/prompts-to-run-when-fable-comes-back)에 실린 시드 프롬프트 16개에서 설계 패턴을 추출하고, 6개 분야의 고유 실패 모드에 맞춰 36개의 새 프롬프트를 생성·검증했다.

## 📚 프롬프트 라이브러리

**[→ prompts/README.md](prompts/README.md)** 에서 전체 인덱스를 볼 수 있다.

| 분야 | 프롬프트 | 초점 |
|------|:---:|------|
| [교육 설계·평가·학습과학](prompts/edtech-learning-design.md) | 6 | 커리큘럼 전이 · 평가 타당도 · AI 튜터 진부화 |
| [콘텐츠 제작·글쓰기](prompts/content-writing.md) | 6 | 목소리 드리프트 · 프록시 포획 · 초안 사멸 |
| [제품·비즈니스 전략](prompts/product-business.md) | 6 | 만듦-기쁨/팔림-가치 · 가격 · 리텐션 · 트랙션 정직성 |
| [코드베이스·아키텍처 감사](prompts/codebase-engineering.md) | 6 | 아키텍처 드리프트 · 테스트 보호 갭 · 죽은 추상화 |
| [개인 학습·지식 관리](prompts/personal-knowledge.md) | 6 | 수집의 무덤 · 아는-하는 간극 · 산출 강제 함수 |
| [개인·사업 재무·리스크](prompts/finance-risk.md) | 6 | 수입 집중 노출 · 진짜 런웨이 · 상관 붕괴 |

프롬프트 본문은 영어(어느 AI 하네스에나 붙여넣기 가능), 제목·해설·변형 팁은 한국어.

## 🔧 무엇이 "Fable급" 프롬프트인가

모델 지능이 한 단계 오를 때마다 산출물 가치가 비선형으로 뛰는 프롬프트. 수록 기준은 **Fable-worthiness 루브릭 7항목**(전체 횡단 종합 · 자기모순 탐지 · 적대적 전환 · 잠재 구조 발굴 · 미래 외삽 · 시스템 변경 산출물 · 인터뷰 탈출구, 14점 만점에 11점 이상)과 **Mid-model test**(하위 모델이 80% 품질을 내면 탈락)다. 상세 기준: [.claude/skills/fable-prompt-craft/SKILL.md](.claude/skills/fable-prompt-craft/SKILL.md)

## 🤖 확장 하네스 (Claude Code)

이 저장소는 정적 모음이 아니라 확장 가능한 시스템이다. Claude Code로 열면 오케스트레이터 스킬이 트리거된다:

- **"여행 계획 분야 프롬프트 추가해줘"** → 새 분야 생성 → 독립 QA 검증 → 라이브러리 수록
- **"이 글의 프롬프트도 분석해줘 {URL}"** → 새 시드에서 패턴 추출 → 루브릭/패턴 갱신 제안

```
.claude/
├── agents/          # domain-prompt-expander · prompt-verifier · library-curator · seed-analyst
└── skills/
    ├── fable-prompt-craft/   # 루브릭 7항목 + 시드 문형 패턴 8종 (핵심 작성법)
    └── fable-prompt-forge/   # 오케스트레이터 (생성→검증→통합 파이프라인)
prompts/             # 최종 라이브러리 (36 prompts)
_workspace/          # 중간 산출물 · QA 리포트 (감사 추적용)
```

모든 프롬프트는 생성 에이전트의 자가 채점을 **무시하고 독립 재채점**하는 QA 에이전트를 통과했다 (1차 실행: PASS 31 → REVISE 5건 수정 → 최종 36/36 PASS, 분야 간 교차 중복 1쌍 적발·해소).

## 출처와 라이선스

시드 프롬프트 16개의 저작권은 [Daniel Miessler](https://danielmiessler.com)에게 있다 (`.claude/skills/fable-prompt-craft/references/seed-prompts.md`에 출처 링크와 함께 보관). 이 저장소의 확장 프롬프트 36개와 하네스는 자유롭게 사용·수정 가능.
