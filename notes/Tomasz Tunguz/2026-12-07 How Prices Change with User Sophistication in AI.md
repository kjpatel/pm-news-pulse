# How Prices Change with User Sophistication in AI

**Source**: [Tomasz Tunguz](https://tomtunguz.com/how-prices-change-with-user-sophistication-in-ai/)
**Author**: Tomasz Tunguz | **Date**: Dec 07, 2026

---

## Summary

AI software splits into quick Q&A, which is cheap and getting cheaper, and autonomous agents, which consume about 1,000x more tokens and erode gross margins. Teams must choose among four pricing strategies (eat the loss, bill the buyer, cap usage, or use a harness to cut cost), and often combine them.

## Key Takeaways

- **Segment your users by AI usage pattern.** Separate quick-question users from autonomous-agent users, since their token costs differ by orders of magnitude and each needs its own pricing approach.
- **Model agent token consumption before setting flat prices.** Agent loops can use about 1,000x more tokens than Q&A, so estimate per-user agent costs and check whether a flat seat price still clears gross margin.
- **Move to usage or outcome billing when margins go negative.** Replit shifted to effort-based billing after agents cut its gross margin from 36% to -14%, and per-outcome pricing works only while model spend stays below the value of the outcome.
- **Build a harness around cheaper models for repeated workflows.** Routing, caching, fewer steps, and custom or open models can restore margins, as Harvey did after a 20x token surge, but this requires domain-specific evals to keep quality intact.
- **Use free tiers as a funnel into enterprise contracts.** Claude Code's heavily subsidized individual plans convert power users into enterprise deals, but this only works if enterprise revenue offsets the cost of the subsidized tail.

## Related

- [[2026-09-17 The Harness Margin Opportunity]]
- [[2026-09-23 The Most Important Market in AI is the Middle]]
- [[2026-03-20 The Pricing Power of Agents]]
