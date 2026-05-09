# 논문 요약 — GEO: Generative Engine Optimization

> Aggarwal, Murahari, Rajpurohit, Kalyan, Narasimhan, Deshpande (KDD '24)
> [arXiv:2311.09735](https://arxiv.org/abs/2311.09735) · [DOI:10.1145/3637528.3671900](https://doi.org/10.1145/3637528.3671900)

이 문서는 KoGEO Skill 사용자가 빠르게 논문 핵심을 이해하도록 한국어로 정리한 요약입니다. 정확한 정의·실험·증명은 원논문을 참고하세요.

## 1. 문제 의식

생성형 엔진(Generative Engine, GE; ChatGPT/Bing Chat/Perplexity 등)은 검색엔진의 결과를 **요약·재구성**해 응답합니다. 이 변화는 사용자에게는 좋지만 **콘텐츠 제작자에게는 가시성을 통제할 수단이 사라지는** 위협이 됩니다.

전통 SEO는 랭킹 위주 알고리즘에 맞춰져 있어 GE에 직접 적용되지 않습니다. 저자들은 이 공백을 메우기 위해 **GEO(Generative Engine Optimization)** 라는 새로운 패러다임을 제안합니다.

## 2. GE 구조

논문은 GE를 다음 모듈 합성으로 형식화합니다.

```
질의 q  →  Query Reformulation Model  →  서브쿼리 {q1..qn}
                                          ↓
                                       Search Engine
                                          ↓
                                       소스 집합 S
                                          ↓
                                     Summarizing Model
                                          ↓
                                     Response Model
                                          ↓
                                  응답 r (인라인 인용 포함)
```

**핵심**: GE는 키워드 매칭이 아니라 **의미 기반 요약·재구성**을 수행. 따라서 GEO는 텍스트의 구조·신뢰도·인용 가치를 높이는 방향이어야 합니다.

## 3. 가시성 측정 — 두 지표

### Position-Adjusted Word Count (PAWC)

응답 안에서 인용이 차지하는 단어 수 비중을, 위치별 가중치(앞에 등장할수록 ↑)로 정규화한 객관 지표.

지수 감쇠 함수 `e^(-pos/|S|)`로 위치 가중을 줍니다. 클릭률이 순위에 대해 멱함수를 따른다는 기존 연구 (Goodwin 2011, Dean 2023) 에서 동기를 차용했습니다.

### Subjective Impression (SI)

사용자 인지 측면을 G-Eval(GPT 기반 평가)로 측정하는 7개 서브 지표:

1. Relevance (관련성)
2. Influence (영향력)
3. Uniqueness (고유성)
4. Subjective Position (주관적 위치)
5. Subjective Count (주관적 양)
6. Probability of Click (클릭 확률)
7. Diversity (다양성)

## 4. 실험 — GEO-bench

10,000개 쿼리로 구성된 벤치마크. 9개 데이터셋(MS MARCO, ORCAS-1, Natural Questions, AllSouls, LIMA, Davinci-Debate, Perplexity Discover, ELI-5, GPT-4 합성) + 25개 도메인 + 9가지 쿼리 유형.

**평가 환경**: 1단계로 Google 상위 5개 결과를 가져오고, 2단계에서 gpt-3.5-turbo가 응답 생성. Perplexity.ai에서도 별도 평가.

## 5. 9가지 GEO 메서드와 효과

논문 Table 1 (gpt-3.5 기준 절대 점수, baseline = 19.3) 핵심:

| 메서드 | PAWC | SI 평균 |
|-------|------|---------|
| Quotation Addition | **27.2** (+41%) | 24.7 (+28%) |
| Statistics Addition | 25.2 (+30%) | 23.7 (+23%) |
| Fluency Optimization | 24.7 (+28%) | 21.9 (+13%) |
| Cite Sources | 24.6 (+27%) | 21.9 (+13%) |
| Easy-to-Understand | 22.0 (+14%) | 20.5 (+6%) |
| Authoritative | 21.3 (+10%) | 22.9 (+19%) |
| Technical Terms | 22.7 (+18%) | 21.4 (+11%) |
| Unique Words | 20.5 (+6%) | 20.4 (+6%) |
| Keyword Stuffing | 17.7 **(-8%)** | 20.2 (-1%) |

**관찰**: Keyword Stuffing(SEO 시대 관행) 은 GE에서 역효과. LLM이 의미 기반으로 처리하기 때문.

## 6. 도메인 의존성 (Table 3)

같은 메서드라도 도메인에 따라 효과 차이가 큽니다. 각 메서드의 Top-3 도메인:

| 메서드 | Rank-1 | Rank-2 | Rank-3 |
|-------|--------|--------|--------|
| Authoritative | Debate | History | Science |
| Fluency Opt. | Business | Science | Health |
| Cite Sources | Statement | Facts | Law & Gov. |
| Quotation Addition | People & Society | Explanation | History |
| Statistics Addition | Law & Gov. | Debate | Opinion |

→ **콘텐츠 도메인에 맞춘 GEO 전략 선택이 중요**.

## 7. SERP 순위대별 효과 (Table 2)

같은 메서드도 검색 결과 순위에 따라 효과 차이가 큽니다. 핵심 결과:

- **Rank-5 사이트에 Cite Sources** → +115.1%
- **Rank-5 사이트에 Quotation Addition** → +99.7%
- **Rank-5 사이트에 Statistics Addition** → +97.7%
- **Rank-1 사이트에 Cite Sources** → -30.3% (오히려 감소)

→ **GEO는 작은 콘텐츠 제작자에게 유리한 기회**. 백링크·도메인 권위에 의존하던 기존 SEO 격차를 GEO에서는 텍스트 품질로 좁힐 수 있습니다.

## 8. 조합 시너지 (Figure 4)

상위 4개 메서드의 쌍 조합을 평가한 heatmap에서:

- **Fluency + Statistics** = 가장 강력한 조합 (+35.8%)
- **Fluency**는 다른 모든 메서드와 시너지가 좋음 (열 평균 31.4%)
- **Cite Sources**는 단독 효과는 약하지만 조합 시 평균 31.4%

→ **GEO는 조합 사용이 현실적**.

## 9. Perplexity.ai 실측 (Table 5)

상용 GE에서도 동일 패턴 검증:

- Quotation Addition: PAWC 29.1 (+22%)
- Statistics Addition: SI 33.9 (+37%)
- Keyword Stuffing: PAWC 21.9 (**baseline보다 낮음**)

→ 제안 메서드의 일반화 가능성 확인.

## 10. 한계 (논문 §9)

저자들이 직접 명시한 한계:

1. GE는 빠르게 진화하므로 GEO 전략도 지속 업데이트 필요
2. GEO-bench 쿼리는 시간 경과에 따라 변경 가능 → 지속적 업데이트 필요
3. GEO 변경이 SEO 랭킹에 미치는 영향은 평가하지 않음
4. 영어 기반 실험 — 비영어권 일반화에는 추가 검증 필요

## 11. KoGEO에서의 반영

| 논문 발견 | KoGEO 모듈 |
|----------|-----------|
| Quotation Addition (PAWC 1위) | M2 인용구 삽입 |
| Statistics Addition (SI 1위) | M1 통계 보강 |
| Cite Sources (저순위 사이트 +115%) | M3 출처 표기 |
| Fluency Optimization (조합 1위) | M4 유창성 향상 |
| Position 가중치 메커니즘 | M5 두괄식 배치 |
| Technical Terms | M6 전문 용어 |
| Easy-to-Understand | M7 쉬운 표현 |
| Authoritative (Debate/History 한정) | M8 권위적 어조 (선택 적용) |
| Keyword Stuffing -8% (역효과) | M9 키워드 과밀 회피 |
| Query Reformulation 메커니즘 | M10 FAQ 블록 |

→ 논문이 검증한 효과는 그대로 가져오되, 한국어 도메인·시장 맥락에 맞게 우선순위·예시·체크리스트를 재구성했습니다.
