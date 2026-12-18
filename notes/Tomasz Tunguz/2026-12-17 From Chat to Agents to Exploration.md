# From Chat to Agents to Exploration

**Source**: [Tomasz Tunguz](https://tomtunguz.com/from-chat-to-agents-to-exploration/)
**Author**: Tomasz Tunguz | **Date**: Dec 17, 2026

---

## Summary

AI use is evolving from single-turn chat to parallelized agents and now to exploratory swarms that search for new opportunities on their own. Tunguz argues that exploration needs clear missions, evaluation criteria, shared learnings, a balance of exploration and exploitation, and strict write guardrails, and he reports running five such swarms.

## Key Takeaways

- **Define a bounded mission for each exploration swarm.** Give agents a clear objective and boundary so they know which problem to solve and when to stop.
- **Write explicit pass/fail evaluation criteria.** Agents need concrete rules to judge candidate solutions instead of relying on subjective impressions.
- **Maintain a persistent log of what worked and what failed.** Shared learnings let the swarm build on past results rather than repeating dead ends.
- **Balance exploration against exploitation.** Use a strategy such as Thompson sampling so the swarm does not lock onto the first decent answer.
- **Restrict write access by default.** Let agents explore in read-only mode and require explicit approval before they change live systems.

## Related

- [[2026-05-29 Skill Distillation]]
- [[2026-09-24 Thinking in Systems, Shipping in Loops]]
- [[2026-06-22 Agent Loops for PMs 20+ You Can Run This Week]]
