# Changelog

All notable changes to KoGEO will be documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/), and this project adheres to [Semantic Versioning](https://semver.org/).

## [0.1.0] — 2026-05-09

### Added
- Initial release of KoGEO Skill
- `ko-geo/SKILL.md` — entry point with `geo_analyze` / `geo_transform` / `geo_report` workflow
- 10 GEO transformation modules (M1–M10) covering all 9 paper methods plus Position Front-loading and FAQ Block
- `references/modules.md` — module prompts with checklists and domain fit scores
- `references/methodology.md` — PAWC formula and Subjective Impression 7 sub-metrics explained
- `references/domain-strategy.md` — 25+ Korean market category-to-module mappings
- `references/combinations.md` — 5 combination patterns (Trust / Authority / B2C / Low-rank Boost / Debate)
- `examples/` — 3 before/after walkthroughs (restaurant, beauty, tech blog)
- `docs/paper-overview.md` — Korean summary of the GEO paper
- MIT license

### Notes
- All effect sizes (PAWC %, Subjective Impression %) cite the paper's Table 1 / Table 2 / Figure 4
- `Authoritative` and `Unique Words` paper methods are de-prioritized given the paper's findings of weak single-method effect
- `Keyword Stuffing` is included only as an anti-pattern (M9: anti-stuffing)
