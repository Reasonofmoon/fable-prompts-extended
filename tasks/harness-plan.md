# Fable Prompt Forge 하네스 구축 계획

날짜: 2026-07-06
출처: https://danielmiessler.com/blog/prompts-to-run-when-fable-comes-back
요청: "페이블용 프롬프트인데 분야별로 더 확장해보자"

## 목표

Miessler의 시드 프롬프트 16개(5개 분야)에서 "최상위 지능 모델에서만 가치가 나오는 프롬프트"의
설계 패턴을 추출하고, 이를 새 분야로 확장 생성하는 재사용 가능한 하네스를 구축한다.

## 아키텍처

- 패턴: 팬아웃(분야별 병렬 생성) → 생성-검증 → 통합
- 실행 모드: 서브 에이전트 (이 환경에 팀 도구 부재 + 분야 간 통신 불필요)
- 데이터 전달: 파일 기반 (`_workspace/`)

## 구성 요소

| 종류 | 이름 | 역할 |
|------|------|------|
| 에이전트 | domain-prompt-expander | 분야 1개당 프롬프트 6개 생성 |
| 에이전트 | prompt-verifier | 루브릭 기반 QA (mid-model test 포함) |
| 에이전트 | library-curator | 최종 라이브러리 통합·포맷 |
| 에이전트 | seed-analyst | 새 시드 소스에서 패턴 추출·갱신 |
| 스킬 | fable-prompt-craft | Fable-worthiness 루브릭 + 문형 패턴 |
| 스킬 | fable-prompt-forge | 오케스트레이터 (전체 워크플로우) |

## 1차 확장 분야 (6개)

1. edtech-learning-design — 교육 설계·평가·학습과학
2. content-writing — 콘텐츠 제작·글쓰기·퍼스널 브랜드
3. product-business — 제품·비즈니스 전략 (1인 EdTech 개발자)
4. codebase-engineering — 코드베이스·아키텍처 심층 감사
5. personal-knowledge — 학습·지식 관리 (PKM)
6. finance-risk — 재무·리스크·의사결정

## 산출물

- `prompts/README.md` (인덱스) + `prompts/{domain}.md` × 6
- 중간 산출물: `_workspace/02_expander_{domain}.md`, `_workspace/03_verifier_report.md`
