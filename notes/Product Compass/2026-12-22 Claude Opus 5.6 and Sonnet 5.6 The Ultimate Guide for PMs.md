# Claude Opus 5.6 and Sonnet 5.6: The Ultimate Guide for PMs

**Source**: [Product Compass](https://www.productcompass.pm/p/claude-opus-5-6-guide)
**Author**: Pawel Huryn | **Date**: Dec 22, 2026

---

## Summary

Claude Opus 5.6 and Sonnet 5.6 are a much bigger leap than the version number suggests, and their results depend largely on how well PMs delegate to them. Many complaints about the models trace back to weak delegation, missing boundaries, and agentic setups that were never fixed, not to the models themselves.

## Key Takeaways

- **Delegate goals, not steps:** Share the goal and how success will be scored, then let the model work out the steps instead of writing strict instructions.
- **Define boundaries explicitly:** Pair delegation with clear autonomy limits and constraints, such as what the agent may access or change, so you can trust it without micromanaging.
- **Run Opus 5.6 at Extra effort by default:** Use Extra (xhigh) for complex work like coding, prototyping, or multi-document analysis to avoid premature shortcuts, and use Sonnet 5.6 High as the main agent on tighter budgets.
- **Keep auto-compact at its default and guide it:** Leave the 400K default in place, and use /compact with a note about the new task and the plan to keep cache costs down in long sessions.
- **Use multiple models and verify claims:** Have Opus orchestrate, use other models for implementation and code review, and treat agent outputs as claims to confirm with independent review and tests.

## Related

- [[2026-12-21 My honest Opus 5.6 and Sonnet 5.6 review]]
- [[2026-04-27 Claude Code's Limits Are Generous. The Problem Is Your Setup.]]
- [[2026-11-09 Claude Fable 5.2 review fast, creative, and finally not annoying]]
