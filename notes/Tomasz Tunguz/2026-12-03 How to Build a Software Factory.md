# How to Build a Software Factory

**Source**: [Tomasz Tunguz](https://tomtunguz.com/dan-shiebler-office-hours-debrief/)
**Author**: Tomasz Tunguz (featuring Dan Shiebler) | **Date**: Dec 03, 2026

---

## Summary

Dan Shiebler, CTO of Artemis Security, argues that when building costs almost nothing, the scarce skills become deciding what not to build and verifying what comes back. His team's software factory merged 72,000 pull requests in thirteen weeks with fewer than 25 engineers, and it relies on specification, testing, and telemetry rather than raw coding throughput.

## Key Takeaways

- **Treat the PRD as a tool for saying no.** Since agents can build almost anything quickly, write specs that explicitly reject requests, and run incoming requests (Artemis gets 10 to 25 a day) through multiple agents from different model providers before a product manager reviews them.
- **Invest in a production-like test environment and telemetry.** Build test environments that mimic production and monitoring that catches what tests miss, so agents can detect a 500 error, root-cause it, patch, test, and deploy with human review as the backstop.
- **Run one monorepo with a single fast pipeline.** Artemis runs one pipeline at about six deploys a day and bundles pull requests by test type to control CI costs as PR volume grows into the tens of thousands per month.
- **Build a feature more than once instead of over-designing it.** Use technical design docs to coordinate teams and reduce duplicated work, and accept that building a prototype is often faster than mapping hidden requirements on paper.
- **Make every engineer an architect.** Focus engineers on context and on questioning dependencies that agents introduce without being asked, since judgment is what remains valuable once typing is cheap.

## Related

- [[2026-05-31 I Don't Review the Code. I Review the Artifacts.]]
- [[2026-05-11 Spec-driven development The AI engineering workflow at Notion Ryan Nystrom]]
- [[2026-11-24 Engineering at Machine Speed]]
