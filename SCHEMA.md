# Market Intelligence Wiki — SCHEMA

> 이 파일은 LLM 에이전트가 위키를 운영하는 방법을 정의하는 규칙서(rulebook)입니다.
> Claude Code, Codex, 또는 기타 LLM 에이전트에 이 파일을 전달하세요.

---

## 1. 시스템 목적

특정 기업들의 시장 동향, 기술 변화, 전략적 움직임을 **지속적으로 수집·축적·요약**하여
경쟁 인텔리전스 위키를 자동 유지하는 시스템.

## 2. 디렉토리 구조

```
market-intel-wiki/
├── SCHEMA.md                  # 이 파일 — 운영 규칙서
├── index.md                   # 위키 전체 페이지 목록 + 한줄 요약
├── log.md                     # 모든 작업의 시간순 기록
├── targets.md                 # 추적 대상 기업 및 키워드 정의
├── raw/                       # 원본 자료 (수정 금지)
│   ├── daily/
│   │   └── YYYY-MM-DD/
│   │       └── {company}_{source}_{hash}.md
│   └── manual/                # 수동 투입 자료 (백서, IR 등)
├── wiki/                      # LLM이 유지하는 지식 레이어
│   ├── companies/             # 기업별 페이지
│   │   └── {company}.md
│   ├── technologies/          # 기술/개념 페이지
│   │   └── {tech_topic}.md
│   ├── signals/               # 주요 시그널·이벤트 페이지
│   │   └── {signal_id}.md
│   └── comparisons/           # 기업 간·기술 간 비교 분석
│       └── {a}_vs_{b}.md
├── summaries/                 # 주간/월간 요약 (고급 모델 생성)
│   ├── weekly/
│   │   └── YYYY-WXX.md
│   └── monthly/
│       └── YYYY-MM.md
└── outputs/                   # 파생 산출물 (보고서, 슬라이드 등)
```

## 3. 추적 대상 정의 (`targets.md`)

각 추적 대상은 다음을 포함:

| 필드 | 설명 |
|---|---|
| `company` | 회사명 (영문 slug) |
| `display_name` | 표시용 이름 |
| `aliases` | 검색용 동의어/약어 리스트 |
| `keywords` | 핵심 기술·제품·인물 키워드 |
| `sources` | 우선 탐색 소스 (뉴스, X/Twitter, arXiv, GitHub 등) |
| `priority` | high / medium / low |
| `competitors` | 비교 대상 기업 목록 |

## 4. 2-Tier 운영 모델

### Tier 1 — 일일 수집 (Daily Collect)

| 항목 | 사양 |
|---|---|
| **주기** | 매일 1~2회 (오전/오후) |
| **모델** | 저비용 모델 (Haiku, GPT-4o-mini, Gemini Flash 등) |
| **에이전트 구성** | 키워드 당 1개 수집 에이전트 + 1개 검증 에이전트 (Multi-agent) |
| **토큰 예산** | 기업 당 ~50K input tokens/일 |

**수집 에이전트(Collector) 워크플로:**
1. `targets.md`에서 담당 기업의 키워드·소스 목록을 읽는다.
2. 각 소스에서 최근 24시간 이내 자료를 검색한다.
3. 수집한 자료를 `raw/daily/YYYY-MM-DD/{company}_{source}_{hash}.md` 에 저장한다.
4. 각 raw 파일의 프론트매터에 메타데이터를 기록한다:
   ```yaml
   ---
   source: "techcrunch"
   url: "https://..."
   collected_at: "2026-04-07T09:00:00Z"
   company: "openai"
   keywords_matched: ["gpt-5", "reasoning"]
   relevance_score: 0.85        # 수집 에이전트의 자체 평가
   validation_status: "pending"  # pending → validated / rejected
   ---
   ```

**검증 에이전트(Validator) 워크플로:**
1. `validation_status: pending`인 raw 파일들을 읽는다.
2. 교차 검증 수행:
   - **사실 일관성**: 동일 사건에 대한 복수 소스 대조
   - **출처 신뢰도**: 소스 티어 평가 (Tier 1: 공식 발표/IR > Tier 2: 주요 언론 > Tier 3: SNS/블로그)
   - **시간 정합성**: 날짜·시점이 맞는지 확인
   - **중복 감지**: 이미 위키에 반영된 정보인지 확인
3. `validation_status`를 `validated` 또는 `rejected`로 업데이트하고, `validator_notes`를 추가한다.
4. `log.md`에 검증 결과를 기록한다.

**위키 업데이트 에이전트(Updater) 워크플로:**
1. `validated` 상태의 raw 파일을 읽는다.
2. 해당 기업 페이지(`wiki/companies/{company}.md`)를 업데이트한다:
   - "Recent Developments" 섹션에 새 항목 추가
   - 관련 기술 페이지에 백링크 추가
   - 기존 내용과 모순되면 `⚠️ CONFLICT` 태그로 표시
3. 새로운 기술·개념이 등장하면 `wiki/technologies/` 에 페이지를 생성한다.
4. 주요 이벤트는 `wiki/signals/` 에 별도 시그널 페이지를 만든다.
5. `index.md`와 `log.md`를 갱신한다.

### Tier 2 — 주간/월간 요약 (Periodic Synthesis)

| 항목 | 사양 |
|---|---|
| **주기** | 주 1회 (주간), 월 1회 (월간) |
| **모델** | 최고 등급 모델 (Claude Opus, GPT-4.5, Gemini Pro 등) |
| **입력** | 해당 기간 wiki/ 변경분 + raw/ 핵심 자료 |
| **토큰 예산** | ~200K input tokens/회 |

**주간 요약 워크플로:**
1. 해당 주의 `log.md` 항목을 읽어 변경된 페이지 목록을 파악한다.
2. 변경된 `wiki/companies/*.md` 페이지들의 "Recent Developments"를 읽는다.
3. 다음을 생성하여 `summaries/weekly/YYYY-WXX.md`에 저장:
   - **Executive Summary**: 3~5문장, 이번 주 가장 중요한 움직임
   - **기업별 하이라이트**: 기업 당 2~3개 핵심 변화
   - **기술 트렌드**: 복수 기업에서 관찰된 공통 패턴
   - **시그널 & 리스크**: 전략적으로 주목할 시그널
   - **비교 업데이트**: 경쟁 구도 변화
   - **다음 주 Watch List**: 예상되는 이벤트, 발표, 지표
4. 기업 페이지의 "Recent Developments" 중 1주 이상 지난 항목을 "History" 섹션으로 이동(압축).

**월간 요약 워크플로:**
1. 해당 월의 주간 요약 4~5개를 입력으로 받는다.
2. 월간 전략 보고서를 생성하여 `summaries/monthly/YYYY-MM.md`에 저장:
   - 시장 전체 내러티브
   - 기업별 월간 포지션 변화
   - 기술 로드맵 업데이트
   - 전략적 시사점 및 권고

## 5. 페이지 형식 규칙

### 기업 페이지 (`wiki/companies/{company}.md`)

```markdown
---
company: "{slug}"
display_name: "{표시명}"
last_updated: "YYYY-MM-DDTHH:MM:SSZ"
source_count: N
---

# {표시명}

## Overview
[기업 개요 — 2~3문장]

## Key Metrics
- 설립: / 본사: / CEO: / 직원 수: / 최근 밸류에이션:

## Core Technologies & Products
[주력 기술과 제품 라인 정리]

## Recent Developments
<!-- 최근 7일 이내 항목만. 오래된 항목은 History로 이동 -->
- **[YYYY-MM-DD]** 내용 [[raw/daily/YYYY-MM-DD/filename|출처]]

## Strategic Position
[경쟁 구도 내 포지셔닝, SWOT 요약]

## History
<!-- 압축된 과거 이력 — 주간 요약 시 Recent에서 이동 -->

## Related
- Technologies: [[tech1]], [[tech2]]
- Competitors: [[competitor1]], [[competitor2]]
- Signals: [[signal_id]]
```

### 시그널 페이지 (`wiki/signals/{signal_id}.md`)

시그널 = 전략적으로 유의미한 단일 이벤트 또는 발표.

```markdown
---
signal_id: "{YYYY-MM-DD}_{slug}"
date: "YYYY-MM-DD"
companies: ["company1", "company2"]
impact: "high" | "medium" | "low"
category: "product_launch" | "partnership" | "funding" | "regulation" | "talent" | "technical" | "market_shift"
---

# {시그널 제목}

## What Happened
[사실 기반 요약 — 2~3문장]

## Why It Matters
[전략적 의미 분석]

## Affected Entities
[관련 기업/기술/시장에 미치는 영향]

## Sources
- [[raw/daily/YYYY-MM-DD/filename|출처1]]
- [[raw/daily/YYYY-MM-DD/filename|출처2]]
```

## 6. index.md 관리 규칙

- 위키 페이지가 생성/삭제될 때마다 `index.md`를 갱신한다.
- 각 항목: `- [페이지명](경로) — 한줄 요약 (최종 수정: YYYY-MM-DD)`
- 카테고리별로 그룹핑: Companies, Technologies, Signals, Comparisons, Summaries

## 7. log.md 형식

모든 항목은 아래 접두사 형식을 따른다 (Unix 도구로 파싱 가능):

```
[YYYY-MM-DD HH:MM] [ACTION] [TARGET] 설명
```

ACTION 종류:
- `COLLECT` — 자료 수집
- `VALIDATE` — 교차 검증 완료
- `REJECT` — 자료 거부
- `UPDATE` — 위키 페이지 갱신
- `CREATE` — 새 페이지 생성
- `SUMMARIZE` — 요약 생성
- `LINT` — 헬스 체크 수행
- `ARCHIVE` — Recent → History 이동

## 8. 비용 최적화 전략

| 작업 | 모델 등급 | 근거 |
|---|---|---|
| 키워드 검색·수집 | 💰 저가 | 패턴 매칭 수준, 고급 추론 불필요 |
| 사실 교차 검증 | 💰 저가 | 구조화된 비교 작업 |
| 위키 페이지 증분 업데이트 | 💰 저가 | 기존 형식에 맞춰 추가하는 작업 |
| 중복·일관성 체크 (Lint) | 💰 저가 | 규칙 기반 점검 |
| 주간 요약 합성 | 💎 고가 | 다중 소스 종합 + 전략적 판단 |
| 월간 전략 보고서 | 💎 고가 | 높은 수준의 분석·추론 필요 |
| 시그널 임팩트 분석 | 💎 고가 | 맥락 이해 + 전략적 함의 도출 |

**예상 일일 비용 (기업 5개 추적 기준):**
- Tier 1 (수집·검증·업데이트): ~$1–3/일
- Tier 2 (주간 요약): ~$2–5/주
- Tier 2 (월간 보고): ~$3–8/월
- **월간 총 예상: ~$50–120**

## 9. 린트(Linting) 규칙

주 1회 (주간 요약 직전) 수행:

1. **Dead Links**: 위키 내부 링크 중 존재하지 않는 페이지를 가리키는 것
2. **Stale Pages**: 14일 이상 업데이트 없는 기업 페이지 → 해당 기업에 대한 수집이 작동 중인지 확인
3. **Orphan Pages**: 어디서도 링크되지 않은 페이지
4. **Conflict Tags**: 미해결 `⚠️ CONFLICT` 태그 목록
5. **Source Freshness**: 최근 7일간 수집된 소스 수가 기대치 이하인 기업 플래그
6. **Index Sync**: `index.md`와 실제 파일 목록의 일치 여부

## 10. Obsidian 링크 규칙

모든 위키 페이지는 Obsidian에서 그래프 뷰로 연결될 수 있도록 아래 규칙을 따른다.

### 내부 페이지 참조 — 반드시 `[[wikilink]]` 사용

```markdown
[[figure_ai]]                          # 기업 페이지 참조
[[humanoid_robotics]]                  # 기술 페이지 참조
[[2026-04-07_figure_funding]]          # 시그널 페이지 참조
[[figure_ai|Figure AI]]                # 표시 이름이 필요한 경우
```

**적용 위치:**
- `Related` 섹션의 Technologies / Competitors / Signals
- 본문(Overview, Strategic Position 등)에서 타 기업·기술을 언급할 때 첫 1회
- 주간/월간 요약의 기업명·기술명 언급 시

### 외부 URL / raw 파일 참조 — 표준 마크다운 사용

```markdown
[TechCrunch 기사](https://techcrunch.com/...)     # 외부 URL
[[raw/daily/2026-04-07/figure_techcrunch_a1b2|출처]]  # raw 파일 내부 참조
```

### 파일명 규칙 (Obsidian slug 일치)

| 유형 | 파일 경로 | wikilink |
|---|---|---|
| 기업 | `wiki/companies/figure_ai.md` | `[[figure_ai]]` |
| 기술 | `wiki/technologies/humanoid_robotics.md` | `[[humanoid_robotics]]` |
| 시그널 | `wiki/signals/2026-04-07_figure_funding.md` | `[[2026-04-07_figure_funding]]` |
| 비교 | `wiki/comparisons/figure_ai_vs_1x_technologies.md` | `[[figure_ai_vs_1x_technologies]]` |

> **주의**: Obsidian은 파일명(확장자 제외)으로 링크를 해석한다. 파일명과 wikilink slug가 반드시 일치해야 한다.

## 11. 에이전트 실행 예시 (Claude Code)

```bash
# 일일 수집 (오전)
claude-code "targets.md를 읽고, 각 기업의 키워드로 최근 24시간 자료를 검색하여 raw/daily/에 저장하라. SCHEMA.md의 Tier 1 Collector 워크플로를 따르라."

# 일일 검증 (수집 직후)
claude-code "raw/daily/$(date +%Y-%m-%d)/에서 pending 상태 자료를 교차 검증하라. SCHEMA.md의 Validator 워크플로를 따르라."

# 위키 업데이트
claude-code "validated 상태의 오늘 자료를 wiki/에 반영하라. SCHEMA.md의 Updater 워크플로를 따르라."

# 주간 요약 (매주 월요일)
claude-code --model opus "이번 주 wiki/ 변경분을 바탕으로 주간 요약을 생성하라. SCHEMA.md의 Tier 2 주간 요약 워크플로를 따르라."

# 린트 (주간 요약 직전)
claude-code "SCHEMA.md의 린트 규칙에 따라 위키 헬스 체크를 수행하라."
```
