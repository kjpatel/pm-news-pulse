# State of AI 2026 : Office Hours with Peter Walker

**Source**: [Tomasz Tunguz](https://tomtunguz.com/state-of-ai-2026-office-hours/)
**Author**: Tomasz Tunguz (featuring Peter Walker) | **Date**: Dec 15, 2026

---

## Summary

This is an announcement for a 15-minute Office Hours conversation with Peter Walker, Head of Insights at OpenRouter, on the State of AI 2026. The discussion centers on OpenRouter data showing agent-driven traffic, a steep drop in token prices, open-weight models gaining token share, and the short useful life of newer models.

## Key Takeaways

- **Design for agent traffic, not human traffic:** Agents now send about four in five tokens on OpenRouter, and their usage patterns differ sharply from people's. Load-test, rate-limit, and monitor your product's AI features as machine-driven workloads.
- **Plan for falling token prices:** The price of a token fell 84% this year, and almost none of that drop came from cheaper models. Revisit your AI unit economics and pricing assumptions now, since costs per output are likely to keep falling even on the same models.
- **Build model-agnostic systems with a short shelf life in mind:** About 84% of tokens go to models less than three months old, so a model's useful life is roughly a quarter. Abstract your model layer and schedule regular re-evaluations so you can swap models without rewriting the product.
- **Test open-weight models alongside closed ones:** Open-weight models took 78% of tokens, while closed models kept about three quarters of the dollars. Benchmark open-weight options on your core tasks to find cost savings, and keep closed models for the workloads where they justify their premium.

## Related

- [[2026-10-16 What on earth is going on with AI pricing and packaging]]
- [[2026-12-12 The Ultimate Guide to Cutting Your AI Bill]]
- [[2026-02-26 How to Price AI Products The Complete Guide for PMs]]
