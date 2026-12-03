# How to run Product Analytics when your Users are Agents

**Source**: [Department of Product](https://departmentofproduct.substack.com/p/how-to-run-product-analytics-when)
**Author**: Rich Holmes | **Date**: Dec 03, 2026

---

## Summary

Product analytics needs to track what AI agents do in a product, whether those actions succeeded, and why they failed, not just what human users click. The article illustrates this with real examples from Granola, Stripe, PostHog, and others.

## Key Takeaways

- **Instrument agent actions as first-class events:** Log which tasks agents start, which tools they call, and where they finish or abandon, so agent behavior appears alongside human funnels in your analytics.
- **Define success for agent sessions explicitly:** Set a clear outcome metric for each agent workflow (task completed, correct result, no human correction needed) before judging whether it 'worked.'
- **Capture failure reasons, not just failure rates:** Tag agent errors by cause, such as bad tool output, missing context, or ambiguous instructions, so you can tell which fix to make.
- **Compare agent and human paths on the same surface:** Segment dashboards by actor type (human, agent, or hybrid) to spot where agents succeed where people struggle and the reverse.
- **Review real agent transcripts regularly:** Sample actual sessions each week and read them alongside the metrics, since aggregate numbers often hide the specific reasoning breakdowns.

## Related

- [[2026-09-22 Advanced evals How to find (and fix) hidden AI failures in your product]]
- [[2026-11-19 Agent Sandboxes Explained - A Guide for Product Teams]]
- [[2026-11-05 Context Graphs Explained - A Guide for Product Teams]]
