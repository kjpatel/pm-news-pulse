# How to Build a Software Factory as a PM

**Source**: [Product Growth](https://www.news.aakashg.com/p/sentry-software-factory)
**Author**: Aakash Gupta | **Date**: Dec 19, 2026

---

## Summary

PMs should own the judgment layer of a 'software factory,' the loop of strategy, prioritization, prototyping, coding, and live monitoring that turns customer signals into shipped fixes. The author argues that PMs should set the metrics and decide which checks and how much autonomy agents get, whether the factory is light (human in the loop) or dark.

## Key Takeaways

- **Make the PM the owner of judgment:** Decide which problems the factory solves, which metrics it optimizes, and which checks it runs, even if engineering builds the system.
- **Close the loop with monitoring:** Wire error and evals monitoring (e.g., Sentry) into the process so shipped bugs feed back into strategy instead of surfacing only through angry customer emails.
- **Pull every customer touchpoint into strategy:** Aggregate social, review sites, support channels, in-app feedback, and call recordings into a feedback-signals process, tagged to the metric or guardrail each theme affects.
- **Prioritize by revenue, not ticket count:** Connect feedback clusters to ARR at stake, as in the SSO example ($2.4M ARR outweighed 2,000 performance tickets), and rank initiatives by strategic alignment and business impact.
- **Validate prototypes with synthetic and real users:** Have the AI generate multiple solution options, build the top few, and run persona-based agents through edge cases before testing with real users.

## Related

- [[2026-09-22 Advanced evals How to find (and fix) hidden AI failures in your product]]
- [[2026-06-17 The AI Product Operating Model]]
- [[2026-03-09 How to Build Product Strategy in the Age of AI Step-by-Step with Claude Code]]
