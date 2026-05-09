# K-GEO

> 한국어 콘텐츠를 생성형 AI(ChatGPT · Perplexity · Gemini · Claude 등)에 더 잘 인용되도록 자동 최적화하는 Claude Code Skill

Princeton/IIT KDD 2024 GEO 논문 *"GEO: Generative Engine Optimization"* (Aggarwal et al., [arXiv:2311.09735](https://arxiv.org/abs/2311.09735)) 의 9가지 최적화 전략을 한국어 콘텐츠에 맞게 10개 모듈로 재구성한 Skill입니다.

## 무엇을 해주나요

블로그 글·상세페이지·랜딩페이지 등 한국어 콘텐츠를 입력하면:

1. **`geo_analyze`** — 10개 모듈로 GEO 취약점 진단 (점수 + 우선순위)
2. **`geo_transform`** — 도메인에 맞는 모듈을 순차 적용해 자동 변환
3. **`geo_report`** — 변환 전/후 비교 및 예상 인용률 향상치 보고

## 왜 K-GEO인가

기존 SEO 시대의 키워드 스터핑 같은 관행은 GEO에서 **역효과** (논문 검증 -8%) 입니다. 생성형 엔진은 텍스트의 의미·신뢰도·구조를 평가합니다.

이 Skill은:

- 논문이 직접 검증한 향상률 수치(예: Quotation +41%, Statistics +30%, Cite Sources +27%) 를 모듈별로 반영
- **저순위 사이트일수록 GEO 효과가 큼** (Rank-5 사이트 Cite Sources 적용 시 +115%) — 작은 콘텐츠 제작자에게 유리한 기회를 활용하도록 설계
- **도메인별 최적 전략 매핑** — 맛집·뷰티·법·정부·IT 등 한국 시장 카테고리에 맞춘 우선순위 가이드
- **사실 날조 금지 원칙** — 통계·인용을 만들어내지 않고 합리적 추정은 "(추정)" 명시

## 설치

### 옵션 1: `.skill` 파일 사용 (Claude Desktop / 호환 클라이언트)

1. Releases 페이지에서 `k-geo.skill` 다운로드
2. Skill 디렉토리에 import

### 옵션 2: 디렉토리 직접 사용 (Claude Code 등)

```bash
git clone https://github.com/<your-username>/k-geo.git
cp -r k-geo/k-geo ~/.claude/skills/
```

또는 Claude Code의 skill 경로에 `k-geo/` 디렉토리를 그대로 배치합니다.

## 사용법

Claude에게 다음과 같이 요청하면 Skill이 자동으로 호출됩니다.

```
"이 블로그 글 GEO 최적화해줘: <콘텐츠>"
"내 상세페이지가 ChatGPT에 인용되게 만들어줘"
"GEO 점수 알려줘"
"퍼플렉시티에 잘 나오게 해줘"
```

특정 모듈만 원할 때:

```
"통계 보강(M1)만 해줘"
"FAQ 블록(M10) 추가해줘"
```

## 10개 모듈

| 모듈 | 논문 메서드 | PAWC 향상 | 비고 |
|------|------------|-----------|------|
| M1 통계 보강 | Statistics Addition | +30% | Subjective Impression 1위 (+37%) |
| M2 인용구 삽입 | Quotation Addition | **+41%** | 단일 1위 |
| M3 출처 표기 | Cite Sources | +27% | 저순위 사이트에서 +115% |
| M4 유창성 향상 | Fluency Optimization | +28% | 조합 시너지 1위 |
| M5 두괄식 배치 | (Position 가중치 기반) | — | 모든 모듈 효과 증폭 |
| M6 전문 용어 | Technical Terms | +18% | IT·헬스 |
| M7 쉬운 표현 | Easy-to-Understand | +14% | B2C |
| M8 권위적 어조 | Authoritative | +10% | 토론·역사 한정 |
| M9 키워드 과밀 회피 | Anti Keyword Stuffing | (-8% 역효과 방지) | **필수 점검** |
| M10 FAQ 블록 | (Query Reformulation 매칭) | — | B2C·롱테일 |

## 디렉토리 구조

```
k-geo/
├── SKILL.md                       # Skill 진입점 (워크플로우, 출력 형식)
└── references/
    ├── modules.md                 # 10개 모듈 상세 프롬프트·체크리스트
    ├── methodology.md             # PAWC, Subjective Impression 지표 정의
    ├── domain-strategy.md         # 도메인별 모듈 우선순위 매핑
    └── combinations.md            # 조합 시너지·적용 순서 가이드
```

## 논문과의 매핑

| 논문 섹션 | 본 Skill 반영 위치 |
|-----------|-------------------|
| §2.2.1 Impressions for GEs | `references/methodology.md` |
| §2.2.2 GEO methods (9개) | `references/modules.md` (M1~M10) |
| §4 Results (Table 1) | 각 모듈 효과 수치 |
| §5.1 Domain-Specific (Table 3) | `references/domain-strategy.md` |
| §5.2 Optimization of Multiple Websites (Table 2) | SERP 순위대별 전략 |
| §5.3 Combination of Strategies (Figure 4) | `references/combinations.md` |

## 한계

- 논문 실험은 영어 기반 (gpt-3.5 + Perplexity.ai). 한국어 적용은 본 Skill의 해석을 거친 권장이며 정기 재검증 필요.
- 생성형 엔진 모델·랭킹은 빠르게 변동. 분기별 재진단 권장.
- 본 Skill은 `geo_analyze` 단계에서 콘텐츠의 SERP 순위를 추정하지만 정확하지 않을 수 있음 — 사용자가 명시적으로 알려주면 더 정확한 전략 매칭 가능.

## 기여

PR / Issue 환영합니다. 다음 영역 기여가 특히 가치 있습니다:

- 도메인 매핑 추가 (특히 산업·전문 분야)
- 한국어 GEO 실측 데이터 (변환 전/후 인용 여부 측정)
- 새로운 생성형 엔진(예: Naver Cue, Kakao 등) 동작 차이 보고

## 라이선스

MIT License — `LICENSE` 파일 참조.

## 인용

논문 인용 시:

```
Aggarwal, P., Murahari, V., Rajpurohit, T., Kalyan, A., Narasimhan, K., & Deshpande, A. (2024).
GEO: Generative Engine Optimization. KDD '24.
```

본 Skill 인용 시:

```
K-GEO: Korean Adaptation of Generative Engine Optimization Skill (2026).
https://github.com/<your-username>/k-geo
```
