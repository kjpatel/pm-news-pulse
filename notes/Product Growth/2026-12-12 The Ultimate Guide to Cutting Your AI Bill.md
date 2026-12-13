# The Ultimate Guide to Cutting Your AI Bill

**Source**: [Product Growth](https://www.news.aakashg.com/p/how-to-cut-your-ai-bill)
**Author**: Aakash Gupta | **Date**: Dec 12, 2026

---

## Summary

Aakash Gupta argues that AI spending should be optimized rather than simply minimized: teams should first raise output quality with evals, then cut costs while holding that quality steady. He shows that most of a Claude Code bill comes from cached input rather than expensive output, so the biggest savings come from targeting those buckets and using seat-based plans through a swappable harness.

## Key Takeaways

- **Break your bill into its four components** (input, cache write, cache read, output) and price them at current API list rates, since the token mix matters more than the raw token count.
- **Target the largest cost buckets first.** Cache reads and writes made up 87% of his spend, so trimming re-read conversation context saves more than optimizing the pricier output tokens, which were only 13%.
- **Run the AI Hike method:** raise quality with evals first, then step down to cheaper models or configurations only while your quality baseline holds.
- **Baseline cost and quality before changing anything.** Use a prompt to sum usage by model and token type over 30 days, and rate your top 10 task categories on a 1-10 scale to create a quality bar.
- **Build a harness that can swap between seat-based plans.** When one account runs out of included usage, switch to another account instead of paying API overage fees, which carry much less subsidy.

## Related

- [[2026-08-02 How to Cut Your AI Bill From $200 to $20 a Month]]
- [[2026-04-08 Claude Code Pricing Subscriptions vs API, Token Visibility, and the Models That]]
- [[2026-04-27 Claude Code's Limits Are Generous. The Problem Is Your Setup.]]
