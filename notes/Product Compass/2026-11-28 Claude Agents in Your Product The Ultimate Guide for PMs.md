# Claude Agents in Your Product: The Ultimate Guide for PMs

**Source**: [Product Compass](https://www.productcompass.pm/p/build-ai-agents-with-claude)
**Author**: Pawel Huryn | **Date**: Nov 28, 2026

---

## Summary

Building customer-facing AI agents is a core PM skill, and it is more manageable than it seems. Pawel Huryn argues that PMs should specify each embedded agent with an agent card, enforce critical rules in code rather than prompts, and test security before launch.

## Key Takeaways

- **Separate workspace agents from embedded agents.** Workspace agents like Claude Code help you work, while embedded agents face customers and carry far higher risk in data privacy, real transactions, and reputation, so they need stricter discipline.
- **Enforce critical rules in code, not prompts.** Restrict each agent's tools to what it needs, pin sensitive parameters such as user email so the code injects them, and require a human click to approve any change the agent proposes.
- **Write an agent card before building.** Define the agent's job, who it talks to, what it can see, each tool and whether it reads, proposes, or executes changes, what it can never do, and its cost and rate limits.
- **Choose the Messages API for cost and flexibility.** In the author's tests it was the most cost-efficient option and can be hosted anywhere, while Agent SDK and Managed Agents remain alternatives.
- **Test for failure before launch.** Deliberately try to make the agent misbehave and verify it cannot perform actions it is not permitted to take, focusing on security and implementation checks rather than AI evals.

## Related

- [[2026-11-19 Agent Sandboxes Explained - A Guide for Product Teams]]
- [[2026-11-20 How to Ship to Production with AI Agents]]
- [[2026-09-14 Product Engineering for PMs, Part 3 Build a SaaS App Without Coding]]
