# How to Build Your Own Local Agent

**Source**: [Tomasz Tunguz](https://tomtunguz.com/ninety-days-of-failed-experiments/)
**Author**: Tomasz Tunguz | **Date**: Dec 04, 2026

---

## Summary

Running a local AI agent on a Mac for privacy and cost depends less on the model than on the control system around it. A five-layer harness around Ollama moved 71% of calls local and cut calls per task from 2.88 to 1.26, with evals and a watchdog guarding quality.

## Key Takeaways

- **Treat the harness as the product, not the model.** Wrap a local model in pre-flight context injection, memory, skills, deterministic APIs, and validation, since swapping models is a single config change.
- **Make privacy boundaries hard rules, not routing guesses.** Keep email and tasks locked to the local model so inbox data never leaves the machine, and escalate only heavy research and coding to the cloud.
- **Convert repeated agent mistakes into deterministic code.** When a small model keeps writing the same faulty program, have an agent detect the pattern and rewrite it as fixed code.
- **Gate writes with hard-coded checks.** Block bad emails, conflicting calendar invites, and broken blog publishes with explicit gates, backed by a decision model that catches false positives.
- **Measure drift continuously.** Run daily evals, log production misses, and track friction events and policy revisions with a watchdog, since a local classifier with 82.9% accuracy still misses about one in six emails.

## Related

- [[2026-05-11 Localmaxxing]]
- [[2026-07-14 The Harness Is the New Battleground]]
- [[2026-12-08 The Neapolitan AI Harness Three Flavors for Optimum Performance]]
