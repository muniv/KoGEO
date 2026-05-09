<div align="center">

# KoGEO

**한국어 콘텐츠를 생성형 AI(ChatGPT · Perplexity · Gemini · Claude) 응답에 더 잘 인용되도록 최적화하는 Claude Skill**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Skill](https://img.shields.io/badge/Claude-Skill-orange.svg)](https://docs.claude.com/en/docs/claude-code/skills)
[![Paper](https://img.shields.io/badge/paper-KDD%202024-blue.svg)](https://arxiv.org/abs/2311.09735)
[![Korean](https://img.shields.io/badge/lang-한국어-red.svg)](#)

[설치](#-설치) · [사용법](#-사용법) · [모듈 10종](#-10개-모듈) · [예시](#-예시) · [문서](#-문서) · [라이선스](#-라이선스)

</div>

---

## 한 줄 요약

> Princeton/IIT KDD 2024 GEO 논문([arXiv:2311.09735](https://arxiv.org/abs/2311.09735))의 9가지 검증된 최적화 전략을 한국어 콘텐츠에 맞게 **10개 모듈**로 재구성한 Claude Skill입니다. 콘텐츠를 입력하면 GEO 취약점을 진단하고, 도메인에 맞는 모듈을 순차 적용해 자동 변환합니다.

## 왜 KoGEO?

기존 SEO 시대의 키워드 스터핑은 GEO에서 **역효과** (논문 검증 -8%)입니다. 생성형 엔진은 텍스트의 의미·신뢰도·구조를 평가하기 때문에, GEO에 맞는 별도의 최적화 전략이 필요합니다.

- ✅ **논문 검증 수치 그대로 반영** — Quotation +41%, Statistics +30%, Cite Sources +27%
- ✅ **저순위 사이트가 최대 수혜** — Rank-5 사이트에 Cite Sources 적용 시 +115% (논문 Table 2)
- ✅ **한국 시장 도메인 매핑** — 맛집·뷰티·법·정부·IT 등 25개+ 카테고리 권장 모듈
- ✅ **사실 날조 금지 원칙** — 통계·인용을 만들어내지 않으며, 추정은 "(추정)" 명시

## 목차

- [설치](#-설치)
- [사용법](#-사용법)
- [10개 모듈](#-10개-모듈)
- [도메인별 추천 전략](#-도메인별-추천-전략)
- [예시](#-예시)
- [문서](#-문서)
- [디렉토리 구조](#-디렉토리-구조)
- [한계](#-한계)
- [기여](#-기여)
- [라이선스](#-라이선스)

## 🚀 설치

### 옵션 A — 디렉토리 직접 설치 (Claude Code 등)

```bash
git clone https://github.com/muniv/KoGEO.git
cp -r KoGEO/ko-geo ~/.claude/skills/
```

### 옵션 B — `.skill` 패키지 사용

[Releases 페이지](https://github.com/muniv/KoGEO/releases)에서 최신 `ko-geo.skill` 다운로드 후 클라이언트가 지정하는 Skills 디렉토리에 import 합니다.

```bash
# repo 안에서 직접 빌드하려면
cd KoGEO/ko-geo
zip -r ../dist/ko-geo.skill SKILL.md references/
```

## 💬 사용법

Claude에게 자연어로 요청하면 Skill이 자동 호출됩니다.

```
"이 블로그 글 GEO 최적화해줘:
<콘텐츠 붙여넣기>"

"내 상세페이지가 ChatGPT에 인용되게 만들어줘"

"GEO 점수 알려줘 / GEO 진단해줘"

"퍼플렉시티에 잘 나오게 해줘"
```

### 특정 모듈만 적용

```
"통계 보강(M1)만 해줘"
"FAQ 블록(M10) 추가해줘"
"M1, M3, M5만 적용해줘"
```

### 워크플로우

```
[1] geo_analyze   → 10개 모듈로 GEO 취약점 진단 (점수 + 우선순위)
[2] geo_transform → 도메인에 맞는 모듈을 순차 적용해 변환
[3] geo_report    → 변환 전/후 비교 + 예상 인용률 향상치 보고
```

## 🧩 10개 모듈

| 모듈 | 논문 메서드 | PAWC | SI | 비고 |
|------|------------|------|-----|------|
| **M1 통계 보강** | Statistics Addition | +30% | **+37%** | Subjective Impression 1위 |
| **M2 인용구 삽입** | Quotation Addition | **+41%** | +28% | 단일 PAWC 1위 |
| **M3 출처 표기** | Cite Sources | +27% | +13% | 저순위 사이트 +115% |
| **M4 유창성 향상** | Fluency Optimization | +28% | +13% | 조합 시너지 1위 |
| **M5 두괄식 배치** | (Position 가중치) | — | — | 모든 모듈 효과 증폭 |
| **M6 전문 용어** | Technical Terms | +18% | +11% | IT·헬스 |
| **M7 쉬운 표현** | Easy-to-Understand | +14% | +6% | B2C |
| **M8 권위적 어조** | Authoritative | +10% | +19% | 토론·역사 한정 |
| **M9 키워드 과밀 회피** | Anti Keyword Stuffing | (-8% 역효과 방지) | — | **필수 점검** |
| **M10 FAQ 블록** | (Query Reformulation 매칭) | — | — | B2C·롱테일 |

> PAWC = Position-Adjusted Word Count, SI = Subjective Impression. 수치는 논문 Table 1 기준 상대 향상률.

## 🎯 도메인별 추천 전략

| 도메인 | 1순위 | 2순위 | 비고 |
|--------|-------|-------|------|
| 법·정부·공공 | M1 통계 | M3 출처 | Statistics가 Law&Gov.에서 1위 |
| 토론·논쟁성 | M8 권위적 | M1 통계 | Authoritative가 Debate 1위 |
| 역사·인물 | M2 인용구 | M8 권위적 | Quotation이 History에서 1위 |
| 사실/스펙 | M3 출처 | M1 통계 | Cite Sources가 Statement/Facts 1위 |
| 비즈니스·과학·헬스 | M4 유창성 | M1 통계 | Fluency가 Business/Science/Health 1위 |
| 맛집·카페 | M2 인용구 | M10 FAQ | 체험 기반 신뢰 + 검색 변형 매칭 |
| 뷰티·화장품 | M1 통계 | M6 전문 용어 | 성분·효능 정량화 |
| IT·기술 블로그 | M6 전문 용어 | M1 통계 | 전문성 신호 |

전체 25개+ 카테고리는 → [`ko-geo/references/domain-strategy.md`](ko-geo/references/domain-strategy.md)

### SERP 순위대별 효과 (논문 Table 2)

| 추정 순위 | 효과 큰 전략 | 평균 향상 |
|-----------|-------------|----------|
| Rank 5+ (저순위·신규) | Cite Sources, Quotation, Statistics | **+97 ~ +115%** |
| Rank 3-4 | Quotation, Cite Sources | +15 ~ +25% |
| Rank 1-2 (이미 상위) | Fluency 중심 | 단독 통계·인용은 비교 우위 약화 |

> **핵심 함의**: GEO는 작은 콘텐츠 제작자에게 유리한 새로운 기회입니다.

## 📚 예시

| 도메인 | 시나리오 | 적용 모듈 | 링크 |
|--------|----------|-----------|------|
| 맛집 블로그 | 동네 카페 후기 | M5 + M1 + M2 + M10 + M9 | [01-restaurant.md](examples/01-restaurant.md) |
| 뷰티 상세페이지 | 세럼 신제품 소개 | M5 + M1 + M3 + M6 | [02-beauty.md](examples/02-beauty.md) |
| IT 기술 블로그 | 데이터베이스 인덱스 | M5 + M6 + M1 + M3 | [03-tech-blog.md](examples/03-tech-blog.md) |

## 📖 문서

- [`ko-geo/SKILL.md`](ko-geo/SKILL.md) — 진입점, 워크플로우, 출력 형식
- [`ko-geo/references/modules.md`](ko-geo/references/modules.md) — 10개 모듈 상세 프롬프트·체크리스트
- [`ko-geo/references/methodology.md`](ko-geo/references/methodology.md) — PAWC, Subjective Impression 7개 지표 정의
- [`ko-geo/references/domain-strategy.md`](ko-geo/references/domain-strategy.md) — 도메인별 모듈 우선순위 매핑
- [`ko-geo/references/combinations.md`](ko-geo/references/combinations.md) — 조합 시너지 + 5가지 적용 패턴
- [`docs/paper-overview.md`](docs/paper-overview.md) — 논문 요약 (한국어)

## 📁 디렉토리 구조

```
KoGEO/
├── README.md
├── LICENSE                 # MIT
├── CHANGELOG.md
├── ko-geo/                 # ← 이 폴더가 Claude Skill 본체
│   ├── SKILL.md
│   └── references/
│       ├── modules.md
│       ├── methodology.md
│       ├── domain-strategy.md
│       └── combinations.md
├── examples/
│   ├── 01-restaurant.md
│   ├── 02-beauty.md
│   └── 03-tech-blog.md
└── docs/
    └── paper-overview.md
```

## ⚠ 한계

- 논문 실험은 영어 기반 (gpt-3.5 + Perplexity.ai). 한국어 적용은 본 Skill의 해석을 거친 권장이며 **정기 재검증 필요**.
- 생성형 엔진 모델·랭킹은 빠르게 변동하므로, **분기별 재진단**을 권장합니다.
- `geo_analyze` 단계에서 콘텐츠 SERP 순위를 추정하지만 정확하지 않을 수 있습니다 — 사용자가 명시적으로 알려주면 더 정확한 전략 매칭이 가능합니다.

## 🤝 기여

PR / Issue 환영합니다. 다음 영역 기여가 특히 가치 있습니다:

- 새로운 도메인 매핑 (특히 산업·전문 분야)
- 한국어 GEO 실측 데이터 (변환 전/후 인용 여부 측정)
- 새로운 생성형 엔진(Naver Cue, Kakao 등) 동작 차이 보고
- examples 추가

[CONTRIBUTING 가이드는 기여 시점에 추가 예정]

## 📜 라이선스

MIT License — [LICENSE](LICENSE) 참조.

## 🙏 인용

논문:

```bibtex
@inproceedings{aggarwal2024geo,
  title={GEO: Generative Engine Optimization},
  author={Aggarwal, Pranjal and Murahari, Vishvak and Rajpurohit, Tanmay and Kalyan, Ashwin and Narasimhan, Karthik and Deshpande, Ameet},
  booktitle={Proceedings of the 30th ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD '24)},
  year={2024},
  doi={10.1145/3637528.3671900}
}
```

본 Skill:

```
KoGEO: Korean Adaptation of Generative Engine Optimization Skill (2026).
https://github.com/muniv/KoGEO
```

---

<div align="center">

논문 리뷰: [GEO: Generative Engine Optimization (한글)](https://muni-dev.tistory.com/entry/GEO-Generative-Engine-Optimization)

Made with Claude · Built on Princeton KDD 2024 GEO

</div>
