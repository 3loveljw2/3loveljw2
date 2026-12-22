# Liang Jizhou · repository index

[English](README.md) · [中文](README.zh-CN.md)

Student. These repositories are systems, methods and protocols for working with AI agents: memory, role definitions, verification, exam generation, data sovereignty.

## AI systems

| Repository | What it is | Problem it addresses |
|---|---|---|
| [self-evolving-agent](https://github.com/3loveljw2/self-evolving-agent) | File-based memory system for AI agents: layered memory, experience distillation, skill evolution, boundary guard | Sessions start from zero and platform memory cannot be read in full or exported |
| [agent-identity-kit](https://github.com/3loveljw2/agent-identity-kit) | 10 role skills for AI coding agents, with review and distillation protocols | One assistant in every role reviews and approves its own output |
| [trace-dig-method](https://github.com/3loveljw2/trace-dig-method) | Research method: conclusion → source → mechanism → root cause → action | Search results are second-hand conclusions, not verified evidence |
| [autonomous-proposition](https://github.com/3loveljw2/autonomous-proposition) | Exam-generation loop: human–AI decision separation, multi-layer review, independent answer verification, rendering checks | AI-generated papers are unverified, mis-calibrated, or carry answers into the shipped file |
| [skill-development-sop](https://github.com/3loveljw2/skill-development-sop) | Eight-stage SOP for building skills: use case → single-task validation → SKILL.md → distillation | Skills get written before anyone knows whether they work |
| [review-and-governance](https://github.com/3loveljw2/review-and-governance) | Review layer and governance: three roles, blind control reviewer, arbitration, task grading, full task records | One pass reviews its own work — and nobody arbitrates or signs off |

## Design documents

| Repository | What it is |
|---|---|
| [sovereign-protocols](https://github.com/3loveljw2/sovereign-protocols) | Five protocols: data sovereignty (SDSP), cognitive sovereignty (CSG), social-enterprise governance constitution, twin-track education, distillation method. Design documents, not software |
| [xinghe-plan](https://github.com/3loveljw2/xinghe-plan) | 16-chapter organizational and education design blueprint, Chinese + English |

Appendix: [The Verification Right Thesis](https://github.com/3loveljw2/sovereign-protocols/blob/main/panama-verification-right-thesis.md) — the credibility of knowledge is its external verifiability.

## Writing (dev.to)

Articles at [dev.to/3loveljw2](https://dev.to/3loveljw2):

- [Generation and judgment must never share a pass](https://dev.to/3loveljw2/the-hard-part-of-working-with-ai-isnt-the-model-its-the-boundary-4eh8) — 2026-12-07
- [Context windows are not memory: a four-file memory design](https://dev.to/3loveljw2/i-asked-my-ai-to-remember-it-gave-me-a-confident-wrong-answer-3ng) — 2026-12-09
- [Why "AI reviews AI" doesn't work (and what to split instead)](https://dev.to/3loveljw2/why-ai-reviews-ai-doesnt-work-and-what-to-split-instead-4e8o) — 2026-12-11
- [Verify the artifact, not the source](https://dev.to/3loveljw2/all-my-checks-passed-the-output-still-shipped-with-the-answers-in-it-1die) — 2026-12-16
- [Data sovereignty is a technical property, not a legal one](https://dev.to/3loveljw2/if-the-platform-shuts-down-tomorrow-what-do-you-actually-keep-298a) — 2026-12-18
- [An identity skill gives an AI agent a role, not a script](https://dev.to/3loveljw2/an-identity-skill-gives-an-ai-agent-a-role-not-a-script-1e0j) — 2026-12-22
- [A skill is a product, not a prompt snippet — an eight-stage SOP](https://dev.to/3loveljw2/a-skill-is-a-product-not-a-prompt-snippet-an-eight-stage-sop-3a9i) — 2026-12-22
- [The review layer has one more seat than the diagram shows](https://dev.to/3loveljw2/the-review-layer-has-one-more-seat-than-the-diagram-shows-337m) — 2026-12-22
- [Anthropic pulped the books, then capped the model you paid for](https://dev.to/3loveljw2/anthropic-pulped-the-books-then-capped-the-model-you-paid-for-21bg) — 2026-12-22

## Stack

Python · Agent Skills · agent workflows · PDF rendering · data cleaning

## License

Each repository states its own license: MITNC-1.0 (MIT-style terms, excluding Anthropic; source-available, not OSI open source) or CC BY-NC-SA 4.0.

**License note (changed 2026-12-22):** MITNC-1.0 is a source-available MIT-style license that excludes Anthropic, PBC and its affiliates; it is **not** OSI-approved open source (GitHub lists it as "Other"). Commits, tags and releases published before 2026-12-22 remain under their original license.
