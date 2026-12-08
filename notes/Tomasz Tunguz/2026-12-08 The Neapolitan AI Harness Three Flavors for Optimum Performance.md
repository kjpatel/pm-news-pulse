# The Neapolitan AI Harness : Three Flavors for Optimum Performance

**Source**: [Tomasz Tunguz](https://tomtunguz.com/the-three-models-every-ai-harness-needs/)
**Author**: Tomasz Tunguz | **Date**: Dec 08, 2026

---

## Summary

Tunguz argues that an efficient AI agent harness should split work across three model tiers: a state-of-the-art model as architect, a mid-range or local model as worker, and a small fast model as router. On his laptop, this setup moves 70-80% of agent work off the cloud and makes routing decisions effectively free, which improves both cost and what the harness can afford to verify.

## Key Takeaways

- **Assign models by role, not by task count.** Use a frontier model only for planning, ambiguous problems, and hard debugging (roughly 20-30% of work), and let cheaper models handle the decomposed execution steps.
- **Decompose plans into worker-executable steps.** Frontier spending drops only if the architect's plan is broken into steps a mid-range or local worker can complete reliably.
- **Run a local worker model for high-volume execution.** A locally loaded model served through a tool like Ollama can handle multiple concurrent threads at no per-token cost once the hardware is paid for.
- **Use a small classifier to route decisions.** A fast, inexpensive decision model can run thousands of routing calls per day, which lets the harness check more outputs and escalate only failures to stronger models.
- **Measure cost blends, not list prices.** Compare blended cost per million tokens at your real input-to-output ratio, since a 200:1 ratio shifts the economics substantially and reveals where spend actually goes.

## Related

- [[2026-11-05 Agent Harness How I Built My Own Claude Code, Step by Step]]
- [[2026-10-13 Decision Models Explained - The New AI Building Block for Product Teams]]
- [[2026-07-14 The Harness Is the New Battleground]]
