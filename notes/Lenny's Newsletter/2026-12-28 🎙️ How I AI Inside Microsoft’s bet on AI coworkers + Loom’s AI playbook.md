# 🎙️ How I AI: Inside Microsoft’s bet on AI coworkers + Loom’s AI playbook

**Source**: [Lenny's Newsletter](https://www.lennysnewsletter.com/p/how-i-ai-inside-microsofts-bet-on)
**Author**: Lenny Rachitsky (featuring Jacob Andreou, Zach Waugh, and Rick Messer) | **Date**: Dec 28, 2026

---

## Summary

This How I AI episode argues that AI products succeed when the product shape, context, and workflow fit the user, not when they rely on raw model intelligence alone. It shows this through Microsoft's rebuild of Copilot around enterprise context and Loom's six-week rebuild of its Mac app with Codex and Cursor.

## Key Takeaways

- **Fix the core before experimenting with new form factors.** Microsoft found Copilot wasn't yet a great product, so it prioritized foundational evals, quality fixes, customer-specific fixes, and function-level workflows for finance, sales, and HR before exploring new interfaces.
- **Invest in context, not just model capability.** Microsoft's Work IQ maps the company's "work chart" (how work actually flows) rather than only the org chart, giving the AI a semantic understanding of the business. Consider what internal knowledge your AI tools can access before upgrading models.
- **Let non-developers build in a cloud sandbox.** Copilot Code runs inside the company's secure tenant, so people can build dashboards and apps without exposing local machines. Microsoft's head of user research used it to replace PDF attachments with a live dashboard.
- **Build a debug panel before polishing.** Loom exposed live controls (like camera masking) so designers could tune the real app, then screenshotted the settings and turned them into a precise prompt. Make adjustable controls visible early so iteration happens on working software.
- **Hand merge conflicts and debugging runbooks to agents.** Loom's engineer says he hasn't resolved a merge conflict manually in a year, and the team turned debugging runbooks into reusable skills (e.g., Datadog and Sentry triage) that support staff can also run. Break large PRs apart early, since a 30-day unmerged PR still caused problems.

## Related

- [[2026-12-23 How Microsoft fixed Copilot, and why context beats smarter models Jacob Andreou]]
- [[2026-11-02 How Figma’s PMs actually use AI every day Ezra Mechaber (PM, Figma)]]
- [[2026-11-09 🎙️ How I AI How this founder built a better Duolingo with Codex]]
