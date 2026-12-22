# What Comes After Quadrillion?

**Source**: [Tomasz Tunguz](https://tomtunguz.com/state-of-ai-2026-office-hours-recap/)
**Author**: Tomasz Tunguz (featuring Peter Walker) | **Date**: Dec 22, 2026

---

## Summary

OpenRouter's usage data shows AI token volume growing about 25x while spend grows only 9x, because agents reuse cached context and cheaper open-weight and specialized models take a growing share of traffic. The author argues that 2027 cost declines will come from decision architecture and specialized models rather than one giant model, and that buyers will shift from token maxing to ROI maxing.

## Key Takeaways

- **Design agents to maximize prompt cache hits.** Agentic keys read 93% of input tokens from cache versus 28% for human keys, and cached tokens cost about 20x less than standard input, so structure multi-turn agent loops to keep context stable and reusable.
- **Route work across model tiers.** Pair a frontier model for planning with cheaper open-weight workers for execution, since open-weight models already hold about 78% of token volume and cut blended costs.
- **Use narrow specialized models for well-defined tasks.** Small decision models that only answer yes-or-no or multiple-choice questions can cut token spend significantly (TypeSafe reports 30% in internal tests), so reserve large models for open-ended work.
- **Plan for short model lifespans.** About 85% of November tokens went to models three months old or younger, so build evaluation and switching capacity rather than locking into one model.
- **Shift measurement from token volume to ROI.** Track governance, observability, and the return on every dollar spent on AI, as buyers move from 2026's token maxing to ROI maxing.

## Related

- [[2026-12-15 State of AI 2026 Office Hours with Peter Walker]]
- [[2026-10-05 Inference Is the Most Important Market in Software]]
- [[2026-06-02 The Thriving Ecosystem of Open Models]]
