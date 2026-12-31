# The Ultimate Guide to Effort Levels

**Source**: [Product Compass](https://www.productcompass.pm/p/claude-effort-levels)
**Author**: Pawel Huryn | **Date**: Dec 31, 2026

---

## Summary

Testing 4 models across more than 1,000 runs, the author finds that high effort is the best setting for scoped build and review tasks, while X-high is reserved for extra complex work like whole-repo bug hunts. Pairing models, such as GPT-6.3 Astra and Claude Opus 5.6 for reviews, catches more serious bugs than either alone.

## Key Takeaways

- **Use high effort for scoped tasks.** Opus 5.6 and GPT-6.3 Astra score almost the same on high, and X-high gives no clear gain while costing about 40% more.
- **Skip low and medium effort.** Low makes no meaningful difference on simple tasks, and medium lowered quality on real projects, so choose high or X-high.
- **Pair models for reviews.** Running Astra and Opus on high together found 80% of serious bugs, and Astra on high with Opus on high found 78%, both better than running one model twice.
- **Separate building from reviewing.** Let one model build and run each review in a fresh session with clean context, with Opus orchestrating the agents and defining scope.
- **Reserve X-high for complex audits.** Use X-high for work like reviewing an entire repo, and use Gemini 4 Neon for security reviews when needed.

## Related

- [[2026-12-22 Claude Opus 5.6 and Sonnet 5.6 The Ultimate Guide for PMs]]
- [[2026-12-15 The Roadmap to Becoming a Product Builder (PB)]]
- [[2026-12-16 The Rise of the Full-Stack Builder]]
