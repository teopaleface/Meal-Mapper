# Changelog

All notable changes to Meal Mapper are listed here. Versions follow
[Semantic Versioning](https://semver.org/).

## 1.0.0 - 2026-12-13

First public release.

### Included

- Grounded search over a pinned Open Food Facts snapshot (130 products, 7,490
  label facts) with hybrid vector and full-text retrieval and graph traversal.
- Query Lab: Text2Cypher with a read-only validator, schema allowlist,
  `EXPLAIN` gate and read transactions.
- Evidence and audit: `Product -> Allergen -> Fact -> Source` proof with
  capture time and confidence, or an explicit withheld result.
- Conversations: a bounded three-tool agent (search, query, audit) whose
  answers are rendered from audited tool results, with follow-ups.
- Recipe Studio with deterministic scaling and label-based nutrition, plus 320
  attributed English Wikibooks Cookbook recipes and 733 USDA pantry
  ingredients.
- Quality checks: a 32-case benchmark with per-case results and
  reproducibility hashes (32/32 with `gemma4:4b` and `nomic-embed-text`).
- Optional local accounts, saved history and recipes, and ElevenLabs voice
  conversations.
- One-command Docker stack and an offline mode that needs no model server.
  Works with any OpenAI-compatible endpoint, including Ollama and LM Studio.

### Changed for the public release

- README, contributing guide, issue and pull request templates rewritten for
  outside contributors.
- Added a security policy, a code of conduct and a full data attribution
  notice (Open Food Facts, Wikibooks, Wikimedia Commons, USDA).
- Removed generated QA screenshots and third-party reference screenshots from
  the repository.
